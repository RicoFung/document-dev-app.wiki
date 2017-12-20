# 1. docker-compose.yml [version:3.3]
```
version: "3.3"

services:

  datasynclog8031:
    image: datasynclog:1.0
    container_name: datasynclog8031
    ports:
      - "8031:8080"
    volumes:
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/logs_8031:/usr/local/tomcat/logs 
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/webapps:/usr/local/tomcat/webapps
    #network_mode: "my_bridge1"
    networks:
      dev_net:
        ipv4_address: 10.0.201.2

  datasynclog8032:
    image: datasynclog:1.0
    container_name: datasynclog8032
    ports:
      - "8032:8080"
    volumes:
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/logs_8032:/usr/local/tomcat/logs 
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/webapps:/usr/local/tomcat/webapps
    #network_mode: "my_bridge1"
    networks:
      dev_net:
        ipv4_address: 10.0.201.3

networks:
  dev_net:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 10.0.201.0/24
```
# 2. docker-compose.yml [version:2]
```
version: "2"

services:

  datasynclog8031:
    image: datasynclog:1.0
    container_name: datasynclog8031
    ports:
      - "8031:8080"
    volumes:
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/logs_8031:/usr/local/tomcat/logs 
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/webapps:/usr/local/tomcat/webapps
    #network_mode: "my_bridge1"
    networks:
      dev_net:
        ipv4_address: 192.168.0.31

  datasynclog8032:
    image: datasynclog:1.0
    container_name: datasynclog8032
    ports:
      - "8032:8080"
    volumes:
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/logs_8032:/usr/local/tomcat/logs 
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/webapps:/usr/local/tomcat/webapps
    #network_mode: "my_bridge1"
    networks:
      dev_net:
        ipv4_address: 192.168.0.32

networks:
  dev_net:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 192.168.0.0/24
          gateway: 192.168.0.1
```
# 4. docker-compose.yml [version:2] (+nginx)
```
version: "2"

services:

  dev-nginx:
    build: ./nginx
    image: dev-nginx:1.0
    container_name: dev-nginx
    depends_on:
      - datasynclog8031
      - datasynclog8032
    links:
      - datasynclog8031
      - datasynclog8032
    ports:
      - "80:80"
      - "81:81"
    volumes:
      - /Users/mac373/dev/docker/dockerfiles/test/nginx/logs:/var/log/nginx
    # command: ["nginx"]
    networks:
      dev-net:
        ipv4_address: 192.168.0.10

  datasynclog8031:
    build: ./datasynclog
    image: datasynclog:1.0
    container_name: datasynclog8031
    ports:
      - "8031:8080"
    volumes:
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/logs_8031:/usr/local/tomcat/logs 
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/webapps:/usr/local/tomcat/webapps
    command: ["catalina.sh", "run"]
    #network_mode: "my_bridge1"
    networks:
      dev-net:
        ipv4_address: 192.168.0.31

  datasynclog8032:
    image: datasynclog:1.0
    container_name: datasynclog8032
    depends_on:
      - datasynclog8031
    ports:
      - "8032:8080"
    volumes:
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/logs_8032:/usr/local/tomcat/logs 
      - /Users/mac373/dev/docker/dockerfiles/test/datasynclog/webapps:/usr/local/tomcat/webapps
    command: ["catalina.sh", "run"]
    #network_mode: "my_bridge1"
    networks:
      dev-net:
        ipv4_address: 192.168.0.32

networks:
  dev-net:
    driver: bridge
    ipam:
      driver: default
      config:
        - subnet: 192.168.0.0/24
          gateway: 192.168.0.1
```

# 5. 自定义shell脚本 start.sh
```
docker-compose stop

docker-compose rm

docker rmi datasynclog:1.0

docker network rm datasynclog_dev_net

docker build -t datasynclog:1.0 .

docker-compose up -d
```