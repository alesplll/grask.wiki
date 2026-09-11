# AuthZ cache strategy

Статус: анализ будущего усиления; текущий TTL — 30 секунд.

## Требуемая семантика

Cache не должен менять authorization policy. Bucket→object inheritance сначала
определяется и тестируется в graph contract, затем может кэшироваться.

Stale ALLOW опаснее stale DENY. Длинный или sliding ALLOW TTL безопасен только при
независимом absolute hard deadline и надёжном revoke protocol. Kafka lag monitoring
обнаруживает задержку, но не делает revoke мгновенным.

Текущие tuple hints не покрывают все decisions после удаления MEMBER_OF. Также
возможна гонка: graph lookup начался до revoke и записал старый ALLOW после
invalidation.

## Рекомендуемое направление

1. Добавить version/epoch для subject/group/resource authorization state.
2. Включить epoch в cache key/value и проверять актуальность перед возвратом.
3. Ограничить ALLOW абсолютным hard TTL, который cache hit не продлевает.
4. Использовать короткий DENY TTL для быстрой видимости grant.
5. Измерять hit rate/latency на реальной нагрузке, не задавать их заранее.

Для нескольких Redis операций обычный pipeline уменьшает round trips, но не даёт
атомарность. Используйте MULTI/EXEC или Lua. `EXAT` доступен начиная с Redis 6.2.
В Python кешированное `False` проверяется через `cached is not None`, а не через
truthiness. In-process L1 под gRPC thread pool нуждается в lock/thread-safe cache.

До реализации этой схемы документированная гарантия — best-effort invalidation и
TTL текущего decision cache.
