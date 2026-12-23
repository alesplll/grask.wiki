# Kafka и надёжность событий

## Текущий runtime

- AuthZ записывает изменения прав в outbox Neo4j. Аудит решений отправляется отдельно.
- Metadata публикует команды удаления объектов через outbox PostgreSQL. Для бакетов пока действует прямая публикация после фиксации изменений.
- Обработчики `storage-cleanup` и `authz-cleanup` обрабатывают команды независимо. Первый удаляет указанный файл, второй отзывает права окончательно удалённого поколения.
- Quota периодически сохраняет расход в Redis.

Retries и Kafka acknowledgements не закрывают разрыв `DB commit → publish`. Если
процесс остановился в этом окне, DB уже изменена, а сообщения нет.

## Целевой контракт

```text
DB transaction: business change + outbox row
→ relay publishes event at least once
→ consumer applies idempotently
→ relay/outbox records completion
```

Exactly-once end-to-end не следует только из использования Kafka. Каждый consumer
хранит deduplication state либо применяет естественно идемпотентную команду.

Event envelope должен содержать `event_id`, schema version, occurred_at и stable
resource generation/version ID. Payload содержит все данные, которые невозможно
получить после удаления catalog row.

Cleanup по bucket/key без generation ID опасен: запоздавший event старого объекта
может удалить права/данные нового объекта с тем же именем. Delete marker скрывает
current object, но не является событием удаления historical blobs.
