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
          |---- logs_[port]/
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
# 2. nginx.conf
```
user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log;
#error_log  /var/log/nginx/error.log  notice;
#error_log  /var/log/nginx/error.log  info;

pid        /var/run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    # 负载分流配置
    upstream datasynclog_server {
        server  192.168.0.31:8080 weight=1;
        server  192.168.0.32:8080 weight=1;
    }

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    server {
        listen       81;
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

    include /etc/nginx/conf.d/*.conf;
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

# 启动tomcat
#CMD ["catalina.sh", "run"]

# 开放容器port（在运行”docker run“时，加上“-p 宿主机port:容器port”映射宿主机端口）
EXPOSE 38080 8080 22
```
# 4. Dockfile-nginx
```
FROM nginx:latest
MAINTAINER "Rico Fung <ricofunghk@gmail.com>"

#安装相关工具
RUN apt-get update && apt-get install net-tools && apt-get install vim -y

# 复制nginx.conf
COPY nginx.conf /etc/nginx/

# 启动nginx
CMD ["nginx", "-g", "daemon off;"]

# 开放容器port（在运行”docker run“时，加上“-p 宿主机port:容器port”映射宿主机端口）
EXPOSE 80 81 8080 8081 22
```