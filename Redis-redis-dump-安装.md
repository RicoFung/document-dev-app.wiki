# 【参考】：[https://www.cnblogs.com/xiaodf/p/10917278.html](https://www.cnblogs.com/xiaodf/p/10917278.html)

## 1. 系统环境
```
[root@ECNGZVLPOS301S ~]# cat /etc/redhat-release 
CentOS release 6.5 (Final)
[root@ECNGZVLPOS301S ~]# uname -r
2.6.32-431.el6.x86_64
```

## 2. gem 切换国内镜像（注：确保只有一个sources）
```
[root@ECNGZVLPOS301S ~]# gem update --sytem
[root@ECNGZVLPOS301S ~]# gem -v
[root@ECNGZVLPOS301S ~]# gem sources --add https://gems.ruby-china.com/ --remove https://rubygems.org/
[root@ECNGZVLPOS301S ~]# gem sources -l
```

## 3. gem 安装 redis-dump
```
[root@ECNGZVLPOS301S ~]# gem install redis-dump -V
[root@ECNGZVLPOS301S ~]# redis-dump -v
```