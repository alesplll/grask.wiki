# Команда OpenS3-ReBAC

Здесь подробно расписано, **кто за что отвечает**, какие **конкретные задачи** выполняет каждый разработчик, **какие технологии** использует, и **какие результаты** от него ожидаются.

***

## 🟢 **Илья — Storage Engineer (Data Nodes)**

### 🎯 **Ответственность**

**Физическое хранение данных**. Data Node — это "тупой и быстрый" сервис, который только пишет/читает байты на диск. Никакой логики, никаких метаданных.

### 🔧 **Что делаешь**

```
Data Node — это "склад с коробками". Принимает поток байтов и дописывает их в конец файла.
```

**Ключевые задачи:**

1. **WAL Engine (Write-Ahead Log)**

```
PUT /chunk → append в log-0001.dat (offset: 10240)
GET /chunk?id=123 → seek(10240) → read 5000 bytes
```

2. **Streaming API**

```go
func PutChunk(w http.ResponseWriter, r *http.Request) {
    // Читает поток из HTTP Request и пишет в WAL
    io.Copy(walFile, r.Body)
    fsync() // Гарантирует, что данные на диске
}
```

3. **Range Reads** (для видео-плееров)

```
GET /chunk?id=123&range=0-1023 → только первый килобайт
```

4. **Health Checks**

```
GET /health → "Disk: 80% free, WAL: log-00042.dat"
```

5. **Fault Tolerance Tests**

```
# Тест: убиваем Data Node во время записи
docker kill datanode-1
# Другие ноды должны продолжить работать
```


### 🛠️ **Технологии**

```
Golang 1.23, io package, syscall.Fsync, file seek
Docker volumes для persistent storage
```


### 📊 **Результат**

```
docker run -v /data:/data datanode → 1GB/s write speed
Файл 10GB загружается за 10 секунд без буферизации в RAM
```


***

## 🟦 **Максим — Gateway Engineer (API Gateway)**

### 🎯 **Ответственность**

**"Входная дверь" системы**. Принимает HTTP-запросы от клиентов (boto3, curl), оркестрирует вызовы к другим сервисам, стримит данные.

### 🔧 **Что делаешь**

```
"Труба, которая льёт байты". Не хранит состояние, только перенаправляет.
```

**Ключевые задачи:**

1. **S3 REST API Parsing**

```bash
# Клиент шлёт:
PUT /photos/cat.jpg HTTP/1.1
Content-Length: 2048576

# Ты парсишь и вызываешь:
grpc.Metadata.PutObject("photos", "cat.jpg", 2048576)
```

2. **AuthZ Integration**

```go
resp, err := authzClient.Can(ctx, &CanRequest{
    User:    "alice",
    Action:  "read",
    Resource: "photos/cat.jpg",
})
```

3. **Streaming Proxy**

```go
// НЕ: ioutil.ReadAll(r.Body) — плохо (10GB в RAM)
// А: io.Copy(dataNodeConn, r.Body) — правильно
```

4. **Multipart Upload**

```
Initiate → UploadPart1 → UploadPart2 → Complete
```

5. **Client Compatibility**

```
✅ boto3 (Python)
✅ aws-cli
✅ MinIO Client (mc)
✅ Cyberduck (GUI)
```


### 🛠️ **Технологии**

```
Gin/Echo (HTTP), grpc-go, io.Copy, AWS Signature V4
```


### 📊 **Результат**

```
curl -T 1GB-file.jpg http://gateway:8080 → 200 OK за 10 сек
boto3.client('s3').upload_file(...) → работает без ошибок
```


***

## 🟨 **Аня — Control Plane Architect (Metadata Service)**

### 🎯 **Ответственность**

**"Мозг" системы**. Знает всё о структуре данных: где что лежит, какие бакеты существуют, какие файлы в них.

### 🔧 **Что делаешь**

```
"Картотека". Превращает логический ключ в физическое расположение.
```

