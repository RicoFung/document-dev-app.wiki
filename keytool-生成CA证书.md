## 1. 服务端生成证书
`$ keytool -genkey -alias cas --keyalg RSA -keystore cas.keystore -validity 3650`

## 2. 服务端导出证书
`$ keytool -export -file cas.crt -alias cas -keystore cas.keystore`

## 3. 客户端导入证书
```
$ keytool -importcert -alias cas -file cas.crt -keystore "${JAVA_HOME}/jre/lib/security/cacerts" -storepass changeit
```
