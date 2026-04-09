# Архитектура "Event-driven commit and outbox/inbox"

Для модели `Event-driven commit + outbox/inbox` я бы проектировал систему так.

## Главная идея

`Storage` делает `durable write` blob-данных и публикует `object-stored` как основной сигнал.  
`Metadata` асинхронно материализует объект и становится authoritative source для его видимости.  
Между сервисами нет общей транзакции и нет попытки симулировать `2PC`.

Это архитектура не про мгновенную согласованность, а про:

- `at-least-once delivery`
- `idempotency`
- `event choreography`
- `eventual consistency`
- `repair loops`

## Границы ответственности

`Storage` хранит:

- финальные immutable blob по `blob_id`
- минимальную техническую метаинформацию для диагностики и reconcile
- журналы локальных операций, если нужны для публикации событий

`Metadata` хранит:

- `bucket`
- `key`
- object identity
- current version
- историю версий
- delete markers / tombstones
- статус материализации
- `outbox`
- `inbox` для входящих событий

Практическое правило:

- blob может существовать физически и ещё не быть опубликованным объектом
- объект считается существующим для `GET/HEAD/LIST`, когда `Metadata` успешно материализовала запись

## Основной поток `PUT`

1. Клиент отправляет `PUT`.
2. `Gateway` проверяет `AuthZ` и отправляет байты в `Storage`.
3. `Storage` делает `durable write`, вычисляет `blob_id`, `etag`, `size_bytes`.
4. `Storage` публикует событие `object-stored`.
5. `Metadata` consumer читает событие.
6. `Metadata` проверяет `inbox`: если `event_id` уже обработан, повторно ничего не делает.
7. Если событие новое, `Metadata` в одной БД-транзакции:
   - создаёт или обновляет logical object
   - создаёт `object_versions`
   - обновляет `objects.current_version_id`
   - пишет запись в `inbox_processed_messages`
   - пишет исходящее событие в `outbox_events`
8. Отдельный relay публикует событие из `outbox`.
9. После коммита в `Metadata` объект становится видимым в `GET/HEAD/LIST`.

Ключевая граница commit здесь такая:

- `Storage` коммитит байты
- `Metadata` коммитит видимость объекта

Это разные commit points.

## Основной поток `DELETE`

Я бы проектировал удаление как metadata-first логическое удаление с асинхронной физической очисткой.

1. Клиент отправляет `DELETE`.
2. `Metadata` создаёт delete marker или ставит tombstone.
3. В той же БД-транзакции пишет событие в `outbox`.
4. Relay публикует событие удаления.
5. `Storage` consumer получает `object-deleted` или `delete-blob-requested`.
6. `Storage` идемпотентно удаляет blob или перемещает его в GC/trash.
7. Reconciler позже добивает хвосты, если физическое удаление не завершилось.

Так delete остаётся user-visible через metadata, а физическая очистка не ломает основной commit path.

## Какие Kafka topics я бы завёл

Минимум:

- `storage.object-events`
- `metadata.object-events`
- `storage.repair-events`
- `metadata.repair-events`

Если хочется проще на первом этапе, можно начать с двух:

- `storage.events`
- `metadata.events`

Пример событий в `storage.events`:

- `object-stored`
- `object-store-failed`
- `blob-delete-completed`
- `blob-delete-failed`

Пример событий в `metadata.events`:

- `object-materialized`
- `object-deleted`
- `object-materialization-failed`
- `repair-requested`

## Схема события `object-stored`

Минимальный полезный payload:

```json
{
  "event_id": "uuid",
  "event_type": "object-stored",
  "schema_version": 1,
  "occurred_at": "2026-04-09T12:00:00Z",
  "request_id": "req-123",
  "operation_id": "op-456",
  "bucket": "photos",
  "key": "2026/cat.jpg",
  "blob_id": "uuid",
  "etag": "md5-or-sha256",
  "size_bytes": 1048576,
  "content_type": "image/jpeg",
  "producer": "storage"
}
```

Без `event_id`, `request_id` и `operation_id` нормальный dedup и audit быстро становятся болезненными.

## Примерная схема таблиц в Metadata

### 1. objects

Логический объект по паре `(bucket_id, key)`.

```text
id uuid pk
bucket_id uuid not null
key text not null
current_version_id uuid null
created_at timestamptz not null
deleted_at timestamptz null
unique (bucket_id, key)
```

### 2. object_versions

Конкретные версии объекта.

```text
id uuid pk
object_id uuid not null references objects(id)
blob_id uuid not null
size_bytes bigint not null
etag text not null
content_type text not null
version_number bigint not null
is_delete_marker boolean not null default false
state text not null -- materializing, committed, deleting, deleted, failed
request_id text null
operation_id text null
created_at timestamptz not null
committed_at timestamptz null
unique (object_id, version_number)
unique (object_id, operation_id)
```

