重启cron service
```
service crond restart
```

查看cron执行日志
```
tail -f /var/log/cron
```

```
Jun 21 13:31:01 ECNGZVLPOS203Ubak crond[123753]: (CRON) INFO (RANDOM_DELAY will be scaled with factor 37% if used.)
Jun 21 13:31:01 ECNGZVLPOS203Ubak crond[123753]: (CRON) INFO (running with inotify support)
Jun 21 13:31:01 ECNGZVLPOS203Ubak crond[123753]: (CRON) INFO (@reboot jobs will be run at computer's startup.)
Jun 21 13:32:01 ECNGZVLPOS203Ubak CROND[127647]: (root) CMD (nohup /usr/bin/curl http://localhost/mid/api/web/index.php?app_act=index/route&api=base/out_info/create_todolist >/dev/null 2>&1 &)
Jun 21 13:33:01 ECNGZVLPOS203Ubak CROND[849]: (root) CMD (nohup /usr/bin/curl http://localhost/mid/api/web/index.php?app_act=index/route&api=base/out_info/create_todolist >/dev/null 2>&1 &)
Jun 21 13:34:01 ECNGZVLPOS203Ubak CROND[4914]: (root) CMD (nohup /usr/bin/curl http://localhost/mid/api/web/index.php?app_act=index/route&api=base/out_info/create_todolist >/dev/null 2>&1 &)
Jun 21 13:35:01 ECNGZVLPOS203Ubak CROND[8912]: (root) CMD (nohup /usr/bin/curl http://localhost/mid/api/web/index.php?app_act=index/route&api=base/out_info/create_todolist >/dev/null 2>&1 &)
Jun 21 13:36:01 ECNGZVLPOS203Ubak CROND[12960]: (root) CMD (nohup /usr/bin/curl http://localhost/mid/api/web/index.php?app_act=index/route&api=base/out_info/create_todolist >/dev/null 2>&1 &)
Jun 21 13:37:01 ECNGZVLPOS203Ubak CROND[17051]: (root) CMD (nohup /usr/bin/curl http://localhost/mid/api/web/index.php?app_act=index/route&api=base/out_info/create_todolist >/dev/null 2>&1 &)
Jun 21 13:38:01 ECNGZVLPOS203Ubak CROND[21179]: (root) CMD (nohup /usr/bin/curl http://localhost/mid/api/web/index.php?app_act=index/route&api=base/out_info/create_todolist >/dev/null 2>&1 &)
```