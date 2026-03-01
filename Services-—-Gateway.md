### Роль в системе

Gateway — **единственная точка входа** в систему для клиентов. Он принимает HTTP-запросы, совместимые с S3 API, и оркестрирует работу трёх остальных сервисов: проверяет права через ReBAC, получает/записывает метаданные через Metadata Service, читает/пишет байты через Data Node.

Клиент никогда не знает о внутренней архитектуре. С его точки зрения — это обычный S3-совместимый endpoint.

**НЕ делает:**
- не хранит никаких данных сам (ни байтов, ни метаданных)
- не принимает решения о правах доступа (это ReBAC — он лишь вызывает Check и доверяет ответу)
- не знает о структуре графа прав (это детали ReBAC)
- не знает, где физически лежат байты (это детали Data Node)

---

### Как к нему обращаются

- **Протокол:** HTTP/1.1 и HTTP/2, порт `:8080` (конфигурируется через `HTTP_PORT`)
- **API:** S3-совместимый REST API (path-style: `/{bucket}/{key}`)
- **Аутентификация:** HTTP заголовок `Authorization: Bearer {token}` — Gateway извлекает `user_id` из токена (JWT или аналог). Сам токен не валидирует глубоко — передаёт `user_id` дальше.
- **Кто вызывает:** внешние клиенты (AWS SDK, boto3, curl, и т.п.)

---

### Общий принцип обработки каждого запроса

Для **любой** операции над объектом или бакетом Gateway выполняет следующую последовательность:

```
1. Извлечь user_id из токена
2. gRPC Check(user_id, action, resource) → ReBAC
3. Если DENY → 403 Forbidden, стоп
4. Если ALLOW → выполнить бизнес-логику (Metadata + Data Node)
5. Вернуть ответ клиенту
```

Никаких исключений из этого правила нет. Даже для ListBuckets.

---

### Поддерживаемые S3 операции

#### Бакеты

| HTTP метод | Path | S3 операция | action в ReBAC | object в ReBAC |
| --- | --- | --- | --- | --- |
| `PUT` | `/{bucket}` | CreateBucket | `create` | `bucket:{bucket}` |
| `DELETE` | `/{bucket}` | DeleteBucket | `delete` | `bucket:{bucket}` |
| `GET` | `/{bucket}` | ListObjects (V2) | `read` | `bucket:{bucket}` |
| `HEAD` | `/{bucket}` | HeadBucket | `read` | `bucket:{bucket}` |
| `GET` | `/` | ListBuckets | `read` | `user:{user_id}` |

#### Объекты

| HTTP метод | Path | S3 операция | action в ReBAC | object в ReBAC |
| --- | --- | --- | --- | --- |
| `PUT` | `/{bucket}/{key}` | PutObject | `write` | `object:{bucket}/{key}` |
| `GET` | `/{bucket}/{key}` | GetObject | `read` | `object:{bucket}/{key}` |
| `HEAD` | `/{bucket}/{key}` | HeadObject | `read` | `object:{bucket}/{key}` |
| `DELETE` | `/{bucket}/{key}` | DeleteObject | `delete` | `object:{bucket}/{key}` |
| `POST` | `/{bucket}/{key}?uploads` | CreateMultipartUpload | `write` | `object:{bucket}/{key}` |
| `PUT` | `/{bucket}/{key}?partNumber=N&uploadId=X` | UploadPart | `write` | `object:{bucket}/{key}` |
| `POST` | `/{bucket}/{key}?uploadId=X` | CompleteMultipartUpload | `write` | `object:{bucket}/{key}` |
| `DELETE` | `/{bucket}/{key}?uploadId=X` | AbortMultipartUpload | `write` | `object:{bucket}/{key}` |

---

### Детальные flow по операциям

#### CreateBucket

```
PUT /{bucket}
    ↓
-- NO ReBAC
    ↓
gRPC CreateBucket(name, owner_id) → Metadata Service → { bucket_id }
    ↓
WriteTuple("user:{uid}", "OWNER_OF", "bucket:{bucket}") → ReBAC
    ↓
200 OK
```

> WriteTuple в ReBAC — создатель автоматически становится владельцем (admin-доступ) через граф прав.

---

#### DeleteBucket

