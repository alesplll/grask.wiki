# Architecture

## Как устроен Grask

```text
HTTP → Gateway ┬→ Metadata → PostgreSQL → outbox удаления объектов → Kafka
               └→ Storage → файловая система

Auth → Users → PostgreSQL
     └→ Redis (сессии и попытки входа)
AuthZ → Neo4j (права и очередь изменений), Redis (кэш решений), Kafka (события)
Quota → DashMap → периодическая запись в Redis
```

Gateway передаёт поток данных одному узлу Storage и регистрирует версию в Metadata
до подтверждения PUT. Сервисы Auth, AuthZ и Quota доступны по gRPC. Их подключение
к HTTP-запросам входит в следующий этап разработки.

## Целевой внешний write contract

```text
authenticate + authorize + reserve quota
→ durable Storage commit
→ atomic committed Metadata version/current pointer
→ HTTP success
```

После окончательного успеха следующий GET/HEAD/LIST должен видеть committed
version. Внутри можно использовать pending state и Kafka, но клиентский success
barrier остаётся после видимости Metadata. При ошибке quota reservation
компенсируется.

Retry одной внутренней операции определяется отдельным operation ID. ETag/content
hash не является operation ID; независимые PUT одинаковых bytes могут создавать
разные versions.

## Versioning и delete

Current pointer выбирает читаемую version. Pending overwrite не скрывает прежнюю
committed current. Если current — delete marker, обычный GET возвращает 404, но
historical versions остаются доступны по version ID. Permanent version delete и
physical blob GC — отдельная операция.

## События

При окончательном удалении объекта Metadata меняет каталог и записывает команды
очистки в одной транзакции PostgreSQL. После подтверждения Kafka процесс доставки
удаляет команду из очереди. Повторная доставка безопасна благодаря адресации файлов
по blob_id и прав по UUID поколения. Для удаления бакета пока используется прямая
публикация после фиксации в базе.

## Распределённое хранение

`W + R > N` даёт только пересечение кворумов при дополнительных предпосылках и не
доказывает strong consistency само по себе. Read должен обращаться к подтверждённым
holders current version. Placement хранит topology epochs и repair state; status
`suspect` не заменяет fencing token, проверяемый Storage.

Текущий StoreObject сам создаёт UUID, поэтому для репликации требуется либо
coordinator-selected logical ID в API, либо mapping logical blob → node-local IDs.
