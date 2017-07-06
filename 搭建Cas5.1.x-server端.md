## 环境要求
* jdk 1.8
* tomcat8

## 1. 下载 cas-gradle-overlay-template
* [下载地址](https://github.com/apereo/cas-gradle-overlay-template.git)

## 2. 下载并安装gradle
* [下载地址](https://gradle.org/releases)

## 3. 编译与部署Cas server
* 修改 cas-gradle-overlay-template-master/cas/build.gradle 文件中的dependencies
```
dependencies {
    compile "org.apereo.cas:cas-server-webapp:${project.'cas.version'}@war"
    compile "org.apereo.cas:cas-server-support-json-service-registry:${project.'cas.version'}"
    compile "org.apereo.cas:cas-server-support-jdbc-drivers:${project.'cas.version'}"
    compile "org.apereo.cas:cas-server-support-jdbc:${project.'cas.version'}"
    compile "mysql:mysql-connector-java:6.0.6"
}
```
* 解压后，进入 cas-gradle-overlay-template-master 目录
* `$ gradle build` **_输入命令，编译源码为war, 在cas-gradle-overlay-template-master/cas/build/libs/目录下_**
* 将war部署至tomcat/webapps目录下，并启动tomcat
* 浏览器输入`http://localhost:8080/cas/login`，即可访问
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
* 浏览器输入`https://localhost:8443/cas/login`，即可访问

## 4. application.porperties
```
##
# CAS Server Context Configuration
#
server.context-path=/cas
server.port=18443

server.ssl.key-store=/Users/mac373/dev/Cas/key/cas.keystore
server.ssl.key-store-password=888888
server.ssl.key-password=888888
server.max-http-header-size=2097152
server.max-http-post-size=2097152
server.use-forward-headers=true

# server.ssl.ciphers=
# server.ssl.client-auth=
# server.ssl.enabled=
# server.ssl.key-alias=
# server.ssl.key-store-provider=
# server.ssl.key-store-type=
# server.ssl.protocol=
# server.ssl.trust-store=
# server.ssl.trust-store-password=
# server.ssl.trust-store-provider=
# server.ssl.trust-store-type=
        
#server.tomcat.basedir=build/tomcat
#server.tomcat.accesslog.enabled=true
#server.tomcat.accesslog.pattern=%t %a "%r" %s (%D ms)
#server.tomcat.accesslog.suffix=.log
#server.tomcat.max-threads=5
#server.tomcat.port-header=X-Forwarded-Port
#server.tomcat.protocol-header=X-Forwarded-Proto
#server.tomcat.protocol-header-https-value=https
#server.tomcat.remote-ip-header=X-FORWARDED-FOR
#server.tomcat.uri-encoding=UTF-8
server.error.include-stacktrace=ALWAYS
        
spring.http.encoding.charset=UTF-8
spring.http.encoding.enabled=true
spring.http.encoding.force=true

##
# CAS Cloud Bus Configuration
#
spring.cloud.bus.enabled=false
# spring.cloud.bus.refresh.enabled=true
# spring.cloud.bus.env.enabled=true
# spring.cloud.bus.destination=CasCloudBus
# spring.cloud.bus.ack.enabled=true

endpoints.enabled=true
endpoints.sensitive=true
management.context-path=/status
endpoints.restart.enabled=false
endpoints.shutdown.enabled=false


##
# CAS Web Application Session Configuration
#
server.session.timeout=300
server.session.cookie.http-only=true
server.session.tracking-modes=COOKIE

##
# CAS Thymeleaf View Configuration
#
spring.thymeleaf.encoding=UTF-8
spring.thymeleaf.cache=false
spring.thymeleaf.mode=HTML
##
# CAS Log4j Configuration
#
# logging.config=file:/etc/cas/log4j2.xml
server.context-parameters.isLog4jAutoInitializationDisabled=true

##
# CAS AspectJ Configuration
#
spring.aop.auto=true
spring.aop.proxy-target-class=true

##
# CAS Authentication Credentials
# cas.authn.accept.users=casuser::Mellon
# == Basic database connection pool configuration ==
cas.authn.jdbc.query[0].sql=SELECT tc_password FROM sys.tb_user WHERE tc_code=?
cas.authn.jdbc.query[0].healthQuery=SELECT 1 FROM SYS.TB_USER
cas.authn.jdbc.query[0].isolateInternalQueries=false
#cas.authn.jdbc.query[0].url=jdbc:mysql://10.12.42.61:3306/sys
cas.authn.jdbc.query[0].url=jdbc:mysql://10.12.42.61:3306/sys?useUnicode=true&characterEncoding=utf8&allowMultiQueries=true&autoReconnect=true
cas.authn.jdbc.query[0].failFast=true
cas.authn.jdbc.query[0].isolationLevelName=ISOLATION_READ_COMMITTED
cas.authn.jdbc.query[0].dialect=org.hibernate.dialect.MySQLDialect
cas.authn.jdbc.query[0].leakThreshold=10
cas.authn.jdbc.query[0].propagationBehaviorName=PROPAGATION_REQUIRED
cas.authn.jdbc.query[0].batchSize=1
cas.authn.jdbc.query[0].user=sys
cas.authn.jdbc.query[0].ddlAuto=create-drop
cas.authn.jdbc.query[0].maxAgeDays=180
cas.authn.jdbc.query[0].password=sys
cas.authn.jdbc.query[0].autocommit=false
cas.authn.jdbc.query[0].driverClass=com.mysql.cj.jdbc.Driver
cas.authn.jdbc.query[0].idleTimeout=5000
# cas.authn.jdbc.query[0].credentialCriteria=

cas.authn.jdbc.query[0].passwordEncoder.type=DEFAULT
cas.authn.jdbc.query[0].passwordEncoder.characterEncoding=UTF-8
cas.authn.jdbc.query[0].passwordEncoder.encodingAlgorithm=MD5
#cas.authn.jdbc.query[0].passwordEncoder.secret=
cas.authn.jdbc.query[0].passwordEncoder.strength=32

## 
# log
logging.level.org.apereo=DEBUG

```
补充说明：CAS 5.0.X 登录密码经MD5加密后为小写字符串，登录验证时区分大小写，估初始化用户密码加密MD5时,必须转换为小写MD5字符串！

## 5. 异常说明
```
java.io.FileNotFoundException: cas.log (Permission denied) 
```
* 原因：log4j.xml配置的默认路径/etc/cas/logs，tomcat用户没有访问权限。
* 解决：修改log4j.xml配置中的<RollingFile>的fileName属性
```
        <RollingFile name="file" fileName="/Users/mac373/Dev/apache-tomcat-8.5.11-18080/logs/cas.log" append="true"
                     filePattern="cas-%d{yyyy-MM-dd-HH}-%i.log">
            <PatternLayout pattern="%d %p [%c] - &lt;%m&gt;%n"/>
            <Policies>
                <OnStartupTriggeringPolicy />
                <SizeBasedTriggeringPolicy size="10 MB"/>
                <TimeBasedTriggeringPolicy />
            </Policies>
        </RollingFile>
        <RollingFile name="auditlogfile" fileName="/Users/mac373/Dev/apache-tomcat-8.5.11-18080/logs/cas_audit.log" append="true"
                     filePattern="cas_audit-%d{yyyy-MM-dd-HH}-%i.log">
            <PatternLayout pattern="%d %p [%c] - %m%n"/>
            <Policies>
                <OnStartupTriggeringPolicy />
                <SizeBasedTriggeringPolicy size="10 MB"/>
                <TimeBasedTriggeringPolicy />
            </Policies>
        </RollingFile>

        <RollingFile name="perfFileAppender" fileName="/Users/mac373/Dev/apache-tomcat-8.5.11-18080/logs/perfStats.log" append="true"
                     filePattern="perfStats-%d{yyyy-MM-dd-HH}-%i.log">
            <PatternLayout pattern="%m%n"/>
            <Policies>
                <OnStartupTriggeringPolicy />
                <SizeBasedTriggeringPolicy size="10 MB"/>
                <TimeBasedTriggeringPolicy />
            </Policies>
        </RollingFile>
```