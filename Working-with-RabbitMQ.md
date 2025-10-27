# Working with RabbitMQ
* [RabbitMQ](https://www.rabbitmq.com/)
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
  * user=demo
  * pass=xitgmLwmp


Add new user
```
$sudo rabbitmqctl add_user <username> <password>
$sudo rabbitmqctl set_user_tags <username> administrator # or other appropriate tags
$sudo rabbitmqctl set_permissions -p / <username> ".*" ".*" ".*"
```

## 2. Create pipeline on Logstash
* Input = RabbitMQ
  * https://www.elastic.co/docs/reference/logstash/plugins/plugins-inputs-rabbitmq
* Output = RabbitMQ
  * https://www.elastic.co/docs/reference/logstash/plugins/plugins-outputs-rabbitmq


Pipeline 1 = `hello-rabbitmq1.conf`
```
input {
    stdin {  }
}

output {
    stdout {  }
    rabbitmq {
        host => "167.172.64.170"
        port => 5672
        user => "demo"
        password => "xitgmLwmp"
        exchange => "demo_exchange"
        exchange_type => "fanout" # or direct, topic, headers
        persistent => true # Persist messages to disk
        durable => true
    }
}
```

Pipeline 2 = `hello-rabbitmq2.conf`
```
input {
    rabbitmq {
        host => "167.172.64.170"
        port => 5672
        user => "demo"
        password => "xitgmLwmp"
        exchange => "demo_exchange"
        exchange_type => "fanout" # or direct, topic, headers

        queue => "my_log_queue"
        ack => true
        durable => true
    }
}

output {
    stdout {  }
}
```

Run pipelines
```
$./bin/logstash -f hello-rabbitmq1.conf
$./bin/logstash -f hello-rabbitmq2.conf --path.data ./demo2/
```

Check exchange and queue in RabbitMa Management
* http://167.172.64.170:15672/
