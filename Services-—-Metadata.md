
### Роль в системе

Metadata Service — **единственный источник правды о том, что существует в системе**. Он знает: какие бакеты созданы, какие объекты в них лежат, какой `blob_id` соответствует текущей версии объекта, и какой размер/ETag у каждой версии.

Именно через Metadata Service Gateway узнаёт `blob_id` перед тем, как пойти к Data Node за байтами. И именно в Metadata Service фиксируется факт успешной записи объекта.

**НЕ делает:**
- не хранит байты объектов (это Data Node)
- не проверяет права доступа (это ReBAC / AuthZ)
- не знает об HTTP-клиентах и S3 API (это Gateway)
- не генерирует `blob_id` — он его только записывает (генерирует Data Node)

---

### Как к нему обращаться

- **Протокол:** gRPC (unary), порт `:50052` (конфигурируется через `GRPC_PORT`)
- **Package:** `opens3.metadata.v1`, сервис `MetadataService`
- **Proto-файл:** `proto/metadata.proto`
- **Кто вызывает:** только **Gateway** (напрямую). Data Node никогда не вызывает Metadata Service по gRPC — только через Kafka.

---

### Концепция данных

Иерархия сущностей (из схемы):

```
Bucket (контейнер)
  └── Object (ключ внутри бакета, например photos/2026/cat.jpg)
        └── Version (неизменяемый снимок — blob_id + размер + ETag)
              current_version_id → указатель на актуальную версию
```

- **Bucket** — контейнер с уникальным именем и владельцем.
- **Object** — запись с ключом (`key`), привязанная к бакету. Сам по себе объект — это просто адрес; данные живут в версии.
- **Version** — неизменяемая запись: `blob_id` + `size_bytes` + `etag` + `created_at`. Создаётся при каждом успешном PutObject.
- **`current_version_id`** — указатель в таблице `objects` на актуальную версию. При новой загрузке указатель переключается, старые версии не удаляются (если включено versioning).

---

### Операции (gRPC API)

#### `CreateBucket`

- **Когда вызывается:** Gateway получил `PUT /{bucket}` от клиента, ReBAC дал ALLOW.
- **Что делает:** создаёт запись в таблице `buckets`. Если бакет уже существует — возвращает `ALREADY_EXISTS`.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `name` | string | имя бакета (уникальное) |
  | `owner_id` | string (UUID) | user_id владельца |

- **Выход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `bucket_id` | string (UUID) | присвоенный идентификатор |
  | `created_at` | int64 (unix ms) | время создания |

- **gRPC Status коды:**
  - `OK` — создан
  - `ALREADY_EXISTS` — бакет с таким именем уже есть
  - `INVALID_ARGUMENT` — пустое имя или невалидный owner_id
  - `INTERNAL` — ошибка БД

---

#### `DeleteBucket`

- **Когда вызывается:** Gateway получил `DELETE /{bucket}`, ReBAC дал ALLOW.
- **Что делает:** удаляет бакет. Если в бакете есть объекты — возвращает ошибку.
- **Вход:** `{ bucket_name: string }`
- **Выход:** `{ success: bool }`
- **gRPC Status коды:**
  - `OK` — удалён
  - `NOT_FOUND` — бакет не существует
  - `FAILED_PRECONDITION` — бакет не пуст
  - `INTERNAL` — ошибка БД

---

#### `GetBucket`

- **Когда вызывается:** Gateway проверяет существование бакета.
- **Вход:** `{ bucket_name: string }`
- **Выход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `bucket_id` | string (UUID) | |
  | `name` | string | |
  | `owner_id` | string (UUID) | |
  | `created_at` | int64 (unix ms) | |

- **gRPC Status коды:**
  - `OK` — найден
  - `NOT_FOUND` — не существует

---

#### `ListBuckets`

- **Когда вызывается:** Gateway получил `GET /` (список всех бакетов пользователя).
- **Вход:** `{ owner_id: string }`
- **Выход:** `{ buckets: repeated BucketInfo }`
- **gRPC Status коды:** `OK` всегда (пустой список если нет бакетов)

---

#### `CreateObjectVersion`

Главный метод записи. Вызывается после того, как Data Node успешно сохранил blob.

- **Когда вызывается:** Gateway получил `{ blob_id, checksum_md5 }` от Data Node и сообщает об этом Metadata Service.
- **Что делает:** создаёт или находит запись в `objects` (по `bucket_id` + `key`), создаёт новую версию в `versions`, обновляет `current_version_id` в `objects`.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `bucket_name` | string | имя бакета |
  | `key` | string | ключ объекта (`photos/2026/cat.jpg`) |
  | `blob_id` | string (UUID) | от Data Node |
  | `size_bytes` | int64 | размер объекта |
  | `etag` | string | MD5 от Data Node (будет возвращён клиенту как ETag) |
  | `content_type` | string | `"image/jpeg"` и т.п. |

