```
# 筛选n天内的目录 （-n n日内；+n n日前）
find /home/data/www/mid/logs/api_resp/* -mtime -1 -type d

# 统计文件夹下目录个数
ls -l |grep "^d"|wc -l

# 按find条件统计目录个数 
find /home/data/www/mid/logs/api_resp/* -mtime -1 -type d | wc -l

# 按find条件筛选并排序（-r 逆序）
find /home/data/www/midtest/logs/api_resp/ -mtime +10 -type d | sort -r

# 按find条件筛选并删除
find /home/data/www/midtest/logs/api_resp/ -mtime +166 -type d | sort -r | xargs rm -rf

# 按find条件统计大小
find /data/www/default/midtest/logs/api_resp/ -mtime +100 -type d | sort -r | xargs du -hcs | grep total

# 按时间统计大小
find /home/data/www/mid/logs/api_resp/ -type d \( -newermt '2019-07-28 00:00' -a -not -newermt '2019-07-28 23:59' \) | xargs du -hcs | grep total

# 按find条件压缩文件
find /data/www/default/midtest/logs/api_resp/* -mtime +100 -type d | xargs tar -zcvPf api_resp_100.tar.xz ;
```

### 按find条件压缩文件到指定目录并删除
```
find /home/data/www/mid/logs/api_resp/* -mtime +1 -type d | xargs tar -zcvPf /home/data/backup/api_resp_logs/api_resp_`date -d '1 days ago' +%Y%m%d`.tar ;
find /home/data/www/mid/logs/api_resp/* -mtime +1 -type d | xargs rm -rf
```