**Ключевые задачи:**

1. **БД Схема**

```sql
CREATE TABLE objects (
    bucket VARCHAR(255),
    key VARCHAR(1024) PRIMARY KEY,
    size BIGINT,
    data_locations JSONB, -- [{"node": "node1", "path": "log-42.dat", "offset": 10240}]
    etag VARCHAR(64),
    created_at TIMESTAMP
);
```

2. **Node Selection (Sharding)**

```python
def select_nodes(key: str) -> List[str]:
    # Consistent Hashing: node1, node2, node3
    return ["node1", "node2", "node3"]
```

3. **LIST API (с папками)**

```python
GET /bucket?prefix=photos/2024/
# Возвращает: photos/2024/jan/, photos/2024/feb/
```

4. **Background Jobs**

```
- Healthcheck всех Data Nodes каждые 30 сек
- Garbage Collection (удаление orphan chunks)
- Rebalancing при добавлении новых нод
```


### 🛠️ **Технологии**

```
FastAPI, SQLAlchemy, PostgreSQL, Celery (background), Redis (кеш)
```


### 📊 **Результат**

```
SELECT * FROM objects WHERE bucket='photos' LIMIT 1000 → 1ms
1000 QPS на одном PostgreSQL instance
```


***

## 🟣 **Леша — Security \& Observability (AuthZ Engine)**

### 🎯 **Ответственность**

**Безопасность + мониторинг**. Контролирует доступ и следит за здоровьем системы.

### 🔧 **Что делаешь**

```
"Охранник + врач". Говорит "Можно/Нельзя" и рисует красивые графики.
```

**Ключевые задачи:**

#### **ReBAC Engine**

1. **Графовая модель**

```cypher
// Создание бакета
CREATE (b:Bucket {name: 'photos'})
CREATE (u:User {name: 'alice'})-[:OWNER]->(b)

// Шеринг
MATCH (u:User {name: 'bob'}), (b:Bucket {name: 'photos'})
CREATE (u)-[:VIEWER]->(b)
```

2. **gRPC API**

```proto
service AuthZ {
    rpc Can(CanRequest) returns (CanResponse);
}
```

3. **Policy Engine**

```
Can(alice, read, photos/cat.jpg) → 
Проверяем: owner(bucket) OR viewer(bucket) OR shared_with(file)
```


#### **Observability Stack**

```
- Prometheus: метрики (RPS, latency, disk usage)
- Grafana: дашборды (Node Health, Request Flow)
- Loki: structured logs
- OpenTelemetry: tracing через все сервисы
```


### 🛠️ **Технологии**

```
FastAPI (gRPC), Neo4j, py2neo, Prometheus Client, Grafana
Docker Compose (оркестрация всего проекта)
```


### 📊 **Результат**

```
Can() запрос → < 5ms (с кешем Redis)
Grafana dashboard показывает живую систему
docker-compose up → все сервисы поднялись
```


***

## 📋 **Взаимодействие сервисов (gRPC контракты)**

```
Gateway → AuthZ: Can(user="alice", action="read", resource="photos/cat.jpg")
Gateway → Metadata: GetLocations(bucket="photos", key="cat.jpg")
Metadata → DataNode: ["node1:8080", "node2:8080", "node3:8080"]
Gateway → DataNode: HTTP stream (байты)
```


***

## 🎯 **Критерии успеха каждого**

| Разработчик | Acceptance Criteria |
| :-- | :-- |
| **Илья** | `docker run datanode` → 1GB/s write/read |
| **Максим** | `boto3` работает без ошибок |
| **Аня** | `SELECT * FROM objects` → 1ms latency |
| **Леша** | `Can()` → <5ms, Grafana показывает метрики |


***

**Каждый отвечает за свой сервис полностью** (от кода до деплоя в Docker). Сервисы общаются только по **gRPC контракту** (договорим заранее).
