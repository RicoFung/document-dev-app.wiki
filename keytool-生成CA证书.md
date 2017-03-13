## 1. 生成证书
`$ keytool -genkey -alias cas --keyalg RSA -keystore cas.keystore -validity 3650`

## 2. 导出证书
`$ keytool -export -file cas.crt -alias cas -keystore cas.keystore`