- **Выход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `object_id` | string (UUID) | ID записи в таблице objects |
  | `version_id` | string (UUID) | ID новой версии |
  | `created_at` | int64 (unix ms) | |

- **gRPC Status коды:**
  - `OK` — версия зафиксирована
  - `NOT_FOUND` — бакет не существует
  - `INTERNAL` — ошибка БД

---

#### `GetObjectMeta`

Главный метод чтения. Вызывается перед каждым GetObject.

- **Когда вызывается:** Gateway получил `GET /{bucket}/{key}`, ReBAC дал ALLOW — нужно узнать `blob_id`.
- **Что делает:** ищет объект по `bucket_name` + `key`, возвращает метаданные текущей версии включая `blob_id`.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `bucket_name` | string | |
  | `key` | string | |
  | `version_id` | string (UUID, optional) | если нужна конкретная версия; пусто = текущая |

- **Выход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `object_id` | string (UUID) | |
  | `version_id` | string (UUID) | |
  | `blob_id` | string (UUID) | **главное поле** — нужно Gateway для запроса к Data Node |
  | `size_bytes` | int64 | |
  | `etag` | string | |
  | `content_type` | string | |
  | `last_modified` | int64 (unix ms) | |

- **gRPC Status коды:**
  - `OK` — найден
  - `NOT_FOUND` — объект или версия не существует
  - `INTERNAL` — ошибка БД

---

#### `DeleteObjectMeta`

- **Когда вызывается:** Gateway получил `DELETE /{bucket}/{key}`, ReBAC дал ALLOW.
- **Что делает:** помечает объект как удалённый (soft delete или реальное удаление записи), публикует событие `ObjectDeleted` в Kafka с `blob_id` чтобы Data Node удалил файл.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `bucket_name` | string | |
  | `key` | string | |

- **Выход:** `{ object_id: string, blob_id: string, success: bool }`
- **gRPC Status коды:**
  - `OK` — удалён (событие отправлено в Kafka)
  - `NOT_FOUND` — объект не существует
  - `INTERNAL` — ошибка БД или Kafka

---

#### `ListObjects`

- **Когда вызывается:** Gateway получил `GET /{bucket}?list-type=2` (S3 ListObjectsV2).
- **Что делает:** возвращает список объектов в бакете с поддержкой prefix и pagination.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `bucket_name` | string | |
  | `prefix` | string (optional) | `"photos/2026/"` |
  | `continuation_token` | string (optional) | для pagination (cursor) |
  | `max_keys` | int32 | по умолчанию 1000 |

- **Выход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `objects` | repeated ObjectInfo | список объектов |
  | `next_continuation_token` | string | пустой если это последняя страница |
  | `is_truncated` | bool | есть ли ещё результаты |

  `ObjectInfo`: `{ key, size_bytes, etag, last_modified, version_id }`

- **gRPC Status коды:**
  - `OK` — всегда (пустой список если нет объектов с таким prefix)
  - `NOT_FOUND` — бакет не существует

---

### Что хранит

**База данных:** PostgreSQL.

#### Схема таблиц

```sql
-- Бакеты
CREATE TABLE buckets (
    id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name       TEXT UNIQUE NOT NULL,
    owner_id   UUID NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Объекты (логические записи с ключом)
CREATE TABLE objects (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bucket_id          UUID NOT NULL REFERENCES buckets(id) ON DELETE CASCADE,
    key                TEXT NOT NULL,
    current_version_id UUID NULL,       -- указатель на актуальную версию
    UNIQUE (bucket_id, key)
);

-- Версии (неизменяемые снимки)
CREATE TABLE versions (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    object_id    UUID NOT NULL REFERENCES objects(id) ON DELETE CASCADE,
    blob_id      UUID NOT NULL,          -- ссылка на файл в Data Node
    size_bytes   BIGINT NOT NULL,
    etag         TEXT NOT NULL,          -- MD5 из Data Node
    content_type TEXT,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_deleted   BOOLEAN NOT NULL DEFAULT false
);
```

> Индексы нужны минимум на `objects(bucket_id, key)` и `versions(object_id)`. Для ListObjects с prefix — функциональный индекс на `objects(bucket_id, key text_pattern_ops)` чтобы `LIKE 'photos/2026/%'` работал через индекс.

#### Связи

