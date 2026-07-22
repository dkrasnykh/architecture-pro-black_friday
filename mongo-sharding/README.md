# pymongo-api

## Как запустить

Переходим в директорию проекта /mongo-sharding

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
Инициализируем шарды
```shell
docker exec -it shard1 mongosh --port 27018
```
```shell
> rs.initiate(
    {
      _id : "shard1",
      members: [
        { _id : 0, host : "shard1:27018" }
      ]
    }
);
```
```shell
> exit();
```
```shell
docker exec -it shard2 mongosh --port 27019
```
```shell
> rs.initiate(
    {
      _id : "shard2",
      members: [
        { _id : 1, host : "shard2:27019" }
      ]
    }
  );
```
```shell
> exit();
```
Инцициализируем роутер и наполняем его тестовыми данными:
```shell
docker exec -it mongos_router mongosh --port 27020
```
```shell
> sh.addShard( "shard1/shard1:27018");
> sh.addShard( "shard2/shard2:27019");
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