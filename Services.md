# Services

| Сервис | Язык | Порт | Состояние | Зависимости |
|---|---|---:|---|---|
| Auth | Go | 50050 | реализован | Users, Redis |
| AuthZ | Python | 50051 | реализован | Neo4j, Redis, Kafka |
| Metadata | Go | 50052 | реализован | PostgreSQL, Kafka |
| Storage | Go | 50053 | реализован single-node | filesystem |
| Users | Go | 50054 | реализован | PostgreSQL |
| Quota | Rust | 50055 | реализован single-writer | Redis |
| Gateway | Go | 8080 | PUT, GET, HEAD, DELETE | Metadata, Storage |
| Placement | не выбран | — | проект | distributed Storage |

- [[Services-—-Gateway]]
- [[Services-—-Metadata]]
- [[Services-—-AuthZ]]
- [[Services-—-Data-Node]]
- [[Services-‐-Quota]]
- [[Services-—-Utils-—-Kafka]]

Standard gRPC Health во многих сервисах получает SERVING при старте процесса и не
равен динамической проверке всех зависимостей. Реальный readiness contract нужно
смотреть в реализации конкретного сервиса.
