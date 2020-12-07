# frp-服务端配置（Linux)

# frp-客户端配置（widnows)
## 1.编辑 frpc.ini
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
## 2.启动客户端
```
frpc.exe -c frpc.ini
```