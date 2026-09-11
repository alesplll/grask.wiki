# Roadmap

Актуализировано: 2026-09-11. Статус означает наличие кода в текущем checkout, а
не только закрытый issue.

| Область | Статус |
|---|---|
| Auth, Users | реализованы внутренние gRPC API; refresh revocation/security boundary требуют работ |
| AuthZ | graph/cache/audit реализованы; strict revoke и inheritance не реализованы |
| Metadata | catalog CRUD/versions реализованы; outbox/full versioning lifecycle не завершены |
| Storage | single-node blob + multipart RPC реализованы; replication/Kafka cleanup не реализованы |
| Quota | single-writer in-memory + Redis flush реализованы; idempotent reservations/distributed accounting не реализованы |
| Gateway | не реализован |
| S3 compatibility | не заявляется до Gateway, SigV4 и SDK E2E |
| Distributed Storage | проект |
| Kubernetes production deployment | проект |

Приоритет следующих этапов:

1. Исправить/проверить Metadata version insert и Quota failed flush.
2. Утвердить Gateway operation→authorization table и внешний success barrier.
3. Реализовать SigV4 или явно собственный HTTP auth contract.
4. Реализовать Put/Get с immediate visibility и idempotent operation IDs.
5. Добавить transactional outbox и version-aware cleanup.
6. Реализовать multipart orchestration/versioning и SDK E2E.
7. Только затем вводить replication, placement и production Kubernetes.

Устаревшие issues могут быть закрыты или помечены superseded владельцем после
сверки; сам Roadmap не меняет их статус автоматически.
