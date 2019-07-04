### 升级
参考：[https://blog.csdn.net/jeikerxiao/article/details/83628833](https://blog.csdn.net/jeikerxiao/article/details/83628833)

### 异常
Q1:
```
/usr/lib/python2.7/site-packages/requests/__init__.py:80: RequestsDependencyWarning: urllib3 (1.22) or chardet (2.2.1) doesn't match a supported version! RequestsDependencyWarning)
```
A1:
```
pip uninstall urllib3
pip uninstall chardet
pip install requests
```