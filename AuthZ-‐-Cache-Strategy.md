# Cache Strategy для AuthZ: Redis Decision Cache

> Разбор текущего подхода, проблем и альтернатив.

## Текущее состояние

```python
# service.py:105
self._cache.set(subject, action, object, allowed, ttl_seconds=30)
```

**Ключ**: `auth_decision:{subject}:{action}:{object_}`  
**Инвалидация**: Kafka `auth-changes` → `SCAN` по паттерну → `DEL`  
**TTL**: 30 секунд, одинаковый для всех решений

---

## Почему 30s — проблема

### Hit rate асимметричен по операциям S3

| S3 операция | Что проверяется | Hit rate |
|---|---|---|
| `PutObject` | `(user:X, write, object:bucket_name)` | **Высокий** — все загрузки в один бакет = один ключ |
| `ListBucket` | `(user:X, read, bucket:name)` | **Высокий** — один ключ на весь листинг |
| `GetObject` | `(user:X, read, object:bucket/key)` | **Низкий** — каждый объект = новый ключ |
| `DeleteObject` | `(user:X, delete, object:bucket/key)` | **Низкий** — аналогично |

Итог: для read-heavy воркнагрузки (скачивание разных файлов) кеш почти не помогает — каждый объект генерирует промах.

### TTL vs event-driven: дублирование механизмов

У нас уже есть Kafka-инвалидация. Если она работает, TTL — это просто safety net.  
30 секунд — слишком коротко для safety net (Kafka не падает каждые 30s) и слишком долго для security-чувствительного сценария (отозванный доступ).

### SCAN+DEL — O(N) по кейспейсу

```python
# invalidation_consumer.py:50
keys = list(self.redis_cache._client.scan_iter(match=pattern))
```

При любом изменении графа полный обход всех ключей Redis. Масштабируется плохо.

---

## Идеи и варианты

### Идея 1: Длинный TTL + доверие Kafka (quick win)

**Суть**: Поднять TTL до 5–30 минут. TTL становится safety net, не основным механизмом.

```
Текущее:  TTL=30s   → Neo4j каждые 30s, даже если ничего не менялось
Предложение: TTL=600s  → Neo4j только на cache miss ИЛИ после инвалидации
```

**Плюсы**:
- Trivial изменение (одна константа)
- Резко снижает нагрузку на Neo4j для любых повторяющихся проверок
- Kafka-инвалидация при `WriteTuple`/`DeleteTuple` всё равно сбрасывает кеш мгновенно

**Минусы**:
- Если Kafka consumer упал — stale permissions живут дольше
- Нужен monitoring consumer lag (алерт при lag > threshold)

**Когда подходит**: когда Kafka доступна и Consumer lag контролируется.

---

### Идея 2: Асимметричный TTL: DENY vs ALLOW

**Суть**: `ALLOW` и `DENY` имеют разную "цену" при протухании.

| Решение | Угроза при stale | Предлагаемый TTL |
|---|---|---|
| `ALLOW` (кеш сказал "можно") | Security риск: отозванный доступ работает | 5–30 мин (но Kafka инвалидирует) |
| `DENY` (кеш сказал "нельзя") | UX проблема: только что выданный доступ не работает | 10–30 секунд |

```python
# service.py
ttl = DENY_TTL_SECONDS if not allowed else ALLOW_TTL_SECONDS
self._cache.set(subject, action, object, allowed, ttl_seconds=ttl)
```

**Плюсы**:
- Быстрее "видит" newly granted permissions (DENY истекает быстро)
- ALLOW живёт долго, но сбрасывается Kafka при отзыве — security корректно

**Минусы**:
- Если пользователь постоянно пытается получить доступ к тому, на что у него нет прав, DENY-кеш всё равно часто истекает → нагрузка на Neo4j
- Нужно добавить DENY_TTL_SECONDS в config.py

---

### Идея 3: Sliding TTL (extend on hit)

**Суть**: При каждом попадании в кеш сбрасывать TTL на полное значение.

```python
# redis_cache.py
def get(self, subject, action, object_):
    key = self._make_key(subject, action, object_)
    value = self._client.get(key)
    if value is not None:
        self._client.expire(key, self._ttl)   # reset TTL on hit
        return value == "1"
    return None
```

