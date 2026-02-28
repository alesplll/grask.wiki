# Детали сервисов

## 1. [AuthZ Engine (Леша)](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-AuthZ)

## 2. [Data Node](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-Data-Node)
```
docker run data-node --port 8080 --data-dir /data
```
**API:**
- `POST /chunks` — записать chunk
- `GET /chunks/{id}` — прочитать
- **WAL:** append-only log

## 3. [Gateway](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-Gateway)
```
curl -T file.jpg http://gateway:8080/bucket/key
```

## 4. [Metadata](https://github.com/alesplll/opens3-rebac/wiki/Services-%E2%80%94-Metadata)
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


