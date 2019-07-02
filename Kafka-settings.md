## kafka connect config (deployment yaml)
```
      - env:

        - name: CONNECT_INTERNAL_KEY_CONVERTER
          value: org.apache.kafka.connect.json.JsonConverter
        - name: CONNECT_INTERNAL_VALUE_CONVERTER
          value: org.apache.kafka.connect.json.JsonConverter
        - name: CONNECT_KEY_CONVERTER
          value: org.apache.kafka.connect.json.JsonConverter
        - name: CONNECT_KEY_CONVERTER_SCHEMAS_ENABLE
          value: "false"

        - name: CONNECT_VALUE_CONVERTER
          value: org.apache.kafka.connect.json.JsonConverter
        - name: CONNECT_VALUE_CONVERTER_SCHEMAS_ENABLE
          value: "false"

```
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
    Brokers     164.70.10.26:9093,164.70.7.127:9093,164.70.3.82:9093
    Topics      test-elasticsearch-sink
    rdkafka.ssl.key.location         /certs/private-key.pem
    rdkafka.ssl.certificate.location /certs/cert-signed.pem
    rdkafka.ssl.ca.location          /certs/ca-cert.pem
    rdkafka.ssl.key.password         sslkafka234
    rdkafka.security.protocol        ssl
```