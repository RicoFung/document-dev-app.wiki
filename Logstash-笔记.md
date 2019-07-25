### 配置文件（/安装路径/bin/logstash-*.conf）

[Guide说明文档](https://www.elastic.co/guide/en/logstash/current/index.html)
```
input {
    file {
        path => ["/home/test.log"]
        start_position => "beginning"
        sincedb_path => "/dev/null"
        #设置多长时间扫描目录，发现新文件
        discover_interval => 5
        #设置多长时间检测文件是否修改
        stat_interval => "1 s"
    }
}

output {
    gelf {
        host => "10.12.203.103"
        port => 12201
        protocol => "UDP"
        custom_fields => {
            "application" => "IPOS-PLUS"
            "environment" => "DEV"
        }
        level => ["INFO"]
    }
  #elasticsearch {
    #hosts => ["10.12.203.103:12201"]
    #index => "%{[@metadata][beat]}-%{[@metadata][version]}-%{+YYYY.MM.dd}"
    #user => "elastic"
    #password => "changeme"
  #}
  #stdout { codec => rubydebug}
}
```

### 执行
```
/home/logstash/logstash-7.2.0/bin/logstash -f /home/logstash/logstash-7.2.0/config/logstash-*.conf
```

### 插件-更换Gemfile镜像源
```
vi /home/logstash/logstash-7.2.0/Gemfile
```
将 source "https://rubygems.org" 改为：source "https://gems.ruby-china.com"

### 插件-列出可用插件
```
/home/logstash/logstash-7.2.0/bin/logstash-plugin list
```

### 插件-安装
```
/home/logstash/logstash-7.2.0/bin/logstash-plugin install logstash-output-gelf
```
