# Детали сервисов

## 1. [Data Node (Илья)](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-Data-Node)
```
docker run data-node --port 8080 --data-dir /data
```
**API:**
- `POST /chunks` — записать chunk
- `GET /chunks/{id}` — прочитать
- **WAL:** append-only log

## 2. API Gateway (Максим)
```
curl -T file.jpg http://gateway:8080/bucket/key
```

## 3. Metadata Service (Аня)
**БД схема:**
```sql
CREATE TABLE objects (
    bucket VARCHAR,
    key VARCHAR PRIMARY KEY,
    size BIGINT,
    data_nodes JSONB,
    created_at TIMESTAMP
);
```

## 4. [AuthZ Engine (Леша)](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-AuthZ)
