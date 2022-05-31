## ENDPOINTS
http://keycloakhost:9090/realms/realm_test_01/.well-known/openid-configuration

# PASSWORD
## 获取JWT
```
POST /realms/realm_test_01/protocol/openid-connect/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

client_id=client_test_01&username=user_test_01&password=888888&grant_type=password
```

## 刷新JWT
```
POST /realms/felord.cn/protocol/openid-connect/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

client_id=springboot-client&grant_type=refresh_token&refresh_token=eyJhbGciOiJIUzI1NiIsInR5cCIgOiAiSldUIiwia2lkIiA6ICJlM2IwNzk3NS1mNmI4LTRkMTUtOWUyMC1jNDg1MDgzZjU5MGUifQ.eyJleHAiOjE2NTEzOTQ3MjMsImlhdCI6MTY1MTM5MjkyMywianRpIjoiOWU0OGMzOTMtNzIzYS00NGZjLWEwNGUtZDhjNmRjOTM5Yjg0IiwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL3JlYWxtcy9yZWFsbV90ZXN0XzAxIiwiYXVkIjoiaHR0cDovL2xvY2FsaG9zdDo4MDgwL3JlYWxtcy9yZWFsbV90ZXN0XzAxIiwic3ViIjoiYjM0YjMwOGMtNjkxYy00ZDk4LWI3NDUtMzdjYTJhZDUzZTAzIiwidHlwIjoiUmVmcmVzaCIsImF6cCI6ImNsaWVudF90ZXN0XzAxIiwic2Vzc2lvbl9zdGF0ZSI6IjIxOWM3ZTViLWUzNDEtNDIyMi1hMmQ2LTE1Mzc0MTk2NzkzNiIsInNjb3BlIjoicHJvZmlsZSBlbWFpbCIsInNpZCI6IjIxOWM3ZTViLWUzNDEtNDIyMi1hMmQ2LTE1Mzc0MTk2NzkzNiJ9.5P32BoUhS_p1aeJmdGbv3ovjweqhILKGHG1Q2fX2efM
```

## 命令行创建管理员（针对非localhost访问）
https://www.keycloak.org/docs/latest/server_admin/#creating-the-account-remotely
```
[root@ECNGZVLAPM201U bin]# export KEYCLOAK_ADMIN=admin
[root@ECNGZVLAPM201U bin]# export KEYCLOAK_ADMIN_PASSWORD=123
[root@ECNGZVLAPM201U bin]# ./kc.sh start-dev
```

## 指定端口
```
 bin/kc.sh start-dev --http-port=9090
```

# PKCE
## 获取authorization_code
### 注意：不能使用ajax，只能用location.href
```
http://keycloakhost:9090/realms/realm_test_01/protocol/openid-connect/auth
?client_id=client_test_03
&code_challenge={{code_challenge}}
&code_challenge_method=S256
&redirect_uri={{redirect_uri}}
&response_type=code
&scope=openid
```

## 返回authorization_code
```
{{redirect_uri}}?session_state=468df0aa-52c8-44a5-9b6e-5a8bcc77a8c4&code={{code}}
```

## 获取JWT
```
http://keycloakhost:9090/realms/realm_test_01/protocol/openid-connect/token
?client_id=client_test_03
&code={{code}}
&code_verifier={{code_verifier}}
&grant_type=authorization_code
&redirect_uri={{redirect_uri}}
```