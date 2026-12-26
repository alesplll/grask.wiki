# Словарь терминов

- **Blob** — immutable bytes в Storage, адресуемые blob ID.
- **Object** — объект каталога с UUID поколения. Пара `(bucket, key)` задаёт путь. Повторное создание после окончательного удаления даёт новый UUID.
- **Version** — конкретное состояние object с непрозрачным external version ID и
  внутренним порядком.
- **Current version** — версия, на которую указывает каталог. Если это маркер удаления, обычный GET не возвращает байты.
- **Delete marker** — current marker без blob; скрывает object, но не удаляет
  historical versions.
- **Operation ID** — стабильный идентификатор одной повторяемой команды. Не равен
  ETag или request correlation ID.
- **Correlation ID** — идентификатор трассировки запроса между сервисами; сам по
  себе не дедуплицирует мутации.
- **ETag** — validator/идентификатор representation согласно выбранному S3 режиму;
  не универсальный MD5 и не operation ID.
- **Strong read-after-write visibility** — требование к видимости изменений после успешной записи. ListObjectsV2 показывает текущие ключи владельцу бакета.
- **Eventual consistency** — при доставке обновлений и отсутствии новых конфликтов
  replicas со временем сходятся; термин не задаёт конкретную задержку.
- **2PC** — протокол атомарного решения commit/abort участников. Сам по себе не
  определяет isolation или linearizability всей системы.
- **Transactional outbox** — business change и outbound event фиксируются одной
  DB transaction, затем event доставляет relay.
- **At-least-once delivery** — сообщение может прийти повторно, поэтому consumer
  должен быть идемпотентным.
- **Quorum intersection** — пересечение read/write sets при заданных условиях;
  формула без version/read protocol не является полной consistency guarantee.
- **Fencing token** — монотонный epoch, по которому исполнитель отвергает команды
  старого coordinator.
