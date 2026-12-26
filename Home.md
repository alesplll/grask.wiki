# Grask

Grask хранит объекты и их версии. Владелец установки может загрузить файл, выдать другому пользователю право чтения и отозвать его. Авторизация учитывает прямые права и членство в группах.

**Что уже работает.** В существующем бакете через boto3 проверены `put_object`, `head_object`, `get_object`, `list_objects_v2` и `delete_object` с подписью AWS SigV4. Владелец бакета может просматривать ключи по префиксу и запрашивать следующие страницы. Также проверены `create_bucket`, `head_bucket`, `list_buckets` и `delete_bucket`. Владелец бакета загружает и удаляет файлы, читает историю и выдаёт READ на отдельный файл. [Проверка с двумя аккаунтами](https://github.com/alesplll/grask/blob/2639573/services/gateway/tests/identity.py) охватывает выдачу доступа, немедленный отзыв и повторное использование имён.

## Первый запуск

В корне репозитория выполните `make smoke-gateway-local`. Понадобятся Docker с Compose 2.24+, Make, Python 3 и Go 1.26.12 для клиента проверки. Команда собирает сервисы, создаёт локальные ключи и тестовые бакеты, проверяет передачу данных и удаление версий. На слабом компьютере сборка может занять значительные ресурсы. Остановить сервисы с сохранением томов можно через `make down`.

- [Установка и порты](https://github.com/alesplll/grask/blob/main/GETTING_STARTED.md) · [Gateway](https://github.com/alesplll/grask/wiki/Gateway) · [Auth и Users](https://github.com/alesplll/grask/wiki/Accounts)
- [Архитектура](https://github.com/alesplll/grask/wiki/Architecture) · [Как проходят запросы](https://github.com/alesplll/grask/wiki/Sequence-Diagrams) · [Сервисы и порты](https://github.com/alesplll/grask/wiki/Services) · [Словарь](https://github.com/alesplll/grask/wiki/Glossary)
- [Запись в БД и публикация в Kafka](https://github.com/alesplll/grask/wiki/Database-and-Kafka) · [Проектные решения](https://github.com/alesplll/grask/wiki/Design-Notes) · [Рисунки и диаграммы](https://github.com/alesplll/grask/wiki/Diagram-History)
- [Дорожная карта](https://github.com/alesplll/grask/wiki/Roadmap) · [Проверки CI](https://github.com/alesplll/grask/blob/main/docs/ci.md)

**Границы версии.** Используйте доверенную сеть. Внутренние gRPC-порты не предназначены для публичного доступа. Пока нет multipart через Gateway, автоматического учёта квот при загрузке и веб-консоли.

Сверено 25 декабря 2026 года с [кодом Grask](https://github.com/alesplll/grask/tree/3ae5d82/services/gateway).
