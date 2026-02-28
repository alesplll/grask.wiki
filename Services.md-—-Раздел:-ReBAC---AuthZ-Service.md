---

## ReBAC / AuthZ Service

### Роль в системе

Единственный сервис авторизации в open-S3. Отвечает на вопрос: **«может ли `subject` выполнить `action` над `object`?»** — и возвращает ALLOW / DENY.

Решение принимается путём обхода графа отношений в Neo4j: пользователь → (транзитивно через группы) → ресурс.

**НЕ делает:**
- не аутентифицирует пользователей (это Gateway / IAM)
- не хранит метаданные объектов и бакетов (это Metadata Service)
- не хранит и не читает бинарные данные (это Data Storage) 
- тоесть он ничего не знает о том что там в чем содержится - ему похуй, галвное у кого к чему какой доступ, не более
- не знает ничего об HTTP-сессиях

---

### Как к нему обращаться

- **Протокол:** gRPC (unary), порт `:50051` (конфигурируется через `GRPC_PORT`)
- **Package:** `rebac.authz.v1`, сервис `PermissionService`
- **Proto-файл:** `proto/authz.proto`
- **gRPC Reflection:** включена — можно интроспектировать: `grpcurl -plaintext localhost:50051 list`
- **TLS:** в production — mTLS; в local/dev — без шифрования

---

### Соглашение об ID сущностей

Все идентификаторы в запросах имеют формат **`prefix:name`**. Префикс определяет тип узла в графе:

| Префикс | Тип узла | Пример |
|---|---|---|
| `user:` | User | `user:alice`, `user:42` |
| `group:` | Group | `group:editors`, `group:admins` |
| `bucket:` | Resource | `bucket:photos` |
| `object:` | Resource | `object:photos/cat.jpg` |
| `folder:` | Folder | `folder:reports/2024` |

**Gateway обязан знать это соглашение** и формировать `subject`, `object` по этому шаблону перед каждым вызовом `Check`.

Маппинг S3 API → поля `Check`:

| S3 операция | subject | action | object |
|---|---|---|---|
| GetObject | `user:{uid}` | `read` | `object:{bucket}/{key}` |
| PutObject | `user:{uid}` | `write` | `object:{bucket}/{key}` |
| DeleteObject | `user:{uid}` | `delete` | `object:{bucket}/{key}` |
| ListBucket | `user:{uid}` | `read` | `bucket:{bucket}` |
| CreateBucket | `user:{uid}` | `create` | `bucket:{bucket}` |
| DeleteBucket | `user:{uid}` | `delete` | `bucket:{bucket}` |

---

### Операции (gRPC API)

#### `Check`

Главный метод. Gateway вызывает его **перед каждой** операцией с данными.

- **Что делает:** проверяет авторизацию, сначала в Redis-кэше, при промахе — Cypher-запросом к Neo4j. Каждое решение аудитируется в Kafka для валидации Redis.
- **Вход:**

  | поле | тип | описание |
  |---|---|---|
  | `subject` | string | `"user:alice"` |
  | `action` | string | `"read"` / `"write"` / `"create"` / `"delete"` / `"admin"` |
  | `object` | string | `"bucket:photos"` / `"object:photos/cat.jpg"` |

- **Выход:**

  | поле | тип | описание |
  |---|---|---|
  | `allowed` | bool | `true` = ALLOW, `false` = DENY |
  | `reason` | string | отладочная строка (не использовать в бизнес-логике) |

- **gRPC Status коды:**
  - `OK` — запрос обработан (в т.ч. если `allowed=false`)
  - `INVALID_ARGUMENT` — неверный формат `subject`/`object` (нет префикса) или неизвестный `action`
  - `UNAVAILABLE` — Neo4j или Redis недоступны
  - `INTERNAL` — непредвиденная ошибка

- **Зависимости:** Redis (кэш) → Neo4j (граф) → Kafka (аудит-событие `ACCESS_GRANTED` / `ACCESS_DENIED`)

---

#### `WriteTuple`

