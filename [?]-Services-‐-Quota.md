---

## Quota Service

### Роль в системе

Quota Service — самый горячий сервис в системе. Вызывается **на каждом PutObject и CreateBucket** и отвечает на вопрос: **«есть ли у субъекта ресурс для выполнения этой операции?»**

Отслеживает текущее использование (байты, объекты, бакеты) и сравнивает с лимитами. Возвращает ALLOW / DENY ещё до того как Gateway начнёт стримить данные в Data Node.

**НЕ делает:**
- не аутентифицирует пользователей (это Gateway)
- не проверяет права доступа (это AuthZ)
- не знает о blob_id, физических файлах, ключах объектов
- не прерывает загрузки в процессе — только предварительный check
- не хранит лимиты как источник правды (в идеальной картине это Users Service)

---

### Как к нему обращаться

- **Протокол:** gRPC (unary), порт `:50055` (конфигурируется через `GRPC_PORT`)
- **Package:** `opens3.quota.v1`, сервис `QuotaService`
- **Proto-файл:** `shared/api/quota/v1/quota.proto`
- **Язык реализации:** Rust (`tonic` + `tokio`)

---

### Архитектура хранилища

Quota Service намеренно **не использует PostgreSQL**. Вся персистентность — Redis с AOF.

```
┌──────────────────────────────────────────────┐
│              Quota Service (Rust)            │
│                                              │
│  ┌────────────────────────────────────────┐  │
│  │  In-memory layer                       │  │
│  │                                        │  │
│  │  UsageMap:  DashMap<str, UsageEntry>   │  │  ← горячий путь: ~100ns
│  │    UsageEntry { bytes: AtomicI64,      │  │    lock-free чтение/запись
│  │                objects: AtomicI64,     │  │
│  │                buckets: AtomicI64,     │  │
│  │                dirty: AtomicBool }     │  │
│  │                                        │  │
│  │  LimitsMap: RwLock<HashMap<str, Lim>>  │  │  ← меняется редко
│  │    LimitEntry { bytes: i64,            │  │    -1 = unlimited
│  │                 objects: i64,          │  │
│  │                 buckets: i64 }         │  │
│  └──────────────────┬─────────────────────┘  │
│                     │ async flush каждые 500ms│
│  ┌──────────────────▼─────────────────────┐  │
│  │  Redis (AOF: appendfsync everysec)     │  │  ← персистентность
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

**Жизненный цикл данных:**
1. **Старт сервиса** → гидратация UsageMap и LimitsMap из Redis
2. **Горячий путь** → чисто in-memory, нет сетевых вызовов
3. **Фоновый flush** → каждые 500ms пишем dirty-записи в Redis пайплайном
4. **Изменение лимитов** → Redis Pub/Sub `quota:limits-changed` → обновляем LimitsMap

**Redis-схема:**

```
quota:limit:{subject_id}    → HASH { bytes, objects, buckets }
quota:usage:{subject_id}    → HASH { bytes, objects, buckets }

# Примеры
quota:limit:user:alice      → { bytes: 10737418240, objects: -1, buckets: 100 }
quota:limit:bucket:photos   → { bytes: 5368709120, objects: -1, buckets: -1 }
quota:usage:user:alice      → { bytes: 3221225472, objects: 1500, buckets: 3 }
quota:usage:bucket:photos   → { bytes: 1073741824, objects: 200, buckets: -1 }
```

**AOF как WAL:** `appendfsync everysec` — при крэше теряем максимум 1 секунду обновлений. Для счётчиков использования это допустимо.

---

### Алгоритм CheckQuota (reserve-and-rollback)

Ключевое свойство: **нет блокировок на горячем пути**, нет сетевых вызовов, O(1).

Проблема наивного подхода (read → compare → write) — TOCTOU race condition при конкурентных загрузках. Решение — атомарный increment с rollback:

```
1. Читаем лимит из LimitsMap (RwLock::read — не блокирует других читателей)
2. Если лимит == -1 (unlimited) → сразу ALLOW, увеличиваем счётчик
3. Если лимит > 0:
   a. fetch_add(delta) → получаем new_val атомарно
   b. Если new_val > limit → fetch_sub(delta) (rollback) → DENY
   c. Иначе → ALLOW, помечаем dirty=true
