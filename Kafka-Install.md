# Window
### 1. 下载安装zookeeper
1.Zookeeper下载路径   http://zookeeper.apache.org/releases.html#download

2.解压到文件下（我的目录是  D:\dev\servers\zookeeper-3.4.12）

3.打开D:\dev\servers\zookeeper-3.4.12\conf，复制zoo_sample.cfg重命名成zoo.cfg

4.编辑zoo.cfg
```
dataDir=D:\\dev\\servers\\zookeeper-3.4.12\\data
dataLogDir=D:\\dev\\servers\\zookeeper-3.4.12\\log
```

5.添加环境变量
```
   ZOOKEEPER_HOME          D:\\dev\\servers\\zookeeper-3.4.12
   Path 在现有的值后面添加     ;%ZOOKEEPER_HOME%\bin;
```
6.打开cmd，运行Zookeeper---zkserver
### 2. 下载安装Kafka
1.添加环境变量
```
KAFKA_HOME=D:\dev\servers\kafka_2.12-1.1.0
PATH=%KAFKA_HOME%\bin\windows
```
2.配置Kafka

%KAFKA_HOME%\config\server.properties
```
log.dirs=D:\\dev\\servers\\kafka_2.12-1.1.0\\log
```
3.启动
```
在%KAFKA_HOME%目录下执行命令：
kafka-server-start.bat .\config\server.properties 
或者在%KAFKA_HOME%\bin\windows目录下执行命令:
kafka-server-start.bat ..\..\config\server.properties 
```
4.运行
```
-- 创建一个主体  
  
kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic kafka-test-topic  
  
-- 查看创建的主题列表  
kafka-topics.bat --list --zookeeper localhost:2181  
  
-- 启动生产者：  
  
kafka-console-producer.bat --broker-list localhost:9092 --topic kafka-test-topic  
  
此时可以从控制台输入信息，待消费者启动后可接收到生产者发布的消息。   
  
-- 启动消费者：  
  
kafka-console-consumer.bat --zookeeper localhost:2181 --topic kafka-test-topic --from-beginning  
  
此时便能看到发布出去的消息了   

```
# Linux
```
$KAFKA_HOME/bin/kafka-topics.sh --create --topic test --zookeeper mq_zookeeper_1:2181 --replication-factor 1 --partitions 1

$KAFKA_HOME/bin/kafka-topics.sh --zookeeper mq_zookeeper_1:2181 --describe --topic test

$KAFKA_HOME/bin/kafka-console-producer.sh --topic=test --broker-list mq_kafka_1:9092

$KAFKA_HOME/bin/kafka-console-consumer.sh --bootstrap-server mq_kafka_1:9092 --from-beginning --topic test

$KAFKA_HOME/bin/kafka-topics.sh -delete -zookeeper mq_zookeeper_1:2181 -topic test
```