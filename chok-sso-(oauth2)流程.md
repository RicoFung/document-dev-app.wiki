[org.springframework.security.web.DefaultRedirectStrategy]
```

##########
### 登入 ###
##########
http://localhost:9093/chok-demo/admin/home/query

http://localhost:9090/chok-sso/oauth/authorize?client_id=client3&redirect_uri=http://localhost:9093/chok-demo/login&response_type=code&state=Wr19bV

http://localhost:9090/chok-sso/login

(login submit)

http://localhost:9090/chok-sso/oauth/authorize?client_id=client3&redirect_uri=http://localhost:9093/chok-demo/login&response_type=code&state=Wr19bV

http://localhost:9093/chok-demo/admin/home/query


##########
### 登出 ###
##########

(logout submit)

http://localhost:9093/chok-demo/logout

http://localhost:9090/chok-sso/logout

http://localhost:9093/chok-demo/admin/home/query

http://localhost:9093/chok-demo/login

http://localhost:9090/chok-sso/oauth/authorize?client_id=client3&redirect_uri=http://localhost:9093/chok-demo/login&response_type=code&state=XrEb5B

http://localhost:9090/chok-sso/login

(login submit)

http://localhost:9090/chok-sso/oauth/authorize?client_id=client3&redirect_uri=http://localhost:9093/chok-demo/login&response_type=code&state=XrEb5B

http://localhost:9093/chok-demo/admin/home/query

```