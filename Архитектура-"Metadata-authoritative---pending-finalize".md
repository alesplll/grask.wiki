  Для модели Metadata authoritative + pending/finalize я бы
  проектировал так.

  Главный принцип

  Metadata хранит:

  - bucket
  - key
  - object identity
  - versions
  - состояние загрузки
  - видимость объекта для чтения

  Storage хранит:

  - только blob по blob_id
  - временные multipart parts/staging blobs
  - минимум локальной метаинформации для GC и диагностики

  То есть объект photos/2026/cat.jpg существует не тогда, когда файл
  лежит на диске, а тогда, когда Metadata перевела его в committed.

  Примерная схема таблиц в Metadata

  1. buckets

  id uuid pk
  name text unique not null
  owner_id uuid not null
  created_at timestamptz not null
  deleted_at timestamptz null

  2. objects
     Это логический объект по паре (bucket_id, key).

  id uuid pk
  bucket_id uuid not null references buckets(id)
  key text not null
  current_version_id uuid null
  created_at timestamptz not null
  deleted_at timestamptz null
  unique (bucket_id, key)

  3. object_versions
     Это конкретные версии объекта.

  id uuid pk
  object_id uuid not null references objects(id)
  blob_id uuid not null
  size_bytes bigint not null
  etag text not null
  content_type text not null
  storage_class text not null default 'STANDARD'
  version_number bigint not null
  is_delete_marker boolean not null default false
  state text not null -- pending, committed, superseded, deleting,
  deleted, failed
  created_at timestamptz not null
  committed_at timestamptz null
  finalized_at timestamptz null
  request_id text null
  idempotency_key text null
  unique (object_id, version_number)
  unique (object_id, idempotency_key) -- если используете

  4. uploads
     Это upload session для single-part и multipart.

  id uuid pk
  bucket_id uuid not null references buckets(id)
  object_id uuid null references objects(id)
  key text not null
  upload_type text not null -- single, multipart
  state text not null -- initiated, uploading, blob_stored, finalized,
  aborted, expired, failed
  expected_parts int null
  content_type text null
  initiated_by uuid not null
  created_at timestamptz not null
  expires_at timestamptz not null
  final_blob_id uuid null
  request_id text null
  idempotency_key text null
  unique (bucket_id, key, idempotency_key)

  5. upload_parts
     Для multipart.

  id uuid pk
  upload_id uuid not null references uploads(id)
  part_number int not null
  staging_blob_id uuid not null
  size_bytes bigint not null
  etag text not null
  created_at timestamptz not null
  unique (upload_id, part_number)

  6. blob_references
     Не обязательно, но очень полезно для GC и reconcile.

  blob_id uuid pk
  ref_count int not null
  first_seen_at timestamptz not null
  last_seen_at timestamptz not null
  state text not null -- staging, referenced, deleting, orphaned

  Можно не делать отдельной таблицей в самом начале, но для настоящей
  системы она полезна.

  7. outbox_events
     Если хотите взрослую надёжность событий.

  id uuid pk
  aggregate_type text not null
  aggregate_id uuid not null
  event_type text not null
  payload jsonb not null
  created_at timestamptz not null
  published_at timestamptz null
  attempt_count int not null default 0

  8. inbox_processed_messages
     Если Metadata потребляет внешние события и нужна дедупликация.

  message_id text pk
  consumer_name text not null
  processed_at timestamptz not null

  Как это работает в pending/finalize

  Для обычного PutObject:

  1. GW вызывает InitiateUpload(bucket, key, ...)
  2. Metadata создаёт/находит object, создаёт uploads(state=initiated)
  3. GW грузит байты в Storage, но Storage пишет их как staging blob
  4. GW вызывает FinalizeUpload(upload_id, blob_id, size, etag)
  5. Metadata в транзакции:

  - проверяет upload state
  - создаёт object_versions(state=committed)
  - обновляет objects.current_version_id
  - помечает upload как finalized
  - пишет outbox event

  6. После этого объект виден в GET/HEAD/List

  То есть current_version_id меняется только в FinalizeUpload, не
  раньше.

  Какие состояния реально нужны

  Минимум:

  - initiated
  - uploading
  - blob_stored
  - finalized
  - aborted
  - expired
  - failed

  Для versions:

  - pending
  - committed
  - superseded
  - deleting
  - deleted

  Это важно, потому что именно состояния делают систему “настоящей”, а
  не просто CRUD над таблицами.

  Как хранить файлы в Storage

  Я бы разделил физически на 3 зоны:

  /data/
    blobs/
      ab/
        abcd-...-uuid
    staging/
      uploads/
        <upload_id>/
          object.bin           -- single-part staging
          part_00001
          part_00002
          manifest.json
    gc/
      trash/
        2026-04-08/
          <blob_id>

  Что где лежит:

  - blobs/ — только финальные immutable blob, адресуются по blob_id
  - staging/uploads/<upload_id>/ — всё временное до finalize
  - gc/trash/ — опциональная мягкая зона перед окончательным удалением

  Какой naming я бы выбрал

  Для финальных blob:

  /data/blobs/<blob_id[0:2]>/<blob_id>

  Для staging multipart:

  /data/staging/uploads/<upload_id>/part_00001
  /data/staging/uploads/<upload_id>/part_00002
  /data/staging/uploads/<upload_id>/manifest.json

  Для single-part upload:

  /data/staging/uploads/<upload_id>/object.bin

  Почему так лучше, чем сразу писать в финальный blob_id:

  - upload ещё не committed в metadata
  - проще GC зависших загрузок
  - проще различать staging и published data
  - легче отлаживать и восстанавливать partial failures

  Нужен ли Storage знать bucket/key
  Я бы сказал: для финального blob нет.
  Storage должен оставаться blob store.

  Но для staging-upload ему полезно знать:

  - upload_id
  - тип upload
  - part_number
  - maybe checksum/size

  bucket/key можно не передавать в storage вообще. Это сохраняет
  хорошее разделение ответственности.

  Что важно для delete

  Удаление лучше делать не как “удалили строку и файл”, а так:

  1. Metadata создаёт delete marker или помечает current version как
     deleted
  2. объект пропадает из обычных GET/List
  3. асинхронный worker уменьшает ref_count blob
  4. если ссылок больше нет, blob переходит в orphaned/deleting
  5. Storage удаляет физический файл

  Это ближе к взрослой модели, особенно если будут версии.

  Подводные камни этой схемы

  - Если upload создан, но клиент пропал: нужен TTL cleanup
  - Если Storage сохранил staging blob, а FinalizeUpload не дошёл:
    нужен reconciler
  - Если FinalizeUpload повторили: нужна идемпотентность
  - Если объект перезаписали новым PUT: старую версию нельзя удалять
    сразу, если версии включены
  - Если версии выключены логически, всё равно внутри полезно хранить
    version rows

  Что я бы советовал как минимально серьёзный набор таблиц
  Если не хочется сразу переусложнять, но хочется уже “по-взрослому”:

  - buckets
  - objects
  - object_versions
  - uploads
  - upload_parts
  - outbox_events

  Этого уже хватит, чтобы строить настоящую stateful distributed flow.

  Если хочешь, следующим сообщением я могу дать уже конкретную целевую
  PostgreSQL-схему для Metadata:

  - с полями
  - индексами
  - enum-статусами
  - и разбором flow PutObject, CompleteMultipartUpload, DeleteObject,
    AbortMultipartUpload.
