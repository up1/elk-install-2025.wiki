## 1. Steps to Configure ILM for Deleting Indices Older Than 7 Days
* To automatically delete Elasticsearch indices older than 7 days, utilize Index Lifecycle Management (ILM)
* ILM policies define the lifecycle of an index, including when it should be deleted

```
PUT _ilm/policy/delete_after_7_days
{
  "policy": {
    "phases": {
      "delete": {
        "min_age": "7d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}

GET _ilm/policy/delete_after_7_days

PUT _index_template/my_log_template
{
  "index_patterns": [
    "logstash-*"
  ],
  "template": {
    "settings": {
      "index.lifecycle.name": "delete_after_7_days",
      "index.lifecycle.rollover_alias": "logstash-write"
    }
  },
  "priority": 500
}

GET _ilm/policy/delete_after_7_days


PUT logstash-000001/_doc/1
{
  "name": "001"
}

PUT logstash-000002/_doc/1
{
  "name": "002"
}

GET _ilm/policy/delete_after_7_days


```

## 2. Setup in Libana
* Stack management
  * Index Lifecycle Policies
  * Snapshot and Restore