Эта страница — единственный источник правды о том, что, куда и когда публикуется в Kafka. Если страница сервиса противоречит этой странице — правильная эта.
---
```mermaid
flowchart LR
    GW["🌐 Gateway"]
    META["🗄️ Metadata Service"]
    DN["💾 Data Node"]
    REBAC["🔐 ReBAC / AuthZ"]

    KOS[["Kafka\nobject-stored"]]
    KOD[["Kafka\nobject-deleted"]]
    KBD[["Kafka\nbucket-deleted"]]
    KAC[["Kafka\nauth-changes"]]
    KAA[["Kafka\nauth-audit"]]

    %% object-stored
    DN -->|publishes| KOS
    KOS -->|consumes| META

    %% object-deleted
    META -->|publishes| KOD
    KOD -->|consumes| DN
    KOD -->|consumes| REBAC

    %% bucket-deleted
    META -->|publishes| KBD
    KBD -->|consumes| REBAC

    %% auth-changes
    REBAC -->|publishes| KAC
    KAC -->|consumes| REBAC

    %% auth-audit
    REBAC -->|publishes| KAA

    %% styles
    style KOS fill:#ff9f43,color:#000
    style KOD fill:#ff9f43,color:#000
    style KBD fill:#ff9f43,color:#000
    style KAC fill:#ff9f43,color:#000
    style KAA fill:#ff9f43,color:#000
```

<img width="1326" height="602" alt="image" src="https://github.com/user-attachments/assets/f3c8ce93-929e-493b-93a2-6059e30dd1df" />

---

### Топики

| Топик | Кто пишет | Кто читает | Смысл |
|---|---|---|---|
| `object-stored` | Data Node | Metadata Service | blob полностью записан на диск |
| `object-deleted` | Metadata Service | Data Node, ReBAC | объект помечен удалённым в БД |
| `bucket-deleted` | Metadata Service | ReBAC | бакет удалён из БД |
| `auth-changes` | ReBAC | ReBAC (cache invalidator) | граф прав изменился → инвалидация Redis |
| `auth-audit` | ReBAC | (внешние системы / логи) | каждое решение Check — аудит |

---

### `object-stored`

**Кто публикует:** Data Node — сразу после того как blob полностью записан на диск.

**Кто читает:** Metadata Service — опциональная async-проверка консистентности. По основному флоу Gateway вызывает `CreateObjectVersion` по gRPC синхронно, не дожидаясь этого события. Событие нужно как страховка: если gRPC-вызов от Gateway до Metadata потерялся, Metadata может восстановить версию из Kafka.

**Когда публикуется:** после `StoreObject` и после `CompleteMultipartUpload`.

**Payload:**
```json
{
  "event_type": "ObjectStored",
  "timestamp_ms": 1709123456789,
  "blob_id": "3f2a1b4c-0001-...",
  "checksum_md5": "d41d8cd98f00b204e9800998ecf8427e",
  "size_bytes": 1048576
}
```

---

### `object-deleted`

**Кто публикует:** Metadata Service — сразу после того как объект помечен удалённым в PostgreSQL, до того как возвращает ответ Gateway.

**Кто читает:** двое:
- **Data Node** — удаляет blob с диска по `blob_id`
- **ReBAC** — делает `DETACH DELETE` узла объекта из Neo4j вместе со всеми его рёбрами (`HAS_PERMISSION`, `PARENT_OF` и т.п.)

**Когда публикуется:** в методе `DeleteObjectMeta`.

**Payload:**
```json
{
  "event_type": "ObjectDeleted",
  "timestamp_ms": 1709123456789,
  "blob_id": "3f2a1b4c-0001-...",
  "object_id": "a1b2c3d4-...",
  "bucket_id": "f0e1d2c3-...",
  "object_key": "photos/2026/cat.jpg",
  "bucket_name": "photos"
}
```

**Почему не синхронно:** Gateway не оркестрирует двух независимых потребителей (Data Node и ReBAC) — это хрупко. Metadata публикует факт, каждый реагирует сам. Также защищает от ситуации когда Gateway упал после Metadata но до вызовов downstream.

---

### `bucket-deleted`

**Кто публикует:** Metadata Service — после того как бакет удалён из PostgreSQL.

**Кто читает:** ReBAC — делает `DETACH DELETE` узла бакета из Neo4j вместе со всеми рёбрами (`OWNER_OF`, `HAS_PERMISSION` и т.п.).

**Когда публикуется:** в методе `DeleteBucket`, только если бакет был пустым (иначе `DeleteBucket` возвращает `FAILED_PRECONDITION` и до публикации не доходит).

> Data Node этот топик **не читает** — бакет можно удалить только если он пуст, значит файлов на диске уже нет.

