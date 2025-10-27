# Workshop ELK stack on Ubuntu
* Elasticsearch
* Kibana
* Logstash
* Filebeat
* RabbitMQ

## Flow
```
Log file <-- Filebeat --> Logstash --> RabbitMQ --> Logstash --> Elasticsearch <-- Kibana
```