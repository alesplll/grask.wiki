```
docker run data-node --port 8080 --data-dir /data
```
**API:**
- `POST /chunks` — записать chunk
- `GET /chunks/{id}` — прочитать
- **WAL:** append-only log