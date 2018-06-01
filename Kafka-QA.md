### Q: 1. kafka启动报错，找不到或无法加载主类 Files\Java\jdk1.8.0_144\lib\dt.jar;C:\Program
### A: 1. 修改kafka-run-class.bat中的179行给%CLASSPATH%加上双引号即可
```
set COMMAND=%JAVA% %KAFKA_HEAP_OPTS% %KAFKA_JVM_PERFORMANCE_OPTS% %KAFKA_JMX_OPTS% 
%KAFKA_LOG4J_OPTS% -cp "%CLASSPATH%" %KAFKA_OPTS% %*
```