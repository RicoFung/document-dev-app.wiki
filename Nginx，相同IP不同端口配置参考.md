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
        server  localhost:8080 weight=1;
    }
    upstream sys_server {
        server  localhost:8081 weight=1;
    }
    upstream origami_server {
        server  localhost:8082 weight=1;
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
        server_name  119.23.57.155;

        charset utf-8;

        #access_log  logs/host.access.log  main;

        # portal项目配置
        location /portal {
            root   /webapps/portal;
            proxy_pass http://api_server;
	        proxy_set_header   Host             $host; 
	        proxy_set_header   X-Real-IP        $remote_addr; 
	        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
        }
        # sso项目配置
        location /sso {
            root   /webapps/sso;
            proxy_pass http://api_server;
	        proxy_set_header   Host             $host; 
	        proxy_set_header   X-Real-IP        $remote_addr; 
	        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
        }
    	# static静态资源
        location /static/ {
            alias /tmp/static/;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
    }

    server {
        listen       81;
        server_name  119.23.57.155;

        charset utf-8;

        #access_log  logs/host.access.log  main;

        # sys项目配置
        location /sys {
            root   /webapps/sys;
            proxy_pass http://sys_server;
	        proxy_set_header   Host             $host:$server_port; 
	        proxy_set_header   X-Real-IP        $remote_addr; 
	        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
        }
    	# static静态资源
        location /static/ {
            alias /tmp/static/;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
    }

    server {
        listen       82;
        server_name  119.23.57.155;

        charset utf-8;

        #access_log  logs/host.access.log  main;

        # origami项目配置
        location /origami {
            root   /webapps/origami;
            proxy_pass http://origami_server;
	        proxy_set_header   Host             $host:$server_port; 
	        proxy_set_header   X-Real-IP        $remote_addr; 
	        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
        }
    	# static静态资源
        location /static/ {
            alias /tmp/static/;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
    }

}
```