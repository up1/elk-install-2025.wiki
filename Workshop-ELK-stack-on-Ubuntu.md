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

## 1. Update packages in Ubuntu
```
$apt-get update && apt dist-upgrade -y && apt-get install -y vim curl zip gnupg gpg
```

## 2. Install Elasticsearch
```
$wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo gpg --dearmor -o /usr/share/keyrings/elasticsearch-keyring.gpg
$echo "deb [signed-by=/usr/share/keyrings/elasticsearch-keyring.gpg] https://artifacts.elastic.co/packages/9.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-9.x.list

$apt-get update
$apt-get install -y apt-transport-https
```

Start Elasticsearch server
```
$apt-get install -y elasticsearch
```

Copy results after installed
```
--------------------------- Security autoconfiguration information ------------------------------

Authentication and authorization are enabled.
TLS for the transport and HTTP layers is enabled and configured.

The generated password for the elastic built-in superuser is : qIF86RaQKwz1ZsQ9o6pH

If this node should join an existing cluster, you can reconfigure this with
'/usr/share/elasticsearch/bin/elasticsearch-reconfigure-node --enrollment-token <token-here>'
after creating an enrollment token on your existing cluster.

You can complete the following actions at any time:

Reset the password of the elastic built-in superuser with 
'/usr/share/elasticsearch/bin/elasticsearch-reset-password -u elastic'.

Generate an enrollment token for Kibana instances with 
 '/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana'.

Generate an enrollment token for Elasticsearch nodes with 
'/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s node'.

-------------------------------------------------------------------------------------------------
### NOT starting on installation, please execute the following statements to configure elasticsearch service to start automatically using systemd
 sudo systemctl daemon-reload
 sudo systemctl enable elasticsearch.service
### You can start elasticsearch service by executing
 sudo systemctl start elasticsearch.service
```

## 3. Config Elasticsearch
```
$cat /etc/elasticsearch/elasticsearch.yml
$vi /etc/elasticsearch/elasticsearch.yml
```

View configuration with security
```
$grep -Ev '^#|^$' /etc/elasticsearch/elasticsearch.yml

path.data: /var/lib/elasticsearch
path.logs: /var/log/elasticsearch
xpack.security.enabled: true
xpack.security.enrollment.enabled: true
xpack.security.http.ssl:
  enabled: true
  keystore.path: certs/http.p12
xpack.security.transport.ssl:
  enabled: true
  verification_mode: certificate
  keystore.path: certs/transport.p12
  truststore.path: certs/transport.p12
cluster.initial_master_nodes: ["es01"]
http.host: 0.0.0.0
```

## 4. Adjust memory of JVM
* RAM = 4g
```
$echo "-Xms4g -Xmx4g" > /etc/elasticsearch/jvm.options.d/jvm-heap.options
```

## 5. Start and enable Elasticsearch to run on system boot
```
$systemctl daemon-reload
$systemctl enable --now elasticsearch

$systemctl status elasticsearch
```

Check status of Elasticsearch with password
```
$curl https://139.59.235.231:9200 --cacert /etc/elasticsearch/certs/http_ca.crt -u elastic

{
  "name" : "es01",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "Y91_4sGYTT2dXBOHSzS8xQ",
  "version" : {
    "number" : "9.2.0",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "25d88452371273dd27356c98598287b669a03eae",
    "build_date" : "2025-10-21T10:06:21.288851013Z",
    "build_snapshot" : false,
    "lucene_version" : "10.3.1",
    "minimum_wire_compatibility_version" : "8.19.0",
    "minimum_index_compatibility_version" : "8.0.0"
  },
  "tagline" : "You Know, for Search"
}
```

Check ports in server
```
$ss -altnp | grep -E "9200|9300"
LISTEN 0      4096   [::ffff:127.0.0.1]:9300            *:*    users:(("java",pid=15389,fd=587))                       
LISTEN 0      4096                    *:9200            *:*    users:(("java",pid=15389,fd=589))                       
LISTEN 0      4096                [::1]:9300         [::]:*    users:(("java",pid=15389,fd=586))   
```

Check log of Elasticsearch
```
$tail -f /var/log/elasticsearch/elasticsearch.log
```

## 6. Install Kibana in another server
* Run step 1 and 2
```
$apt install kibana -y
```

## 7. Config Kibana
```
$vi /etc/kibana/kibana.yml
```

Try to edit
* server.host: "IP"
* server.port: 5601
* elasticsearch.hosts: ["http://es-ip:9200"]
```

## 8. Generate enrollment token of Kibana from Elasticsearch server
```
$/usr/share/elasticsearch/bin/elasticsearch-create-enrollment-token -s kibana
```

Generate password of user=kibana_system
```
$/usr/share/elasticsearch/bin/elasticsearch-reset-password -u kibana_system
```

Generate Kibana Encryption Keys
```
$/usr/share/kibana/bin/kibana-encryption-keys generate

Settings:
xpack.encryptedSavedObjects.encryptionKey: aa744eec406966f1a783cb6f23ccc5dd
xpack.reporting.encryptionKey: e5fe11fb0c78e3786fb466a3c4a07111
xpack.security.encryptionKey: b257eb8f4379a45f8fa4b6d50e2ba5e5
```

Insert these lines into Kibana config file, kibana.yml.
```
echo -e "xpack.encryptedSavedObjects.encryptionKey: aa744eec406966f1a783cb6f23ccc5dd
xpack.reporting.encryptionKey: e5fe11fb0c78e3786fb466a3c4a07111
xpack.security.encryptionKey: b257eb8f4379a45f8fa4b6d50e2ba5e5" >> /etc/kibana/kibana.yml
```

See config
```
$grep -Ev '^#|^$' /etc/kibana/kibana.yml

server.port: 5601
server.host: "0.0.0.0"
elasticsearch.hosts: ["https://139.59.235.231:9200"]
elasticsearch.username: "kibana_system"
elasticsearch.password: "xMEKZNuQGTwwC*WPp3Kl"
elasticsearch.ssl.verificationMode: none
logging:
  appenders:
    file:
      type: file
      fileName: /var/log/kibana/kibana.log
      layout:
        type: json
  root:
    appenders:
      - default
      - file
pid.file: /run/kibana/kibana.pid
xpack.encryptedSavedObjects.encryptionKey: aa744eec406966f1a783cb6f23ccc5dd
xpack.reporting.encryptionKey: e5fe11fb0c78e3786fb466a3c4a07111
xpack.security.encryptionKey: b257eb8f4379a45f8fa4b6d50e2ba5e5
```

## 9. Start Kibana server

Start Kibana
```
$systemctl enable --now kibana
$systemctl restart kibana
$systemctl status kibana
$journalctl -u kibana.service -f

Kibana has not been configured.
Go to http://localhost:5601/?code=016090 to get started.
```








### Reference websites
* https://kifarunix.com/install-elk-stack-9-x-on-ubuntu-24-04/



