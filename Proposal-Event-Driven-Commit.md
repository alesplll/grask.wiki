# Вариант фиксации версии через события, outbox и inbox

**Предложение.** В текущей реализации Gateway сохраняет файл в Storage и затем создаёт версию в Metadata. Ниже описан один из вариантов изменения этого порядка. См. [Проектные решения](https://github.com/alesplll/grask/wiki/Design-Notes).

## Durable state machine

```text
reserved/pending → blob_committed → metadata_committed
                         ↘ aborted/cleanup_required
```

Каждый переход адресуется operation ID + version ID и проверяет ожидаемое предыдущее
состояние. Business row и outbound event записываются одной DB transaction.

Relay доставляет outbox at least once. Consumer inbox/deduplication не позволяет
повтору применить переход дважды. Out-of-order event не переводит более новое
состояние назад.

Storage event означает durable readable blob, а не просто принятый request.
Metadata commit означает, что current pointer читается GET/HEAD/LIST. Окончательный
HTTP success выдаётся только после этого состояния, даже если ожидание реализовано
poll/callback/event correlation.

При истечении ожидания клиент может получить неопределённый transport outcome;
retry с тем же operation ID возвращает сохранённый terminal result. Независимый
новый PUT получает новый ID и version, даже при одинаковом содержимом.

Cleanup events используют stable generation/version/blob IDs. Delete marker не
удаляет historical version data.
