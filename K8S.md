# 1. 安装 Docker

参考地址：

[https://docs.docker.com/engine/install/centos/](https://docs.docker.com/engine/install/centos/)

[https://developer.aliyun.com/article/1148896](https://developer.aliyun.com/article/1148896)

[https://blog.csdn.net/redamancy_0227/article/details/120991752](https://blog.csdn.net/redamancy_0227/article/details/120991752)

# 2. 安装 socat

参考地址：

[http://www.dest-unreach.org/socat/](http://www.dest-unreach.org/socat/)

[https://blog.csdn.net/qq_45445740/article/details/126049871](https://blog.csdn.net/qq_45445740/article/details/126049871)

# 3. 安装 conntrack




# 4. 安装 K8S

参考地址：

[https://kubesphere.io/docs/v3.3/quick-start/all-in-one-on-linux/](https://kubesphere.io/docs/v3.3/quick-start/all-in-one-on-linux/)

安装 EPEL 软件源
```
yum install epel-release
```

```
tar -zxvf kubekey-v3.0.7-linux-amd64.tar.gz
```

```
chmod +x kk
```

```
sudo ./kk create cluster --with-kubernetes v1.17.9 --with-kubesphere v3.0.0
```