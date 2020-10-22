### 1. 编辑配置文件：/usr/local/apache/conf/httpd.conf
#### 打开注释headers_module modules/mod_headers.so
```
LoadModule headers_module modules/mod_headers.so
```
#### 修改AllowOverride值为All
```
<Directory "/home/data/www">
    ...
    #
    # AllowOverride controls what directives may be placed in .htaccess files.
    # It can be "All", "None", or any combination of the keywords:
    #   AllowOverride FileInfo AuthConfig Limit
    #
    AllowOverride All
   ...
</Directory>

```

### 2. 新建额外配置文件：/usr/local/apache/conf/extra/httpd-cache.conf
#### 建议在此路径下新建：/usr/local/apache/conf/extra/
```
RewriteEngine On

<IfModule mod_headers.c>

    <FilesMatch "\.(html|js|php)$">
        Header set Cache-Control "max-age=0, no-cache, no-store, must-revalidate"
        Header set Pragma "no-cache"
        Header set Expires 0
    </FilesMatch>

    <FilesMatch "\.(ico|pdf|jpg|png|gif|css)$">
        Header set Cache-Control "max-age=172800, public, must-revalidate"
    </FilesMatch>

</IfModule>
```
#### 引入至配置文件中：/usr/local/apache/conf/httpd.conf，添加如下行：
```
# Cache expires settings
Include conf/extra/httpd-cache.conf
```

### 3. 重启Apache
```
[root@localhost ~]# service httpd restart
```

### 4. 刷新页面，通过【F12】查看任一请求的Response Headers来验证配置是否生效：
```
Cache-Control: max-age=0, no-cache, no-store, must-revalidate
Date: Thu, 22 Oct 2020 06:52:05 GMT
Expires: 0
Pragma: no-cache
```