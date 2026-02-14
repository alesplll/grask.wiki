# Архитектура системы

## High-Level Diagram

```mermaid
graph TB
    Client[Client] --> Gateway[API Gateway Go]
    Gateway --> AuthZ[AuthZ Engine Python]
    Gateway --> Metadata[Metadata Service Python]
    Gateway --> DataNodes[Data Nodes Go x3]
```

<img width="1053" height="666" alt="image" src="https://github.com/user-attachments/assets/c6913083-31c1-48c7-ad95-3eca686ce812" />


# [Открыть диаграмму в Excalidraw](https://excalidraw.com/#room=94e5fc55900bc5d02ad0,KZJrfyIYaNe7u8FBbDnuKg)

## Сервисы
1. **API Gateway (Максим)** — HTTP S3 API
2. **Metadata Service (Аня)** — PostgreSQL метаданные
3. **AuthZ Engine (Леша)** — Neo4j ReBAC
4. **Data Nodes (Илья)** — WAL storage

## API Gateway
### Описание

Gateway — входная точка системы. Принимает S3-совместимые HTTP-запросы, проверяет права через AuthZ, запрашивает размещение через Metadata и стримит данные на Data Nodes и обратно.

### Ручки (S3-логика)

**Bucket операции:**
- `PUT /{bucket}` — создать бакет.
- `DELETE /{bucket}` — удалить бакет (если пустой).
- `GET /{bucket}` с параметрами `prefix`, `delimiter` — список объектов.

**Object операции:**
- `PUT /{bucket}/{key}` — создать/перезаписать объект.
- `POST /{bucket}/{key}?append` — дописать данные в конец объекта (наш кастомный экстеншен).
- `GET /{bucket}/{key}` — прочитать объект целиком или по диапазону (`Range`).
- `GET /{bucket}/{key}?versions` — получить список версий объекта (если включено versioning).
- `DELETE /{bucket}/{key}` — удалить объект (возможна логическая/физическая отметка).


## AuthZ Engine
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

## Data Nodes
Replication
Одна из NodeS синхронна, вторая асинхронна (динамчески)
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
[Детали → Services](Services.md)