### 3. inbox_processed_messages

Журнал обработанных входящих событий.

```text
event_id text not null
consumer_name text not null
processed_at timestamptz not null
primary key (event_id, consumer_name)
```

### 4. outbox_events

Исходящие события metadata-сервиса.

```text
id uuid pk
aggregate_type text not null
aggregate_id uuid not null
event_type text not null
payload jsonb not null
created_at timestamptz not null
published_at timestamptz null
attempt_count int not null default 0
last_error text null
```

### 5. repair_jobs

Очередь или журнал задач на reconcile.

```text
id uuid pk
job_type text not null
object_id uuid null
blob_id uuid null
payload jsonb not null
state text not null -- pending, running, done, failed
attempt_count int not null default 0
created_at timestamptz not null
updated_at timestamptz not null
```

## Что важно в обработке consumer'ов

Обработчик `object-stored` должен быть идемпотентным:

- повтор того же `event_id` не создаёт новую версию
- повтор с тем же `operation_id` не создаёт дубликат эффекта
- commit offset в Kafka не должен быть единственной защитой от дублей

Хорошее практическое правило:

1. проверить `inbox`
2. если событие новое, применить доменный эффект в БД
3. записать `inbox`
4. записать `outbox`
5. только потом подтверждать Kafka offset

## Reconciliation workers

Это обязательная часть дизайна, а не приятное дополнение.

Я бы сделал минимум такие workers:

### 1. Orphan blob reconciler

Ищет blob в `Storage`, на которые нет ссылок в `Metadata`.

Действия:

- выдержать grace period
- попробовать восстановить metadata по audit trail
- если восстановление невозможно, отправить blob в GC

### 2. Dangling metadata reconciler

Ищет metadata, которые указывают на отсутствующий blob.

Действия:

- перепроверить по локальному storage registry
- если blob действительно пропал, пометить версию как `failed` или `corrupted`
- создать `repair_job`

### 3. Outbox relay sweeper

Ищет события в `outbox`, которые не были опубликованы.

Действия:

- ретрай публикации
- увеличить `attempt_count`
- алертить после порога ошибок

### 4. Materialization lag checker

Ищет `object-stored`, которые слишком долго не стали `object-materialized`.

Действия:

- повторно поставить задачу на materialization
- поднять метрику lag
- создать audit запись

## Основные инварианты системы

Явно зафиксируйте такие правила:

- для `(bucket, key)` в каждый момент времени есть не более одной current version
- одна и та же операция materialization не должна создавать две версии
- повторная обработка `object-deleted` не должна ломать состояние
- объект не считается опубликованным, пока `Metadata` не закоммитила его видимость
- orphan blobs и dangling metadata допустимы временно, но должны убираться repair loop'ами

## Слабые места и что с ними делать

### Сбой 1. Blob записан, событие не дошло

Что происходит:

- байты уже есть
- metadata о них не знает

Что помогает:

- журнал локальных storage операций
- periodic reconcile scan
- перепубликация `object-stored`

### Сбой 2. Metadata consumer обработал событие, но упал до commit offset

Что происходит:

- Kafka доставит событие снова

Что помогает:

- `inbox`
- уникальный `operation_id`
- идемпотентная materialization

### Сбой 3. Relay из outbox опубликовал событие дважды

Что происходит:

- downstream увидит дубль

Что помогает:

- consumer-side dedup
- стабильный `event_id`

### Сбой 4. Delete marker создан, а blob физически не удалён

Что происходит:

- user-facing delete уже завершён
- storage cleanup отстаёт

Что помогает:

- tombstone-first semantics
- `blob-delete-pending` / repair jobs
- GC worker

## Что вы реально изучите на этой архитектуре

- как работает `at-least-once delivery`
- почему без `idempotency` event-driven система разваливается
- как проводить границу между локальной транзакцией и публикацией события
- зачем нужны `outbox` и `inbox`
- как устроены `eventual consistency` и `repair loops`
- почему reconciliation нужно проектировать сразу, а не дописывать в конце

## Что бы я не делал

- не пытался бы симулировать `2PC`
- не полагался бы на Kafka offset как на единственную защиту от дублей
- не делал бы слишком бедные payload у событий
- не смешивал бы "blob физически записан" и "объект опубликован"
- не откладывал бы reconciliation на потом

## See also

- [Glossary](Glossary.md)
- [Основная проблема доставки и варианты ее решения](Основная-проблема-доставки-и-варианты-ее-решения.md)
- [Архитектура "Metadata authoritative pending/finalize"](Архитектура-"Metadata-authoritative---pending-finalize".md)
