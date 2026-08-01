### <a name="_b7urdng99y53"></a>**Проектирование схем коллекций для шардирования данных**
### <a name="_3bfxc9a45514"></a>**Коллекция orders**
Хранит заказы клиентов.
```json
{
  "_id": {
    "$oid": "66a2b8e39f1c4e0017a5b3c1"
  },
  "user_id": {
    "$oid": "6a6306de9ad300a0d239c865"
  },
  "created_at": {
    "$date": "2026-07-25T15:00:00Z"
  },
  "items": [
    {
      "name": "Apple MacBook Pro 16 (M5 Pro 18C CPU, 20C GPU, 2026) 48 ГБ, 1 ТБ SSD",
      "price": 360000
    }
  ],
  "status": "new",
  "amount": 360000,
  "location": "Nizhny Novgorod"
}
```
Описание полей:

| **Поле**   | **Тип данных** | **Описание**                        | **Ограничения** |
|------------|----------------|-------------------------------------|-----------------|
| _id        | ObjectId       | Уникальный идентификатор заказа     | Обязательное    |
| user_id    | ObjectId       | Идентификатор клиента               | ...             |
| created_at | Date           | Дата и время оформления заказа      | ...             |
| items      | Array          | Список заказанных товаров и их цену | ...             |
| status     | String         | Статус заказа                       | ...             |
| amount     | Integer        | Общую сумма заказа                  | ...             |
| location   | String         | Геозона заказа                      | ...             |
| ...        | ...            | ...                                 | ...             |

#### <a name="_3bfxc9a45514"></a>**Кандидаты для шард-ключей**
location, user_id
#### <a name="_3bfxc9a45514"></a>**Стратегия шардирования**
Геошардинг, хэшированное шардирование
#### <a name="_3bfxc9a45514"></a>**Обоснование**
Данные о заказах распределены по регионам. Распределять заказы по шардам по локации может оптимизировать запросы для обработки заказов/просмотра истории заказов группы пользователей одной локации.
Поиск истории заказов конкретного пользователя - указана как основная операция, поэтому считаем что данные по пользователю оптимальнее хранить на одном шарде.

### <a name="_3bfxc9a45514"></a>**Коллекция products**
Хранит сведения о товарах.
```json
{
  "_id": {
    "$oid": "66a2b8e39f1c4e0017a5b3c1"
  },
  "name": "Apple MacBook Pro 16 (M5 Pro 18C CPU, 20C GPU, 2026) 48 ГБ, 1 ТБ SSD",
  "category": "electronics",
  "price": 360000,
  "stock": [
    {
      "location": "Nizhny Novgorod",
      "qt": 10
    }
  ],
  "attributes": {
    "color": "Space Black",
    "size": ""
  }
}
```
Описание полей:

| **Поле**   | **Тип данных** | **Описание**                           | **Ограничения** |
|------------|----------------|----------------------------------------|-----------------|
| _id        | ObjectId       | Уникальный идентификатор записи        | Обязательное    |
| name       | String         | Наименование                           | ...             |
| category   | String         | Категория товара                       | ...             |
| price      | Integer        | Цена                                   | ...             |
| stock      | Array          | Остаток товара в каждой геозоне        | ...             |
| attributes | Object         | Дополнительные атрибуты (цвет, размер) | ...             |
| ...        | ...            | ...                                    | ...             |

#### <a name="_3bfxc9a45514"></a>**Кандидаты для шард-ключей**
category, price
#### <a name="_3bfxc9a45514"></a>**Стратегия шардирования**
Хэшированное шардирование (category), Диапазонное шардирование (price)
#### <a name="_3bfxc9a45514"></a>**Обоснование**
Среди основных операций указана - Поиск товаров по категориям и фильтрация по диапазону цен.
Для оптимизации запросов шардируем по категории, цене.

