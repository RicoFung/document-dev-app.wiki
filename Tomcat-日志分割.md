打开tomcat/bin/catalina.sh，找到
```
CATALINA_OUT="$CATALINA_BASE"/logs/catalina.out
```
修改为：
```
CATALINA_OUT="$CATALINA_BASE"/logs/catalina"-`date "+%Y-%m-%d"`".out
```
保存，重启tomcat即可。