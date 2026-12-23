# Gateway

Gateway предоставляет HTTP API Grask по адресу `127.0.0.1:8080`.
Маршрут `/objects/{bucket}/{key}` принимает PUT, GET, HEAD и DELETE.
Для чтения или удаления конкретной версии укажите `?versionId=<UUID>`.
Бакет создаётся через gRPC API Metadata.

Gateway обращается к Metadata и Storage. Интеграция проверок Auth, AuthZ и Quota
находится в разработке. До её завершения ограничьте доступ локальным интерфейсом.
[Запуск и примеры запросов](https://github.com/alesplll/grask/blob/main/services/gateway/README.md).

Следующие разделы описывают требования к дальнейшей разработке.

## До заявления S3 compatibility

- выбрать и реализовать SigV4; Bearer JWT можно оставить отдельным расширением,
  но неизменённый AWS SDK не подменяет SigV4 на Bearer;
- реализовать S3 XML success/error formats и operation-specific status codes;
- проверить path-style/virtual-host routing;
- определить таблицу operation → AuthZ resource/action;
- сохранить strong read-after-write visibility для object writes/deletes;
- проверить операции реальными версиями aws-cli, Go SDK и boto3.

## Authorization policy

Для нового ключа требуется право записи в бакет. Для существующего объекта
используется ресурс `object:<object_id>`, где UUID выдаёт Metadata. При повторном
создании ключа после окончательного удаления UUID меняется. Для перезаписи
предстоит согласовать сочетание прав на бакет и объект.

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

Default `100 buckets` — настройка Grask, не текущий AWS default. AWS general
purpose bucket quota по умолчанию составляет 10 000, а максимальный multipart
object — 48.8 TiB. Grask вправе иметь меньшие limits, если они явно названы
локальными.
