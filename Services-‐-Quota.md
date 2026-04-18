## Quota Service

### Роль в системе

Quota Service — горячий сервис в системе. Вызывается **на каждом PutObject и CreateBucket** и отвечает на вопрос: **«есть ли у субъекта ресурс для выполнения этой операции?»**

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
┌──────────────────────────────────────────────────┐
│               Quota Service (Rust)               │
│                                                  │
│  ┌──────────────────────────────────────────┐    │
│  │  MemoryCache                             │    │
│  │                                          │    │
│  │  usage:  DashMap<String, UsageEntry>     │    │  ← горячий путь: ~100ns
│  │    UsageEntry { bytes, objects, buckets }│    │    shard-locked, атомарный
│  │                                          │    │    check-and-reserve
│  │  limits: DashMap<String, QuotaEntry>     │    │  ← меняется редко
│  │    QuotaEntry { bytes_limit,             │    │    -1 = unlimited
│  │               objects_limit,            │    │
│  │               buckets_limit }           │    │
│  │                                          │    │
│  │  dirty:  DashSet<String>                 │    │  ← только изменённые субъекты
│  └─────────────────┬────────────────────────┘    │
│                    │ flush каждые 1s (dirty only) │
│  ┌─────────────────▼────────────────────────┐    │
│  │  Redis DB 1 (appendfsync everysec)       │    │  ← персистентность
│  └──────────────────────────────────────────┘    │
└──────────────────────────────────────────────────┘
```

**Жизненный цикл данных:**
1. **Старт сервиса** → загрузка usage и limits из Redis в MemoryCache
2. **Горячий путь** → чисто in-memory, нет сетевых вызовов
3. **Фоновый flush** → каждые 1s пишем только dirty-записи в Redis; если ничего не изменилось — Redis не трогается
4. **SetQuota** → write-through: сразу пишет в cache И в Redis (лимиты важны)

**Redis-схема:**

```
quota:usage:{subject_id}  →  HASH { bytes, objects, buckets }
quota:limit:{subject_id}  →  HASH { bytes_limit, objects_limit, buckets_limit }

# Примеры
quota:usage:user:alice          →  { bytes: 3221225472, objects: 1500, buckets: 3 }
quota:usage:bucket:photos       →  { bytes: 1073741824, objects: 200, buckets: 0 }
quota:limit:user:alice          →  { bytes_limit: 10737418240, objects_limit: -1, buckets_limit: 100 }
quota:limit:bucket:photos       →  { bytes_limit: 5368709120, objects_limit: -1, buckets_limit: -1 }
```

**Dirty-set:** при каждом `update()` или успешном `check_and_reserve()` subject_id добавляется в `DashSet<dirty>`. Flush читает только эти ключи и очищает сет. `load_usage` при старте не помечает dirty — данные уже в Redis. `delete_subject` убирает ключ из dirty, чтобы удалённый субъект не был записан обратно.

**AOF как WAL:** `appendfsync everysec` — при крэше теряем максимум 1 секунду обновлений. Для счётчиков использования это допустимо.

---

### Алгоритм CheckQuota (reserve-and-rollback)

Ключевое свойство: **нет сетевых вызовов на горячем пути**, O(1).

Проблема наивного подхода (read → compare → write) — TOCTOU race condition при конкурентных загрузках. Решение — атомарный check-and-reserve через DashMap shard lock:

```
check_and_reserve(subject_id, delta, default_limit):

1. Читаем лимит из DashMap<limits> — O(1), ~50ns
2. DashMap<usage>.entry(subject_id).and_modify(|usage| {
       if would_exceed(usage, limit, delta):
           denied = Some(reason)     ← не трогаем usage
       else:
           usage.apply(delta)        ← резервируем
   })                                ← всё под одним shard lock
3. Если Allowed → dirty.insert(subject_id)
4. Возвращаем CheckResult
```

Проверка выполняется **дважды**: по пользователю и по бакету. Если пользователь прошёл, но бакет — нет, откатываем резервацию пользователя через `cache.update(subject_id, delta.negate())`.

---

### gRPC API

```protobuf
service QuotaService {
  // CheckQuota — синхронная проверка ПЕРЕД операцией.
  // Атомарно резервирует ресурс (reserve-and-rollback при превышении бакета).
  rpc CheckQuota(CheckQuotaRequest) returns (CheckQuotaResponse);

  // UpdateUsage — обновить счётчики ПОСЛЕ успешной операции.
  // Fire-and-forget. Delta может быть отрицательной (удаление).
  rpc UpdateUsage(UpdateUsageRequest) returns (UpdateUsageResponse);

  // GetUsage — текущее использование субъекта.
  rpc GetUsage(GetUsageRequest) returns (GetUsageResponse);

  // SetQuota — установить лимиты (admin). Write-through в Redis. -1 = unlimited.
  rpc SetQuota(SetQuotaRequest) returns (SetQuotaResponse);

  // GetQuota — прочитать лимиты субъекта.
  // NOT_FOUND если лимиты не заданы (субъект работает на дефолтах из env).
  rpc GetQuota(GetQuotaRequest) returns (GetQuotaResponse);

  // DeleteSubject — удалить все данные квоты (usage + limits).
  // Вызывается при удалении пользователя или бакета.
  rpc DeleteSubject(DeleteSubjectRequest) returns (DeleteSubjectResponse);

  // HealthCheck — NOT_SERVING если Redis недоступен.
  rpc HealthCheck(HealthCheckRequest) returns (HealthCheckResponse);
}
```

**Ключевые сообщения:**

```protobuf
message CheckQuotaRequest {
  string subject_id = 1;   // "user:{uuid}"
  string bucket_id  = 2;   // "bucket:{name}", пусто при CreateBucket
  ResourceDelta delta = 3;
}

