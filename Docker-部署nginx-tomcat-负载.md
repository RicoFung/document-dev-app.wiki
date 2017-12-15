# 1. nginx.conf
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
        server  10.0.200.31:8080 weight=1;
        server  10.0.200.32:8080 weight=1;
    }

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;

    server {
        listen       80;
        #server_name  localhost;

        charset utf-8;

       # access_log  /var/log/nginx/host.access.log  main;

        # web项目配置
        location / {
            proxy_pass http://datasynclog_server;
	        proxy_set_header   Host             $host; 
	        proxy_set_header   X-Real-IP        $remote_addr; 
	        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
    }

}
```
# 2. docker run cmd
```
docker run -d --name dev-nginx --network=my_bridge1 --ip 10.0.200.10 --link=datasynclog_8031:t01 --link=datasynclog_8032:t02 -p 80:80 -v /Users/mac373/dev/docker/dockerfiles/nginx/logs:/var/log/nginx dev-nginx:1.0
```