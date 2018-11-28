# docker-compose.yml
```
version: "3"
services:
  nexus3:
    image: sonatype/nexus3
    container_name: nexus3
    ports:
      - "8081:8081"
    volumes:
      - ./data:/nexus-data
    logging:
      driver: "json-file"
      options:
        max-size: "10k"
        max-file: "10"
    restart: always
```
# setting.xml
```
    <server>
      <id>epo-erp</id>
      <username>dev</username>
      <password>dev123</password>
    </server>
```
# 批处理upload_jar.bat，批量上传jar到nexus
```
@echo off  
:: init params  
set version=1.0.0
set groupId=epo
set artifactIdPrefix=epo-erp
set url=http://10.11.3.81:8081/repository/epo-erp/
set repositoryId=epo-erp  
set deployFile=*.jar  
echo Searching jar file...
rem 启用"延缓环境变量扩充"  
SETLOCAL ENABLEDELAYEDEXPANSION  
for %%f in (%deployFile%) do (  
   set name=%%f  
   set prefixName=!name:.jar=!  
   echo !name! to deploy to %url%  
   rem deploy to server  
  call mvn deploy:deploy-file -DgroupId=%groupId% -DartifactId=epo-!prefixName! -Dversion=%version% -Dpackaging=jar -Dfile=!name! -Durl=%url% -DrepositoryId=%repositoryId%  
)  
  
pause  
```