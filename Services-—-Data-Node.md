# Storage / Data Node

Go gRPC blob store на порту 50053. Текущая реализация single-node: она знает
`blob_id`/`upload_id`, но не bucket/key/user.

Single-part write: temporary file → copy/checksum → fsync file → close → rename.
Final path появляется после rename. Atomicity rename предполагает одну filesystem;
directory fsync пока отсутствует, поэтому полная power-loss durability не
заявляется.

Multipart session создаётся заранее. Complete проверяет parts, собирает blob,
сохраняет completion metadata и best-effort очищает session внутри Storage. Blob
ID в текущем flow совпадает с upload ID. Storage не ждёт Metadata finalize.

Full-blob MD5 — внутренний checksum, а не универсальный S3 multipart ETag.
Minimum 5 MiB применяется на Complete ко всем выбранным parts, кроме последней.

Kafka cleanup consumer, multi-node replication и placement пока не реализованы.
Delete marker не должен удалять blobs historical versions. Permanent delete/GC
адресует конкретные version/blob IDs.

Подробнее: [Storage README](https://github.com/alesplll/opens3-rebac/blob/main/services/storage/README.md).