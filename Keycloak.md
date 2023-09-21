# 1. START
### _命令行创建管理员（针对非localhost访问）_
https://www.keycloak.org/docs/latest/server_admin/#creating-the-account-remotely
```
[root@ECNGZVLAPM201U bin]# export KEYCLOAK_ADMIN=admin
[root@ECNGZVLAPM201U bin]# export KEYCLOAK_ADMIN_PASSWORD=123
[root@ECNGZVLAPM201U bin]# ./kc.sh start-dev
```
### _指定端口_
```
 bin/kc.sh start-dev --http-port=9090
```

### _指定数据库+端口+日志_
```
/home/keycloak-22.0.3/bin/kc.sh start-dev \
--db mysql \
--db-url jdbc:mysql://{ip}:3306/keycloak?useSSL=false \
--db-username {username} \
--db-password {password} \
--http-port 9090 \
--log-level="INFO,org.hibernate.SQL:debug,com.example.spi.CustomUserStorageProvider:debug"
```

# 2. ENDPOINTS
http://keycloakhost:9090/realms/realm_test_01/.well-known/openid-configuration

# 3. 认证与授权
## 3.1 PASSWORD
### _获取JWT_
```
POST /realms/realm_test_01/protocol/openid-connect/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

client_id={{client_id}}&username={{username}}&password={{password}}&grant_type=password
```

### _刷新JWT_
```
POST /realms/felord.cn/protocol/openid-connect/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

client_id={{client_id}}&grant_type=refresh_token&refresh_token={{refresh_token}}
```

## 3.2 PKCE
### _获取 authorization_code（注意：不能使用 ajax，只能用 location.href）_
```
http://keycloakhost:9090/realms/realm_test_01/protocol/openid-connect/auth
?client_id=client_test_03
&code_challenge={{code_challenge}}
&code_challenge_method=S256
&redirect_uri={{redirect_uri}}
&response_type=code
&scope=openid
```

### _返回 authorization_code_
```
{{redirect_uri}}?session_state=468df0aa-52c8-44a5-9b6e-5a8bcc77a8c4&code={{code}}
```

### _获取JWT_
```
http://keycloakhost:9090/realms/realm_test_01/protocol/openid-connect/token
?client_id=client_test_03
&code={{code}}
&code_verifier={{code_verifier}}
&grant_type=authorization_code
&redirect_uri={{redirect_uri}}
```