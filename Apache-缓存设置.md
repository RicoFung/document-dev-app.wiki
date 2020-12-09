# 方式一：改mod_headers
## 1. 编辑配置文件：/usr/local/apache/conf/httpd.conf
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

## 2. 新建额外配置文件：/usr/local/apache/conf/extra/httpd-cache.conf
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

## 3. 重启Apache
```
[root@localhost ~]# service httpd restart
```

## 4. 刷新页面，通过【F12】查看任一请求的Response Headers来验证配置是否生效：
```
Cache-Control: max-age=0, no-cache, no-store, must-revalidate
Date: Thu, 22 Oct 2020 06:52:05 GMT
Expires: 0
Pragma: no-cache
```

# 方式二：改mod_expires
## 1. 编辑配置文件：/usr/local/apache/conf/httpd.conf
#### 打开注释 expires_module modules/mod_expires.so
```
LoadModule expires_module modules/mod_expires.so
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
### 修改httpd.conf中的[IfModule mod_expires.c]
```
<IfModule mod_expires.c>
# enable expirations
ExpiresActive On
#ExpiresDefault A2592000
# expire images after a month in the client's cache
#ExpiresByType image/gif A2592000
#ExpiresByType image/jpg A2592000
#ExpiresByType image/jpeg A2592000
#ExpiresByType image/png A2592000
# css/js
#ExpiresByType text/css "access plus 4 weeks"
#ExpiresByType text/javascript "access plus 4 weeks"
# html
#ExpiresByType text/html "access plus 2 days"
#ExpiresByType text/html A60
</IfModule>
```

## 2. 新建额外配置文件：/usr/local/apache/conf/extra/httpd-cache.conf
#### 建议在此路径下新建：/usr/local/apache/conf/extra/
```
RewriteEngine On

<IfModule mod_expires.c>
 ExpiresActive On
 ExpiresDefault "access plus 10 days"
 ExpiresByType text/html "access plus 3 days"
</IfModule>
```
#### 引入至配置文件中：/usr/local/apache/conf/httpd.conf，添加如下行：
```
# Cache expires settings
Include conf/extra/httpd-cache.conf
```

## 3. 重启Apache
```
[root@localhost ~]# service httpd restart
```

## 4. 刷新页面，通过【F12】查看任一请求的Response Headers来验证配置是否生效：
```
Date: Wed, 09 Dec 2020 09:16:35 GMT
Expires: Sat, 12 Dec 2020 09:16:35 GMT
```