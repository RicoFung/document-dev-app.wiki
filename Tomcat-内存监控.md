classpath.sh 补充以下参数
```
JAVA_OPTS="$JAVA_OPTS -Dcatalina.vendor=alibaba -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=3302 -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.authenticate=false"
```