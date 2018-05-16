```
$ /sbin/iptables -I INPUT -p tcp --dport 8081 -j ACCEPT
```
```
$ service iptables save
```
```
$ service iptables restart
```