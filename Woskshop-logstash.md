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

## 5. App log
* Unstructure log to structured log


### 5.1 log file
```
2025-09-21 16:42:22,012 INFO com.BillPaymentService.dao.EdlDao [75] InquiryBalance EDL !!! [CR9Y04VRZS]
2025-09-21 16:42:22,013 INFO com.BillPaymentService.dao.EdlDao [76] Request Time: 2025-09-21 16:42:22 [CR9Y04VRZS]
2025-09-21 16:42:22,013 INFO com.BillPaymentService.dao.EdlDao [77] Request Message: {"consumerNo":"00091906","providerCode":"EDL_LAUNGPRABANG","userRequest":"BCELONE","exSource":"BCELONE","action":"INQ","xRef":"KLHLTI3OPCOS"} [CR9Y04VRZS]
```

### 5.2 Create new pipeline with logstash
```
input {
    file {
        path => "/Users/somkiatpuisungnoen/data/slide/elk/elk-2025/software/logstash-9.2.0-bak/sample-data/app-log.txt"
        start_position => "beginning"
    }
}

filter {
    mutate {
        gsub => [ "message", "\r", "" ]
    }

    grok {
        match => [
            "message",
                "^(?<log_timestamp>%{YEAR}-%{MONTHNUM}-%{MONTHDAY} %{TIME}(?:[.,]\d+)) %{LOGLEVEL:log_level} %{JAVACLASS:logger} \[%{INT:source_line}\] %{GREEDYDATA:log_body} \[%{DATA:correlation_id}\]$"
        ]
        tag_on_failure => ["grok_header_fail"]
    }

    # Request Time: 2025-09-21 16:42:22
    # grok {
    #     match => [
    #     "log_body",
    #     "^Request Time:\s*%{TIMESTAMP_ISO8601:request_time}$"
    #     ]
    #     tag_on_failure => []
    # }

    # # Request Message: {...json...}
    grok {
        match => [
        "log_body",
        "^Request Message:\s*%{GREEDYDATA:request_json}$"
        ]
        tag_on_failure => []
    }

    json {
        source => "request_json"
        target => "doc"
    }

    # # Response EDL INQ: {...json...}
    # grok {
    #     match => [
    #     "log_body",
    #     "^Response EDL INQ:\s*%{GREEDYDATA:response_json}$"
    #     ]
    #     tag_on_failure => []
    # }

    # # remove if grok_header_fail
    # if "grok_header_fail" in [tags] {
    #     drop { }
    # }
}

output {
    stdout {  }
}
```

## 6. CSV + Key-value data

### 6.1 Data
```
"Oct 27, 2025 @ 10:59:41.479","SystemTime=Oct 27 03:59:41 ,Host=Card,Protocol=udp,SourceIP=10.1.12.202,SourcePort=39449,DestinationIP=192.168.131.234,DestinationPort=53,BeginTime=2025-10-27T10:59:06+07:00,EndTime=2025-10-27T10:59:06+07:00,SendPackets=1,SendBytes=71,RecievePackets=1,RecieveBytes=157,SecurityPolicy=Allow-IBS-Zone-To-Any,status=aged-out,time=1000"
```

### 6.2 Pipeline
```
input {
    file {
        path => "/Users/somkiatpuisungnoen/data/slide/elk/elk-2025/software/logstash-9.2.0-bak/sample-data/*.csv"
        start_position => "beginning"
    }
}

filter {
    csv {
        separator => ","
        columns => [ "log_time", "data" ]
    }

    # Remove spaces before parsing
    # mutate {
    #     gsub => ["data", "\s+", ""]
    # }

    kv {
        source => "data"
        field_split => ","
        value_split => "="
    }

    # Convert fields to appropriate data types
    mutate {
        convert => {
        "SourcePort" => "integer"
        "DestinationPort" => "integer"
        "SendPackets" => "integer"
        "SendBytes" => "integer"
        "RecievePackets" => "integer"
        "RecieveBytes" => "integer"
        "time" => "integer"
        }
    }

    # mutate {
    #     remove_field => [ "message", "event"]
    # }
}

output {
    stdout {  }
}
```

## 7. Output to Elasticsearch
```
input {
    file {
        path => "/Users/somkiatpuisungnoen/data/slide/elk/elk-2025/software/logstash-9.2.0-bak/sample-data/*.csv"
        start_position => "beginning"
    }
}

filter {
    csv {
        separator => ","
        columns => [ "log_time", "data" ]
    }

    # Remove spaces before parsing
    # mutate {
    #     gsub => ["data", "\s+", ""]
    # }

    kv {
        source => "data"
        field_split => ","
        value_split => "="
    }

    # Convert fields to appropriate data types
    mutate {
        convert => {
        "SourcePort" => "integer"
        "DestinationPort" => "integer"
        "SendPackets" => "integer"
        "SendBytes" => "integer"
        "RecievePackets" => "integer"
        "RecieveBytes" => "integer"
        "time" => "integer"
        }
    }

    # mutate {
    #     remove_field => [ "message", "event"]
    # }
}

output {
    stdout {  }
    elasticsearch {
        hosts => ["https://127.0.0.1:9200"]
        index => "hello-logstash"
        ssl_enabled => true
        user => "elastic"
        password => "kzS*ZnCqVAwRRnDfi6*E"
        ssl_certificate_authorities => 'http_ca.crt' # Cert from ES
    }
}
```
