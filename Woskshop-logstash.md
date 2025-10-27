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

## 8. Parse Log with Exception

### 8.1 Data
```
Oct 27, 2025 9:53:00 PM ExceptionLogExample main
SEVERE: An error occurred while reading the file.
java.io.FileNotFoundException: nonExistentFile.txt (No such file or directory)
	at java.base/java.io.FileInputStream.open0(Native Method)
	at java.base/java.io.FileInputStream.open(FileInputStream.java:216)
	at java.base/java.io.FileInputStream.<init>(FileInputStream.java:157)
	at java.base/java.io.FileInputStream.<init>(FileInputStream.java:111)
	at java.base/java.io.FileReader.<init>(FileReader.java:60)
	at ExceptionLogExample.readFile(ExceptionLogExample.java:23)
	at ExceptionLogExample.main(ExceptionLogExample.java:14)
Oct 27, 2025 9:53:00 PM Normal main1
Oct 27, 2025 9:53:00 PM Normal main2

```

### 8.2 Pipeline
```
input {
    file {
        path => "/Users/somkiatpuisungnoen/data/slide/elk/elk-2025/software/logstash-9.2.0-bak/sample-data/error.log"
        start_position => "beginning"
        # Multiline at INPUT to avoid cross-worker mixing
        codec => multiline {
            # A new event starts when a header line like:
            # "Oct 27, 2025 9:53:00 PM ExceptionLogExample main" appears.
            pattern => "^(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec) \d{1,2}, \d{4} \d{1,2}:\d{2}:\d{2} (?:AM|PM)\b"
            negate  => true
            what    => "previous"
            # Helps flush an event if file ends without a new header
            auto_flush_interval => 2
        }
  }
}

filter {
  # Normalize line endings, just in case
  mutate {
    gsub => ["message", "\r", ""]
  }

  # Parse header + level/message + optional exception + stacktrace
  # The (?m) lets ^ and $ match start/end of each line within the multiline message.
  grok {
    break_on_match => true
    match => {
      "message" => [
        # Full form: header line, level line, exception line, then stack frames
        '(?m)^(?<header>%{MONTH:month} %{MONTHDAY:day}, %{YEAR:year} %{TIME:time} %{WORD:ampm} %{JAVACLASS:class} %{WORD:method})\n%{LOGLEVEL:level}: %{GREEDYDATA:log_message}\n%{JAVACLASS:exception_type}: %{GREEDYDATA:exception_message}(?:\n(?<stacktrace>(?:\tat .+\n?)+))?$',

        # If there’s NO explicit "Exception:" line (rare), still capture header + level/message
        '(?m)^(?<header>%{MONTH:month} %{MONTHDAY:day}, %{YEAR:year} %{TIME:time} %{WORD:ampm} %{JAVACLASS:class} %{WORD:method})\n%{LOGLEVEL:level}: %{GREEDYDATA:log_message}(?:\n(?<stacktrace>(?:\tat .+\n?)+))?$',

        # Header only (fallback)
        '^(?<header>%{MONTH:month} %{MONTHDAY:day}, %{YEAR:year} %{TIME:time} %{WORD:ampm} %{JAVACLASS:class} %{WORD:method})$'
      ]
    }
  }

  # Derive a single parseable timestamp from the header parts
  mutate {
    add_field => {
      "timestamp" => "%{month} %{day}, %{year} %{time} %{ampm}"
    }
    # Clean up
    remove_field => ["host","@version"]
  }

  # Convert to @timestamp
  date {
    match  => [ "timestamp", "MMM dd, yyyy hh:mm:ss a" ]
    target => "@timestamp"
    # timezone can be set if your logs are local time; example:
    # timezone => "Asia/Bangkok"
  }

  # Optional: split stacktrace into an array of frames (keeps original too)
  if [stacktrace] {
    mutate {
      add_field => { "stacktrace_raw" => "%{stacktrace}" }
    }
    # Extract just the "at ..." lines into an array
    ruby {
      code => '
        st = event.get("stacktrace")
        if st.is_a?(String)
          frames = st.split("\n").select { |l| l.start_with?("\tat ") }.map { |l| l.strip }
          event.set("stack_frames", frames) unless frames.empty?
        end
      '
    }
  }
}

output {
    stdout {  }
}
```
