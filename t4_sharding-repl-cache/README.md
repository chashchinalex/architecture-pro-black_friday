# MongoDB Sharding with replication — Task 3

## Запуск
```bash
docker compose up -d
```

## Инициализация **configSrv**
Подключитесь к контейнеру configSrv и инициализируйте одиночный реплика‑сет конфиг‑сервера:
```bash
docker exec -it configSrv mongosh --port 27017
```
В консоли `mongosh` выполните:
```javascript
rs.initiate({
  _id: "configSrv",
  configsvr: true,
  members: [{ _id: 0, host: "configSrv:27017" }]
})
rs.status()
```
Дождитесь, пока узел станет `PRIMARY`.

## Инициализация реплика‑сетов шардов

### Шард 1 — `shard1`
```bash
docker exec -it shard1-1 mongosh --port 27018
```
```javascript
rs.initiate({
  _id: "shard1rs",
  members: [
    { _id: 0, host: "shard1-1:27018" },
    { _id: 1, host: "shard1-2:27018" },
    { _id: 2, host: "shard1-3:27018" }
  ]
})
rs.status()
```

### Шард 2 — `shard2`
```bash
docker exec -it shard2-1 mongosh --port 27019
```
```javascript
rs.initiate({
  _id: "shard2rs",
  members: [
    { _id: 0, host: "shard2-1:27019" },
    { _id: 1, host: "shard2-2:27019" },
    { _id: 2, host: "shard2-3:27019" }
  ]
})
rs.status()
```

## Подключение шардов в `mongos`
После того как **configSrv**, `shard1` и `shard2` перешли в рабочий статус:
```bash
docker exec -it mongos_router mongosh --port 27020
```
```javascript
sh.addShard("shard1rs/shard1-1:27018,shard1-2:27018,shard1-3:27018")
sh.addShard("shard2rs/shard2-1:27019,shard2-2:27019,shard2-3:27019")
sh.status()
```

## Включение шардирования для базы/коллекции
Пример для базы `somedb` и коллекции `users`:
```javascript
sh.enableSharding("somedb")
sh.shardCollection("somedb.users", { _id: "hashed" })
```

## Проверка распределения данных
```javascript
use somedb
for (let i = 0; i < 10000; i++) db.users.insertOne({ name: "u" + i })
sh.status()
```

## Подключение приложения
Переменные окружения сервиса уже настроены:
```
MONGODB_URL=mongodb://mongos_router:27020
MONGODB_DATABASE_NAME=somedb
```
При необходимости пересоберите и перезапустите сервис:
```bash
docker compose build pymongo_api && docker compose up -d pymongo_api
```
