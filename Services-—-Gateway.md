# Gateway

Статус: **проектируется; кода сервиса в текущем checkout нет**.

Gateway станет внешней HTTP/S3 границей и будет оркестрировать Auth, AuthZ,
Metadata, Storage и Quota.

## До заявления S3 compatibility

- выбрать и реализовать SigV4; Bearer JWT можно оставить отдельным расширением,
  но неизменённый AWS SDK не подменяет SigV4 на Bearer;
- реализовать S3 XML success/error formats и operation-specific status codes;
- проверить path-style/virtual-host routing;
- определить таблицу operation → AuthZ resource/action;
- сохранить strong read-after-write visibility для object writes/deletes;
- проверить операции реальными версиями aws-cli, Go SDK и boto3.

## Authorization policy

Entity `bucket:<name>` и `object:<bucket>/<key>` различны. Для нового key проверка
должна идти по bucket policy; overwrite может требовать bucket permission,
object permission или оба — это нужно зафиксировать до реализации. Строка
`object:<bucket>` не является bucket entity.

Grant/revoke выполняется только после admin-check инициатора. Внутренний WriteTuple
не должен становиться публичным незащищённым endpoint.

## Quota

`CheckQuota(+delta)` уже резервирует usage: при allowed дельта учтена. После
успеха нельзя снова делать `UpdateUsage(+delta)`; при failure выполняется
компенсация. Для сетевых retries требуется operation/reservation ID.

## PutObject success

```text
Storage durable commit
→ Metadata committed version/current pointer
→ success response
```

Async processing допустим для cleanup, но не для откладывания видимости после
окончательного успеха.

## Multipart

Initiate создаёт tracking в Metadata и session в Storage с rollback при частичном
успехе. Upload привязан к bucket/key/initiator. Minimum part size проверяется на
Complete для всех выбранных parts, кроме последней. Storage full-blob MD5 и
external multipart ETag хранятся как разные значения.

## Лимиты

Default `100 buckets` — настройка OpenS3, не текущий AWS default. AWS general
purpose bucket quota по умолчанию составляет 10 000, а максимальный multipart
object — 48.8 TiB. OpenS3 вправе иметь меньшие limits, если они явно названы
локальными.
