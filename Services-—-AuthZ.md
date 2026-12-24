# AuthZ Service

Python gRPC ReBAC service на порту 50051. Neo4j хранит graph, Redis — decision
cache, Kafka получает события изменения прав и аудит решений.

Отношения в gRPC API: MEMBER_OF, HAS_PERMISSION, PARENT_OF. Владение выражается
`HAS_PERMISSION + ADMIN`; OWNER_OF существует только как legacy store relation и
не входит в protobuf enum.

Permission hierarchy: `admin > delete > create > write > read`. Текущий check
следует через MEMBER_OF и ищет HAS_PERMISSION на точно запрошенном resource.
PARENT_OF можно записать, но inheritance bucket → object пока не реализован.

Gateway запрашивает READ на `object:<UUID из Metadata>` для обычного пользователя. UUID отличает поколения одного пути. Ключ администратора установки позволяет менять прямое право через [[Services-—-Gateway]]. Внутренние RPC изменения графа требуют доверенной сети.

В реализации [#67](https://github.com/alesplll/grask/issues/67)
после успешного отзыва допустимо 0 устаревших ALLOW для новых проверок.
Параллельные проверки сверяют версии членства и ресурса перед принятием
решения. Redis хранит решения до 30 секунд без продления срока жизни.
Для этой гарантии нужно обновить все экземпляры AuthZ.

Compose запускает `authz-invalidator`, который доставляет изменения из Neo4j
в `auth-changes` и удаляет старые версии из Redis. В этот же топик AuthZ
напрямую отправляет аудит решений. Задержка Kafka не продлевает доступ.

Подробнее: [AuthZ README](https://github.com/alesplll/grask/blob/main/services/authz/README.md)
и [Cache Strategy](https://github.com/alesplll/grask/wiki/%5B%3F%5D-AuthZ-%E2%80%90-Cache-Strategy).
