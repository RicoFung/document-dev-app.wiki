1、查看redis是否在运行： 
```
ps aux | grep redis
```

2、启动redis：    
```
redis-server redis-conf
```

3、关闭redis：    
```
redis-cli shutdown
```

4. 安装redis-dump
```
gem install redis-dump -V
```

5. redis-dump导出
```
redis-dump -u :password@172.20.0.1:6379 > 172.20.0.1.json 
```
或
```
redis-dump -u 10.12.204.42:7003 > 10.12.204.42-7003.json
```

6. redis-load导入
```
cat 172.20.0.1.json | redis-load -u :password@172.20.0.2:6379 
```

7. 访问某节点redis
```
/usr/local/redis/bin/redis-cli -h 10.12.204.38 -p 7003 -c
```

8. 查key
```
keys *
```

9. 删key
```
del test1
```

10. redis-trib 相关命令
```
10-1 进入redis安装目录
cd /usr/local/redis-3.2.8/src

10-2 检测
./redis-trib.rb check 127.0.0.1:7000

10-3 修复集群节点,如7000,需要修复全部集群节点
./redis-trib.rb fix 127.0.0.1:7000     

10-4 测试
redis-cli -c -p 7000
set test ok
```