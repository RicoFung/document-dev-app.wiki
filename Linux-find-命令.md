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
```