**Payload:**
```json
{
  "event_type": "BucketDeleted",
  "timestamp_ms": 1709123456789,
  "bucket_id": "f0e1d2c3-...",
  "bucket_name": "photos",
  "owner_id": "550e8400-..."
}
```

**Почему не синхронно:** единообразие с `object-deleted`. Если Gateway упадёт после `DeleteBucket` в Metadata но до `DeleteTuple` в ReBAC — узел бакета зависнет в Neo4j навсегда. Kafka гарантирует что ReBAC получит событие и почистит граф независимо от состояния Gateway.

---

### `auth-changes`

**Кто публикует:** ReBAC — при каждом `WriteTuple` и `DeleteTuple`.

**Кто читает:** ReBAC сам себя (фоновый процесс `cache_invalidator`).

**Когда публикуется:** после успешной записи в Neo4j.

**Payload:**
```json
{
  "event_type": "tuple_written",
  "timestamp_ms": 1709123456789,
  "tuple": {
    "subject": "user:alice",
    "relation": "HAS_PERMISSION",
    "object": "bucket:photos"
  },
  "invalidation_hints": ["auth_decision:user:alice:*:bucket:photos"]
}
```

```json
{
  "event_type": "tuple_removed",
  "timestamp_ms": 1709123456789,
  "tuple": {
    "subject": "bucket:photos",
    "relation": "PARENT_OF",
    "object": "object:photos/cat.jpg"
  },
  "invalidation_hints": ["auth_decision:*:*:object:photos/cat.jpg"]
}
```

**Что делает `cache_invalidator`:** читает `invalidation_hints`, делает Redis `SCAN + DEL` по паттерну. Гарантирует что старые решения `Check` не остаются в кэше после изменения графа.

---

### `auth-audit`

**Кто публикует:** ReBAC — при каждом вызове `Check`.

**Кто читает:** никто внутри системы. Топик для внешнего мониторинга, логирования, compliance.

**Payload:**
```json
{
  "event_type": "ACCESS_GRANTED",
  "timestamp_ms": 1709123456789,
  "subject": "user:alice",
  "action": "read",
  "object": "object:photos/cat.jpg",
  "from_cache": true
}
```

---

### Полная карта событий по операциям

```
PutObject
─────────
Gateway → ReBAC: Check(user, write, bucket) — gRPC
Gateway → Data Node: StoreObject — gRPC stream
Data Node → Kafka[object-stored]: { blob_id, etag, size }
Gateway → Metadata: CreateObjectVersion — gRPC
Gateway → ReBAC: WriteTuple(bucket, PARENT_OF, object) — gRPC

GetObject / HeadObject / ListObjects / ListBuckets
───────────────────────────────────────────────────
Kafka не используется. Только gRPC.

DeleteObject
────────────
Gateway → ReBAC: Check(user, delete, object) — gRPC
Gateway → Metadata: DeleteObjectMeta — gRPC
Metadata → Kafka[object-deleted]: { blob_id, object_id, object_key, bucket_name }
  ├── Data Node читает → удаляет файл с диска
  └── ReBAC читает → DETACH DELETE узел объекта из Neo4j

CreateBucket
────────────
Kafka не используется.
Gateway → Metadata: CreateBucket — gRPC
Gateway → ReBAC: WriteTuple(user, OWNER_OF, bucket) — gRPC

DeleteBucket
────────────
Gateway → ReBAC: Check(user, delete, bucket) — gRPC
Gateway → Metadata: DeleteBucket — gRPC
  └── Metadata проверяет: бакет пустой? Нет → FAILED_PRECONDITION, стоп
Metadata → Kafka[bucket-deleted]: { bucket_id, bucket_name, owner_id }
  └── ReBAC читает → DETACH DELETE узел бакета из Neo4j
```

---

### Гарантии и важные моменты

**At-least-once доставка.** Kafka гарантирует что сообщение будет доставлено минимум один раз. Значит все обработчики должны быть идемпотентны:
- Data Node: удалить уже удалённый файл — не ошибка
- ReBAC: `DETACH DELETE` несуществующего узла — не ошибка

**Порядок событий.** Metadata публикует события **до** того как возвращает ответ Gateway. Это значит что к моменту когда клиент получает `204 No Content` — событие уже в Kafka, но Data Node и ReBAC могут обработать его чуть позже. Это нормально: объект уже недоступен через Metadata (`GetObjectMeta` вернёт `NOT_FOUND`), даже если файл ещё физически лежит на диске секунду-другую.

**Единственный источник правды об удалении** — Metadata Service. Он решает когда и что публиковать. Data Node и ReBAC никогда не инициируют удаление сами — только реагируют на события.

---