```
buckets.id  ←── objects.bucket_id   (1:N)
objects.id  ←── versions.object_id  (1:N)
objects.current_version_id ──→ versions.id  (N:1, nullable pointer)
```

---

### Kafka

| Топик | Роль | Событие | Когда |
| --- | --- | --- | --- |
| `object-stored` | **Читает** (опционально) | `ObjectStored` | Data Node подтверждает запись blob — можно использовать для async-подтверждения версии вместо прямого gRPC |
| `object-deleted` | **Пишет** | `ObjectDeleted` | Metadata Service пометил объект удалённым → Data Node должен удалить blob с диска ->(параллельно) AuthZ должен удалить связь |

**Payload `ObjectDeleted`:**
```json
{
  "event_type": "ObjectDeleted",
  "timestamp_ms": 1709123456789,
  "blob_id": "3f2a1b4c-...",
  "object_id": "a1b2c3d4-...",
  "bucket_id": "f0e1d2c3-..."
}
```

> **Про `object-stored`:** по основному флоу Gateway вызывает `CreateObjectVersion` напрямую по gRPC сразу после получения `blob_id` от Data Node — это синхронный путь. Kafka `ObjectStored` — это асинхронный fallback или дополнительная проверка консистентности. Для MVP достаточно только синхронного пути.

---

### Полный flow запросов

#### PutObject

```
Gateway → gRPC StoreObject → Data Node → { blob_id, etag }
    ↓
Gateway → gRPC CreateObjectVersion(bucket, key, blob_id, size, etag) → Metadata Service
    ↓
Metadata Service: UPSERT objects, INSERT versions, UPDATE current_version_id
    ↓
Metadata Service → { object_id, version_id } → Gateway
    ↓
Gateway → 200 OK { ETag }
```

#### GetObject

```
Gateway → gRPC GetObjectMeta(bucket, key) → Metadata Service
    ↓
Metadata Service: SELECT objects JOIN versions WHERE bucket+key, current_version
    ↓
Metadata Service → { blob_id, size, etag, content_type } → Gateway
    ↓
Gateway → gRPC RetrieveObject(blob_id) → Data Node → stream
```

#### DeleteObject

```
Gateway → gRPC DeleteObjectMeta(bucket, key) → Metadata Service
    ↓
Metadata Service: найти blob_id через current_version, пометить удалённым
    ↓
Metadata Service → Kafka: ObjectDeleted { blob_id, object_id }
    ↓
Metadata Service → { blob_id, success } → Gateway
    ↓
Gateway → 204 No Content
    (параллельно Data Node читает Kafka и удаляет файл)
```

#### ListObjects

```
Gateway → gRPC ListObjects(bucket, prefix, max_keys, token) → Metadata Service
    ↓
Metadata Service: SELECT objects WHERE bucket_id AND key LIKE prefix ORDER BY key LIMIT max_keys
    ↓
Metadata Service → { objects[], next_token, is_truncated } → Gateway
    ↓
Gateway → 200 OK { XML / JSON список }
```

---

### Конфигурация (env vars)

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `GRPC_PORT` | `50052` | Порт gRPC-сервера |
| `DATABASE_URL` | — | PostgreSQL DSN (обязателен), например `postgres://user:pass@localhost:5432/metadata` |
| `DB_MAX_CONNECTIONS` | `20` | Размер connection pool |
| `KAFKA_BOOTSTRAP` | `localhost:9092` | Kafka bootstrap servers |
| `KAFKA_OBJECT_DELETED_TOPIC` | `object-deleted` | Топик для публикации событий удаления |
| `KAFKA_OBJECT_STORED_TOPIC` | `object-stored` | Топик для (опционального) прослушивания подтверждений Data Node |

---

### Health Check

Реализует стандартный gRPC Health Checking Protocol:
- `grpc.health.v1.Health/Check` — liveness/readiness probe
- Проверяет доступность PostgreSQL (простой `SELECT 1`)

---

### Как Gateway использует этот сервис

```
Операция       │ Metadata Service метод         │ До или после Data Node?
───────────────┼────────────────────────────────┼──────────────────────────────
PutObject      │ CreateObjectVersion(blob_id)   │ ПОСЛЕ (blob_id получен от DN)
GetObject      │ GetObjectMeta → blob_id        │ ДО (нужен blob_id для DN)
DeleteObject   │ DeleteObjectMeta               │ ДО Data Node (DN через Kafka)
ListObjects    │ ListObjects                    │ Без Data Node (только метаданные)
CreateBucket   │ CreateBucket                   │ Без Data Node
DeleteBucket   │ DeleteBucket                   │ Без Data Node
HeadObject     │ GetObjectMeta                  │ Без Data Node (только meta)
```

---

