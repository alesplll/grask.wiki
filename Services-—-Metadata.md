# Metadata Service

Go gRPC catalog service на порту 50052. Source of truth —
`shared/api/metadata/v1/metadata.proto`, schema — `services/metadata/migrations`.

Metadata хранит buckets, objects, versions, `current_version_id`,
`pending_version_id` и lifecycle state. GetBucket возвращает вложенный `bucket`;
также существует HeadBucket. Ошибки PostgreSQL могут сделать List/Get RPC
неуспешными, поэтому «всегда OK» не является контрактом.

## Текущее состояние

CreateObjectVersion регистрирует версию после записи файла в Storage и обновляет
указатель текущей версии под блокировкой строки объекта. Версионирование задаётся
при создании бакета через `versioning_enabled`. По умолчанию оно выключено.

## Удаление и очистка

В бакете с версионированием обычный DELETE создаёт маркер. При чтении через Gateway текущий GET возвращает
404 для администратора. Предыдущие версии доступны ему по UUID. Обычный читатель получает 403 при отсутствии текущего объекта или при явном выборе версии. Запрос с `version_id` окончательно
удаляет выбранную версию. Без версионирования удаление ключа ставит в очередь
очистку всех его файлов.

Metadata фиксирует изменение каталога и команды очистки в одной транзакции.
Событие `object-deleted` содержит `event_id`, `generation`, `object_id`,
`version_id`, `blob_id` и `retire_object`. Поколение равно UUID объекта.
При удалении последнего маркера команда может содержать пустой `blob_id`.
Событие `bucket-deleted` с полями `bucket_id` и `bucket_name` публикуется
напрямую после фиксации транзакции.

## Видимость изменений

После успешного PUT новая версия доступна сразу. После обычного DELETE без указания версии ключ
скрыт из текущих GET, HEAD и списка Metadata. Физическая очистка и отзыв прав
выполняются асинхронно. [Подробности](https://github.com/alesplll/grask/blob/main/services/metadata/README.md).
