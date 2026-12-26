# Архитектура Grask

В текущем развёртывании Gateway передаёт байты одному узлу Storage. Metadata хранит в PostgreSQL соответствие имени объекта, версий и файлов. Базы Users и Metadata разделены.

```mermaid
flowchart TD
    C[Клиент] -->|SigV4| G[Gateway]
    C -->|Вход и обновление сессии| A[Auth]
    C -->|Обмен access JWT| G
    G -->|GetIdentity| A
    A --> U[Users] --> P[(PostgreSQL Users)]
    A --> R[(Redis)]
    G -->|Проверка чтения и изменение прав| Z[AuthZ]
    Z --> N[(Neo4j)]
    Z --> R
    G --> M[Metadata] --> D[(PostgreSQL Metadata)]
    G --> S[Storage] --> F[(Файлы)]
    M -->|Команды очистки| K[Kafka]
    K --> SC[storage-cleanup] --> S
    K --> AC[authz-cleanup] --> Z
    N --> I[authz-invalidator]
    I --> K
    K --> I
    I --> R
    Z -->|Аудит решений| K
    Q[Quota] -->|Периодическое сохранение| R
```

Схема показывает основные потоки данных. Quota предоставляет отдельный gRPC API. Проверка лимитов в пути PUT запланирована в [#52](https://github.com/alesplll/grask/issues/52).

## Кто получает доступ

Auth проверяет учётную запись через Users. Gateway получает UUID и срок действия access JWT через Auth и выпускает временный ключ SigV4. При чтении чужого объекта Gateway получает UUID объекта и версии из Metadata, проверяет READ в AuthZ и запрашивает именно эту версию. Владение определяется по UUID пользователя в Metadata. Флаг admin не даёт доступа к чужим бакетам и файлам. Подробнее на страницах [Auth и Users](https://github.com/alesplll/grask/wiki/Accounts) и [AuthZ](https://github.com/alesplll/grask/wiki/AuthZ).

## Запись и удаление

Успешный PUT означает, что Storage принял файл, а Metadata зарегистрировала версию. Эти шаги выполняются последовательно. Сбой между ними может оставить файл без ссылки, а потеря ответа после регистрации — неопределённый результат для клиента. Автоматический повтор PUT может создать ещё одну версию.

Обычный DELETE в бакете с версионированием создаёт маркер. История остаётся доступна владельцу бакета. При окончательном удалении Metadata сохраняет команды очистки в той же транзакции, что и изменение каталога. Обработчики Kafka удаляют файлы по `blob_id` и права по UUID окончательно удалённого объекта. Удаление бакета и запись в отдельную очередь событий также фиксируются одной транзакцией.

[Как проходят запросы](https://github.com/alesplll/grask/wiki/Sequence-Diagrams) · [События Kafka](https://github.com/alesplll/grask/wiki/Kafka) · [Проектные решения](https://github.com/alesplll/grask/wiki/Design-Notes)

## Исходный рисунок архитектуры

Схема от 30 марта 2026 года показывает ранний замысел. Для текущих связей сервисов используйте схему в начале страницы.

![Первоначальная архитектура Grask](https://github.com/user-attachments/assets/6f5eb24c-b033-4afa-ad09-32639f53cc03)

В [Рисунки и диаграммы](https://github.com/alesplll/grask/wiki/Diagram-History) сохранены ранние варианты, схемы графа прав и репликации, а также все 16 исходных последовательностей.
