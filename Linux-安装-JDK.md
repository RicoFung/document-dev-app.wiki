### yum 方式
```
yum list java-1.8*
yum install java-1.8.0-openjdk.x86_64 -y
```

### tar 方式
```
tar -zxvf jdk-8u191-linux-x64.tar.gz
```
###### tar 方式 - 编辑profile
```
vi /etc/profile
```
###### tar 方式 - 编辑profile - 尾行添加如下内容
```
export JAVA_HOME=/usr/local/jdk1.8.0_191
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export PATH=$JAVA_HOME/bin:$PATH
export PATH=/usr/local/btrace/bin:$PATH

```
###### tar 方式 - 生效profile
```
source /etc/profile
```