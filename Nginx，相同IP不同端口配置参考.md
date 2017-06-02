```
#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       mime.types;
    default_type  application/octet-stream;

    # 负载分流配置
    upstream api_server {
        server localhost:8080 weight=1;
    }
    upstream sys_server {
        server localhost:8081 weight=1;
    }
    upstream origami_server {
        server localhost:8082 weight=1;
    }

    #log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
    #                  '$status $body_bytes_sent "$http_referer" '
    #                  '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;

    server {
        listen       80;
        server_name  localhost:8080;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        # portal项目配置
        location /portal {
            root   /webapps/portal;
            index  index.html index.htm index.jsp;
            proxy_pass http://api_server;
        }
        # sso项目配置
        location /sso {
            root   /webapps/sso;
            index  index.html index.htm index.jsp;
            proxy_pass http://api_server;
        }
        # static静态资源
        location /static {
            root /webapps/static;
            proxy_pass http://api_server;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
    }

    server {
        listen       81;
        server_name  localhost:8081;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        # web项目配置
        location /sys {
            root   /webapps/sys;
            index  index.html index.htm index.jsp;
            proxy_pass http://sys_server;
        }
        # static静态资源
        location /static {
            root /webapps/static;
            proxy_pass http://api_server;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
    }

    server {
        listen       82;
        server_name  localhost:8082;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        # web项目配置
        location /origami {
            root   /webapps/origami;
            index  index.html index.htm index.jsp;
            proxy_pass http://origami_server;
        }
        # static静态资源
        location /static {
            root /webapps/static;
            proxy_pass http://api_server;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
    }

}
```