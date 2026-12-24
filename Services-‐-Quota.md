# Quota Service

Rust gRPC-сервис на порту 50055. Текущий hot state хранится в DashMap одного
процесса и периодически записывается в Redis.

`CheckQuota` — check-and-reserve. Allowed ответ уже увеличил usage пользователя и,
если передан, bucket. Повторный `UpdateUsage(+delta)` начислит расход дважды. При
неуспехе операции вызывающий сервис должен компенсировать резерв через `UpdateUsage(-delta)`. Gateway эту схему пока не вызывает.

Операции одной DashMap entry синхронизированы внутри процесса. User и bucket
резервируются двумя шагами; это не distributed transaction. Несколько active
Quota replicas имеют независимую память и не обеспечивают строгий общий лимит.

Flush interval задаётся `REDIS_FLUSH_INTERVAL_MS`; это не верхняя гарантия потери.
Failed flush возвращает entries в dirty set для retry. Development Redis работает
без AOF, поэтому перезапуск может потерять persisted state.

DeleteSubject реализован, но delete должен координироваться с уже начавшимся
snapshot/flush, чтобы старое значение не появилось снова.

По умолчанию Quota задаёт на пользователя 100 бакетов и 10 ГиБ. Это настройки отдельного сервиса. В Gateway лимит одной операции задаёт `GATEWAY_MAX_OBJECT_BYTES`. Код 507 при записи означает нехватку места в Storage.

Подробнее: [Quota README](https://github.com/alesplll/grask/blob/main/services/quota/README.md).
