## kafka broker config
```
        - name: KAFKA_SSL_KEYSTORE_FILENAME
          value: kafka.broker.keystore.jks
        - name: KAFKA_SSL_KEYSTORE_CREDENTIALS
          value: keystore-creds
        - name: KAFKA_SSL_TRUSTSTORE_FILENAME
          value: kafka.broker.truststore.jks
        - name: KAFKA_SSL_TRUSTSTORE_CREDENTIALS
          value: truststore-creds
        - name: KAFKA_SSL_KEY_CREDENTIALS
          value: key-creds
        - name: KAFKA_SECURITY_INTER_BROKER_PROTOCOL
          value: PLAINTEXT
        - name: KAFKA_SSL_ENDPOINT_IDENTIFICATION_ALGORITHM
          value: ' '
        - name: KAFKA_SSL_CLIENT_AUTH
          value: required
        - name: KAFKA_AUTHORIZER_CLASS_NAME
          value: kafka.security.auth.SimpleAclAuthorizer
        - name: KAFKA_LISTENER_SECURITY_PROTOCOL_MAP
          value: SSL:SSL,PLAINTEXT:PLAINTEXT,EXTERNAL:SSL
        - name: KAFKA_ALLOW_EVERYONE_IF_NO_ACL_FOUND
          value: "true"
```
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
curl -XPOST -H "Content-type: application/json" http://confluent-cp-kafka-connect:8083/connectors -d @elasticsearch-sink.json

{
  "name": "elasticsearch-sink",
  "config": {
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