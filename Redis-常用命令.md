### 1、查看redis是否在运行： 
```
ps aux | grep redis
```

### 2、启动redis：    
```
redis-server redis-conf
```

### 3、关闭redis：    
```
redis-cli shutdown
```

### 4. 安装redis-dump
```
gem install redis-dump -V
```

### 5. redis-dump导出
```
redis-dump -u :password@172.20.0.1:6379 > 172.20.0.1.json 
```
或
```
redis-dump -u 10.12.204.42:7003 > 10.12.204.42-7003.json
```

### 6. redis-load导入
```
cat 172.20.0.1.json | redis-load -u :password@172.20.0.2:6379 
```

### 7. 访问某节点redis
```
/usr/local/redis/bin/redis-cli -h 10.12.204.38 -p 7003 -c
```

### 8. 查key
```
keys *
```

### 9. 删key
```
del test1
```

### 9-1. 集群批量删除key
每个节点执行一次以下命令：
```
redis-cli -h 10.12.204.41 -p 7002 --scan --pattern "SSOService_*" | xargs -L 1 redis-cli -h 10.12.204.41 -p 7002 DEL
```

### 10. redis-trib 相关命令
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

10-5 添加从节点 slave-node（下为：7002 作为 7003 的从节点，master-id 为 7003 的 节点id）
/usr/local/redis-3.2.8/src/redis-trib.rb add-node --slave --master-id 08ebeaa2f243346a331354ce1311e13cab1713fd 10.12.204.37:7002 10.12.204.38:7003
```

### 11. 重建redis集群

11-1 关闭各个节点
```
redis-cli -h 10.12.204.37 -p 7000 shutdown
redis-cli -h 10.12.204.37 -p 7001 shutdown
redis-cli -h 10.12.204.37 -p 7002 shutdown
redis-cli -h 10.12.204.38 -p 7004 shutdown
redis-cli -h 10.12.204.38 -p 7005 shutdown
redis-cli -h 10.12.204.38 -p 7006 shutdown
```

11-2 删除以下文件
```
rm -rf /usr/local/redis_cluster/700*/appendonly.aof /usr/local/redis_cluster/700*/dump.rdb /usr/local/redis_cluster/700*/nodes.conf
```

11-3 重新create集群
```
/usr/local/redis-3.2.8/src/redis-trib.rb create --replicas 1 10.12.204.37:7000 10.12.204.37:7001 10.12.204.37:7002 10.12.204.38:7003 10.12.204.38:7004 10.12.204.38:7005
```

5.x
```
redis-cli --cluster create 10.12.204.41:7000 10.12.204.41:7001 10.12.204.41:7002 10.12.204.42:7003 10.12.204.42:7004 10.12.204.42:7005 --cluster-replicas 1
```
5.x 集群检查
```
redis-cli --cluster check 10.12.204.41:7000
```

### 12. 灌数据

12-1 定义脚本（文件名：write_data.sh）
```
#! /bin/bash

#####################################
# Verify that the file exists
#####################################
if [ ! -f $3-data.txt ]; then
    echo "[info] file:$3-data.txt creating... "
    touch $3-data.txt
    if [ $? -eq 0 ]; then
    	echo "[info] file:$3-data.txt create success !"
    else
    	echo "[error] file:$3-data.txt create fail !"
    	exit 1
    fi
    chmod +x $3-data.txt
fi

#####################################
# Write data to file
#####################################
echo "[info] data inserting ..."
for i in `seq $1 $2`
do
	echo "SET K$3-$i V$3[$i]_datadatadatadatadatadatadatadatadatadata" >> /home/redis_test/$3-data.txt 
done

#####################################
# Verify the success of writing data
#####################################
if [ $? -eq 0 ]; then
	echo "[info] data insert success !"
else
	echo "[error] data insert fail !"
	exit 1
fi
```

12-2 调用脚本
```
./write_data.sh 1 999 7000
```

12-3 写入Redis（注：于集群中，v3.2.8 实测无效，v5.0.8 实测有效，但有数据丢失）
```
cat 7000-data.txt | redis-cli -h 10.12.204.41 -p 7000 --pipe
```

13 启动集群
```
cd /home/redis_cluster/7000
/usr/local/redis-3.2.8/src/redis-server redis.conf
#/usr/local/redis/bin/redis-server redis.conf
cd /home/redis_cluster/7001
/usr/local/redis-3.2.8/src/redis-server redis.conf
#/usr/local/redis/bin/redis-server redis.conf
cd /home/redis_cluster/7002
/usr/local/redis-3.2.8/src/redis-server redis.conf
#/usr/local/redis/bin/redis-server redis.conf
```