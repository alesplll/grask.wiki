### Роль в системе

Единственный сервис в системе, который **физически хранит байты**. Его задача — принять blob, записать на диск и отдать обратно по запросу.

Data Node ничего не знает о S3 API, бакетах по имени или правах доступа. Он оперирует только одним понятием: **`blob_id` (UUID) → файл на диске**.

**НЕ делает:**
- не знает, кто такой пользователь и есть ли у него права (это ReBAC / AuthZ)
- не хранит метаданные объектов — имена ключей, bucket_id, версии (это Metadata Service)
- не общается напрямую с клиентом (это Gateway)
- не знает, что такое object key (`photos/2026/cat.jpg`) — это абстракция Metadata Service

---

### Как к нему обращаться

- **Протокол:** gRPC (unary + server-side streaming для чтения, client-side streaming для записи), порт `:50053` (конфигурируется через `GRPC_PORT`)
- **Package:** `opens3.storage.v1`, сервис `DataStorageService`
- **Proto-файл:** `proto/storage.proto`
- **Кто вызывает:** только **Gateway** (напрямую). Metadata Service никогда не обращается к Data Node.

---

### Концепция хранения

Каждый blob — это обычный файл на диске. Имя файла = `blob_id` (UUID v4).

```
/data/
  ├── 3f2a1b4c-0001-...  ← финальный blob (PutObject)
  ├── tmp_a1b2c3d4-...   ← временный файл multipart upload в процессе
  └── ...
```

**Multipart upload** хранится как набор отдельных part-файлов (`part_{part_number}_{upload_id}`). При CompleteMultipart они конкатенируются в один финальный blob и получают постоянный `blob_id`.

---

### Операции (gRPC API)

#### `StoreObject`

Принимает данные объекта и сохраняет как blob.

- **Когда вызывается:** Gateway получил `PutObject` от клиента, ReBAC дал ALLOW, Gateway вызывает этот метод.
- **Что делает:** генерирует `blob_id` (UUID), записывает байты на диск, возвращает `blob_id` Gateway. Gateway затем передаёт `blob_id` в Metadata Service.
- **Вход (client-streaming):**

  | поле | тип | описание |
  | --- | --- | --- |
  | `data` | bytes | chunk данных (повторяется в потоке) |
  | `size` | int64 | ожидаемый полный размер (в первом chunk) |
  | `content_type` | string | `"image/jpeg"` и т.п. |

- **Выход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `blob_id` | string (UUID) | идентификатор сохранённого blob |
  | `checksum_md5` | string | MD5 финального файла (для ETag) |

- **gRPC Status коды:**
  - `OK` — blob записан
  - `RESOURCE_EXHAUSTED` — диск заполнен
  - `INTERNAL` — ошибка I/O

---

#### `RetrieveObject`

Читает blob с диска и стримит байты.

- **Когда вызывается:** Gateway получил `GetObject` от клиента, ReBAC дал ALLOW, Gateway запрашивает данные по `blob_id` (который получил от Metadata Service).
- **Что делает:** открывает файл по `blob_id`, стримит в ответ.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `blob_id` | string (UUID) | какой blob отдать |
  | `range_start` | int64 | байт с которого начать (0 = с начала) |
  | `range_end` | int64 | байт на котором закончить (-1 = до конца) |

- **Выход (server-streaming):**

  | поле | тип | описание |
  | --- | --- | --- |
  | `data` | bytes | chunk данных |
  | `total_size` | int64 | полный размер blob (в первом chunk) |

- **gRPC Status коды:**
  - `OK` — данные отправлены
  - `NOT_FOUND` — `blob_id` не существует на диске
  - `INTERNAL` — ошибка I/O

---

#### `DeleteObject`

Удаляет blob с диска.

- **Когда вызывается:** **не напрямую Gateway'ем**. Data Node читает событие `ObjectDeleted` из Kafka (см. ниже) и сам удаляет файл.
- **Альтернативно** Gateway может вызвать этот метод напрямую как fallback (если Kafka недоступна), но это исключительный случай.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `blob_id` | string (UUID) | что удалить |

- **Выход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `success` | bool | `true` = удалён |

- **gRPC Status коды:**
  - `OK` — удалён (или уже не существовал — idempotent)
  - `INTERNAL` — ошибка файловой системы

---

#### `InitiateMultipartUpload`

Создаёт upload session.

- **Когда вызывается:** Gateway получил `CreateMultipartUpload` от клиента.
- **Что делает:** резервирует `upload_id` (UUID), создаёт директорию под временные part-файлы.
- **Вход:** `{ expected_parts: int32, content_type: string }`
- **Выход:** `{ upload_id: string }`

---

#### `UploadPart`

Загружает одну часть multipart upload.

- **Когда вызывается:** Gateway получил `UploadPart` от клиента (grpcStream).
- **Что делает:** записывает байты во временный файл `part_{part_number}_{upload_id}`.
- **Вход (client-streaming):**

  | поле | тип | описание |
  | --- | --- | --- |
  | `upload_id` | string | к какой сессии относится |
  | `part_number` | int32 | номер части (1..10000) |
  | `data` | bytes | chunk данных |

- **Выход:** `{ part_checksum_md5: string }`

---

#### `CompleteMultipartUpload`

Финализирует upload — собирает части в один blob.

