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
Внутренний Complete проверяет непустой список, положительные возрастающие номера и контрольные суммы. Минимальный размер 5 МиБ здесь не проверяется. [Smoke-клиент](https://github.com/alesplll/grask/blob/f7ca6b9/services/storage/cmd/multipart-smoke/main.go) собирает объект даже из двух коротких строк. Для внешнего multipart API эта проверка запланирована в [#58](https://github.com/alesplll/grask/issues/58).

Обработчик `storage-cleanup` получает команды из Kafka и вызывает DeleteObject
для конкретного blob_id. Маркер удаления сохраняет исторические файлы. Репликация
и распределение данных между узлами входят в планы развития.

Подробнее: [Storage README](https://github.com/alesplll/grask/blob/main/services/storage/README.md).
