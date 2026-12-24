# Services

| Сервис | Язык | Порт | Состояние | Зависимости |
|---|---|---:|---|---|
| Auth | Go | 50050 | реализован | Users, Redis |
| AuthZ | Python | 50051 | реализован | Neo4j, Redis, Kafka |
| Metadata | Go | 50052 | реализован | PostgreSQL, Kafka |
| Storage | Go | 50053 | реализован single-node | filesystem |
| Users | Go | 50054 | реализован | PostgreSQL |
| Quota | Rust | 50055 | реализован single-writer | Redis |
| Gateway | Go | 8080 | SigV4, объекты, выдача ключей и прав | Metadata, Storage, Auth, AuthZ |
| Placement | не выбран | — | проект | distributed Storage |

Порты указаны для локального Compose. Порты 50050, 50054 и 8080 привязаны к `127.0.0.1`. Остальные перечисленные gRPC-порты опубликованы без такого ограничения. Ограничьте доступ к ним доверенной сетью.

- [[Accounts]] — Auth и Users
- [[Services-—-Gateway]]
- [[Services-—-Metadata]]
- [[Services-—-AuthZ]]
- [[Services-—-Data-Node]]
- [[Services-‐-Quota]]
- [[Services-—-Utils-—-Kafka]]

Standard gRPC Health во многих сервисах получает SERVING при старте процесса и не
равен динамической проверке всех зависимостей. Реальный readiness contract нужно
смотреть в реализации конкретного сервиса.