```
DELETE /{bucket}
    ↓
Check("user:{uid}", "delete", "bucket:{bucket}") → ALLOW
    ↓
gRPC DeleteBucket(bucket_name) → Metadata Service
    (Metadata Service вернёт FAILED_PRECONDITION если бакет не пуст)
    ↓
DeleteTuple("user:{uid}", "OWNER_OF", "bucket:{bucket}") → ReBAC
    ↓
204 No Content
```

---

#### PutObject (простая загрузка)

```
PUT /{bucket}/{key}
    ↓
Check("user:{uid}", "write", "object:{bucket}") → ALLOW
    ↓
gRPC StoreObject(stream body) → Data Node → { blob_id, etag }
    ↓
gRPC CreateObjectVersion(bucket, key, blob_id, size, etag) → Metadata Service → { version_id }
    ↓
WriteTuple("object:{bucket}", "PARENT_OF", "object:{bucket}/{key}")

    ↓
200 OK
Headers: ETag: "{etag}", x-amz-version-id: {version_id}
```

---

#### GetObject

```
GET /{bucket}/{key}
Headers: Range: bytes=0-1023  (опционально)
    ↓
Check("user:{uid}", "read", "object:{bucket}/{key}") → ALLOW
    ↓
gRPC GetObjectMeta(bucket, key) → Metadata Service → { blob_id, size, etag, content_type }
    ↓
gRPC RetrieveObject(blob_id, range_start, range_end) → Data Node → stream bytes
    ↓
200 OK (или 206 Partial Content если был Range)
Headers: Content-Length, Content-Type, ETag, Last-Modified
Body: stream bytes
```

---

#### HeadObject

То же что GetObject, но без тела — только метаданные из Metadata Service. Data Node не вызывается.

```
HEAD /{bucket}/{key}
    ↓
Check → ALLOW
    ↓
gRPC GetObjectMeta → Metadata Service → { size, etag, content_type, last_modified }
    ↓
200 OK (без body)
```

---

#### DeleteObject

```
DELETE /{bucket}/{key}
    ↓
Check("user:{uid}", "delete", "object:{bucket}/{key}") → ALLOW
    ↓
gRPC DeleteObjectMeta(bucket, key) → Metadata Service
    (Metadata Service публикует ObjectDeleted в Kafka, Data Node удалит файл async)
    ↓
DeleteTuple("user:{uid}", "HAS_PERMISSION", "object:{bucket}/{key}") → ReBAC  (если была явная запись)
    ↓
204 No Content
```

---

#### ListObjects (V2)

```
GET /{bucket}?list-type=2&prefix=photos/&max-keys=100&continuation-token=...
    ↓
Check("user:{uid}", "read", "bucket:{bucket}") → ALLOW
    ↓
gRPC ListObjects(bucket, prefix, max_keys, token) → Metadata Service → { objects[], next_token }
    ↓
200 OK
Body: XML (ListBucketResult) или JSON
```

---

#### Multipart Upload

```
1. POST /{bucket}/{key}?uploads
   Check → ALLOW
   gRPC InitiateMultipartUpload(content_type) → Data Node → { upload_id }
   200 OK { upload_id }

2. PUT /{bucket}/{key}?partNumber=1&uploadId={upload_id}   (повторяется N раз)
   Check → ALLOW (на каждую часть)
   gRPC UploadPart(upload_id, part_number, stream) → Data Node → { part_checksum }
   200 OK { ETag: part_checksum }

3. POST /{bucket}/{key}?uploadId={upload_id}
   Body: список частей { part_number, etag }[]
   Check → ALLOW
   gRPC CompleteMultipartUpload(upload_id, parts) → Data Node → { blob_id, etag }
   gRPC CreateObjectVersion(bucket, key, blob_id, ...) → Metadata Service → { version_id }
   200 OK { ETag, version_id }

4. DELETE /{bucket}/{key}?uploadId={upload_id}   (отмена)
   Check → ALLOW
   gRPC AbortMultipartUpload(upload_id) → Data Node
   204 No Content
```

---

### gRPC-клиенты внутри Gateway

Gateway является **клиентом** для всех трёх gRPC-сервисов. Макс должен инициализировать три gRPC connection pool при старте:

