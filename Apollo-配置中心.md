# Windows下启动

快速开始:

[https://github.com/ctripcorp/apollo/wiki/Quick-Start](https://github.com/ctripcorp/apollo/wiki/Quick-Start)

异常Q：
```
java.sql.SQLException: The server time zone value '?▒▒???????' is unrecognized or represents more than one time zone. You must configure either th        e server or JDBC driver (via the serverTimezone configuration property) to use a more specifc time zone value if you want to utilize time zone sup        port.
```
异常A：Windows 下需设置MYSQL时区
```
set global time_zone='+8:00';
```
异常A：查看MYSQL时区
```
show variables like '%time_zone%';
```