### <a name="_3bfxc9a45514"></a>**Коллекция carts**
Хранит данные о текущих корзинах (как гостевых, так и пользовательских).
```json
{
  "_id": {
    "$oid": "66a2b8e39f1c4e0017a5b3c1"
  },
  "user_id": "6a6306de9ad300a0d239c865",
  "session_id": "6a64e0f3081247415e0d5828",
  "items": [
    {
      "product_id": "6a64e13a85e7b1b0ec9d562a",
      "quantity": 5
    }
  ],
  "status": "active",
  "created_at": {
    "$date": "2026-07-25T15:00:00Z"
  },
  "updated_at": {
    "$date": "2026-07-25T15:00:00Z"
  },
  "expires_at": {
    "$date": "2026-07-25T15:00:00Z"
  }
}
```
Описание полей:

| **Поле**   | **Тип данных** | **Описание**                                                    | **Ограничения** |
|------------|----------------|-----------------------------------------------------------------|-----------------|
| _id        | ObjectId       | Уникальный идентификатор корзины                                | Обязательное    |
| user_id    | ObjectId       | Идентификатор пользователя (user_id)                            | ...             |
| session_id | ObjectId       | Идентификатор сессии (session_id) для гостей                    | ...             |
| items      | Array          | Массив документов { product_id, quantity }                      | ...             |
| status     | String         | Статус корзины (status): "active", "ordered", "abandoned"       | ...             |
| created_at | Date           | Дата и время создания                                           | ...             |
| updated_at | Date           | Дата и время последнего обновления                              | ...             |
| expires_at | Date           | Время удаления (TTL) — для автоматической очистки старых корзин | ...             |
| ...        | ...            | ...                                                             | ...             |

#### <a name="_3bfxc9a45514"></a>**Кандидаты для шард-ключей** 
user_id (session_id), status
#### <a name="_3bfxc9a45514"></a>**Стратегия шардирования**
Хэшированное шардирование
#### <a name="_3bfxc9a45514"></a>**Обоснование**

### <a name="_3bfxc9a45514"></a>**Задание 8. Выявление и устранение «горячих» шардов**
#### Метрики мониторинга для выявления горячих шардов
1. Балансировка чанков (Chunk Distribution)
```javascript
// Статистика по шардам
db.getSiblingDB("config").shards.find().forEach(function(shard) {
    print(shard._id + ": " + JSON.stringify(shard.host));
});
```
```javascript
// Распределение чанков по шардам
db.getSiblingDB("config").chunks.aggregate([
    { $group: { _id: "$shard", count: { $sum: 1 } } },
    { $sort: { count: -1 } }
]);
```
Если на одном шарде чанков > 20% от общего числа, то шард горячий.
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
2. Метрики операций в секунду (Opcounters)

| **Метрика**           | **Команда/Источник**             | **Что показывает** | 
|-----------------------|----------------------------------|--------------------|
| **queryPerSecond**    | `shardStatus.opcounters.query`   | Чтения на шарде    |
| **insertPerSecond**   | `shardStatus.opcounters.insert`  | Записи на шарде    |
| **updatePerSecond**   | `shardStatus.opcounters.update`  | Обновления         |
| **deletePerSecond**   | `shardStatus.opcounters.delete`  | Удаления           |
| **commandsPerSecond** | `shardStatus.opcounters.command` | Команды            |
| ...                   | ...                              | ...                |

```javascript
// Через mongos
db.adminCommand({ shardStatus: 1 })
```
График в Grafana: Временной ряд opcounters по каждому шарду. Если один шард имеет в 2+ раза больше ops/sec — он горячий.

3. Задержки (Latency) и время выполнения операций
```javascript
// Статистика по операциям на каждом шарде
db.adminCommand({ serverStatus: 1 }).opLatencies
```
Ключевые метрики:
reads.latency — средняя задержка чтения; 
writes.latency — средняя задержка записи; 
commands.latency — задержка команд.

Норма: < 5ms на reads, < 10ms на writes;<br>
Предупреждение: > 50ms;<br>
Критично: > 200ms и отличается от других шардов в 3+ раза.<br>

4. Размер данных (Data Size) на шарде
```javascript
// Сводка по кластеру
db.getSiblingDB("config").chunks.aggregate([
    { $group: {
            _id: "$shard",
            totalSize: { $sum: { $toLong: "$estimatedSize" } }
        }}
])

// Через mongos — детальная статистика
db.adminCommand({ listShards: 1 })
```
Метрики для каждого шарда:

