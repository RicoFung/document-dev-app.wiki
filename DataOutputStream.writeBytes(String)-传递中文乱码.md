```
out.writeBytes("中文");
```
改为
```
out.write("中文".toString().getBytes());
```