| Сервис | Адрес | Package / Service |
| --- | --- | --- |
| ReBAC / AuthZ | `authz:50051` | `rebac.authz.v1.PermissionService` |
| Metadata Service | `metadata:50052` | `opens3.metadata.v1.MetadataService` |
| Data Node | `storage:50053` | `opens3.storage.v1.DataStorageService` |

> Адреса конфигурируются через env vars, не хардкодятся.

---

### Обработка ошибок — маппинг gRPC → HTTP

| gRPC Status | HTTP статус | Когда возникает |
| --- | --- | --- |
| `OK` | `200 / 204` | успех |
| `NOT_FOUND` | `404 Not Found` | бакет/объект не существует |
| `ALREADY_EXISTS` | `409 Conflict` | CreateBucket с существующим именем |
| `FAILED_PRECONDITION` | `409 Conflict` | DeleteBucket непустого бакета |
| `PERMISSION_DENIED` / ReBAC `allowed=false` | `403 Forbidden` | нет прав |
| `INVALID_ARGUMENT` | `400 Bad Request` | невалидные параметры |
| `RESOURCE_EXHAUSTED` | `507 Insufficient Storage` | диск заполнен (Data Node) |
| `UNAVAILABLE` | `503 Service Unavailable` | downstream сервис недоступен |
| `INTERNAL` | `500 Internal Server Error` | непредвиденная ошибка |

Все ошибки возвращаются клиенту в S3-совместимом XML формате:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Error>
  <Code>NoSuchBucket</Code>
  <Message>The specified bucket does not exist</Message>
  <Resource>/my-bucket</Resource>
  <RequestId>abc123</RequestId>
</Error>
```

---

### Аутентификация и извлечение user_id

Gateway ожидает заголовок `Authorization: Bearer {token}`. Для MVP токен — это просто JWT, из которого Gateway берёт поле `sub` как `user_id` (UUID). Валидация подписи через публичный ключ (или shared secret — на усмотрение команды).

Если токен отсутствует или невалиден → `401 Unauthorized` (до вызова ReBAC).

```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
    ↓
Gateway: decode JWT → { sub: "550e8400-e29b-41d4-a716-446655440000" }
    ↓
user_id = "550e8400-..."
subject для ReBAC = "user:550e8400-..."
```

---

### Конфигурация (env vars)

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `HTTP_PORT` | `8080` | Порт HTTP-сервера |
| `AUTHZ_GRPC_ADDR` | `authz:50051` | Адрес ReBAC / AuthZ Service |
| `METADATA_GRPC_ADDR` | `metadata:50052` | Адрес Metadata Service |
| `STORAGE_GRPC_ADDR` | `storage:50053` | Адрес Data Node |
| `JWT_SECRET` | — | Секрет для валидации JWT (обязателен) |
| `JWT_ALGORITHM` | `HS256` | Алгоритм подписи JWT |
| `MAX_UPLOAD_SIZE_BYTES` | `5368709120` | Максимальный размер одного PutObject (5 GB) |
| `GRPC_TIMEOUT_MS` | `5000` | Таймаут для gRPC-вызовов к downstream сервисам |
| `KAFKA_BOOTSTRAP` | — | Kafka (опционально, если Gateway публикует события напрямую) |

---

### Health Check

- `GET /health` → `200 OK { "status": "ok" }` — liveness probe
- `GET /ready` → проверяет доступность всех трёх gRPC-сервисов через их Health Check — readiness probe

---

### Итоговая карта взаимодействий

```
                    ┌──────────────┐
                    │    Client    │
                    └──────┬───────┘
                           │ HTTP/S3 API
                    ┌──────▼───────┐
                    │   Gateway    │  (Макс, Go)
                    └──┬──┬────┬───┘
                       │  │    │
             ┌─────────┘  │    └──────────────┐
             │ gRPC       │ gRPC              │ gRPC
      ┌──────▼──────┐ ┌───▼──────────┐ ┌──────▼──────┐
      │    ReBAC    │ │   Metadata   │ │  Data Node  │
      │  AuthZ Svc  │ │   Service    │ │             │
      │   (Алекс)   │ │    (Аня)     │ │   (Илья)    │
      └─────────────┘ └──────┬───────┘ └──────┬──────┘
                             │                │
                             └────── Kafka ───┘
                                  object-deleted
                                  object-stored
```

---

