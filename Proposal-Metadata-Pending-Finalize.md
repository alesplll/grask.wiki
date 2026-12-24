# Вариант фиксации версии через pending и finalize в Metadata

**Предложение.** В текущей реализации Gateway сохраняет файл в Storage и затем создаёт версию в Metadata. Ниже описан один из вариантов изменения этого порядка. См. [Проектные решения](https://github.com/alesplll/grask/wiki/Design-Notes).

## Протокол

1. Gateway создаёт durable intent с уникальными operation/version IDs.
2. Metadata сохраняет pending version, не меняя читаемый current pointer.
3. Storage сохраняет bytes и выполняет final promotion внутри своего commit.
4. Storage возвращает durable acknowledgement с blob ID/checksum.
5. Gateway или consumer финализирует точно эту pending version идемпотентно.
6. Metadata атомарно меняет current pointer и очищает pending.
7. Только после видимого commit Gateway возвращает окончательный успех клиенту.

Для нового key GET до finalize возвращает 404. Для overwrite GET продолжает
возвращать прежнюю committed current version.

Если Storage пишет staging, протокол обязан явно включать promotion в final path;
нельзя сделать Metadata visible раньше, чем Storage гарантирует чтение blob.

Timeout retry использует operation ID и сохранённый terminal result. ETag не
идентифицирует операцию. Abort очищает pending и создаёт durable cleanup command,
если blob мог быть записан.

Transactional outbox нужен для outbound cleanup/events. Событие содержит exact
version/operation/blob IDs. Kafka delivery — at-least-once, finalize/abort/cleanup
идемпотентны.
