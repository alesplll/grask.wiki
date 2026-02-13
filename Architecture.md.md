# Архитектура системы

## High-Level Diagram

```mermaid
graph TB
    Client[Client] --> Gateway[API Gateway Go]
    Gateway --> AuthZ[AuthZ Engine Python]
    Gateway --> Metadata[Metadata Service Python]
    Gateway --> DataNodes[Data Nodes Go x3]
```

## Сервисы
1. **API Gateway (Максим)** — HTTP S3 API
2. **Metadata Service (Аня)** — PostgreSQL метаданные
3. **AuthZ Engine (Леша)** — Neo4j ReBAC
4. **Data Nodes (Илья)** — WAL storage

### Data Nodes
Replication
Одна из NodeS синхронна, вторая асинхронна (динамчески)
```mermaid
graph TB
    Source[Client] --> Master
    Master --> NodeS1[NodeS1 Sync]
    Master --> NodeS2[NodeS2 Async]
    Read --> Master
    Read --> NodeS1
    Read --> NodeS2
```
[Детали → Services](Services.md)
