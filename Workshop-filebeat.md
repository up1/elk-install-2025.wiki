
## 1. Data
```
127.0.0.1 - - [28/Oct/2025:14:12:23 +0000] "GET /login HTTP/1.1" 200 532 "-" "Mozilla/5.0"
192.168.1.10 - - [28/Oct/2025:14:12:28 +0000] "POST /api/auth HTTP/1.1" 401 210 "-" "curl/8.4.0"
10.0.0.5 - - [28/Oct/2025:14:12:45 +0000] "GET /dashboard HTTP/1.1" 302 1234 "https://app.example.com/" "Mozilla/5.0 (Windows NT 10.0)"
```

## 2. File beat pipeline (filebeat.yml)
```
filebeat.inputs:
 - type: filestream
   enabled: true
   id: demo-stream
   paths:
    - /Users/somkiatpuisungnoen/data/slide/elk/elk-2025/software/filebeat-9.2.0-darwin-aarch64/sample-data/*.log
   prospector.scanner.fingerprint:
    enabled: false
    offset: 0
    length: 1024
output.logstash:
  hosts: ["localhost:5044"]
#output.console:
#  pretty: true
```

Run
```
$filebeat -e -c filebeat.yml -d "publish"
```

## 3. Create pipeline in Logstash

```
input {
    beats {
        port => "5044"
    }
}

output {
    stdout { codec => rubydebug }
}
```