**Плюсы**:
- "Горячие" разрешения (admin читает свой бакет постоянно) живут вечно
- "Холодные" разрешения истекают по стандартному TTL — экономим память Redis

**Минусы**:
- Если доступ отозван у активного пользователя — Kafka инвалидирует правильно, но если Kafka падает — такой ключ никогда не истечет сам
- Нужен внешний hard TTL как backstop (например, `EXAT` Redis 7+)

**Вариант**: Хранить два TTL: `soft_ttl` (sliding, 5min) и `hard_ttl` (absolute, 1h). Реализуется через хранение в Redis Hash `{value, expires_at_hard}`.

---

### Идея 4: L1 in-process cache (двухуровневый кеш)

**Суть**: Перед Redis — Python-level кеш в памяти процесса.

```
Request → L1 (process memory, TTLCache) → L2 (Redis) → Neo4j
```

```python
from cachetools import TTLCache
_l1 = TTLCache(maxsize=1000, ttl=3)  # 1000 entries, 3 seconds

def check(subject, action, object):
    l1_key = (subject, action, object)
    if l1_key in _l1:
        return _l1[l1_key]         # <1μs
    
    result = redis_cache.get(...)   # ~1ms
    if result is None:
        result = neo4j_store.check(...)  # ~10-50ms
        redis_cache.set(...)
    
    _l1[l1_key] = result
    return result
```

**Плюсы**:
- Критически важно при burst-паттерне: 50 файлов загружены в секунду → один и тот же bucket check попадает в L1 50 раз без Redis roundtrip
- Redis roundtrip ~1ms, Neo4j ~10-50ms — L1 даёт порядок величины

**Минусы**:
- При нескольких репликах authz у каждой свой L1 → разные решения на разных репликах в течение TTL
- Инвалидация L1 не тривиальна — нужно ждать истечения TTL (или не кешировать мутирующие решения в L1)

**Рекомендация**: L1 TTL ≤ 3–5s, только для ALLOW. Для текущего масштаба (учебный проект) — overhead не оправдан, но при нагрузке это быстрейший выигрыш.

---

### Идея 5: Tagged invalidation sets (замена SCAN+DEL)

**Суть**: Вместо `SCAN match=pattern` — хранить явные индексы для инвалидации.

```
При SET auth_decision:user:alice:read:object:photos/cat:
  SADD inv_tag:user:alice       → "auth_decision:user:alice:read:object:photos/cat"
  SADD inv_tag:object:photos/cat → "auth_decision:user:alice:read:object:photos/cat"
  SADD inv_tag:bucket:photos     → "auth_decision:user:alice:read:object:photos/cat"

При инвалидации bucket:photos:
  keys = SMEMBERS inv_tag:bucket:photos
  DEL *keys
  DEL inv_tag:bucket:photos
```

**Плюсы**:
- O(k) где k = кол-во затронутых ключей, не O(N) по всему Redis
- Точная инвалидация без паттернов

**Минусы**:
- Значительно сложнее в реализации (3 дополнительных SADD на каждый SET)
- Нужна атомарность (Lua script или Redis pipeline)
- Overhead по памяти на хранение индексов

**Когда стоит**: при Redis > 100k ключей и частых изменениях графа.

---

### Идея 6: Bucket-level permission propagation cache

**Суть**: Использовать иерархию ReBAC. Если у пользователя есть `admin` на `bucket:X` — он может `read/write/delete` любой `object:X/*` без проверки конкретного объекта в Neo4j.

```
Cached: (user:alice, admin, bucket:photos) = ALLOW

Request: check(user:alice, read, object:photos/cat.jpg)
  → кеш (user:alice, admin, bucket:photos) есть?
  → admin >= read (по иерархии read < write < create < delete < admin)?
  → ALLOW без Neo4j и без Redis lookup по точному ключу
```

**Плюсы**:
- Резко снижает промахи для GetObject: не нужен отдельный ключ на каждый объект
- Попадает в реальный паттерн: "владелец бакета читает любые файлы"

**Минусы**:
- Требует реализации permission level lookup в cache layer (знание иерархии read < write < ...)
- Нужно хранить `level` в кеше, а не просто bool
- Сложнее инвалидация: изменение объектного разрешения не всегда отменяет бакетное
- Edge case: у пользователя нет бакетного разрешения, но есть object-level → false negative

