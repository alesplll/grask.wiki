# Сервисы и порты Grask

| Сервис | Язык | Порт | Состояние | Зависимости |
|---|---|---:|---|---|
| Auth | Go | 50050 | реализован | Users, Redis |
| AuthZ | Python | 50051 | реализован | Neo4j, Redis, Kafka |
| Metadata | Go | 50052 | реализован | PostgreSQL, Kafka |
| Storage | Go | 50053 | реализован single-node | filesystem |
| Users | Go | 50054 | реализован | PostgreSQL |
| Quota | Rust | 50055 | реализован single-writer | Redis |
| Gateway | Go | 8080 | SigV4, бакеты, объекты, ListObjectsV2, выдача ключей и прав | Metadata, Storage, Auth, AuthZ |
| Placement | не выбран | — | проект | distributed Storage |

Порты указаны для локального Compose. Порты 50050, 50054 и 8080 привязаны к `127.0.0.1`. Остальные перечисленные gRPC-порты опубликованы без такого ограничения. Ограничьте доступ к ним доверенной сетью.

- [Auth и Users](https://github.com/alesplll/grask/wiki/Accounts)
- [Gateway](https://github.com/alesplll/grask/wiki/Gateway)
- [Metadata](https://github.com/alesplll/grask/wiki/Metadata)
- [AuthZ](https://github.com/alesplll/grask/wiki/AuthZ)
- [Storage](https://github.com/alesplll/grask/wiki/Storage)
- [Quota](https://github.com/alesplll/grask/wiki/Quota)
- [События Kafka](https://github.com/alesplll/grask/wiki/Kafka)

Standard gRPC Health во многих сервисах получает SERVING при старте процесса и не
равен динамической проверке всех зависимостей. Реальный readiness contract нужно
смотреть в реализации конкретного сервиса.
