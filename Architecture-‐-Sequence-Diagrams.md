# Нормативные последовательности

Диаграммы задают требования к развитию Gateway. Реализованные операции описаны на странице [[Services-—-Gateway]].

## PutObject

```text
Client → Gateway: signed/authenticated PUT
Gateway → AuthZ: check agreed bucket/object policy
Gateway → Quota: CheckQuota(+delta) [резерв создан]
Gateway → Storage: StoreObject(stream)
Storage → Gateway: durable blob result
Gateway → Metadata: create committed version/current pointer
Metadata → Gateway: committed and visible
Gateway → Client: success
```

При ошибке после quota reservation Gateway компенсирует `-delta`; orphan blob
попадает в durable cleanup. После client success немедленный GET/HEAD/LIST видит
version.

## Overwrite

Metadata сохраняет предыдущий current, пока новая version pending. GET читает
старую committed version. После durable write Metadata атомарно меняет current;
только затем возвращается success.

## Multipart

Initiate создаёт Metadata tracking и Storage session, связанный с
bucket/key/initiator. Parts можно загружать параллельно и перезаписывать по номеру.
На Complete проверяются ordered list, checksum и minimum size всех частей кроме
последней. Storage commit → Metadata finalize → success. Retry Complete возвращает
тот же durable terminal result.

## DeleteObject при versioning

Metadata атомарно добавляет delete marker и делает его current. После success
обычный GET возвращает 404. Historical versions/blobs сохраняются. Permanent
delete конкретной version создаёт отдельную GC-команду через outbox.

## Grant/revoke

```text
actor authentication
→ AuthZ.Check(actor, ADMIN, resource)
→ WriteTuple/DeleteTuple
→ bounded cache invalidation/version change
→ response
```

Подпись actor как Owner в UI не заменяет admin-check. В версии из #67
AuthZ меняет отношение, версии и outbox одной транзакцией. Новые проверки
после успешного отзыва видят обновлённые версии независимо от задержки Kafka.
