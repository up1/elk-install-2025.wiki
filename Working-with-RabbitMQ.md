# Working with RabbitMQ
* RabbitMa
* Logstash
* Filebeat

## 1. Install RabbitMQ server
```
$sudo apt update
$sudo apt install rabbitmq-server -y

$sudo systemctl start rabbitmq-server
$sudo systemctl status rabbitmq-server
```

Install RabbitMQ Management Plugin
```
$rabbitmq-plugins directories -s
Plugin archives directory: /usr/lib/rabbitmq/plugins:/usr/lib/rabbitmq/lib/rabbitmq_server-4.0.5/plugins
Plugin expansion directory: /var/lib/rabbitmq/mnesia/rabbit@rabbitmq-plugins-expand
Enabled plugins file: /etc/rabbitmq/enabled_plugins


$export PLUGINS_DIR="/usr/lib/rabbitmq/plugins:/usr/lib/rabbitmq/plugins:/usr/lib/rabbitmq/lib/rabbitmq_server-4.0.5/plugins"
$sudo rabbitmq-plugins enable rabbitmq_management

$sudo systemctl restart rabbitmq-server
```

Access to RabiitMq management
* http://167.172.64.170:15672/


Change config of RabbitMQ = `/etc/rabbitmq/rabbitmq.conf`
```
$vi /etc/rabbitmq/rabbitmq.conf

loopback_users.guest = false

$$sudo systemctl restart rabbitmq-server
```
