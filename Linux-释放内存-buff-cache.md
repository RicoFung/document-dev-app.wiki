参考：https://www.jianshu.com/p/016f7cf0380d
```
sync
echo 1 > /proc/sys/vm/drop_caches
echo 2 > /proc/sys/vm/drop_caches
echo 3 > /proc/sys/vm/drop_caches
```
```
du -hsx * | sort -rh | head -10
```