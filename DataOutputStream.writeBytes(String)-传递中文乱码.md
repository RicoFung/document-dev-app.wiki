```
out.writeBytes("中文");
```
改为
```
out.write("中文".toString().getBytes());
```
### 参考：
http://www.cnblogs.com/f91og/p/6817604.html

https://blog.csdn.net/xidianliuy/article/details/51579071