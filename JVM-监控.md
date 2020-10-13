```
top -H -p [PID]
```

```
printf "%x\n" [tid]
```

```
jstack [pid] |grep '[16进制tid]' -C5 --color
```

```
jmap -histo:live PID > xxx.log
```

```
jmap -dump:live,format=b,file=[filename.hprof] [pid]
```

```
jstat -gcutil [pid] 1000 10
```

```
ulimit -a
```

```
ulimit -n 65000
```

```
-XX:+PrintGC -XX:+PrintGCDetails -Xloggc:../logs/gc.log -XX:+PrintGCTimeStamps 
```

```
nohup ./trace_thread/useful-scripts-master/show-busy-java-threads 1 -p 72810 -c 5 -a trace_thread/logs/rec_74_stock_72810_19081601.log &
```

```
vi /etc/security/limits.conf

* soft noproc 10000
* hard noproc 10000
* soft nofile 65000
* hard nofile 65000

```
