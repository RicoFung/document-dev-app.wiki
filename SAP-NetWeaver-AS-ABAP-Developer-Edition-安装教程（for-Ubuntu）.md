# 相关资料
## 1. 安装包下载
* [https://tools.hana.ondemand.com/#abap](https://tools.hana.ondemand.com/#abap)
## 2. 参考教程
* [https://blogs.sap.com/2016/11/03/linux-for-newbies-installing-opensuse-on-oracle-virtualbox/](https://blogs.sap.com/2016/11/03/linux-for-newbies-installing-opensuse-on-oracle-virtualbox/)
* [https://blogs.sap.com/2015/10/14/sap-netweaver-as-abap-740-sp8-developer-edition-to-download-consise-installation-instruction/](https://blogs.sap.com/2015/10/14/sap-netweaver-as-abap-740-sp8-developer-edition-to-download-consise-installation-instruction/)
* [https://help.directadmin.com/item.php?id=368](https://help.directadmin.com/item.php?id=368)
## 3. 所需工具
```
Following software packages are required:

csh – Ubuntu and Debian require to install csh before you start the ABAP installation
libaio – SAP Sybase ASE requires the libaio library to start the installation
32bit libraries – SAP Management Console (SAPMC) requires 32bit libraries (ia32, glibc.i686) for ASE related functionalities
libuuid – SAP AS ABAP requires the OS to run libuuid service to ensure the uniqueness of GUIDs. The service not running, you will be greeted by a short dump after login – but you can continue working on your own risk
English – SAP AS ABAP requires that you configure English (LANG=en_US.UTF-8) as the operating system language
```

# 安装步骤说明
## 1. 修改host, 添加映射
`# vi /etc/hosts`
```
192.168.9.14 sapServerTest
```
## 2. 安装csh
`# apt-get install csh`
## 3. 安装libaio
`# apt-get install libaio1 libaio-dev`
## 4. 安装uuidd
* [https://blogs.sap.com/2015/09/11/sap-netweaver-as-abap-740-sp8-developer-edition-to-download-a-step-by-step-guide-for-linux-newbies/](https://blogs.sap.com/2015/09/11/sap-netweaver-as-abap-740-sp8-developer-edition-to-download-a-step-by-step-guide-for-linux-newbies/)
* 链接中关于uuidd的安装步骤有坑：
* 坑1
```
# sudo update-rc.d uuid defaults
update-rc.d: /etc/init.d/uuid: file does not exist
```
* 坑2
```
# sudo uuidd
Failed to open/create /var/run/uuidd/uuidd.pid: No such file or directory
```
* 解决办法：
```
# sudo apt-get install uuid
# cd /var/run
# mkdir uuidd
# cd /usr/sbin
# sudo uuidd
uuidd daemon already running at pid 7863
```
## 5. 安装(约10分钟)
```
# ./install.sh -h sapServerTest（/etc/hosts 自定义）

安装成功后提示：
Installation of NPL successful
```
## 6. 启动/关闭sap
```
# su npladm

# startsap
# stopsap
```
```
若 SAP GUI 登录时，报错:System Call connect Error No 61 'Connection refused', 则需要关闭防火墙，重启linux，再重启SAP SERVER
```
## 7. SAP GUI 登录
专家模式下输入：
```
conn=/H/192.168.9.14/S/3200
```