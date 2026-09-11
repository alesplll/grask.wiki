# Metadata Service

Go gRPC catalog service на порту 50052. Source of truth —
`shared/api/metadata/v1/metadata.proto`, schema — `services/metadata/migrations`.

Metadata хранит buckets, objects, versions, `current_version_id`,
`pending_version_id` и lifecycle state. GetBucket возвращает вложенный `bucket`;
также существует HeadBucket. Ошибки PostgreSQL могут сделать List/Get RPC
неуспешными, поэтому «всегда OK» не является контрактом.

## Текущее состояние

CreateObjectVersion использует sync flow и создаёт committed version. Каждая
version получает монотонный `version_number` под блокировкой object row. Bucket
versioning mode как внешний S3 feature пока не реализован полностью.

Delete object/bucket сейчас изменяет DB, затем напрямую отправляет Kafka event.
Это best-effort: если publish не удался после commit, durable retry record нет.

## Целевой outbox

Business state и outbox row фиксируются в одной transaction. Relay повторяет
публикацию, consumer deduplicates по event ID. Payload содержит стабильные object,
version и blob IDs до удаления catalog references.

Текущий object-deleted payload содержит только `object_id` и current `blob_id`;
bucket-deleted — `bucket_id` и `bucket_name`. Он не содержит произвольно
предполагаемые key/owner/timestamp fields.

Удаление object с несколькими versions не может физически очистить все blobs по
одному current blob ID. Для versioning нужны delete marker, permanent version
delete и отдельный GC plan.

## Consistency

После внешнего успешного PUT committed current version уже видима для
GET/HEAD/LIST. Pending overwrite не скрывает предыдущую committed version. Object
DELETE имеет сильную видимость; eventual остаётся для physical GC и некоторых
bucket configuration операций.
