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