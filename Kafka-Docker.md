### docker-compose.yml
```
version: '3'
services:
  zookeeper:
    image: wurstmeister/zookeeper
    ports:
      - "2181:2181"
  kafka:
    image: wurstmeister/kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_ADVERTISED_HOST_NAME: "10.11.3.81"
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
    volumes:
      - /etc/localtime:/etc/localtime ## 挂载位置（kafka镜像和宿主机器之间时间保持一直）
      - /var/run/docker.sock:/var/run/docker.sock
```

+tomcat:
```
version: '3'
services:
  zookeeper:
    image: wurstmeister/zookeeper
    ports:
      - "2181:2181"
  kafka:
    image: wurstmeister/kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_ADVERTISED_HOST_NAME: "10.11.3.81"
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_NUM_PARTITIONS: 7
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
  es-epok3-sync-save-provider:
    image: tomcat:8.5-jre8
    container_name: es-epok3-sync-save-provider
    depends_on:
      - kafka
    ports:
      - "9090:8080"
    expose:
      - "22"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - ./apps/es-epok3-sync-save-provider/logs:/usr/local/tomcat/logs 
      - ./apps/es-epok3-sync-save-provider/webapps:/usr/local/tomcat/webapps
    command: ["catalina.sh", "run"]
  es-epok3-sync-save-consumer:
    image: tomcat:8.5-jre8
    container_name: es-epok3-sync-save-consumer
    depends_on:
      - es-epok3-sync-save-provider
    ports:
      - "9091:8080"
    expose:
      - "22"
    environment:
      - TZ=Asia/Shanghai
    volumes:
      - ./apps/es-epok3-sync-save-consumer/logs:/usr/local/tomcat/logs 
      - ./apps/es-epok3-sync-save-consumer/webapps:/usr/local/tomcat/webapps
    command: ["catalina.sh", "run"]
```