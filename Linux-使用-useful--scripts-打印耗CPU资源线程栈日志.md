### 在/home/middleware/目录中新建monitor-busy.sh：
```
#! /bin/bash
V_IP=$(ifconfig eth1 | grep "inet addr" | awk -F. '{print $4}' | awk '{print $1}')
V_BASE_DIR="/home/middleware"
# 打印当天
#V_LOG_DATE=`date "+%Y%m%d"`
# 打印明天
V_LOG_DATE=`date -d "+1 day" "+%Y%m%d"`
V_SHOW_BUSY_CMD_ID=$(ps -ef |grep show-busy* |grep -v 'grep'|awk '{print $2}')
echo "[info] V_IP 为：${V_IP}"
echo "[info] V_LOG_DATE 为：${V_LOG_DATE}"
echo -e "[info] V_SHOW_BUSY_CMD_ID（即：当前 show-busy-java-threads PID） 为：\n${V_SHOW_BUSY_CMD_ID}"
echo "[info] 杀死当前 show-busy-java-threads 进程..."
kill -9 ${V_SHOW_BUSY_CMD_ID}
echo "[info] 清理当前 /tmp/show-busy-*文件..."
rm -rf /tmp/show-busy-java-threads*
echo "[info] 启动后台监控show-busy-java-threads..."
for i in "$@"; do
    V_TOMCAT_HOME="${V_BASE_DIR}/$i/taobao-tomcat-7.0.59"
    V_TOMCAT_PID=$(ps -ef |grep tomcat |grep -w ${V_TOMCAT_HOME}|grep -v 'grep'|awk '{print $2}')
    echo "[info] [TOMCAT_HOME]:${V_TOMCAT_HOME}, [TOMCAT_PID]:${V_TOMCAT_PID}"
    echo "nohup ${V_BASE_DIR}/trace_thread/useful-scripts-master/show-busy-java-threads 1 -p ${V_TOMCAT_PID} -c 5 -a ${V_BASE_DIR}/trace_thread/logs/rec_${V_IP}_${i}_${V_TOMCAT_PID}_${V_LOG_DATE}01.log >/dev/null 2>&1 &" | bash
done
exit 1
```

### crontab 中执行：
```
sh /home/middleware/monitor-busy.sh business stock
```
注：参数 business 和 stock 为模块名，对应服务器中相关模块路径



### Q&A：若monitor-busy.sh 编辑自windows，且文本中有换行，可能会包command not found错误，需要在linux中使用dos2unix命令将文件转换为unix格式
```
dos2unix [文件名]
```