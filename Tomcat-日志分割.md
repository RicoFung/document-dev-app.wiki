创建tomcat_segmentation.sh，并且在VIM中执行:set ff=unix，保存
```
#!/bin/sh
# tomcat-8081 catalina.out log segmentation shell script
#
#需要进行分割log的路径，该脚本一般只修改这个路径就可以用
log_path=/usr/local/apps/servers/apache-tomcat-8.5.11-8081/logs
#获取当前日期
d=`date +%Y-%m-%d`
#获取30天前的日期
d90=`date -d'30 day ago' +%Y-%m-%d`
#cd到log_path路径下 并copy 日志文件到cron目录下
cd ${log_path} && cp catalina.out catalina.out.${d}.log
#清空原日志文件
echo > catalina.out
#移除30天前的日志文件
rm -rf ${log_path}/catalina.out.${d90}.log
```
添加权限
```
chmod +x /tomcat_segmentation.sh
```
编辑crontab 
```
crontab -e

50 23 * * * sh /{文件所在目录路径}/tomcat_segmentation.sh
```