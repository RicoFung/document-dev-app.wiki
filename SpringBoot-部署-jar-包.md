pom.xml
```
	    <plugins>
	        <plugin>
	            <groupId>org.springframework.boot</groupId>
	            <artifactId>spring-boot-maven-plugin</artifactId>
	        </plugin>
	    </plugins>
```

打包
```
mvn clean package -Puat -Dmaven.test.skip=true
```

cmd
```
java -jar ./XXX.jar
```