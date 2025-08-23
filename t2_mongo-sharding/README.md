# MongoDB Sharding — Task 2

## Запуск окружения
docker compose up -d

### Шаг 1. Конфигурационный сервер (ReplicaSet)
docker compose exec -T configSrv mongosh --quiet <<EOF
rs.initiate({
  _id: "configSrv",
  configsvr: true,
  members: [{ _id: 0, host: "configSrv:27017" }]
})
EOF

### Шаг 2. Настройка shard1-1-data
docker compose exec -T shard1-1-data mongosh --port 27018 --quiet <<EOF
rs.initiate({
  _id: "shard1-1-data",
  members: [{ _id: 0, host: "shard1-1-data:27018" }]
})
EOF

### Шаг 3. Настройка shard2-1-data
docker compose exec -T shard2-1-data mongosh --port 27019 --quiet <<EOF
rs.initiate({
  _id: "shard2-1-data",
  members: [{ _id: 0, host: "shard2-1-data:27019" }]
})
EOF

### Шаг 4. Добавляем шарды к роутеру
docker compose exec -T mongos_router mongosh --port 27020 --quiet <<EOF
sh.addShard("shard1-1-data/shard1-1-data:27018");
sh.addShard("shard2-1-data/shard2-1-data:27019");
EOF

### Шаг 5. Включаем шардирование базы и коллекции
docker compose exec -T mongos_router mongosh --port 27020 --quiet <<EOF
sh.enableSharding("somedb");
sh.shardCollection("somedb.helloDoc", { name: "hashed" });
EOF

### Шаг 6. Генерация тестовых данных (1000 документов)
docker compose exec -T mongos_router mongosh --port 27020 --quiet <<'EOF'
use somedb;
for (let i = 0; i < 1000; i++) {
  db.helloDoc.insertOne({ age: i, name: "user" + i });
}
print("Inserted:", db.helloDoc.countDocuments());
EOF

## Проверка результата

### На shard1-1-data
docker compose exec -T shard1-1-data mongosh --port 27018 --quiet <<EOF
use somedb;
db.helloDoc.countDocuments();
EOF

### На shard2-1-data
docker compose exec -T shard2-1-data mongosh --port 27019 --quiet <<EOF
use somedb;
db.helloDoc.countDocuments();
EOF

### Через mongos_router
docker compose exec -T mongos_router mongosh --port 27020 --quiet <<EOF
use somedb;
db.helloDoc.countDocuments();
EOF
