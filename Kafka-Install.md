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