# Workshop [Logstash](https://www.elastic.co/downloads/logstash)

## 1. Input file
```
{
    "@timestamp": [
        "2025-10-27T03:45:27.139Z"
    ],
    "@version": [
        "1"
    ],
    "@version.keyword": [
        "1"
    ],
    "BeginTime": [
        "2025-10-27T03:45:26.000Z"
    ],
    "DestinationIP": [
        "10.0.7.170"
    ],
    "DestinationIP.keyword": [
        "10.0.7.170"
    ],
    "DestinationPort": [
        3001
    ],
    "EndTime": [
        "2025-10-27T03:45:26.000Z"
    ],
    "Host": [
        "Internal Zone Node2"
    ],
    "host.ip": [
        "10.0.254.35"
    ],
    "host.ip.keyword": [
        "10.0.254.35"
    ],
    "Host.keyword": [
        "Internal Zone Node2"
    ],
    "log.syslog.facility.code": [
        0
    ],
    "log.syslog.priority": [
        0
    ],
    "log.syslog.severity.code": [
        0
    ],
    "message": [
        "SystemTime=Oct 27 03:45:26 ,Host=Internal Zone Node2,Protocol=tcp,SourceIP=10.6.5.56,SourcePort=64811,DestinationIP=10.0.7.170,DestinationPort=3001,BeginTime=2025-10-27T10:45:26+07:00,EndTime=2025-10-27T10:45:26+07:00,SendPackets=0,SendBytes=0,RecievePackets=0,RecieveBytes=0,SecurityPolicy=default,status=default-policy-deny,time=1000"
    ],
    "message.keyword": [
        "SystemTime=Oct 27 03:45:26 ,Host=Internal Zone Node2,Protocol=tcp,SourceIP=10.6.5.56,SourcePort=64811,DestinationIP=10.0.7.170,DestinationPort=3001,BeginTime=2025-10-27T10:45:26+07:00,EndTime=2025-10-27T10:45:26+07:00,SendPackets=0,SendBytes=0,RecievePackets=0,RecieveBytes=0,SecurityPolicy=default,status=default-policy-deny,time=1000"
    ],
    "path": [
        "syslog from 10.0.254.35"
    ],
    "path.keyword": [
        "syslog from 10.0.254.35"
    ],
    "Protocol": [
        "tcp"
    ],
    "Protocol.keyword": [
        "tcp"
    ],
    "RecieveBytes": [
        0
    ],
    "RecievePackets": [
        0
    ],
    "SecurityPolicy": [
        "default"
    ],
    "SecurityPolicy.keyword": [
        "default"
    ],
    "SendBytes": [
        0
    ],
    "SendPackets": [
        0
    ],
    "service.type": [
        "system"
    ],
    "service.type.keyword": [
        "system"
    ],
    "SourceIP": [
        "10.6.5.56"
    ],
    "SourceIP.keyword": [
        "10.6.5.56"
    ],
    "SourcePort": [
        64811
    ],
    "status": [
        "default-policy-deny"
    ],
    "status.keyword": [
        "default-policy-deny"
    ],
    "SystemTime": [
        "Oct 27 03:45:26 "
    ],
    "SystemTime.keyword": [
        "Oct 27 03:45:26 "
    ],
    "tags": [
        "process_live",
        "syslog",
        "_grokparsefailure_sysloginput"
    ],
    "tags.keyword": [
        "process_live",
        "syslog",
        "_grokparsefailure_sysloginput"
    ],
    "time": [
        "1000"
    ],
    "time.keyword": [
        "1000"
    ],
    "type": [
        "syslog"
    ],
    "type.keyword": [
        "syslog"
    ],
    "_id": "ua7FI5oBc9lTuEmCWBeC",
    "_ignored": [
        "message.keyword"
    ],
    "_index": "huaweifirewall-2025.10.27",
    "_score": null
}

```

## 2. hello.conf
```
input {
    stdin {}
}

output {
    stdout { codec => rubydebug }
}
```

## 3. hello.conf
* [Input with file](https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-file)
```
input {
    file {
        path => "/Users/somkiatpuisungnoen/data/slide/elk/elk-2025/software/logstash-9.2.0/sample-data/*.log"
        start_position => "beginning"
    }
}

output {
    stdout { codec => rubydebug }
}
```

## 4. Filter with mutate
* https://www.elastic.co/docs/reference/logstash/plugins/plugins-filters-mutate
```
input {
    file {
        path => "/Users/somkiatpuisungnoen/data/slide/elk/elk-2025/software/logstash-9.2.0-bak/sample-data/*.log"
        start_position => "beginning"
    }
}


filter {
    json {
        source => "message"
    }
    mutate {
        add_field => { "demo" => "1234" }
        rename => { "[log][file][path]" => "my_file_path" }
        remove_field => [ "message", "event", "tags.keyword", "tags", "message.keyword" ]
    }
}

output {
    stdout {  }
}
```