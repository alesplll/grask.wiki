# Kafka и надёжность событий

## Доставка событий в текущей версии

- AuthZ записывает изменения прав в outbox Neo4j. Аудит решений отправляется отдельно.
- Metadata публикует команды удаления объектов через outbox PostgreSQL. Для бакетов действует отдельная очередь `bucket_delete_outbox`.
- Обработчики `storage-cleanup` и `authz-cleanup` обрабатывают команды независимо. Первый удаляет указанный файл, второй отзывает права окончательно удалённого поколения.
- Quota периодически сохраняет расход в Redis независимо от Kafka.

Обработчик Metadata публикует `bucket-deleted` с ключом UUID бакета. Поля
`bucket_id` и `generation` обозначают одно поколение. Имя может использоваться
повторно. До подтверждения Kafka команда остаётся в PostgreSQL. При повторе
сохраняется `event_id`. Файлы очищаются по отдельным командам `object-deleted`.
Обработчик удаления бакета в AuthZ пока не подключён.

## Целевой контракт

```text
DB transaction: business change + outbox row
→ relay publishes event at least once
→ relay removes the command after broker acknowledgement

consumer receives event → applies idempotently → commits offset
```

Exactly-once end-to-end не следует только из использования Kafka. Каждый consumer
хранит deduplication state либо применяет естественно идемпотентную команду.

Event envelope должен содержать `event_id`, schema version, occurred_at и stable
resource generation/version ID. Payload содержит все данные, которые невозможно
получить после удаления catalog row.

Cleanup по bucket/key без generation ID опасен: запоздавший event старого объекта
может удалить права/данные нового объекта с тем же именем. Delete marker скрывает
current object, но не является событием удаления historical blobs.


## Историческая схема Kafka

Ранний вариант обмена событиями. Текущая запись объекта завершается синхронно через Storage и Metadata. Подтверждение записи через Kafka не используется.

![Исходный рисунок Kafka](https://github.com/user-attachments/assets/17b977f2-97d9-438d-b5f4-7b3072e46333)

[Рисунки и диаграммы](https://github.com/alesplll/grask/wiki/Diagram-History) · [Как проходят запросы](https://github.com/alesplll/grask/wiki/Sequence-Diagrams)
