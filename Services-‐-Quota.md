# Quota Service

Rust gRPC-сервис на порту 50055. Текущий hot state хранится в DashMap одного
процесса и периодически записывается в Redis.

`CheckQuota` — check-and-reserve. Allowed ответ уже увеличил usage пользователя и,
если передан, bucket. Повторный `UpdateUsage(+delta)` начислит расход дважды. При
неуспехе целевой операции выполняется компенсация `UpdateUsage(-delta)`.

Операции одной DashMap entry синхронизированы внутри процесса. User и bucket
резервируются двумя шагами; это не distributed transaction. Несколько active
Quota replicas имеют независимую память и не обеспечивают строгий общий лимит.

Flush interval задаётся `REDIS_FLUSH_INTERVAL_MS`; это не верхняя гарантия потери.
Failed flush возвращает entries в dirty set для retry. Development Redis работает
без AOF, поэтому перезапуск может потерять persisted state.

DeleteSubject реализован, но delete должен координироваться с уже начавшимся
snapshot/flush, чтобы старое значение не появилось снова.

100 buckets и 10 GiB — defaults OpenS3, если заданы конфигурацией. Это не текущие
лимиты AWS. Внешний error mapping 400/507 также является решением Gateway, а не
универсальным S3 contract.

Подробнее: [Quota README](https://github.com/alesplll/opens3-rebac/blob/main/services/quota/README.md).
