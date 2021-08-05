# `zip`

### 0. 压缩并排除指定目录
```
zip -r novell.zip  novell -x /novell/data/* -x /novell/logs/* 
```

### 1.zip命令
```
zip -r myfile.zip ./*
```
将当前目录下的所有文件和文件夹全部压缩成myfile.zip文件,－r表示递归压缩子目录下所有文件.

### 2.unzip命令
```
unzip -o -d /home/sunny myfile.zip
```
把myfile.zip文件解压到 /home/sunny/
-o:不提示的情况下覆盖文件；
-d:-d /home/sunny 指明将文件解压缩到/home/sunny目录下；

### 3.其他
```
zip -d myfile.zip smart.txt
```
删除压缩文件中smart.txt文件
```
zip -m myfile.zip ./rpm_info.txt
```
向压缩文件中myfile.zip中添加rpm_info.txt文件

# `tar`

### 1.压缩当前目录下文件夹/文件test到test.tar.gz:
```
tar -zcvf test.tar.gz test
```

### 2.解压缩当前目录下的file.tar.gz到file:
```
 tar -zxvf file.tar.gz
```

### 3.在不解压的情况下查看压缩包的内容：
```
tar -tf test.tar.gz
```

### 4.参数详解
* 五个命令中必选一个
```
-c: 建立压缩档案
-x：解压
-t：查看内容
-r：向压缩归档文件末尾追加文件
-u：更新原压缩包中的文件
```
* 这几个参数是可选的
```
-z：有gzip属性的
-j：有bz2属性的
-Z：有compress属性的
-v：显示所有过程
-O：将文件解开到标准输出
```
* -f必选参数
```
-f: 使用档案名字，这个参数是最后一个参数，后面只能接档案名。
```
