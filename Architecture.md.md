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

### API Gateway
#### *Ручки*:
- создать бакет
- удалить бакет
- создать файл
- дописать в конец файла
- прочитать файл 
- прочитать версии файла
- удалить файл




### Data Nodes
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
