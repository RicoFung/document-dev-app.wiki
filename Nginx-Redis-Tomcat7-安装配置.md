Welcome to the nginx-redis-tomcat7 wiki

# 主要步骤
1. 安装nginx
2. 安装redis
3. 配置tomcat7
4. 配置nginx
5. nginx status详解

# 分步说明
## 1. 安装nginx
* [下载nginx](http://nginx.org/en/download.html)
* [下载pcre](http://pcre.org/)
* [下载zlib](http://www.zlib.net/)
* [下载openssl](https://www.openssl.org/source/)
* `# tar -zxvf nginx-1.xx.xx.tar.gz -C /home/nginx/`     **_解压nginx 至 /home/nginx/ 目录下_**
* `# tar -zxvf pcre-8.xx.xx.tar.gz -C /home/nginx/`      **_解压pcre 至 /home/nginx/ 目录下_**
* `# tar -zxvf zlib-1.xx.xx.tar.gz -C /home/nginx/`      **_解压zlib 至 /home/nginx/ 目录下_**
* `# tar -zxvf openssl-1.xx.xx.tar.gz -C /home/nginx/`   **_解压openssl 至 /home/nginx/ 目录下_**
* `# cd nginx-1.xx.xx` _进入安装目录_
* `# ./configure --prefix=/usr/local/nginx --with-http_stub_status_module --with-http_ssl_module --with-http_sub_module --with-zlib=../zlib-1.2.11 --with-pcre=../pcre-8.40 --with-openssl=../openssl-1.1.0e`      
或
* `# ./configure --prefix=/usr/local/nginx --with-http_stub_status_module --with-http_sub_module --with-zlib=../zlib-1.2.13 --with-pcre=../pcre2-10.42`
**_指定安装到/usr/local/nginx目录下，可用./configure –help查看需要哪些编译参数_**
* `# make`
* `# make install`
* `# ll /usr/local/nginx/`                **_查看是否安装成功_**
* `# /usr/local/nginx/sbin/nginx –t`      **_测试Nginx配置文件是否正确_**
* `# /usr/local/nginx/sbin/nginx`         **_启动Nginx_**
* `# /usr/local/nginx/sbin/nginx -s stop` **_停止Nginx_**

## 2. 安装redis
* [下载redis](http://www.redis.cn/)
* `# tar -zxvf redis-x.x.x.tar.gz -C /home/nginx` **_解压redis 至 /home/nginx/ 目录下_**
* `# cd /home/nginx/redis-x.x.xx`                 **_进入安装目录_**
* `# make`
* `# cd /home/nginx/redis-x.x.xx/src/`            **_解压redis 至 /home/nginx/ 目录下_**
* `# ./redis-server`                              **_启动redis_**
* **打开新的shell窗口**
* `# ./redis-cli`                                 **_查看 redis 是否启动？_**
* `127.0.0.1:6379> ping`
* `PONG`                                          **_说明 redis 启动成功_**

## 3. 配置tomcat7
* 修改各个tomcat端口，不再详述
* 复制所需jar包至tomcat/lib/目录下
```
javolution-5.5.1.jar

jedis-2.9.0.jar

memcached-session-manager-2.1.1.jar

memcached-session-manager-tc7-2.1.1.jar

msm-javolution-serializer-2.1.1.jar
```
* 包下载可参考[基于tomcat集群非粘性session实现方案.txt](https://svn.code.sf.net/p/dswork/code/Lib/tomcat_session/%E5%9F%BA%E4%BA%8Etomcat%E9%9B%86%E7%BE%A4%E9%9D%9E%E7%B2%98%E6%80%A7session%E5%AE%9E%E7%8E%B0%E6%96%B9%E6%A1%88.txt)
* 打开 tomcat/conf/context.xml 并添加如下配置

```
<Manager className="de.javakaffee.web.msm.MemcachedBackupSessionManager"
         memcachedNodes="redis://127.0.0.1:6379"
         sticky="false"
         lockingMode="auto"
         sessionBackupAsync="false"
         sessionBackupTimeout="100"
         requestUriIgnorePattern=".*\.(png|gif|jpg|css|js|ico|eot|svg|ttf|woff)$"
         transcoderFactoryClass="de.javakaffee.web.msm.serializer.javolution.JavolutionTranscoderFactory"/>
```

## 4. 配置nginx.conf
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
    upstream tomcat_server {
        server localhost:9090 weight=1;
        server localhost:9191 weight=1;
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
        server_name  localhost;

        #charset koi8-r;

        #access_log  logs/host.access.log  main;

        # web项目配置
        location / {
            root   /webapps/paper;
            index  index.html index.htm index.jsp;
            proxy_pass http://tomcat_server;
        }

        # 页面状态监控，通过http://ip/nginx_status访问
        location /nginx_status {
            stub_status on;
            access_log off;
        }
        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }

        # proxy the PHP scripts to Apache listening on 127.0.0.1:80
        #
        #location ~ \.php$ {
        #    proxy_pass   http://127.0.0.1;
        #}

        # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
        #
        #location ~ \.php$ {
        #    root           html;
        #    fastcgi_pass   127.0.0.1:9000;
        #    fastcgi_index  index.php;
        #    fastcgi_param  SCRIPT_FILENAME  /scripts$fastcgi_script_name;
        #    include        fastcgi_params;
        #}

        # deny access to .htaccess files, if Apache's document root
        # concurs with nginx's one
        #
        #location ~ /\.ht {
        #    deny  all;
        #}
    }


    # another virtual host using mix of IP-, name-, and port-based configuration
    #
    #server {
    #    listen       8000;
    #    listen       somename:8080;
    #    server_name  somename  alias  another.alias;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}


    # HTTPS server
    #
    #server {
    #    listen       443 ssl;
    #    server_name  localhost;

    #    ssl_certificate      cert.pem;
    #    ssl_certificate_key  cert.key;

    #    ssl_session_cache    shared:SSL:1m;
    #    ssl_session_timeout  5m;

    #    ssl_ciphers  HIGH:!aNULL:!MD5;
    #    ssl_prefer_server_ciphers  on;

    #    location / {
    #        root   html;
    #        index  index.html index.htm;
    #    }
    #}

}

```

## 5. nginx status详解
```
# curl http://127.0.0.1/nginx_status
Active connections: 11921 
server accepts handled requests
 11989 11989 11991 
Reading: 0 Writing: 7 Waiting: 42
```
```
active connections – 活跃的连接数量
server accepts handled requests — 总共处理了11989个连接 , 成功创建11989次握手, 总共处理了11991个请求
reading — 读取客户端的连接数.
writing — 响应数据到客户端的数量
waiting — 开启 keep-alive 的情况下,这个值等于 active – (reading+writing), 意思就是 Nginx 已经处理完正在等候下一次请求指令的驻留连接.
```