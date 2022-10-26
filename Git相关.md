# 一. 笔记
### 1.1 查看本地已有分支情况
```
git branch -a
```

### 1.2 一步输入账号密码clone项目
格式：
```
git clone https://账号:密码@地址
```
列子：
```
git clone https://username:password@github.com/UserName/Demo.git
```

### 1.3 拉取远程分支并创建本地分支
格式：
```
git checkout -b 本地分支名 origin/远程分支名
```
列子：
```
git checkout -b ztf_dev_business_monitoring origin/ztf_dev_business_monitoring
```

###  1.4 查看本地已有分支情况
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

### 1.5 拉取更新远程分支列表
```
git remote update origin --prune
```
或
```
git fetch
```

### 1.6 刷新本地仓库与远程仓库的保持这些改动的同步
```
git remote prune origin
```

### 1.7 本地分支关联远程分支
```
git branch --set-upstream-to=origin/远程分支名称
```

### 1.8 远程仓库相关命令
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

###  1.9 一个项目使用多个远程仓库
#### 方式1：

修改当前远程仓库地址：
```
【格式】：
git remote set-url [now_origin_name] [remote_url]
【例子】：
git remote set-url --add origin https://github.com/RicoFung/chok-parent.git
```

#### 方式2：

添加新远程仓库：
```
【格式】：
git remote add [new_origin_name] [remote_url]
【例子】：
git remote add origin-github https://github.com/RicoFung/chok-parent.git
```
查看远程仓库地址：
```
git remote -v
```
使用sourcetree推送：
```
【设置】-> 【远程仓库】
```

### 1.10 删除远程tag
1. 获取 tag 列表
```
git tag
```
2. 删除 tag
```
git tag -d [tag name]
```
3. 提交删除 tag
```
git push origin :[tag name]
```

### 1.11 撤销本地commit
```
git reset --soft HEAD^
```
https://www.cnblogs.com/lfxiao/p/9378763.html

```
git revert <ID>
```
https://www.51cto.com/article/678497.html


# 二. 应用场景
## 2.1 将本地工程push到远程(Github)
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

## 2.2 将本地工程push到远程(Gitlab)
```
cd existing_folder
git init
git remote add origin https://gitlab.*.com/*/*.git
git add .
git commit -m "Initial commit"
git push -u origin master
```


## 2.3 分支合并
```
git checkout branch_a

git pull origin branch_a

git checkout branch_b

git pull origin branch_b

# b 2 a
git checkout branch_a
git merge branch_b
```

## 2.4 强制分支覆盖(不解决冲突)
```
# 切换至master分支
git checkout master

# 强制将远程develop分支覆盖到本地master分支
git reset --hard origin/develop

# 强制推送至远程分支master
git push -f
```

## 2.5 本地创建远程分支
```
# 根据本地master分支创建新本地分支release
git checkout -b release origin/master

# 推送并创建远程分支release
git push origin release

# 关联分支
git branch --set-upstream-to=origin/release
```

