# 一. frp-服务端配置（Linux)
## 1. 编辑frps.ini
```
[common]
bind_port = 7100 #提供给客户端匹配的端口
vhost_http_port = 8444 #对应客户端应用端口
```

## 2. 启动服务端
前台：
```
./frps -c frps.ini
```
或

后台：
```
nohup ./frps -c frps.ini >/dev/null 2>&1 &
```

## 3. Nginx配置
```
    server {
        listen       7000;
        server_name  oauth.ricofung.cn;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        location / {
            proxy_pass http://127.0.0.1:8444;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header   X-Real-IP        $remote_addr;
            proxy_buffering off;
            sendfile off;
            proxy_max_temp_file_size 0;
            client_max_body_size       10m;
            client_body_buffer_size    128k;
            proxy_connect_timeout      90;
            proxy_send_timeout         90;
            proxy_read_timeout         90;
            proxy_temp_file_write_size 64k;
            proxy_http_version 1.1;
            proxy_request_buffering off;
        }
    }
```

## 4. 测试Nginx配置
```
/usr/local/nginx/sbin/nginx -t
```

## 5. 重启Nginx
```
/usr/local/nginx/sbin/nginx -s reload
```

# 二. frp-客户端配置（widnows)
## 1. 编辑 frpc.ini
```
[common]
server_addr = 120.79.57.16 #远程服务器外网IP
server_port = 7100 #对应远程服务器端口[bind_port]

[web]
type = http
local_ip = 127.0.0.1
local_port = 8444 #本地应用端口
custom_domains = oauth.ricofung.cn #远程服务器域名

[ssh]
type = tcp
local_ip = 127.0.0.1
local_port = 22
remote_port = 6000
```
## 2. 启动客户端
```
frpc.exe -c frpc.ini
```

# 三. 外网访问
```
http://oauth.ricofung.cn:7000/
```