- **Когда вызывается:** Gateway получил `CompleteMultipartUpload` от клиента.
- **Что делает:** конкатенирует part-файлы в порядке `part_number`, генерирует финальный `blob_id`, удаляет временные файлы.
- **Вход:**

  | поле | тип | описание |
  | --- | --- | --- |
  | `upload_id` | string | сессия для завершения |
  | `parts` | repeated `{ part_number: int32, checksum_md5: string }` | части в правильном порядке + их MD5 для валидации |

- **Выход:** `{ blob_id: string, checksum_md5: string }`

---

#### `AbortMultipartUpload`

Отменяет upload, чистит временные файлы.

- **Вход:** `{ upload_id: string }`
- **Выход:** `{ success: bool }`

---

### Что хранит

**Файловая система** (локальный диск или смонтированный том). Никакой своей БД нет.

```
/data/blobs/
    {blob_id_1}          ← финальные объекты
    {blob_id_2}
    ...
/data/multipart/
    {upload_id}/
        part_1
        part_2
        part_3
        ...
```

> **Замечание для Ильи:** можно сделать вложенность директорий `blobs/{blob_id[0:2]}/{blob_id}` чтобы не класть миллион файлов в один каталог — у ext4/xfs это начинает деградировать после ~100k файлов в одной директории.

---

### Kafka

Data Node участвует в двух Kafka-топиках:

| Топик | Роль | Событие | Когда |
| --- | --- | --- | --- |
| `object-deleted` | **Читает** | `ObjectDeleted` | Metadata Service помечает объект удалённым → Data Node удаляет blob с диска |
| `object-stored` | **Пишет** | `ObjectStored` | blob полностью записан на диск → Metadata Service фиксирует метаданные |

**Детальный flow через Kafka:**

```
[Kafka: object-deleted]
  Публикует: Metadata Service (когда Gateway вызвал DeleteObject)
  Потребляет: Data Node
  Payload: { blob_id, object_id, bucket_id, timestamp_ms }
  Действие Data Node: удаляет файл по blob_id, публикует подтверждение в object-deleted (другой partition или тот же топик с флагом confirmed=true)

[Kafka: object-stored]
  Публикует: Data Node (после StoreObject)
  Потребляет: Metadata Service
  Payload: { blob_id, checksum_md5, size_bytes, timestamp_ms }
  Действие Metadata Service: обновляет запись объекта — current_version_id, size, etag
```

> Схема с Kafka решает проблему согласованности: если Data Node упал в момент записи — Metadata Service не получит `object-stored` и не подтвердит версию. Объект останется "pending" и может быть очищен GC.

---

### Полный flow запросов

#### PutObject (простая загрузка)

```
Client → HTTP PUT /bucket/key
    ↓
Gateway: Check(user, "write", "object:bucket/key") → ALLOW
    ↓
Gateway → gRPC StoreObject(data stream) → Data Node
    ↓
Data Node записывает на диск, возвращает { blob_id, checksum_md5 }
    ↓
Data Node публикует ObjectStored { blob_id, ... } → Kafka
    ↓
Gateway → gRPC CreateObjectVersion(blob_id, ...) → Metadata Service
    ↓
Gateway → 200 OK { ETag: checksum_md5 }
```

#### GetObject

```
Client → HTTP GET /bucket/key
    ↓
Gateway: Check(user, "read", "object:bucket/key") → ALLOW
    ↓
Gateway → gRPC GetObjectMeta(bucket, key) → Metadata Service → { blob_id, ... }
    ↓
Gateway → gRPC RetrieveObject(blob_id) → Data Node → stream bytes
    ↓
Gateway → 200 OK + body stream
```

#### DeleteObject

```
Client → HTTP DELETE /bucket/key
    ↓
Gateway: Check(user, "delete", "object:bucket/key") → ALLOW
    ↓
Gateway → gRPC DeleteObjectMeta(bucket, key) → Metadata Service
    ↓
Metadata Service публикует ObjectDeleted { blob_id } → Kafka
    ↓
Data Node читает из Kafka, удаляет файл
    ↓
Gateway → 204 No Content
```

#### Multipart Upload

```
Client → CreateMultipartUpload  → Gateway → InitiateMultipartUpload → Data Node → upload_id
Client → UploadPart (N раз)    → Gateway → UploadPart → Data Node (grpcStream) → part checksum
Client → CompleteMultipartUpload → Gateway → CompleteMultipartUpload → Data Node → blob_id
    ↓
Data Node публикует ObjectStored → Kafka
    ↓
Gateway → Metadata Service: CreateObjectVersion(blob_id)
    ↓
Gateway → 200 OK
```

---

### Конфигурация (env vars)

| Переменная | По умолчанию | Описание |
| --- | --- | --- |
| `GRPC_PORT` | `50053` | Порт gRPC-сервера |
| `DATA_DIR` | `/data/blobs` | Директория для хранения blob-файлов |
| `MULTIPART_DIR` | `/data/multipart` | Директория для временных part-файлов |
| `KAFKA_BOOTSTRAP` | `localhost:9092` | Kafka bootstrap servers |
| `KAFKA_OBJECT_DELETED_TOPIC` | `object-deleted` | Топик для получения команд на удаление |
| `KAFKA_OBJECT_STORED_TOPIC` | `object-stored` | Топик для публикации подтверждений записи |
| `MAX_CHUNK_SIZE_BYTES` | `8388608` | Максимальный размер одного gRPC chunk (8 MB) |

---

### Health Check

Реализует стандартный gRPC Health Checking Protocol:
- `grpc.health.v1.Health/Check` — liveness/readiness probe
- Проверяет доступность директории `/data` (можно ли писать)

---
