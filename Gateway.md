# Gateway

Gateway принимает HTTP-запросы на `http://127.0.0.1:8080`. Для объектов используйте адрес `/{bucket}/{key}` и подпись SigV4. Для нового бакета используйте `s3.create_bucket(Bucket=name)` в регионе `us-east-1`. [Пример с boto3](https://github.com/alesplll/grask/blob/main/services/gateway/README.md#примеры-использования) и [проверка с двумя ключами](https://github.com/alesplll/grask/blob/main/services/gateway/tests/s3.py) показывают рабочие настройки.

## Какой ключ нужен

| Запрос | Кто может выполнить | Результат |
|---|---|---|
| `PUT /{bucket}` | Любой пользователь с ключом SigV4 | Создание бакета, 200 и Location |
| `GET /` | Любой пользователь с ключом SigV4 | Только собственные бакеты |
| `HEAD /{bucket}` | Владелец | 200 и регион |
| `DELETE /{bucket}` | Владелец | 204 для пустого бакета |
| `GET /{bucket}?list-type=2` | Владелец бакета | Страница ключей с размером, ETag и временем изменения |
| `PUT /{bucket}/{key}` | Администратор установки | Создание или перезапись, 200 и идентификатор версии |
| `GET /{bucket}/{key}` | Администратор или пользователь с READ на объект | Байты текущей версии |
| `HEAD /{bucket}/{key}` | Те же права, что у GET | Заголовки, включая `X-Grask-Object-Id` |
| GET или HEAD с `?versionId=<UUID>` | Только администратор | Выбранная версия |
| `DELETE /{bucket}/{key}` | Только администратор | 204, в версионируемом бакете создаётся маркер |
| DELETE с `?versionId=<UUID>` | Только администратор | Окончательное удаление версии |
| PUT или DELETE по `/_grask/grants/{objectUUID}/{userUUID}` | Только администратор | Выдать READ или удалить прямую связь HAS_PERMISSION, 204 |

Для управления правами отправляйте подписанный запрос без тела. UUID объекта берите из HEAD, UUID пользователя — из [Auth и Users](https://github.com/alesplll/grask/wiki/Accounts). Выдача права привязана к поколению объекта. Если пользователь также состоит в группе с доступом, удаление прямой связи не закроет доступ через группу.

## Управление бакетами

Пример с настроенным клиентом boto3 создаёт отдельный бакет и сразу удаляет его.

```python
from uuid import uuid4

name = "grask-" + uuid4().hex
s3.create_bucket(Bucket=name)
s3.head_bucket(Bucket=name)
print(s3.list_buckets()["Buckets"])
s3.delete_bucket(Bucket=name)
```

Имя уникально для установки. Для HTTP используйте от 3 до 63 символов, строчные
латинские буквы, цифры, дефисы и точки. [Полные ограничения и пример](https://github.com/alesplll/grask/blob/3ae5d82/services/gateway/README.md#управление-бакетами).
Владельцем становится пользователь, чей ключ подписал запрос. Право записи
объектов пока есть только у администратора. Общие файлы не меняют ListBuckets.

Чужой бакет возвращает 403 на HEAD и DELETE. Если остались версии или маркеры
удаления, DELETE возвращает 409 BucketNotEmpty, даже когда список ключей пуст.
Новые бакеты через HTTP создаются без версионирования.

## Список объектов в бакете

Владелец бакета запрашивает текущие ключи через `ListObjectsV2`. Право READ на отдельный файл не раскрывает имена остальных файлов. Даже для административного ключа UUID пользователя должен совпадать с владельцем бакета.

Пример для настроенного клиента boto3:

```python
pages = s3.get_paginator("list_objects_v2").paginate(
    Bucket="gateway-demo", Prefix="photos/", PaginationConfig={"PageSize": 100}
)
for page in pages:
    for obj in page.get("Contents", []):
        print(obj["Key"], obj["Size"], obj["ETag"], obj["LastModified"])
```

Запрос принимает `prefix`, `max-keys` от 0 до 1000, `encoding-type=url` и `continuation-token`. Для продолжения передайте `NextContinuationToken` с тем же бакетом и префиксом. После перезапуска Gateway начните заново. Группировка по `delimiter` и параметр `start-after` пока недоступны.

## Настройки клиента

В тестах используется boto3 1.45.7. Выберите регион `us-east-1`, сервис `s3`, подпись `s3v4`, `addressing_style="path"` и `payload_signing_enabled=True`. Установите `request_checksum_calculation` и `response_checksum_validation` в `when_required`. Подпись в заголовке охватывает host, дату, SHA-256 тела и Content-Type при наличии. Допустимое расхождение часов — 15 минут.

Сохраняется маршрут `/objects/{bucket}/{key}`. Используйте его, если имя бакета совпадает с зарезервированным префиксом `objects`, `swagger` или `_grask`. Допустимы вложенные ключи до 1024 байт UTF-8. Лимит `GATEWAY_MAX_OBJECT_BYTES` для PUT, GET и HEAD по умолчанию равен 5 ГиБ. Его можно уменьшить.

## Ошибки и диагностика

- `GET /healthz` проверяет HTTP-процесс. `GET /readyz` требует статических ключей и проверяет Metadata, Storage и AuthZ. Сбой Auth мешает обменять JWT, но не мешает использовать выданную пару до истечения срока.
- При отказе в доступе обычный пользователь получает 403. Для него отсутствие объекта тоже может выглядеть как 403. При недоступности AuthZ запрос, требующий проверки прав, получает 503.
- Ошибки объектного API содержат XML с `Code`, `Message` и `RequestId`. Для HEAD смотрите `X-Error-Code`. Идентификатор запроса доступен в `X-Amz-Request-Id` и `X-Request-Id`.
- `/swagger/index.html` показывает описание операций. Интерфейс не подписывает запросы.

## Границы совместимости

На этом этапе нет настройки версионирования через HTTP, Range, условных запросов, multipart, presigned URL, virtual-host style, `UNSIGNED-PAYLOAD` и `aws-chunked`. Обычная потоковая передача HTTP с заранее вычисленным SHA-256 поддерживается. Gateway пока не вызывает Quota.

При потере ответа после регистрации версии повтор PUT может создать ещё одну версию. Обработка таких сбоев описана в [Проектные решения](https://github.com/alesplll/grask/wiki/Design-Notes). [Код маршрутизации и проверок](https://github.com/alesplll/grask/blob/f7ca6b9/services/gateway/internal/handler/httpapi/gateway.go).
