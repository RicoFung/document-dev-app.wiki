# 目录结构
```
|---- deploy/
     |---- docker-compose.yml
     |---- nginx/
          |---- Dockerfile
          |---- nginx.conf
          |---- logs/
     |---- datasynclog/
          |---- Dockerfile
          |---- conf/
          |---- lib/
          |---- logs_[port1]/
          |---- logs_[port2]/
          |---- logs_[...]/
          |---- webapps/
```
# 1. docker-compose.yml [version:2]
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
      - "80-82:80-82"
    expose:
      - "22"
    volumes:
      - ./nginx/logs:/var/log/nginx
      - ./nginx/nginx.conf:/etc/nginx/conf.d/nginx.conf
    command: ["nginx", "-g", "daemon off;"]
    networks:
      dev-net:
        ipv4_address: 192.168.0.10

  datasynclog8031:
    build: ./datasynclog
    image: datasynclog:1.0
    container_name: datasynclog8031
    ports:
      - "8031:8080"
    expose:
      - "22"
    volumes:
      - ./datasynclog/logs_8031:/usr/local/tomcat/logs 
      - ./datasynclog/webapps:/usr/local/tomcat/webapps
    command: ["catalina.sh", "run"]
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
    expose:
      - "22"
    volumes:
      - ./datasynclog/logs_8032:/usr/local/tomcat/logs 
      - ./datasynclog/webapps:/usr/local/tomcat/webapps
    command: ["catalina.sh", "run"]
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
# 2. nginx.conf
```
# 负载分流配置
upstream datasynclog_server {
    server  192.168.0.31:8080 weight=1;
    server  192.168.0.32:8080 weight=1;
}
# datasynclog
server {
    listen       82;
    server_name  localhost;

    charset utf-8;

    # web项目配置
    location / {
        proxy_pass http://datasynclog_server;
        proxy_set_header   Host             $host:$server_port; 
        proxy_set_header   X-Real-IP        $remote_addr; 
        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
    }

    # 页面状态监控，通过http://ip/nginx_status访问
    location /nginx_status {
        stub_status on;
        access_log off;
    }
}
```
# 3. Dockerfile-datasynclog
```
FROM tomcat:8.5-jre8
MAINTAINER "Rico Fung <ricofunghk@gmail.com>"

#安装相关工具
RUN apt-get update && apt-get install net-tools
RUN apt-get update && apt-get install vim -y

# 部署war
COPY webapps/ /usr/local/tomcat/webapps/

# 覆盖tomcat默认配置
COPY conf/context.xml /usr/local/tomcat/conf/
#COPY conf/server.xml /usr/local/tomcat/conf/
#COPY conf/tomcat-users.xml /usr/local/tomcat/conf/
#COPY conf/web.xml /usr/local/tomcat/conf/

# 整合redis所需jar
COPY lib/javolution-5.5.1.jar /usr/local/tomcat/lib/
COPY lib/jedis-2.9.0.jar /usr/local/tomcat/lib/
COPY lib/memcached-session-manager-2.1.1.jar /usr/local/tomcat/lib/
COPY lib/memcached-session-manager-tc8-2.1.1.jar /usr/local/tomcat/lib/
COPY lib/msm-javolution-serializer-2.1.1.jar /usr/local/tomcat/lib/

# 启动tomcat（采用compose.yml配置）
#CMD ["catalina.sh", "run"]

# 开放容器port（采用compose.yml配置）
#EXPOSE 38080 8080 22
```
# 4. Dockfile-nginx
```
FROM nginx:latest
MAINTAINER "Rico Fung <ricofunghk@gmail.com>"

#安装相关工具
RUN apt-get update && apt-get install net-tools && apt-get install vim -y

# 复制nginx.conf（采用compose.yml配置）
# 建议另建*.conf，并COPY至容器/etc/nginx/conf.d目录中，方便实时修改配置
# 通过命令 ‘docker-compose restart 容器名’ 重新加载配置
#COPY nginx.conf /etc/nginx/

# 启动nginx（采用compose.yml配置）
#CMD ["nginx", "-g", "daemon off;"]

# 开放容器port（采用compose.yml配置）
#EXPOSE 80 81 8080 8081 22
```