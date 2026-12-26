# Как проходят запросы в Grask

Текущая реализация в [Gateway](https://github.com/alesplll/grask/tree/3ae5d82/services/gateway/internal). Исторические диаграммы SD-01 — SD-16 доступны в [Рисунки и диаграммы](https://github.com/alesplll/grask/wiki/Diagram-History). Проектные варианты собраны в [Проектные решения](https://github.com/alesplll/grask/wiki/Design-Notes).

## Вход и получение ключа

```mermaid
sequenceDiagram
    actor C as Клиент
    participant A as Auth
    participant U as Users
    participant R as Redis
    participant G as Gateway
    C->>A: Login
    A->>U: ValidateCredentials
    U-->>A: UUID пользователя
    A->>R: Сохранить refresh-сессию
    A-->>C: refresh JWT
    C->>A: GetAccessToken
    A->>R: Проверить сессию
    A-->>C: access JWT
    C->>G: POST /_grask/credentials с Bearer
    G->>A: GetIdentity
    A-->>G: UUID и срок действия
    G-->>C: Временная пара ключей SigV4
```

## Удаление бакета

```mermaid
sequenceDiagram
    actor C as Владелец
    participant G as Gateway
    participant M as Metadata
    participant DB as PostgreSQL
    participant K as Kafka
    C->>G: DELETE /bucket с SigV4
    G->>M: HeadBucket
    M-->>G: UUID бакета и владельца
    G->>M: DeleteOwnedBucket с проверенными UUID
    M->>DB: Блокировка строки, сверка UUID и проверка пустоты
    alt Остались объекты или версии
        M-->>G: FailedPrecondition
        G-->>C: 409 BucketNotEmpty
    else Бакет пуст
        M->>DB: Удаление и вставка в outbox одной транзакцией
        DB-->>M: COMMIT
        M-->>G: Успех
        G-->>C: 204 No Content
        M->>K: Фоновая доставка bucket-deleted
    end
```

## PUT владельца

```mermaid
sequenceDiagram
    actor C as Владелец бакета
    participant G as Gateway
    participant M as Metadata
    participant S as Storage
    C->>G: Подписанный PUT
    G->>G: Проверить подпись и лимит
    G->>M: ResolveObjectAccess по бакету и ключу
    M-->>G: Владелец, UUID бакета и объект при наличии
    G->>G: Сверить владельца
    G->>S: StoreObject, поток байтов
    G->>G: Сверить SHA-256 в конце потока
    alt Хеш совпал
        G->>S: Завершить поток
        S-->>G: blob_id, MD5
        G->>M: CreateOwnedObjectVersion
        M->>M: Сверить владельца и поколение до записи
        M-->>G: UUID версии
        G-->>C: 200, ETag и версия
    else Хеш не совпал
        G--xS: Отменить запись
        G-->>C: 400 без регистрации версии
    end
```

## Список объектов владельца

```mermaid
sequenceDiagram
    actor C as Владелец
    participant G as Gateway
    participant M as Metadata
    C->>G: ListObjectsV2 с подписью SigV4
    G->>M: HeadBucket
    M-->>G: UUID бакета и владельца
    alt Чужой бакет
        G-->>C: 403 AccessDenied
    else Владелец подтверждён
        G->>G: Проверка токена продолжения при наличии
        G->>M: ListObjects с UUID, префиксом, курсором и лимитом
        M->>M: Проверка UUID и выборка в одном снимке
        M-->>G: Ключи и признак продолжения
        G-->>C: XML ListBucketResult
    end
```

## Чтение обычным пользователем

```mermaid
sequenceDiagram
    actor C as Читатель
    participant G as Gateway
    participant M as Metadata
    participant Z as AuthZ
    participant S as Storage
    C->>G: Подписанный GET или HEAD
    G->>M: Получить текущую версию
    M-->>G: object_id и version_id
    G->>Z: Check READ для UUID объекта
    alt Разрешено
        G->>M: Запросить проверенную версию
        opt GET
            G->>S: RetrieveObject по blob_id
            S-->>G: Поток байтов
        end
        G-->>C: 200
    else Отказ
        G-->>C: 403
    else AuthZ недоступен
        G-->>C: 503
    end
```

## Выдача и отзыв прямого права

```mermaid
sequenceDiagram
    actor A as Владелец бакета
    participant G as Gateway
    participant Z as AuthZ
    participant N as Neo4j
    A->>G: PUT или DELETE /_grask/grants/...
    G->>G: Проверить подпись
    participant M as Metadata
    G->>M: ResolveObjectAccess по UUID объекта
    M-->>G: UUID владельца
    G->>G: Сверить владельца с пользователем
    G->>Z: WriteTuple READ или DeleteTuple
    Z->>N: Изменить связь, версию и outbox одной транзакцией
    N-->>Z: Подтверждение
    Z-->>G: Успех
    G-->>A: 204
```

Право через группу может сохраниться после удаления прямой связи. Проверки сверяют версии в Neo4j и не ожидают очистки Redis через Kafka.

## DELETE и фоновая очистка

```mermaid
sequenceDiagram
    actor A as Владелец бакета
    participant G as Gateway
    participant M as Metadata
    participant K as Kafka
    participant W as Обработчики очистки
    A->>G: Подписанный DELETE
    G->>M: ResolveObjectAccess
    M-->>G: UUID владельца, бакета и объекта
    G->>G: Проверить владельца
    G->>M: DeleteOwnedObject с проверкой поколения
    alt Обычный DELETE с версионированием
        M->>M: Создать текущий маркер, сохранить историю
    else Окончательное удаление
        M->>M: Обновить каталог и записать команды в outbox
    end
    M-->>G: Транзакция завершена
    G-->>A: 204
    opt Есть команды очистки
        M->>K: Доставить object-deleted из outbox
        K->>W: Удалить указанный файл или права поколения
    end
```

Доставка может начаться сразу после фиксации транзакции. Клиенту не нужно ждать удаления файлов с диска.
