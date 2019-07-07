### docker-compose.yml
```
version: '3'

services:

 redis-6380:
  container_name: redis-6380
  image: publicisworldwide/redis-cluster
  restart: always
  volumes:
   - /usr/local/servers/docker/redis/mode/cluster/6380/data:/data
  environment:
   - REDIS_PORT=6380
  ports:
    - '6380:6380'
    - '16380:16380'
  networks:
      cluster-net:
        ipv4_address: 172.16.238.10

 redis-6381:
  container_name: redis-6381
  image: publicisworldwide/redis-cluster
  restart: always
  volumes:
   - /usr/local/servers/docker/redis/mode/cluster/6381/data:/data
  environment:
   - REDIS_PORT=6381
  ports:
    - '6381:6381'
    - '16381:16381'
  networks:
      cluster-net:
        ipv4_address: 172.16.238.11

 redis-6382:
  container_name: redis-6382
  image: publicisworldwide/redis-cluster
  restart: always
  volumes:
   - /usr/local/servers/docker/redis/mode/cluster/6382/data:/data
  environment:
   - REDIS_PORT=6382
  ports:
    - '6382:6382'
    - '16382:16382'
  networks:
      cluster-net:
        ipv4_address: 172.16.238.12

 redis-6383:
  container_name: redis-6383
  image: publicisworldwide/redis-cluster
  restart: always
  volumes:
   - /usr/local/servers/docker/redis/mode/cluster/6383/data:/data
  environment:
   - REDIS_PORT=6383
  ports:
    - '6383:6383'
    - '16383:16383'
  networks:
      cluster-net:
        ipv4_address: 172.16.238.13

 redis-6384:
  container_name: redis-6384
  image: publicisworldwide/redis-cluster
  restart: always
  volumes:
   - /usr/local/servers/docker/redis/mode/cluster/6384/data:/data
  environment:
   - REDIS_PORT=6384
  ports:
    - '6384:6384'
    - '16384:16384'
  networks:
      cluster-net:
        ipv4_address: 172.16.238.14
    
 redis-6385:
  container_name: redis-6385
  image: publicisworldwide/redis-cluster
  restart: always
  volumes:
   - /usr/local/servers/docker/redis/mode/cluster/6385/data:/data
  environment:
   - REDIS_PORT=6385
  ports:
    - '6385:6385'
    - '16385:16385'
  networks:
      cluster-net:
        ipv4_address: 172.16.238.15

networks:
  # 创建集群网络，在容器之间通信
  cluster-net:
    ipam:
      config:
        - subnet: 172.16.238.0/24
```

### 使用 redis-trib.rb create 创建集群（必须公网ip）
```
docker run --rm -it --net host inem0o/redis-trib create --replicas 1 120.79.57.16:6380 120.79.57.16:6381 120.79.57.16:6382 120.79.57.16:6383 120.79.57.16:6384 120.79.57.16:6385
```

### 用 redis-trib.rb check 检查集群运行状态
```
docker run --rm -it --net host inem0o/redis-trib check 120.79.57.16:6380
```

### 集群方式访问
```
docker exec -it redis-6380 redis-cli -h 127.0.0.1 -c -p 6380
```

### 异常
```
Waiting for the cluster to join...
```
### 处理
```
docker exec -it redis-6385 redis-cli -h 127.0.0.1 -p 6385

flushall 

cluster reset  
```