# AuthZ Service

Python gRPC ReBAC service на порту 50051. Neo4j хранит graph, Redis — decision
cache, Kafka получает audit/tuple events best-effort.

Публичные relations: MEMBER_OF, HAS_PERMISSION, PARENT_OF. Владение выражается
`HAS_PERMISSION + ADMIN`; OWNER_OF существует только как legacy store relation и
не входит в protobuf enum.

Permission hierarchy: `admin > delete > create > write > read`. Текущий check
следует через MEMBER_OF и ищет HAS_PERMISSION на точно запрошенном resource.
PARENT_OF можно записать, но inheritance bucket → object пока не реализован.

Решения кэшируются на 30 секунд. Основной server entrypoint не запускает Kafka
invalidator. Даже при отдельном запуске group membership change не перечисляет все
derived resource keys, а конкурентный graph-check может записать старый ALLOW
после invalidation. Поэтому текущая гарантия revoke — best-effort с TTL, а не
немедленный отзыв.

Текущий producer использует один topic `auth-changes` по умолчанию для решений и
tuple events. Отдельный `auth-audit` и payload fields `from_cache`/`level` не
реализованы. Neo4j mutation и Kafka publish не атомарны.

Подробнее: [AuthZ README](https://github.com/alesplll/opens3-rebac/blob/main/services/authz/README.md)
и [Cache Strategy](https://github.com/alesplll/opens3-rebac/wiki/%5B%3F%5D-AuthZ-%E2%80%90-Cache-Strategy).