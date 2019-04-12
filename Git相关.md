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

###  查看本地已有分支情况
```
git branch -a
```
显示如下：
```
  baseline_v1.0.0
  develop
* release_e3_v1.6.1
  remotes/origin/baseline_v1.0.0
  remotes/origin/develop
  remotes/origin/master
  remotes/origin/release_e3_v1.6.1

```

### 拉取更新远程分支列表
```
git remote update origin --prune
```