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
#  elasticsearch {
#    hosts => ["10.12.203.103:5044"]
    #index => "%{[@metadata][beat]}-%{[@metadata][version]}-%{+YYYY.MM.dd}"
    #user => "elastic"
    #password => "changeme"
#  }
  stdout { codec => rubydebug }
}

```