NGINX,改变配置想让它生效而不停止服务,如下两种方式都可以:

nginx -t; nginx -s reload
nginx -t; kill -HUP