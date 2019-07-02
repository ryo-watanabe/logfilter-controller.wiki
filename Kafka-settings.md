## kafka elasticsearch connector config
```
{
    "connector.class": "io.confluent.connect.elasticsearch.ElasticsearchSinkConnector",
    "tasks.max": "1",
    "topics": "test-elasticsearch-sink",
    "topic.index.map": "test-elasticsearch-sink:<elasticsearch_sink-{now/d}>",
    "key.ignore": "true",
    "schema.ignore": "true",
    "connection.url": "http://elasticsearch.local:9200",
    "type.name": "kafka-connect",
    "name": "elasticsearch-sink"
}
```
## Fluentbit kafka output
```
[OUTPUT]
    Name        kafka
    Match       *
    Brokers     192.168.1.3:9092
    Topics      test
```