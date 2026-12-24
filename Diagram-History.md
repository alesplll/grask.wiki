# Архив рисунков и диаграмм

Здесь собраны шесть исходных рисунков из истории Wiki и 18 схем Mermaid из версии `009dbd2` от 19 апреля 2026 года. Действующую систему описывают [Архитектура](https://github.com/alesplll/grask/wiki/Architecture) и [Как проходят запросы](https://github.com/alesplll/grask/wiki/Sequence-Diagrams).

На старых схемах есть проектные решения. Например, Gateway пока не обслуживает бакеты и multipart через HTTP, Storage не публикует событие object-stored, а версии решений AuthZ меняются в Neo4j в транзакции с правами. Поэтому старые схемы нельзя использовать как инструкцию по API.

## Рисунки до переработки Wiki

### Архитектура · 5962eec

![Архитектура · 5962eec](https://github.com/user-attachments/assets/6f5eb24c-b033-4afa-ad09-32639f53cc03)

[Копия в Wiki](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/architecture-5962eec.png)

### Kafka · 422c530

![Kafka · 422c530](https://github.com/user-attachments/assets/17b977f2-97d9-438d-b5f4-7b3072e46333)

[Копия в Wiki](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/kafka-422c530.png)

## Более ранние варианты

### Архитектура · 9128d99

![Архитектура · 9128d99](https://github.com/user-attachments/assets/36cf1a04-02cf-4553-98dc-c140a1478c64)

[Копия в Wiki](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/architecture-9128d99.png)

### Архитектура · 655fb7e

![Архитектура · 655fb7e](https://github.com/user-attachments/assets/c6913083-31c1-48c7-ad95-3eca686ce812)

[Копия в Wiki](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/architecture-655fb7e.png)

### Kafka · c83442c

![Kafka · c83442c](https://github.com/user-attachments/assets/701705e8-7724-42e3-804e-ec39917b2b17)

[Копия в Wiki](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/kafka-c83442c.png)

### Kafka · ee2d119

![Kafka · ee2d119](https://github.com/user-attachments/assets/f3c8ce93-929e-493b-93a2-6059e30dd1df)

[Копия в Wiki](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/kafka-ee2d119.png)

## Исходная схема AuthZ

```mermaid
graph TD
    %% Стилизация
    classDef service fill:#f9f,stroke:#333,stroke-width:2px,color:black;
    classDef db fill:#ff9,stroke:#333,stroke-width:2px,color:black;
    classDef bus fill:#9cf,stroke:#333,stroke-width:2px,color:black;
    classDef client fill:#ddd,stroke:#333,stroke-width:2px,stroke-dasharray: 5 5,color:black;

    subgraph "External World"
        Client[("Client Microservices<br/>(e.g., Billing, Documents)")]:::client
    end

    subgraph "ReBAC System (Docker Compose)"
        direction TB

        %% Сервисы приложений
        subgraph "Application Layer"
            AuthService["ReBAC Auth Service<br/>(gRPC Server)"]:::service
            Invalidator["Cache Invalidator<br/>(Kafka Consumer)"]:::service
        end

        %% Данные
        subgraph "Data Layer"
            Redis[("Redis<br/>(Decision Cache)")]:::db
            Neo4j[("Neo4j<br/>(Graph Database)")]:::db
        end

        %% Шина событий
        subgraph "Event Backbone"
            Kafka["Apache Kafka<br/>(Audit Log)"]:::bus
            Zookeeper["Zookeeper"]:::bus
        end
    end

    %% --- Связи ---

    %% 1. Клиент делает запросы
    Client -- "gRPC: Check(alice, read, doc:1)" --> AuthService
    Client -- "gRPC: WriteTuple / DeleteTuple" --> AuthService

    %% 2. Работа Auth Service
    AuthService -- "1. Get/Set Decision (TTL 30s)" --> Redis
    AuthService -- "2. Cypher Queries (Read/Write)" --> Neo4j
    AuthService -- "3. Produce Event: tuple_written" --> Kafka

    %% 3. Работа Инвалидатора
    Kafka -- "Topic: auth-changes" --> Invalidator
    Invalidator -- "DEL auth_decision:..." --> Redis

    %% 4. Инфраструктура
    Kafka -.-> Zookeeper
```

## Исходная схема узлов хранения

```mermaid
graph TB
    Source[Client] --> Master
    Master --> NodeS1[NodeS1 Sync]
    NodeS1[NodeS1 Sync] --> Master
    Master --> NodeS2[NodeS2 Async]
    NodeS1 --> Read
    Master --> Read
    NodeS2 --> Read
```

# Проектные последовательности SD-01 — SD-16

## SD-01: Загрузка объекта (PutObject)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant DN as Хранилище данных
    participant MD as Метаданные
    participant KF as Kafka

    Client->>+GW: Загрузить файл
    GW->>+AZ: Проверить права на запись
    AZ-->>-GW: Разрешено
    GW->>+DN: Передать байты файла
    DN-->>GW: Файл сохранён (blob_id, контрольная сумма)
    DN->>KF: Файл записан на диск
    deactivate DN
    GW->>+MD: Зафиксировать новую версию объекта
    MD-->>-GW: Версия создана (object_id, version_id)
    GW->>+AZ: Связать объект с бакетом в графе прав
    AZ-->>-GW: Связь создана
    GW-->>-Client: Успех (ETag, version_id)
```

---

## SD-02: Скачивание объекта (GetObject)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant MD as Метаданные
    participant DN as Хранилище данных

    Client->>+GW: Скачать файл
    GW->>+AZ: Проверить права на чтение
    AZ-->>-GW: Разрешено
    GW->>+MD: Где лежит файл?
    MD-->>-GW: Адрес файла (blob_id, размер, тип)
    GW->>+DN: Получить байты файла
    DN-->>-GW: Поток байт
    GW-->>-Client: Файл (байты)
```

---

## SD-03: Удаление объекта (DeleteObject)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant MD as Метаданные
    participant KF as Kafka
    participant DN as Хранилище данных

    Client->>+GW: Удалить файл
    GW->>+AZ: Проверить права на удаление
    AZ-->>-GW: Разрешено
    GW->>+MD: Пометить объект удалённым
    MD->>KF: Объект удалён из БД
    MD-->>-GW: Успех
    GW-->>-Client: Успех (204)

    Note over KF: Асинхронно, независимо от клиента
    KF->>+DN: Удалить файл с диска
    DN-->>-DN: Файл удалён
    KF->>+AZ: Удалить права объекта из графа
    AZ-->>-AZ: Узел и рёбра удалены
```

---

## SD-04: Создание бакета (CreateBucket)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant MD as Метаданные
    participant AZ as Авторизация

    Note over GW: Проверка прав перед созданием не нужна —<br/>любой пользователь может создать бакет

    Client->>+GW: Создать бакет
    GW->>+MD: Создать запись бакета
    MD-->>-GW: Бакет создан (bucket_id)
    GW->>+AZ: Назначить создателя владельцем
    AZ-->>-GW: Связь создана в графе
    GW-->>-Client: Успех
```

---

## SD-05: Удаление бакета (DeleteBucket)

В этой копии исправлены полосы активности участников Mermaid. [Исходник SD-05](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/SD-05.mmd)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant MD as Метаданные
    participant KF as Kafka

    Client->>+GW: Удалить бакет
    GW->>+AZ: Проверить права на удаление
    AZ-->>-GW: Разрешено
    GW->>+MD: Удалить бакет

    alt Бакет не пустой
        MD-->>GW: Ошибка — бакет не пуст
        GW-->>Client: 409 Конфликт
    else Бакет пустой
        MD->>KF: Бакет удалён из БД
        MD-->>GW: Успех
        GW-->>Client: Успех (204)
        Note over KF: Асинхронно
        KF->>+AZ: Очистить граф прав бакета
        AZ-->>-AZ: Узел бакета и все рёбра удалены
    end

    deactivate GW
    deactivate MD
```

---

## SD-06: Список объектов (ListObjects)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant MD as Метаданные

    Client->>+GW: Получить список объектов<br/>(с префиксом, лимитом, токеном)
    GW->>+AZ: Проверить права на чтение бакета
    AZ-->>-GW: Разрешено
    GW->>+MD: Запросить список объектов
    Note right of MD: Только метаданные.<br/>Хранилище данных не вызывается.
    MD-->>-GW: Список объектов (ключ, размер, ETag)<br/>+ токен следующей страницы
    GW-->>-Client: Список объектов (XML)
```

---

## SD-07: Метаданные объекта (HeadObject)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant MD as Метаданные

    Client->>+GW: Запросить метаданные объекта
    GW->>+AZ: Проверить права на чтение
    AZ-->>-GW: Разрешено
    GW->>+MD: Получить метаданные
    Note right of MD: Хранилище данных не вызывается —<br/>только метаданные.
    MD-->>-GW: Размер, ETag, тип, дата изменения
    GW-->>-Client: Заголовки (без тела файла)
```

---

## SD-08: Список бакетов (ListBuckets)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant MD as Метаданные

    Client->>+GW: Получить список своих бакетов
    GW->>+AZ: Проверить права пользователя
    AZ-->>-GW: Разрешено
    GW->>+MD: Запросить список бакетов
    MD-->>-GW: Список бакетов (имя, дата создания)
    GW-->>-Client: Список бакетов (XML)
```

---

## SD-09: Составная загрузка (Multipart Upload)

```mermaid
sequenceDiagram
    actor Client as Клиент
    participant GW as Шлюз
    participant AZ as Авторизация
    participant DN as Хранилище данных
    participant MD as Метаданные
    participant KF as Kafka

    rect rgb(230, 240, 255)
        Note over Client,KF: Шаг 1: Открыть сессию загрузки
        Client->>+GW: Начать составную загрузку
        GW->>+AZ: Проверить права на запись
        AZ-->>-GW: Разрешено
        GW->>+DN: Открыть сессию загрузки
        DN-->>-GW: Идентификатор сессии (upload_id)
        GW-->>-Client: Сессия открыта (upload_id)
    end

    rect rgb(230, 255, 235)
        Note over Client,KF: Шаг 2: Загрузить части (повторяется N раз)
        loop Каждая часть файла
            Client->>+GW: Загрузить часть №N
            GW->>+AZ: Проверить права на запись
            AZ-->>-GW: Разрешено
            GW->>+DN: Сохранить часть №N
            DN-->>-GW: Часть сохранена (контрольная сумма)
            GW-->>-Client: Часть принята (ETag)
        end
    end

    rect rgb(255, 245, 220)
        Note over Client,KF: Шаг 3а: Завершить загрузку
        Client->>+GW: Завершить загрузку (список частей)
        GW->>+AZ: Проверить права на запись
        AZ-->>-GW: Разрешено
        GW->>+DN: Собрать части в один файл
        DN-->>GW: Файл готов (blob_id, контрольная сумма)
        DN->>KF: Файл записан на диск
        deactivate DN
        GW->>+MD: Зафиксировать новую версию объекта
        MD-->>-GW: Версия создана
        GW->>+AZ: Связать объект с бакетом в графе прав
        AZ-->>-GW: Связь создана
        GW-->>-Client: Загрузка завершена (ETag, version_id)
    end

    rect rgb(255, 230, 230)
        Note over Client,KF: Шаг 3б: Отменить загрузку
        Client->>+GW: Отменить загрузку
        GW->>+AZ: Проверить права
        AZ-->>-GW: Разрешено
        GW->>+DN: Удалить временные части
        DN-->>-GW: Части удалены
        GW-->>-Client: Загрузка отменена (204)
    end
```

---

## SD-10: Выдача прав доступа

```mermaid
sequenceDiagram
    actor Admin as Владелец
    participant GW as Шлюз
    participant AZ as Авторизация
    participant N4 as Neo4j
    participant KF as Kafka
    participant RD as Redis

    Admin->>+GW: Дать пользователю доступ к ресурсу
    GW->>+AZ: Записать связь в граф прав
    AZ->>+N4: Создать ребро (пользователь → ресурс)
    N4-->>-AZ: Готово
    AZ->>KF: Граф прав изменился
    AZ-->>-GW: Права выданы
    GW-->>-Admin: Успех

    Note over KF: Асинхронно
    KF->>+AZ: Инвалидировать кэш
    AZ->>+RD: Удалить устаревшие решения из кэша
    RD-->>-AZ: Готово
    deactivate AZ
```

---

## SD-11: Отзыв прав доступа

```mermaid
sequenceDiagram
    actor Admin as Владелец
    participant GW as Шлюз
    participant AZ as Авторизация
    participant N4 as Neo4j
    participant KF as Kafka
    participant RD as Redis

    Admin->>+GW: Забрать доступ у пользователя
    GW->>+AZ: Удалить связь из графа прав
    AZ->>+N4: Удалить ребро (пользователь → ресурс)
    N4-->>-AZ: Готово
    AZ->>KF: Граф прав изменился
    AZ-->>-GW: Права отозваны
    GW-->>-Admin: Успех (204)

    Note over KF: Асинхронно
    KF->>+AZ: Инвалидировать кэш
    AZ->>+RD: Удалить устаревшие решения из кэша
    RD-->>-AZ: Готово
    deactivate AZ
```

---

## SD-12: Проверка прав (Check — внутренний flow)

В этой копии исправлены полосы активности участников Mermaid. [Исходник SD-12](https://raw.githubusercontent.com/wiki/alesplll/grask/images/history/SD-12.mmd)

```mermaid
sequenceDiagram
    participant GW as Шлюз
    participant AZ as Авторизация
    participant RD as Redis кэш TTL 30с
    participant N4 as Neo4j граф прав
    participant KF as Kafka аудит

    GW->>+AZ: Проверить: может ли пользователь выполнить действие над ресурсом?
    AZ->>+RD: Поиск в кэше

    alt Кэш попал
        RD-->>AZ: Решение из кэша (разрешено / запрещено)
    else Кэш промахнулся
        RD-->>AZ: Не найдено
        AZ->>+N4: Обойти граф прав (транзитивно через группы и иерархию)
        N4-->>-AZ: Авторизован: да / нет
        AZ->>RD: Сохранить решение в кэш
    end
    deactivate RD

    AZ->>KF: Записать решение в аудит-лог
    AZ-->>-GW: Разрешено / Запрещено
```

---

## SD-13: Kafka — подтверждение записи файла (object-stored)

```mermaid
sequenceDiagram
    participant DN as Хранилище данных
    participant KF as Kafka object-stored
    participant MD as Метаданные

    Note over DN: Срабатывает после<br/>сохранения файла на диск

    DN->>+KF: Файл полностью записан на диск<br/>(blob_id, контрольная сумма, размер)

    Note over KF,MD: Асинхронный резервный путь.<br/>По основному флоу Шлюз уже зафиксировал версию напрямую.<br/>Это — страховка на случай потери gRPC-вызова.

    KF->>+MD: Проверить консистентность версии
    MD-->>-MD: Версия уже есть? — ничего не делать.<br/>Нет? — восстановить из события.
    deactivate KF
```

---

## SD-14: Kafka — удаление файла с диска (object-deleted)

```mermaid
sequenceDiagram
    participant MD as Метаданные
    participant KF as Kafka object-deleted
    participant DN as Хранилище данных
    participant AZ as Авторизация

    Note over MD: Объект помечен удалённым в БД

    MD->>+KF: Объект удалён<br/>(blob_id, object_id, ключ объекта)

    Note over KF: Два независимых подписчика<br/>работают параллельно

    par Удаление файла с диска
        KF->>+DN: Удалить файл с диска
        DN-->>-DN: Файл удалён (повторное удаление — не ошибка)
    and Удаление прав из графа
        KF->>+AZ: Удалить права объекта из графа
        AZ-->>-AZ: Узел и все рёбра удалены (удаление несуществующего — не ошибка)
    end

    deactivate KF
```

---

## SD-15: Kafka — удаление бакета из графа (bucket-deleted)

```mermaid
sequenceDiagram
    participant MD as Метаданные
    participant KF as Kafka bucket-deleted
    participant AZ as Авторизация

    Note over MD: Бакет удалён из БД (был пустым)

    MD->>+KF: Бакет удалён<br/>(bucket_id, имя бакета, владелец)

    Note over KF: Хранилище данных не уведомляется —<br/>бакет был пустым, файлов на диске нет

    KF->>+AZ: Очистить граф прав бакета
    AZ-->>-AZ: Узел бакета и все его рёбра удалены из Neo4j<br/>(повторное удаление — не ошибка)
    deactivate KF
```

---

## SD-16: Kafka — инвалидация кэша прав (auth-changes)

```mermaid
sequenceDiagram
    participant AZ as Авторизация
    participant KF as Kafka auth-changes
    participant RD as Redis (кэш)

    Note over AZ: Срабатывает при любом<br/>WriteTuple или DeleteTuple

    AZ->>+KF: Граф прав изменился<br/>(какие ключи кэша устарели)

    Note over KF: Авторизация читает собственный топик<br/>через фоновый процесс

    KF->>+AZ: Получить подсказки по инвалидации
    AZ->>+RD: Найти и удалить устаревшие ключи кэша
    RD-->>-AZ: Ключи удалены
    deactivate AZ
    deactivate KF

    Note over RD: Следующий Check по этому ресурсу<br/>пойдёт в Neo4j за свежим решением
```
