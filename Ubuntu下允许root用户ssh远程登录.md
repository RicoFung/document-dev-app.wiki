SSH服务器，可以通过SSH协议来访问远程服务器，代替telnet和ftp。但是ubuntu默认是不启用root用户也不允许root远程登录的。所以需要先启用root用户
 
启用root用户：sudo passwd root      //修改密码后就启用了。
 
安装OpenSSH server：
## 1. 使用apt命令安装openssh server
```
$ sudo apt-get install openssh-server
```
 
## 2. 可以对 openssh server进行配置
```
$ sudo vi /etc/ssh/sshd_config
```
找到PermitRootLogin no一行，改为PermitRootLogin yes, 允许ROOT用户登陆
 
## 3. 重启 openssh server
```
$ sudo service ssh restart
```

