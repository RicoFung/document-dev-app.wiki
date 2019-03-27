### 手动上传jar包
```
mvn deploy:deploy-file -Dfile=ojdbc-8.jar -DgroupId=bs.oracle -DartifactId=ojdbc -Dversion=8 -Dpackaging=jar -Durl=http://nexus.moco.com/repository/e3middleware-libs-mixed

```