dataSize — объём данных;<br>
storageSize — место на диске;<br>
indexSize — размер индексов;<br>
fileSize — файлы БД.<br>

Признак проблемы: один шард > 30% общего объёма данных.

6. Сканирование документов (Documents Scanned)
7. Сетевой трафик (Network)
```javascript
db.adminCommand({ serverStatus: 1 }).network
```

bytesIn — входящий трафик;<br>
bytesOut — исходящий трафик;<br>
numRequests — число запросов.<br>

Если у одного шарда bytesIn/bytesOut значительно больше других — он горячий.

9. Дашборд для Grafana (рекомендуемые панели)

| Панель | Метрика | Источник данных |
|--------|---------|-----------------|
| **Chunk distribution** | `count by shard` | MongoDB Exporter / config.chunks |
| **Opcounters per shard** | `rate(mongodb_op_counters_total[1m])` by shard | Prometheus + mongo_exporter |
| **Data size per shard** | `mongodb_dbstats_dataSize` | mongo_exporter |
| **Cache dirty %** | `mongodb_wiredtiger_cache_dirty_percent` | mongo_exporter |
| **Scanned docs ratio** | `rate(mongodb_metrics_document_total[1m])` | mongo_exporter |
| **Latency (avg)** | `mongodb_op_latencies_reads_latency` / `writes_latency` | mongo_exporter |
| **Network I/O** | `rate(mongodb_network_bytes_total[1m])` by shard | mongo_exporter |
| **Tickets** | `mongodb_wiredtiger_concurrent_transactions_available_*` | mongo_exporter |

#### Основные причины и их устранение
1. Плохой ключ шардирования (Shard Key)
   Самая частая причина. Ключ выбирает один и тот же шард для большинства данных или операций.
```javascript
// Показать ключ шардирования коллекции
db.collection.getShardDistribution()

// Chunks per shard
sh.status("myDatabase.myCollection")
```
Решение:

Выберите кардинальный ключ (множество уникальных значений)
Используйте составной ключ, например: { userId: 1, timestamp: 1 }
Избегайте монотонно возрастающих ключей (ObjectId, timestamp) — они пишут в один шард
Рассмотрите hashed shard key для равномерного распределения:
```javascript
sh.shardCollection("db.collection", { userId: "hashed" })
```
Важно: Изменить ключ шардирования можно только до записи данных. Для существующих коллекций — миграция на новую коллекцию или решардинг (MongoDB 5.0+).

2. Дисбаланс чанков (Jumbo Chunks / Uneven Distribution)
Некоторые шарды содержат больше чанков или чанки разного размера.
```javascript
// Текущее распределение
db.getSiblingDB("config").chunks.aggregate([
    { $match: { ns: "myDatabase.myCollection" } },
    { $group: { _id: "$shard", count: { $sum: 1 }, totalSize: { $sum: "$estimatedSizeBytes" } } }
])

// Jumbo chunks
db.getSiblingDB("config").chunks.find({ jumbo: true }).count()
```
Решение:
```javascript
// Запустить баллансировщик вручную
sh.startBalancer()
sh.enableBalancing("myDatabase.myCollection")

// Разделить jumbo chunk — временно повысить max chunk size
// Или вручную разбить:
sh.splitAt("myDatabase.myCollection", { shardKey: value })
sh.moveChunk("myDatabase.myCollection", { shardKey: value }, "targetShard")
```
3. Горячая партиция (Hot Partition)

Все запросы идут по одному значению ключа (например, по одному пользователю).

Признаки: один шард перегружен, остальные — нет.

Решение:

- Добавьте суффикс к ключу — разбейте данные одной записи на поддокументы (bucketing pattern)
- Для time-series используйте комбинацию { time: -1, hash: 1 }
- Используйте zone sharding — принудительно распределите данные по зонам:
```javascript
sh.addShardTag("shard01", "zoneA")
sh.updateZoneKeyRange("db.collection", { region: "east" }, { region: "east\uffff" }, "zoneA")
```

