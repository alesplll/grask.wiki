# Architecture

Актуализировано: 2026-09-11.

## Текущий runtime

```text
Auth ──gRPC──> Users ──> PostgreSQL
 │
 └────────────> Redis (login attempts)

AuthZ ──> Neo4j
  ├────> Redis (decision cache)
  └────> Kafka (best-effort events)

Metadata ──> PostgreSQL
    └──────> Kafka (delete event после DB change, без outbox)

Storage ──> local filesystem
Quota ────> in-memory DashMap ──periodic flush──> Redis
```

Gateway и multi-node Storage пока отсутствуют. Текущий Metadata/Storage можно
вызывать по gRPC, но это ещё не S3-compatible end-to-end system.

## Целевой внешний write contract

```text
authenticate + authorize + reserve quota
→ durable Storage commit
→ atomic committed Metadata version/current pointer
→ HTTP success
```

После окончательного успеха следующий GET/HEAD/LIST должен видеть committed
version. Внутри можно использовать pending state и Kafka, но клиентский success
barrier остаётся после видимости Metadata. При ошибке quota reservation
компенсируется.

Retry одной внутренней операции определяется отдельным operation ID. ETag/content
hash не является operation ID; независимые PUT одинаковых bytes могут создавать
разные versions.

## Versioning и delete

Current pointer выбирает читаемую version. Pending overwrite не скрывает прежнюю
committed current. Если current — delete marker, обычный GET возвращает 404, но
historical versions остаются доступны по version ID. Permanent version delete и
physical blob GC — отдельная операция.

## События

DB change и Kafka publish не атомарны без transactional outbox. Целевая модель:
business state + outbox row в одной DB transaction, relay с at-least-once delivery,
idempotent consumers. Resource events несут стабильный generation/version ID,
чтобы позднее удаление не затронуло новый объект с тем же bucket/key.

## Распределённое хранение

`W + R > N` даёт только пересечение кворумов при дополнительных предпосылках и не
доказывает strong consistency само по себе. Read должен обращаться к подтверждённым
holders current version. Placement хранит topology epochs и repair state; status
`suspect` не заменяет fencing token, проверяемый Storage.

Текущий StoreObject сам создаёт UUID, поэтому для репликации требуется либо
coordinator-selected logical ID в API, либо mapping logical blob → node-local IDs.
