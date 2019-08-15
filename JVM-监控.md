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