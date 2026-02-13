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
```mermaid
graph TB
    Source[Client] --> Master
    Master --> NodeS1[Asyn]
    Master --> NodeS1[Sync]
```
[Детали → Services](Services.md)
