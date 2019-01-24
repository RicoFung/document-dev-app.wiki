### 查看本地已有分支情况
```
git branch -a
```

### 一步输入账号密码clone项目
格式：
```
git clone https://账号:密码@地址
```
列子：
```
git clone https://username:password@github.com/UserName/Demo.git
```

### 拉取远程分支并创建本地分支
格式：
```
git checkout -b 本地分支名 origin/远程分支名
```
列子：
```
git checkout -b ztf_dev_business_monitoring origin/ztf_dev_business_monitoring
```