message ResourceDelta {
  int64 bytes   = 1;  // Content-Length; 0 если неприменимо
  int64 objects = 2;
  int64 buckets = 3;
}

message CheckQuotaResponse {
  bool     allowed = 1;
  DenyCode code    = 2;  // заполнено только при allowed=false
  string   reason  = 3;  // человекочитаемое пояснение для отладки
}

enum DenyCode {
  DENY_CODE_UNSPECIFIED               = 0;
  DENY_CODE_USER_STORAGE_EXCEEDED     = 1;  // → HTTP 507
  DENY_CODE_BUCKET_STORAGE_EXCEEDED   = 2;  // → HTTP 507
  DENY_CODE_USER_BUCKET_LIMIT_REACHED = 3;  // → HTTP 400
  DENY_CODE_USER_OBJECT_LIMIT_REACHED = 4;  // → HTTP 400
}
```

---

### S3-совместимость: коды ошибок

При DENY Gateway обязан вернуть клиенту S3-совместимый ответ:

| DenyCode | HTTP | S3 Error Code |
|---|---|---|
| `USER_STORAGE_EXCEEDED` | 507 | `QuotaExceeded` |
| `BUCKET_STORAGE_EXCEEDED` | 507 | `QuotaExceeded` |
| `USER_BUCKET_LIMIT_REACHED` | 400 | `TooManyBuckets` |
| `USER_OBJECT_LIMIT_REACHED` | 507 | `QuotaExceeded` |

```xml
<Error>
  <Code>QuotaExceeded</Code>
  <Message>User storage quota exceeded.</Message>
  <Resource>/photos/cat.jpg</Resource>
  <RequestId>abc123</RequestId>
</Error>
```

> **Важно:** проверку `EntityTooLarge` (>5TB, >5GB без multipart) делает сам Gateway по Content-Length до вызова CheckQuota — это не задача Quota Service.

---

### Маппинг S3-операций → вызовы Quota Service

| S3 операция | CheckQuota | UpdateUsage |
|---|---|---|
| PutObject | ✅ subject_id=user, bucket_id=bucket, delta.bytes=Content-Length, delta.objects=1 | ✅ те же параметры (fire-and-forget) |
| GetObject | ❌ | ❌ |
| DeleteObject | ❌ | ✅ delta.bytes=-size, delta.objects=-1 (fire-and-forget) |
| CreateBucket | ✅ subject_id=user, bucket_id пустой, delta.buckets=1 | ✅ delta.buckets=1 |
| DeleteBucket | ❌ | ✅ delta.buckets=-1 для пользователя + DeleteSubject(bucket_id) |
| ListBucket / Head | ❌ | ❌ |

---

### Взаимодействие с другими сервисами

**Синхронные вызовы (в request path):**

```
PutObject:
  Gateway → Quota.CheckQuota(user_id, bucket_id, delta{bytes=size, objects=1}) → ALLOW
  Gateway → ... StoreObject, CreateObjectVersion ...
  Gateway → Quota.UpdateUsage(user_id, bucket_id, delta{bytes=size, objects=1})  [fire-and-forget]

CreateBucket:
  Gateway → Quota.CheckQuota(user_id, bucket_id="", delta{buckets=1}) → ALLOW
  Gateway → ... CreateBucket в Metadata ...
  Gateway → Quota.UpdateUsage(user_id, bucket_id="", delta{buckets=1})  [fire-and-forget]
