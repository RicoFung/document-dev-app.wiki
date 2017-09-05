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
    compile "org.apereo.cas:cas-server-support-audit-jdbc:${project.'cas.version'}"
    compile "mysql:mysql-connector-java:6.0.6"
}
```
* 解压后，进入 cas-gradle-overlay-template-master/cas/ 目录
* `$ sudo gradle clean build` **_输入命令，编译源码为war, 在cas-gradle-overlay-template-master/cas/build/libs/目录下_**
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
# ======================================================
# ==         CAS Server Context Configuration         ==
# ======================================================
server.context-path=/cas
server.port=18443
        
server.ssl.key-store=/Users/mac373/dev/Cas/key/cas.keystore
server.ssl.key-store-password=888888
server.ssl.key-password=888888
# server.ssl.ciphers=
# server.ssl.client-auth=
server.ssl.enabled=true
server.ssl.key-alias=cas
# server.ssl.key-store-provider=
# server.ssl.key-store-type=
# server.ssl.protocol=
# server.ssl.trust-store=
# server.ssl.trust-store-password=
# server.ssl.trust-store-provider=
# server.ssl.trust-store-type=
server.max-http-header-size=2097152
server.use-forward-headers=true
server.connection-timeout=20000
server.error.include-stacktrace=ALWAYS
#server.tomcat.max-http-post-size=2097152
#server.tomcat.basedir=build/tomcat
#server.tomcat.accesslog.enabled=true
#server.tomcat.accesslog.pattern=%t %a "%r" %s (%D ms)
#server.tomcat.accesslog.suffix=.log
#server.tomcat.max-threads=10
#server.tomcat.port-header=X-Forwarded-Port
#server.tomcat.protocol-header=X-Forwarded-Proto
#server.tomcat.protocol-header-https-value=https
#server.tomcat.remote-ip-header=X-FORWARDED-FOR
#server.tomcat.uri-encoding=UTF-8
spring.http.encoding.charset=UTF-8
spring.http.encoding.enabled=true
spring.http.encoding.force=true

# ======================================================
# ==          CAS Cloud Bus Configuration             == 
# ======================================================
spring.cloud.bus.enabled=false
# spring.cloud.bus.refresh.enabled=true
# spring.cloud.bus.env.enabled=true
# spring.cloud.bus.destination=CasCloudBus
# spring.cloud.bus.ack.enabled=true
endpoints.enabled=false
endpoints.sensitive=true
endpoints.restart.enabled=false
endpoints.shutdown.enabled=false
management.security.enabled=true
management.security.roles=ACTUATOR,ADMIN
management.security.sessions=if_required
management.context-path=/status
management.add-application-context-header=false
security.basic.authorize-mode=role
security.basic.enabled=false
security.basic.path=/cas/status/**

# ======================================================
# ==     CAS Web Application Session Configuration    ==
# ======================================================
server.session.timeout=300
server.session.cookie.http-only=true
server.session.tracking-modes=COOKIE

# ======================================================
# ==         CAS Thymeleaf View Configuration         ==
# ======================================================
spring.thymeleaf.encoding=UTF-8
spring.thymeleaf.cache=true
spring.thymeleaf.mode=HTML

# ======================================================
# ==               CAS Log4j Configuration            ==
# ======================================================
# logging.config=file:/etc/cas/log4j2.xml
server.context-parameters.isLog4jAutoInitializationDisabled=true

# ======================================================
# ==            CAS AspectJ Configuration             ==
# ======================================================
spring.aop.auto=true
spring.aop.proxy-target-class=true

# ======================================================
# ==           CAS 登出后，跳转至指定页面               ==
# ======================================================
cas.logout.followServiceRedirects=true
# 重定向url参数
cas.logout.redirectParameter=service
# 登出是否需要确认
cas.logout.confirmLogout=true

# ======================================================
# ==           CAS Authentication Credentials         ==
# ======================================================
#当启用该配置时，为默认静态认证，登陆名为ideal密码为ideal
#cas.authn.accept.users=ideal::ideal

#注释掉上面一条配置，配置数据库认证方式，示例为query方式
#注意数据库字段与数据库名字默认时区分大小写的，CAS_USER不能查到该表
cas.authn.jdbc.query[0].sql=SELECT tc_password FROM sys.tb_user WHERE tc_code=?
cas.authn.jdbc.query[0].healthQuery=
cas.authn.jdbc.query[0].isolateInternalQueries=false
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
#cas.authn.jdbc.query[0].credentialCriteria=
#cas.authn.jdbc.query[0].name=
#cas.authn.jdbc.query[0].order=0
#cas.authn.jdbc.query[0].dataSourceName=
#cas.authn.jdbc.query[0].dataSourceProxy=false

#此处很关键，必须要配置查询字段的名字，否则认证失败，官方文档中未找到说明，跟踪源代码找到的。
cas.authn.jdbc.query[0].fieldPassword=tc_password

#cas.authn.jdbc.query[0].fieldExpired=
#cas.authn.jdbc.query[0].fieldDisabled=
#cas.authn.jdbc.query[0].principalAttributeList=sn,cn:commonName,givenName

#默认为NONE密码明文认证，可以自定义加密算法类(implements PasswordEncoder)
cas.authn.jdbc.query[0].passwordEncoder.type=DEFAULT
cas.authn.jdbc.query[0].passwordEncoder.characterEncoding=UTF-8
cas.authn.jdbc.query[0].passwordEncoder.encodingAlgorithm=MD5
cas.authn.jdbc.query[0].passwordEncoder.strength=32

#多属性返回
cas.authn.attributeRepository.jdbc[0].singleRow=true
cas.authn.attributeRepository.jdbc[0].order=0
cas.authn.attributeRepository.jdbc[0].url=jdbc:mysql://10.12.42.61:3306/sys?useUnicode=true&characterEncoding=utf8&allowMultiQueries=true&autoReconnect=true
cas.authn.attributeRepository.jdbc[0].username=tc_name
cas.authn.attributeRepository.jdbc[0].user=sys
cas.authn.attributeRepository.jdbc[0].password=sys
cas.authn.attributeRepository.jdbc[0].sql=select * from sys.tb_user where tc_name=?
#取消以下两行则在返回属性中仅包含表中的这两个字段属性，注释情况下返回该表行所有属性
#cas.authn.attributeRepository.jdbc[0].attributes.id=id
#cas.authn.attributeRepository.jdbc[0].attributes.name=name
cas.authn.attributeRepository.jdbc[0].dialect=org.hibernate.dialect.MySQLDialect
cas.authn.attributeRepository.jdbc[0].ddlAuto=none
cas.authn.attributeRepository.jdbc[0].driverClass=com.mysql.cj.jdbc.Driver
cas.authn.attributeRepository.jdbc[0].leakThreshold=10
cas.authn.attributeRepository.jdbc[0].propagationBehaviorName=PROPAGATION_REQUIRED
cas.authn.attributeRepository.jdbc[0].batchSize=1
cas.authn.attributeRepository.jdbc[0].healthQuery=SELECT 1
cas.authn.attributeRepository.jdbc[0].failFast=true

# ======================================================
# ==                 Database Audits                  ==
# ==             保存登录日志，需要建表（MYSQL）        ==
# ======================================================
# CREATE TABLE `com_audit_trail` (
#  `id` bigint(20) NOT NULL AUTO_INCREMENT,
#  `AUD_USER` varchar(100) DEFAULT NULL,
#  `AUD_CLIENT_IP` varchar(15) DEFAULT NULL,
#  `AUD_SERVER_IP` varchar(15) DEFAULT NULL,
#  `AUD_RESOURCE` varchar(100) DEFAULT NULL,
#  `AUD_ACTION` varchar(100) DEFAULT NULL,
#  `APPLIC_CD` varchar(5) DEFAULT NULL,
#  `AUD_DATE` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
#  PRIMARY KEY (`id`)
# )
#
 cas.audit.jdbc.healthQuery=
 cas.audit.jdbc.isolateInternalQueries=false
 cas.audit.jdbc.url=jdbc:mysql://10.12.42.61:3306/sys?useUnicode=true&characterEncoding=utf8&allowMultiQueries=true&autoReconnect=true
 cas.audit.jdbc.failFast=true
 cas.audit.jdbc.isolationLevelName=ISOLATION_READ_COMMITTED
 cas.audit.jdbc.dialect=org.hibernate.dialect.MySQLDialect
 cas.audit.jdbc.leakThreshold=10
 cas.audit.jdbc.propagationBehaviorName=PROPAGATION_REQUIRED
 cas.audit.jdbc.batchSize=1
 cas.audit.jdbc.user=sys
 cas.audit.jdbc.ddlAuto=update
 cas.audit.jdbc.maxAgeDays=180
 cas.audit.jdbc.password=sys
 cas.audit.jdbc.autocommit=false
 cas.audit.jdbc.driverClass=com.mysql.cj.jdbc.Driver
 cas.audit.jdbc.idleTimeout=5000
# cas.audit.jdbc.dataSourceName=
# cas.audit.jdbc.dataSourceProxy=false

 cas.audit.jdbc.pool.suspension=false
 cas.audit.jdbc.pool.minSize=6
 cas.audit.jdbc.pool.maxSize=18
 cas.audit.jdbc.pool.maxWait=2000

# ====================================================== 
# ==                      log                         ==
# ======================================================
logging.level.org.apereo=DEBUG

```
补充说明：CAS 5.1.X 登录密码经MD5加密后为小写字符串，登录验证时区分大小写，估初始化用户密码加密MD5时,必须转换为小写MD5字符串！

## 5. 修改HTTPSandIMAPS-10000001.json 配置
```
{
  "@class" : "org.apereo.cas.services.RegexRegisteredService",
  "serviceId" : "^(https|imaps|http)://.*",
  "name" : "HTTPS and IMAPS",
  "id" : 10000001,
  "description" : "This service definition authorizes all application urls that support HTTPS and IMAPS protocols.",
  "evaluationOrder" : 1,
  "attributeReleasePolicy" : {
    "@class" : "org.apereo.cas.services.ReturnAllAttributeReleasePolicy"
  }
}
```

## 6. 异常说明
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