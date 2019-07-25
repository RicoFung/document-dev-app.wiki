### bin/logstash-test.conf
```
input {
    file {
        path => ["/home/test.log"]
        start_position => "beginning"
        sincedb_path => "/dev/null"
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