```

Проверка выполняется **дважды**: по пользователю и по бакету. Если пользователь прошёл, но бакет — нет, откатываем обе резервации.

---

### gRPC API

```protobuf
service QuotaService {
  // CheckQuota — синхронная проверка ПЕРЕД операцией.
  // Gateway вызывает это до StoreObject / CreateBucket.
  // Единственный блокирующий вызов в request path.
  rpc CheckQuota(CheckQuotaRequest) returns (CheckQuotaResponse);

  // UpdateUsage — обновить счётчики ПОСЛЕ успешной операции.
  // Gateway вызывает fire-and-forget (не ждёт ответа).
  // Kafka-события — backup path для случаев когда Gateway упал до вызова.
  rpc UpdateUsage(UpdateUsageRequest) returns (UpdateUsageResponse);

  // GetUsage — текущее использование субъекта (для admin UI / отчётов).
  rpc GetUsage(GetUsageRequest) returns (GetUsageResponse);

  // SetQuota — установить лимиты (admin). В будущем переедет в Users Service.
  rpc SetQuota(SetQuotaRequest) returns (SetQuotaResponse);

  // GetQuota — прочитать лимиты субъекта.
  rpc GetQuota(GetQuotaRequest) returns (GetQuotaResponse);

  rpc HealthCheck(HealthCheckRequest) returns (HealthCheckResponse);
}
```

**CheckQuotaRequest:**
```protobuf
message CheckQuotaRequest {
  string user_id     = 1;  // "user:alice"
  string bucket_id   = 2;  // "bucket:photos" (пусто при CreateBucket)
  int64  bytes_delta = 3;  // Content-Length, 0 если неизвестен
  QuotaOperation operation = 4;
}

enum QuotaOperation {
  PUT_OBJECT    = 0;
  CREATE_BUCKET = 1;
}

message CheckQuotaResponse {
  bool   allowed         = 1;
  string deny_reason     = 2;  // "user_storage_exceeded" | "bucket_storage_exceeded"
                                // | "user_bucket_limit" | "user_object_limit"
  int64  bytes_remaining = 3;  // сколько байт ещё можно залить (для заголовка ответа)
}
```

---

### S3-совместимость: коды ошибок

При DENY Gateway обязан вернуть клиенту S3-совместимый ответ:

| Причина отказа | HTTP | S3 Error Code |
|---|---|---|
| `user_storage_exceeded` | 507 | `QuotaExceeded` |
| `bucket_storage_exceeded` | 507 | `QuotaExceeded` |
| `user_bucket_limit` | 400 | `TooManyBuckets` |
| `user_object_limit` | 507 | `QuotaExceeded` |
| Объект > 5 TB | 400 | `EntityTooLarge` |
| Объект > 5 GB без multipart | 400 | `EntityTooLarge` |

```xml
<Error>
  <Code>QuotaExceeded</Code>
  <Message>User storage quota exceeded. 0 bytes remaining.</Message>
  <Resource>/photos/cat.jpg</Resource>
  <RequestId>abc123</RequestId>
</Error>
```

> **Важно:** проверку `EntityTooLarge` (>5TB, >5GB без multipart) делает сам Gateway по Content-Length до вызова CheckQuota — это не задача Quota Service.

---

### Маппинг операций → вызовы Quota Service

| S3 операция | CheckQuota | UpdateUsage |
|---|---|---|
| PutObject | ✅ user + bucket (bytes_delta=Content-Length) | ✅ +bytes, +objects (fire-and-forget) |
| GetObject | ❌ не нужен | ❌ не нужен |
| DeleteObject | ❌ не нужен | ✅ −bytes, −objects (fire-and-forget) |
| CreateBucket | ✅ user (operation=CREATE_BUCKET) | ✅ +buckets (fire-and-forget) |
| DeleteBucket | ❌ не нужен | ✅ −buckets, удалить bucket usage (fire-and-forget) |
| ListBucket | ❌ | ❌ |
| HeadObject | ❌ | ❌ |

---

### Взаимодействие с другими сервисами

**Синхронные вызовы (в request path):**

```
PutObject:
  Gateway → Quota.CheckQuota(user_id, bucket_id, content_length) → ALLOW/DENY
  [после успеха]
  Gateway → Quota.UpdateUsage(user_id, bucket_id, +size) [fire-and-forget]

CreateBucket:
  Gateway → Quota.CheckQuota(user_id, "", CREATE_BUCKET) → ALLOW/DENY
  [после успеха]
  Gateway → Quota.UpdateUsage(user_id, bucket_id=new, +1 bucket) [fire-and-forget]