Создаёт ребро в графе. Используется при выдаче прав (AdminAPI, IAM).

- **Что делает:** добавляет связь `(subject)-[:RELATION]->(object)` в Neo4j. После успеха публикует событие `tuple_written` в Kafka, которое инвалидирует кэш.
- **Вход:**

  | поле | тип | описание |
  |---|---|---|
  | `subject` | string | `"user:bob"` |
  | `relation` | string | `MEMBER_OF` / `HAS_PERMISSION` |
  | `object` | string | `"group:editors"` / `"bucket:photos"` |
  | `level` | string | **обязателен** при `MEMBER_OF`: нет. При `HAS_PERMISSION`: `read` / `write` / `create` / `delete` / `admin` |

- **Выход:** `{ success: bool }`
- **gRPC Status коды:**
  - `OK` — успешно или ребро уже существует (idempotent)
  - `INVALID_ARGUMENT` — `relation=HAS_PERMISSION` без корректного `level`; неверный префикс ID
  - `INTERNAL` — ошибка Neo4j

- **Зависимости:** Neo4j + Kafka (`auth-changes`, событие `tuple_written`)

---

#### `DeleteTuple`

Удаляет ребро из графа. Используется при отзыве прав.

- **Что делает:** удаляет связь `(subject)-[:RELATION]->(object)`. После успеха публикует `tuple_removed` в Kafka → CacheInvalidator инвалидирует соответствующие ключи Redis.
- **Вход:** `subject`, `relation`, `object` — аналогично `WriteTuple`, без `level`.
- **Выход:** `{ success: bool }`
- **gRPC Status коды:**
  - `OK` — успешно
  - `NOT_FOUND` — ребро не существует
  - `INVALID_ARGUMENT` — неверный формат полей
  - `INTERNAL` — ошибка Neo4j

- **Зависимости:** Neo4j + Kafka (`auth-changes`, событие `tuple_removed`)

---

#### `Read`

Возвращает все исходящие связи субъекта. Используется в AdminAPI и отладке.

- **Вход:** `{ subject: string }`
- **Выход:** список `RelationTuple { subject, relation, object, level? }`
- **gRPC Status коды:**
  - `OK` — всегда, даже если список пустой
  - `INVALID_ARGUMENT` — неверный формат `subject`
- **Зависимости:** Neo4j только

---

### Что хранит

**База данных:** Neo4j (граф).

#### Типы узлов

| Label | Префикс | Пример |
|---|---|---|
| `User` | `user:` | `user:alice` |
| `Group` | `group:` | `group:editors` |
| `Resource` | `bucket:`, `object:` | `bucket:photos`, `object:photos/cat.jpg` |
| `Folder` | `folder:` | `folder:reports/2024` |

#### Типы рёбер

| Тип | От → К | Свойства | Смысл |
|---|---|---|---|
| `MEMBER_OF` | User/Group → Group | — | Транзитивное членство. `user:alice → group:editors → group:all` |
| `HAS_PERMISSION` | User/Group → Resource | `level: read\|write\|create\|delete\|admin` | Явное разрешение с уровнем доступа |
| `PARENT_OF` | Resource/Folder → Resource | — | Иерархия: `bucket:photos → folder:2024 → object:photos/2024/x.jpg` |
| `OWNER_OF` | User → Resource | — | Legacy: полный доступ (эквивалент `HAS_PERMISSION {level: admin}`) |
| `VIEWER` | User → Resource | — | Legacy: только чтение (эквивалент `HAS_PERMISSION {level: read}`) |

#### Иерархия уровней (level на HAS_PERMISSION)

```
read < write < create < delete < admin
```
`admin` покрывает все действия. `read` — только чтение.

| Запрошенный action | Какие level разрешают |
|---|---|
| `read` | read, write, create, delete, admin |
| `write` | write, create, delete, admin |
| `create` | create, delete, admin |
| `delete` | delete, admin |
| `admin` | admin |

#### Логика проверки (граф-запрос)