**Реализация-набросок**:
```python
def check_with_hierarchy(subject, action, object_):
    # 1. Прямая проверка
    if cached := cache.get(subject, action, object_): return cached
    
    # 2. Если object:bucket/key — попробовать bucket-level
    if object_.startswith("object:"):
        parts = object_[7:].split("/", 1)  # "photos/cat.jpg" → ["photos", "cat.jpg"]
        if len(parts) > 1:
            bucket_entity = f"bucket:{parts[0]}"
            for higher_action in actions_above_or_equal(action):
                if cached := cache.get(subject, higher_action, bucket_entity):
                    if cached: return True  # bucket-level grants object-level
    
    # 3. Neo4j
    ...
```

---

### Идея 7: Stale-while-revalidate

**Суть**: Отвечать из кеша даже при "протухшем" значении, но фоново перепроверять.

```
fresh (0–30s): отвечаем из кеша, ничего не делаем
stale (30–120s): отвечаем из кеша, но в фоне запускаем Neo4j check
expired (>120s): полный cache miss, синхронный Neo4j
```

**Плюсы**:
- Нет latency spike при первом запросе после TTL
- Кеш "прогревается" проактивно для горячих ключей

**Минусы**:
- Нужен asyncio / background thread pool в PermissionService
- Хранение двух TTL в Redis (или `HSET` вместо `SET`)
- Stale ALLOW при revocation — security риск в промежутке

**Реализация**: хранить JSON `{"v": "1", "fresh_until": 1712345678, "stale_until": 1712345738}` в Redis.

---

## Сравнительная таблица

| Идея | Сложность impl | Выигрыш | Подходит сейчас? |
|---|---|---|---|
| 1. Длинный TTL | Trivial (1 константа) | Высокий (меньше Neo4j queries) | ✅ Да |
| 2. Asymmetric DENY/ALLOW TTL | Низкая | Средний (UX при grant) | ✅ Да |
| 3. Sliding TTL | Низкая | Средний (горячие ключи) | ✅ Да |
| 4. L1 in-process cache | Средняя | Высокий при burst | ⚠️ При нагрузке |
| 5. Tagged invalidation | Высокая | Средний (scalability) | ❌ Преждевременно |
| 6. Bucket-level propagation | Высокая | Очень высокий (S3 паттерн) | ⚠️ Архитектурный рефактор |
| 7. Stale-while-revalidate | Высокая | Средний (latency) | ❌ Over-engineering сейчас |

---

## Предполагаемый roadmap (на подумать)
Как мне кажется 1-3 идеи отлично реализовать прям сейчас.
Идея 6 на подумать, а остальные под вопросом.

### Сейчас (Phase 1–2)

Три изменения, которые дают максимум при минимальном риске:

```python
# config.py
ALLOW_TTL_SECONDS = 300    # 5 минут для ALLOW (Kafka инвалидирует при изменениях)
DENY_TTL_SECONDS = 15      # 15 секунд для DENY (быстро видит newly granted)

# service.py
ttl = cfg.allow_ttl() if allowed else cfg.deny_ttl()
self._cache.set(subject, action, object, allowed, ttl_seconds=ttl)

# redis_cache.py — sliding TTL for ALLOW only
if value == "1":  # ALLOW hit → extend
    self._client.expire(key, self._allow_ttl)
```

### Phase 3 (если нужно)

- Bucket-level propagation для снижения miss rate на GetObject
- Stale-while-revalidate для latency SLO

### Phase 4 (при нагрузке)

- L1 in-process cache для burst (PutObject pipeline)
- Tagged invalidation вместо SCAN+DEL



---

## Заметки о безопасности

- **ALLOW с длинным TTL** безопасен только при надёжной Kafka-инвалидации. Нужен мониторинг consumer lag.
- **Не кешировать** `admin` actions с длинным TTL если нет гарантии инвалидации — privilege escalation window.
- **DENY → ALLOW** переход должен быть видим быстро (поэтому DENY TTL короткий).
- **ALLOW → DENY** (отзыв) должен применяться немедленно через Kafka — TTL здесь secondary защита.
