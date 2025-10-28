# Workshop :: Log pipeline

## 1. Log file
```
127.0.0.1 - - [28/Oct/2025:14:12:23 +0000] "GET /login HTTP/1.1" 200 532 "-" "Mozilla/5.0"
192.168.1.10 - - [28/Oct/2025:14:12:28 +0000] "POST /api/auth HTTP/1.1" 401 210 "-" "curl/8.4.0"
10.0.0.5 - - [28/Oct/2025:14:12:45 +0000] "GET /dashboard HTTP/1.1" 302 1234 "https://app.example.com/" "Mozilla/5.0 (Windows NT 10.0)"
```

Code to generate log data
```
import time
import random
from datetime import datetime

ips = ["127.0.0.1", "192.168.1.10", "10.0.0.5", "172.16.0.22"]
methods = ["GET", "POST", "PUT", "DELETE"]
paths = ["/login", "/logout", "/api/auth", "/dashboard", "/profile", "/metrics"]
statuses = [200, 201, 400, 401, 403, 404, 500]
user_agents = [
    "Mozilla/5.0",
    "curl/8.4.0",
    "PostmanRuntime/7.36.1",
    "Go-http-client/1.1"
]

while True:
    log = (
        f'{random.choice(ips)} - - '
        f'[{datetime.now().strftime("%d/%b/%Y:%H:%M:%S +0000")}] '
        f'"{random.choice(methods)} {random.choice(paths)} HTTP/1.1" '
        f'{random.choice(statuses)} {random.randint(100, 5000)} '
        f'"-" "{random.choice(user_agents)}"\n'
    )
    with open("access.log", "a") as f:
        f.write(log)
    time.sleep(random.uniform(0.5, 2))

```

## 2. Filebeat
```
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /path/to/access.log

output.logstash:
  hosts: ["localhost:5044"]
```

Run
```
$filebeat -e -c filebeat.yml
```

## 3. Logstash
```
input {
  beats {
    port => 5044
  }
}

filter {
  grok {
    match => { "message" => "%{COMBINEDAPACHELOG}" }
  }
}

output {
  stdout { codec => rubydebug }
  # Or send to Elasticsearch:
  # elasticsearch { hosts => ["http://localhost:9200"] }
}
```

Run
```
$bin/logstash -f logstash.conf
```