```

**Kafka-потребление (async, backup path):**

| Топик | Событие | Действие Quota Service |
|---|---|---|
| `object-stored` | Data Node подтвердил blob | Backup: инкремент если UpdateUsage не дошёл |
| `object-deleted` | Metadata пометила удалённым | Декремент bytes + objects у user и bucket |
| `bucket-deleted` | Metadata удалила бакет | Декремент buckets у user, удалить `quota:usage:bucket:{name}` |
| `quota-limits-changed` | *(future)* Users Service изменил лимит | Обновить LimitsMap + Redis |
| `user-deleted` | *(future)* Users Service удалил пользователя | Удалить все ключи пользователя и его бакетов |

Kafka — страховочная сетка, не первичный путь обновления. Gateway вызывает UpdateUsage напрямую — это быстрее и даёт более точные счётчики.

---

### Обработка удалений

**DeleteObject:**
- Metadata публикует `object-deleted { user_id, bucket_id, size_bytes }`
- Quota Service: `user.bytes -= size_bytes`, `user.objects -= 1`, `bucket.bytes -= size_bytes`, `bucket.objects -= 1`
- Идемпотентно: если счётчик уходит в минус — фиксируем на 0

**DeleteBucket:**
- Metadata публикует `bucket-deleted { user_id, bucket_id }`
- Quota Service: `user.buckets -= 1`, удаляем ключ `quota:usage:bucket:{name}` из Redis и in-memory map
- Лимит бакета (`quota:limit:bucket:{name}`) тоже удаляем

**DeleteUser *(future)*:**
- Users Service публикует `user-deleted { user_id, owned_bucket_ids[] }`
- Quota Service: удаляет `quota:usage:user:{uid}`, `quota:limit:user:{uid}` и все связанные bucket-ключи

---

### Лимиты по умолчанию

Если для субъекта нет записи в Redis — применяются дефолты из env:

| Env Var | Default | Описание |
|---|---|---|
| `DEFAULT_USER_STORAGE_BYTES` | `10737418240` | 10 GB на пользователя |
| `DEFAULT_USER_BUCKET_COUNT` | `100` | Макс. бакетов (как в AWS) |
| `DEFAULT_USER_OBJECT_COUNT` | `-1` | Без лимита |
| `DEFAULT_BUCKET_STORAGE_BYTES` | `-1` | Без лимита на бакет |
| `DEFAULT_BUCKET_OBJECT_COUNT` | `-1` | Без лимита |

---

### Конфигурация (env vars)

| Var | Default | Описание |
|---|---|---|
| `GRPC_PORT` | `50055` | gRPC порт |
| `REDIS_URL` | `redis://localhost:6379` | Redis с включённым AOF |
| `KAFKA_BOOTSTRAP` | `localhost:9092` | |
| `KAFKA_OBJECT_STORED_TOPIC` | `object-stored` | |
| `KAFKA_OBJECT_DELETED_TOPIC` | `object-deleted` | |
| `KAFKA_BUCKET_DELETED_TOPIC` | `bucket-deleted` | |
| `USAGE_FLUSH_INTERVAL_MS` | `500` | Как часто сбрасывать dirty-счётчики в Redis |
| `DEFAULT_USER_STORAGE_BYTES` | `10737418240` | |
| `DEFAULT_USER_BUCKET_COUNT` | `100` | |
| `DEFAULT_USER_OBJECT_COUNT` | `-1` | |
| `DEFAULT_BUCKET_STORAGE_BYTES` | `-1` | |
| `DEFAULT_BUCKET_OBJECT_COUNT` | `-1` | |

---

### Технический стек (Rust)

| Crate | Для чего |
|---|---|
| `tonic` | gRPC сервер |
| `prost` / `tonic-build` | кодогенерация из proto |
| `tokio` | async runtime |
| `dashmap` | lock-free concurrent HashMap для UsageMap |
| `fred` | async Redis клиент с connection pooling |
| `rdkafka` | Kafka consumer |
| `tracing` | structured logging |

---

### Идеальная картина: интеграция с Users Service

Сейчас: лимиты устанавливаются через `QuotaService.SetQuota` напрямую — это заглушка.

Идеально:
- **Users Service** — источник правды для лимитов (квота — атрибут пользователя)
- При создании пользователя Users публикует `user-created { user_id, quota_limits }` в Kafka
- При изменении тарифного плана — `quota-limits-changed { user_id, new_limits }`
- Quota Service потребляет → обновляет LimitsMap + Redis, не хранит бизнес-логику тарифов

Quota Service остаётся источником правды только для **usage** (факт использования). Лимиты — это ответственность Users Service.

**До интеграции:** `SetQuota` RPC остаётся для ручной настройки и тестов.

---

### Health Check

`NOT_SERVING` если:
- Redis недоступен (нельзя ни загрузить состояние, ни персистировать)
- Не удалось загрузить usage при старте (corrupt data)

`SERVING` при деградации Kafka (в-памяти данные актуальны, flush в Redis работает).