4. Перегруженный реплика-сет
Диагностика:
```javascript
// Время ответа шардов
db.adminCommand({ shardDistribution: "db.collection" })

// Проверить репликацию внутри шарда
rs.printSecondaryReplicationInfo()
```
Решение:

Добавьте ресурсы на шард (CPU, RAM, IOPS)
Добавьте дополнительные реплики
Перенесите чанки на менее нагруженные шарды

### <a name="_3bfxc9a45514"></a>**Задание 9. Настройка чтения с реплик и консистентность**
#### Заказы (orders)

| **Операция**                                   | **Реплика** | **Задержка** | **Обоснование**                                                            |
|------------------------------------------------|-------------|--------------|----------------------------------------------------------------------------|
| Отображение данных заказа после создания       | Primary     | 0s           | Пользователь формирует заказ, важно отображать текущие данные без задержки |
| Поиск истории заказов конкретного пользователя | Secondary   | 2s           | Для просмотра уже сформированных заказов задержка допустима                |
| Отображение данных заказа                      | Secondary   | 2s           | Для просмотра уже сформированных заказов задержка допустима                |
| ...                                            | ...         | ...          | ...                                                                        |

#### Cведения о товарах (products)

| **Операция**                                              | **Реплика** | **Задержка** | **Обоснование**                                                                                     |
|-----------------------------------------------------------|-------------|--------------|-----------------------------------------------------------------------------------------------------|
| Остатки товаров                                           | Primary     | 0s           | При добавлении товара в корзину (и формировании заказа)<br>необходимо отображать актуальные остатки |
| Поиск товаров по категориям и фильтрация по диапазону цен | Secondary   | 2s           | Данные меняются не часто, задержка допустима                                                        |
| Описание товара на странице продукта                      | Secondary   | 2s           | Данные меняются не часто, задержка допустима                                                        |
| ...                                                       | ...         | ...          | ...                                                                                                 |

#### Корзина (carts)
Корзина меняется часто и важно чтобы пользователь видел актуальные данные на этапе формирования заказа. 
Все операции с корзиной должны выполняться с primary, без задержек.

### <a name="_3bfxc9a45514"></a>**Задание 10. Миграция на Cassandra: модель данных, стратегии репликации и шардирования**
Для объектов хранящих остатки важно чтобы операции выполнялись в транзакции

| **Данные**              | **Важность целостности* | **Важность скорости** | **Подходит cassandra**                              |
|-------------------------|-------------------------|-----------------------|-----------------------------------------------------|
| заказы                  | высокая                 | высокая               | Нет (целостность, ACID транзакции)                  |
| товары                  | высокая                 | высокая               | Нет (консистентность критична,  ACID транзакции)    |
| корзины                 | средняя                 | высокая               | Да (временные данные, чтение по session_id/user_id) |
| история заказов         | высокая                 | средняя               | Да                                                  |
| пользовательские сессии | низкая                  | высокая               | Да                                                  |
| ...                     | ...                     | ...                   | ...                                                 |

#### Стратегии обеспечения целостности данных

| **Данные**               | **Стратегия**       | **Обоснование**       | 
|--------------------------|---------------------|-----------------------|
| пользовательские сессии	 | Hinted Handoff      | временные данные      | 
| история заказов          | Anti-Entropy Repair | данные читаются редко |
| корзины                  | Read Repair         | консистентность       |
| ...                      | ...                 | ...                   | 

#### Модель данных в Cassandra
Корзины
```
CREATE TABLE carts (
    id UUID, -- идентификатор корзины
    user_id UUID,
    session_id UUID,
    status TEXT,  
    items list<frozen<item>>,  -- item содержит идентификатор товара и его количество
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    PRIMARY KEY ((id, user_id, session_id))
) WITH default_time_to_live = 2592000;  -- 30 дней TTL
```
Partition key: (user_id, session_id)

Пользовательские сессии
```
CREATE TABLE user_sessions (
    session_id UUID,
    user_id UUID,
    created_at TIMESTAMP,
    last_activity TIMESTAMP,
    user_agent TEXT,
    ip_address INET,
    PRIMARY KEY (session_id)
) WITH default_time_to_live = 86400;  -- 24 часа TTL
```
Partition key: session_id