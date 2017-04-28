## 环境要求
* jdk 1.8
* tomcat8

## 1. 下载CAS源码
* [下载地址](https://github.com/apereo/cas/releases)

## 2. 下载并安装gradle
* [下载地址](https://gradle.org/releases)

## 3. 编译与部署Cas server
* 解压cas-5.x.x.zip后，进入webapp/cas-server-webapp 目录
* `$ gradle build` **_输入命令，编译源码为war, 在webapp/cas-server-webapp/build/libs/目录下_**
* 将war部署至tomcat/webapps目录下，并启动tomcat
* 浏览器输入`http://localhost:8080/cas-server-webapp-5.x.x/login`，即可访问
* Cas server默认的安全认证是基于https协议的，这就要求在应用程序和CAS Server端配置SSL，生成CA证书见[keytool 生成CA证书
](https://github.com/RexFun/Documents/wiki/keytool-%E7%94%9F%E6%88%90CA%E8%AF%81%E4%B9%A6)
```
<Connector port="8443" protocol="org.apache.coyote.http11.Http11NioProtocol"
               keystoreFile="/Users/mac373/dev/Cas/key/cas.keystore"
               keystorePass="888888"
               maxThreads="150" SSLEnabled="true" scheme="https" secure="true"
               clientAuth="false" sslProtocol="TLS" />
```
* 重启tomcat
* 浏览器输入`https://localhost:8443/cas-server-webapp-5.0.2/login`，即可访问