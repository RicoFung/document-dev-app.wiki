# 一. 笔记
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
或
```
git fetch
```

### 刷新本地仓库与远程仓库的保持这些改动的同步
```
git remote prune origin
```

### 本地分支关联远程分支
```
git branch --set-upstream-to=origin/远程分支名称
```

### 远程仓库相关命令
```
##################################################
# 检出仓库：
##################################################
git clone git://github.com/jquery/jquery.git

##################################################
# 查看远程仓库：
##################################################
git remote -v

##################################################
# 添加远程仓库：
##################################################
git remote add [name] [url]

##################################################
# 删除远程仓库：
##################################################
git remote rm [name]

##################################################
# 修改远程仓库：
##################################################
git remote set-url --push [name] [newUrl]

##################################################
# 拉取远程仓库：
##################################################
git pull [remoteName] [localBranchName]

##################################################
# 推送远程仓库：
##################################################
git push [remoteName] [localBranchName]
```

# 二. 应用场景
## 将本地工程push到远程(Github)
```
##################################################
# 创建文件
##################################################
echo "# GitStudy" >> README.md

##################################################
# 建立本地仓库
##################################################
git init

##################################################
# 添加当前目录下所有文件到暂存区
##################################################
git add .

##################################################
# 提交并注释
##################################################
git commit -m "first commit"

##################################################
# 让本地仓库与远程仓库进行关联
##################################################
git remote add origin https://账号:密码@地址


##################################################
# 推送到远程
##################################################
git push -u origin master
```

## 将本地工程push到远程(Gitlab)
```
cd existing_folder
git init
git remote add origin https://gitlab.*.com/*/*.git
git add .
git commit -m "Initial commit"
git push -u origin master
```


## 分支合并
```
git checkout branch_a

git pull origin branch_a

git checkout branch_b

git pull origin branch_b

# b 2 a
git checkout branch_a
git merge branch_b
```

## 强制分支覆盖(不解决冲突)
```
# 切换至master分支
git checkout master

# 强制将远程develop分支覆盖到本地master分支
git reset --hard origin/develop

# 强制推送至远程分支master
git push -f
```

## 本地创建远程分支
```
# 根据本地master分支创建新本地分支release
git checkout -b release origin/master

# 推送并创建远程分支release
git push origin release

# 关联分支
git branch --set-upstream-to=origin/release
```