```

**Kafka-потребление (async, Phase 2):**

| Топик | Событие | Действие Quota Service |
|---|---|---|
| `object-deleted` | Metadata пометила объект удалённым | `UpdateUsage(user, bucket, delta{bytes=-size, objects=-1})` |
| `bucket-deleted` | Metadata удалила бакет | `UpdateUsage(user, delta{buckets=-1})` + `DeleteSubject(bucket_id)` |
| `user-deleted` | *(future)* Users Service | `DeleteSubject(user_id)` + все его бакеты |

Kafka — страховочная сетка, не первичный путь обновления. Gateway вызывает UpdateUsage напрямую — это быстрее и даёт более точные счётчики.

---

### Обработка удалений

**DeleteObject:**
- Metadata публикует `object-deleted { user_id, bucket_id, size_bytes }`
- Quota: `UpdateUsage` с `delta.bytes=-size, delta.objects=-1` для user и bucket
- Идемпотентно: счётчики не уходят в минус (clamped at 0)

**DeleteBucket:**
- Metadata публикует `bucket-deleted { user_id, bucket_id }`
- Quota: `UpdateUsage(user, delta.buckets=-1)` + `DeleteSubject(bucket_id)`
- `DeleteSubject` удаляет из MemoryCache (usage + limits + dirty) и из Redis (`DEL quota:usage:bucket:{name} quota:limit:bucket:{name}`)

**DeleteUser *(future)*:**
- Users Service публикует `user-deleted { user_id }`
- Quota: `DeleteSubject(user_id)` + `DeleteSubject` для каждого из его бакетов

---

### Лимиты по умолчанию

Если для субъекта нет явно заданного лимита — применяются дефолты из env:

| Env Var | Default | Описание |
|---|---|---|
| `DEFAULT_USER_BYTES_LIMIT` | `10737418240` | 10 GiB на пользователя |
| `DEFAULT_USER_BUCKETS_LIMIT` | `100` | Макс. бакетов (как в AWS) |
| `DEFAULT_USER_OBJECTS_LIMIT` | `-1` | Без лимита |
| `DEFAULT_BUCKET_BYTES_LIMIT` | `-1` | Без лимита на бакет |
| `DEFAULT_BUCKET_OBJECTS_LIMIT` | `-1` | Без лимита |

---

### Конфигурация (env vars)

| Var | Default | Описание |
|---|---|---|
| `GRPC_PORT` | `50055` | gRPC порт |
| `REDIS_HOST` | `localhost` | Redis хост |
| `REDIS_PORT` | `6379` | Redis порт |
| `REDIS_DB` | `1` | Redis DB индекс (0 занят AuthZ) |
| `REDIS_PASSWORD` | — | Опционально |
| `REDIS_FLUSH_INTERVAL_MS` | `1000` | Интервал flush dirty-записей |
| `DEFAULT_USER_BYTES_LIMIT` | `10737418240` | |
| `DEFAULT_USER_BUCKETS_LIMIT` | `100` | |
| `DEFAULT_USER_OBJECTS_LIMIT` | `-1` | |
| `DEFAULT_BUCKET_BYTES_LIMIT` | `-1` | |
| `DEFAULT_BUCKET_OBJECTS_LIMIT` | `-1` | |
| `ENABLE_OTLP` | `false` | OTel экспорт; в docker-compose `true` |
| `OTLP_ENDPOINT` | `http://otel-collector:4317` | |

---

### Observability

- **gRPC метрики** (Tower `MetricsLayer`): `grpc_quota_requests_total`, `grpc_quota_response_total`, `grpc_quota_histogram_response_time_seconds`
- **Redis flush метрики** (`QuotaMetrics`): `quota_redis_flush_total`, `quota_redis_flush_errors_total`, `quota_redis_flush_entries`, `quota_redis_flush_duration_seconds`
- **Трейсы** (`#[instrument]`): span attributes `subject_id`, `allowed`, `bucket` на transport и service слоях. Flush-спаны на уровне `debug` чтобы не засорять трейсы.
- **Логи** → OTLP → Elasticsearch (Kibana) через `opentelemetry-appender-tracing`
- **Grafana дашборд**: `infra/otel/grafana/dashboards/quota.json` — 5 секций: Summary / Traffic / Latency / Errors / Redis Persistence

---

### Технический стек (Rust)

| Crate | Для чего |
|---|---|
| `tonic` | gRPC сервер |
| `prost` / `tonic-build` | кодогенерация из proto |
| `tokio` | async runtime |
| `dashmap` | `DashMap` (concurrent HashMap) + `DashSet` (dirty tracker) |
| `fred` | async Redis клиент с connection pool (8 соединений) |
| `tracing` + `opentelemetry-appender-tracing` | structured logging + OTLP export |
| `thiserror` | типизированные ошибки |

---

### Идеальная картина: интеграция с Users Service

Сейчас: лимиты устанавливаются через `SetQuota` RPC напрямую — это заглушка для разработки.

Идеально:
- **Users Service** — источник правды для лимитов (квота — атрибут пользователя/тарифного плана)
- При создании пользователя Users публикует `user-created { user_id, bytes_limit, buckets_limit }` в Kafka
- При смене тарифа — `quota-limits-changed { user_id, new_limits }`
- Quota Service потребляет → вызывает `SetQuota` внутренне → cache + Redis

Quota Service остаётся источником правды только для **usage** (факт использования). Лимиты — ответственность Users Service.

**До интеграции:** `SetQuota` RPC остаётся для ручной настройки и тестов.

---

### Health Check

`NOT_SERVING` если Redis недоступен (нельзя ни загрузить состояние, ни персистировать flush).

`SERVING` при деградации Kafka — in-memory данные актуальны, flush в Redis работает.