**Путь 1 — транзитивный (основной):**
```cypher
MATCH (subj {id: $subject})-[:MEMBER_OF*0..]->(x)-[p:HAS_PERMISSION]->(res {id: $object})
WHERE p.level IN $allowed_levels
RETURN count(p) > 0 AS authorized
```
Нулевой шаг `*0..` означает, что `User` сам себе является "группой" — права можно выдать напрямую пользователю.

**Путь 2 — иерархия ресурсов (через PARENT_OF):**
```cypher
MATCH (subj {id: $subject})-[:MEMBER_OF*0..]->(x)-[p:HAS_PERMISSION]->(ancestor)
MATCH (ancestor)-[:PARENT_OF*0..]->(res {id: $object})
WHERE p.level IN $allowed_levels
RETURN count(p) > 0 AS authorized
```
Права на `bucket:photos` автоматически распространяются на `object:photos/cat.jpg`.

**Путь 3 — Legacy (fallback):**
Прямые рёбра `OWNER_OF` / `VIEWER` без уровня (обратная совместимость).

**Кэш:** Redis, ключ `auth_decision:{subject}:{action}:{object}`, TTL 30 с (конфигурируется).

---

### Kafka

| Топик | Роль | Событие | Формат сообщения |
|---|---|---|---|
| `auth-changes` | **Пишет** при WriteTuple | `tuple_written` | `{ event_type, timestamp_ms, tuple: {subject, relation, object}, invalidation_hints: [...] }` |
| `auth-changes` | **Пишет** при DeleteTuple | `tuple_removed` | то же |
| `auth-audit` | **Пишет** при каждом Check | `ACCESS_GRANTED` / `ACCESS_DENIED` | `{ event_type, timestamp_ms, subject, action, object }` |
| `auth-changes` | **Читает** (процесс `cache_invalidator`) | `tuple_written` / `tuple_removed` | инвалидирует Redis-ключи по паттерну `auth_decision:*:*:{object}` через `SCAN + DEL` |

> Аудит-события (`ACCESS_GRANTED` / `ACCESS_DENIED`) идут в отдельный топик `auth-audit` — чтобы не смешивать с событиями инвалидации кэша.

---

### Конфигурация (env vars)

| Переменная | По умолчанию | Описание |
|---|---|---|
| `GRPC_PORT` | `50051` | Порт gRPC-сервера |
| `NEO4J_URI` | `bolt://localhost:7687` | URI Neo4j |
| `NEO4J_USER` | `neo4j` | Пользователь Neo4j |
| `NEO4J_PASSWORD` | — | Пароль Neo4j (обязателен) |
| `REDIS_HOST` | `localhost` | Хост Redis |
| `REDIS_PORT` | `6379` | Порт Redis |
| `CACHE_TTL_SECONDS` | `30` | TTL решений в Redis |
| `KAFKA_BOOTSTRAP` | `localhost:9092` | Kafka bootstrap servers |
| `KAFKA_CHANGES_TOPIC` | `auth-changes` | Топик для событий инвалидации |
| `KAFKA_AUDIT_TOPIC` | `auth-audit` | Топик для аудита решений |

---

### Health Check

Сервис реализует стандартный [gRPC Health Checking Protocol](https://grpc.github.io/grpc/core/md_doc_health-checking.html):
- `grpc.health.v1.Health/Check` — используется для liveness/readiness probe в Kubernetes

---

### Как Gateway использует этот сервис

```
Входящий HTTP-запрос от клиента
    ↓
Gateway извлекает user_id из JWT / подписи запроса
    ↓
Формирует: subject="user:{uid}", action="read", object="bucket:{name}"
    ↓
gRPC: Check(subject, action, object) → { allowed, reason }
    ↓
allowed=false → 403 Forbidden (Gateway не идёт дальше)
allowed=true  → Gateway обращается к Data Storage / Metadata Service
```

При изменении прав (AdminAPI):
```
PUT /internal/acl/grant  → WriteTuple(subject, "HAS_PERMISSION", object, level)
PUT /internal/acl/revoke → DeleteTuple(subject, "HAS_PERMISSION", object)
```
