# pymongo-api

## Как запустить

Переходим в директорию проекта /mongo-sharding-repl

Запускаем mongodb и приложение

```shell
docker compose up -d
```
Подключаемся к серверу конфигурации и делаем инициализацию

```shell
docker exec -it configSrv mongosh --port 27017
```
```shell
> rs.initiate(
  {
    _id : "config_server",
       configsvr: true,
    members: [
      { _id : 0, host : "configSrv:27017" }
    ]
  }
);
```
```shell
> exit(); 
```
Создаём набор реплик для каждого шарда
```shell
docker exec -it shard11 mongosh --port 27018
```
```shell
> rs.initiate({_id: "shard1", members: [
{_id: 0, host: "shard11:27018"},
{_id: 1, host: "shard12:27021"},
{_id: 2, host: "shard13:27022"}
]}); 
```
```shell
> exit();
```
```shell
docker exec -it shard21 mongosh --port 27019
```
```shell
> rs.initiate({_id: "shard2", members: [
{_id: 0, host: "shard21:27019"},
{_id: 1, host: "shard22:27023"},
{_id: 2, host: "shard23:27024"}
]}); 
```
```shell
> exit();
```
Инцициализируем роутер и наполняем тестовыми данными:
```shell
docker exec -it mongos_router mongosh --port 27020
```
```shell
> sh.addShard( "shard1/shard11:27018,shard12:27021,shard13:27022");
> sh.addShard( "shard2/shard21:27019,shard22:27023,shard23:27024");
```
```shell
> sh.enableSharding("somedb");
> sh.shardCollection("somedb.helloDoc", { "name" : "hashed" } )
```
```shell
> use somedb
```
```shell
> for(var i = 0; i < 1000; i++) db.helloDoc.insert({age:i, name:"ly"+i})
```
```shell
> db.helloDoc.countDocuments() 
> exit(); 
```

## Как проверить

Откройте в браузере http://localhost:8080

## Доступные эндпоинты

Список доступных эндпоинтов, swagger http://localhost:8080/docs