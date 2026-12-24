# Запись в БД и публикация в Kafka

Проблема dual write возникает, когда сервис сначала меняет БД, затем публикует
Kafka event. Сбой между шагами оставляет новое business state без сообщения;
обратный порядок способен создать сообщение о незафиксированной операции.

## Допустимые варианты

### Transactional outbox

Business state и outbox row пишутся одной DB transaction. Relay повторяет publish,
consumer применяет событие идемпотентно. Так уже работает очистка объектов в Metadata и доставка изменений прав в AuthZ. Удаление бакета всё ещё использует прямую публикацию после транзакции.

### Reconciliation

Периодический worker сравнивает authoritative catalog и фактическое состояние,
создавая недостающие cleanup/repair команды. Это страховка outbox, а не замена
немедленной внешней consistency.

### Синхронная orchestration

Gateway подтверждает PUT после записи файла в Storage и регистрации версии в Metadata.
Восстановление после частичных сбоев требует отдельного учёта незавершённых операций.

## Что не решает проблему самостоятельно

- Kafka retries/acks после того, как outbox record не был создан;
- общий correlation ID без deduplication state;
- `W + R > N` без version ordering/read protocol;
- ETag как idempotency key;
- ответ success до видимости Metadata с последующим Eventually polling.

Целевой контракт после реализации HTTP LIST предусматривает, что после успешного object write или
delete последующие GET/HEAD/LIST видят результат, тогда как physical GC может
оставаться eventual.
