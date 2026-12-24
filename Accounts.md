# Учётные записи, сессии и ключи S3

Users хранит учётные записи и хеши паролей в PostgreSQL. Auth проверяет пароль через Users и ведёт refresh-сессии в Redis. Gateway принимает access JWT только для управления временными ключами. Объектные запросы подписываются SigV4.

## Проверка на локальном хосте

Выполните из корня репозитория в виртуальном окружении Python. Понадобятся Docker Compose 2.24+, Make и Python 3. Оператор создаёт учётную запись один раз. Вторая команда клиента проводит вход, обновляет сессию, показывает UUID и срок действия ключа и завершает сессию. Пароль вводится по запросу.

```bash
make up-gateway
python -m pip install grpcio==1.80.0 protobuf==6.33.6 boto3==1.45.7
python -m examples.grask_session create-user reader@example.com --name Reader
python -m examples.grask_session session reader@example.com
```

В Compose порты Users (50054), Auth (50050) и Gateway (8080) привязаны к loopback. Доступ к Users доверенный. Сам RPC Create не проверяет роль оператора. На многопользовательской машине защитите этот порт отдельно.

## Срок действия

1. `Login` возвращает refresh JWT. Срок по умолчанию — один час. `GetRefreshToken` заменяет его. Сохраните новый токен, повторное применение предыдущего может завершить сессию.
2. `GetAccessToken` выдаёт access JWT на 15 минут по умолчанию.
3. `POST /_grask/credentials` принимает `Authorization: Bearer <access JWT>` без тела и параметров. Gateway запрашивает у `Auth.GetIdentity` UUID и срок действия. Ответ содержит `id`, `secret`, `user`, `admin=false` и `expires_at` в секундах Unix. Неверный JWT даёт 401, недоступность Auth — 503.
4. На аккаунт действует одна временная пара. Повторный POST заменяет её. Срок ограничен сроком действия access JWT. В памяти одной реплики Gateway помещается до 4096 активных пар. Перезапуск удаляет их.
5. `DELETE /_grask/credentials` с access JWT отзывает пару. `Logout` в Auth закрывает refresh-сессию. Сам access JWT остаётся действительным до истечения срока и позволяет снова получить ключ. Клиент `Session.logout()` запрашивает отзыв ключа перед выходом.

Статические ключи установки и временные пары независимы. `make gateway-keys` создаёт `.gateway.env` и `.auth.local.env`. Выполните команду перед прямым запуском Compose. Цели `make up-gateway` и `make up-services` делают это автоматически. Не публикуйте эти файлы и полный вывод `docker compose config`.

[Клиент](https://github.com/alesplll/grask/blob/main/examples/grask_session.py) · [Auth](https://github.com/alesplll/grask/blob/main/services/auth/README.md) · [Users](https://github.com/alesplll/grask/blob/main/services/users/README.md) · [Gateway](https://github.com/alesplll/grask/wiki/Gateway)
