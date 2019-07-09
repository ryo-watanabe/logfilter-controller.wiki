## helm install
```
$ helm repo add confluentinc https://confluentinc.github.io/cp-helm-charts/
$ helm repo update
$ helm install confluentinc/cp-helm-charts --name confluent --namespace kafka
```
## ssl certs
kafka-secrets.yaml.template
```
apiVersion: v1
kind: Secret
metadata:
  name: kafka-broker-secrets
  namespace: kafka
type: Opaque
data:
  kafka.broker.truststore.jks: TRUSTSTORE_BASE64
  kafka.broker.keystore.jks: KEYSTORE_BASE64
  truststore-creds: PASSWD_BASE64
  keystore-creds: PASSWD_BASE64
  key-creds: PASSWD_BASE64
```
client-secrets.yaml.template
```
apiVersion: v1
data:
  ca-cert.pem: CA_CERT_BASE64
  cert-signed.pem: CERT_SIGNED_BASE64
  private-key.pem: PRIVATE_KEY_BASE64
kind: Secret
metadata:
  name: kafka-client-cert
  namespace: fluent-bit
type: Opaque
```
run
```
#!/bin/sh

DAYS=3650
PASSWD=kafka1234
IP1=10.10.10.1
IP2=10.10.10.2
IP3=10.10.10.3

#Create server keystore
keytool -keystore kafka.server.keystore.jks -alias localhost -validity $DAYS -genkey -dname "C=JP, L=Setagaya, O=SpwInc CN=kafka.local" -storepass $PASSWD -keypass $PASSWD -ext SAN=ip:$IP1,ip:$IP2,ip:$IP3

#Create CA and truststore
openssl req -new -x509 -keyout ca-key -subj "/C=JP/L=Setagaya/O=SpwInc/CN=kafka.local" -out ca-cert -days $DAYS -passout pass:$PASSWD
keytool -keystore kafka.server.truststore.jks -alias CARoot -import -file ca-cert -storepass $PASSWD -keypass $PASSWD -noprompt
keytool -keystore kafka.client.truststore.jks -alias CARoot -import -file ca-cert -storepass $PASSWD -keypass $PASSWD -noprompt

#Sign server cert and import into keystore
keytool -keystore kafka.server.keystore.jks -alias localhost -certreq -file cert-file -storepass $PASSWD -keypass $PASSWD -noprompt
openssl x509 -req -CA ca-cert -CAkey ca-key -in cert-file -out cert-signed -days $DAYS -CAcreateserial -passin pass:$PASSWD
keytool -keystore kafka.server.keystore.jks -alias CARoot -import -file ca-cert -storepass $PASSWD -keypass $PASSWD -noprompt
keytool -keystore kafka.server.keystore.jks -alias localhost -import -file cert-signed -storepass $PASSWD -keypass $PASSWD -noprompt

#Export private key
keytool -importkeystore -srckeystore kafka.server.keystore.jks -destkeystore kafka.server.keystore.p12 -deststoretype PKCS12 -srcalias localhost -deststorepass $PASSWD -destkeypass $PASSWD -srcstorepass $PASSWD -srckeypass $PASSWD -noprompt
openssl pkcs12 -in kafka.server.keystore.p12 -nocerts -out cert-key -passin pass:$PASSWD -passout pass:$PASSWD

#Kafka broker secrets (ConfigMap)
cp kafka-secrets.yaml.template kafka-secrets.yaml
sed -i "s|TRUSTSTORE_BASE64|$(cat kafka.server.truststore.jks | base64 -w 0)|" kafka-secrets.yaml
sed -i "s|KEYSTORE_BASE64|$(cat kafka.server.keystore.jks | base64 -w 0)|" kafka-secrets.yaml
sed -i "s|PASSWD_BASE64|$(echo -n $PASSWD | base64 -w 0)|g" kafka-secrets.yaml

#Client secrets (ConfigMap)
cp client-secrets.yaml.template client-secrets.yaml
sed -i "s|CA_CERT_BASE64|$(cat ca-cert | base64 -w 0)|" client-secrets.yaml
sed -i "s|CERT_SIGNED_BASE64|$(cat cert-signed | base64 -w 0)|" client-secrets.yaml
sed -i "s|PRIVTE_KEY_BASE64|$(cat cert-key | base64 -w 0)|" client-secrets.yaml
```
create ConfigMap
```
$ kubectl apply -f kafka-secrets.yaml
$ kubectl apply -f client-secrets.yaml
```
## kafka broker config (statefulset yaml)
command:
```
      - command:
        - sh
        - -exc
        - |
          export KAFKA_BROKER_ID=${POD_NAME##*-} && \
          export KAFKA_ZOOKEEPER_CONNECT=${CONFLUENT_CP_ZOOKEEPER_SERVICE_HOST}:2181 && \
          export KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://${POD_IP}:9092,SSL://${POD_IP}:9093,EXTERNAL://${HOST_IP}:$((31090 + ${KAFKA_BROKER_ID})) && \
          exec /etc/confluent/docker/run
```
spec:
```
      hostNetwork: true
```
env:
```
        - name: POD_NAME
          valueFrom:
            fieldRef:
              apiVersion: v1
              fieldPath: metadata.name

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
volumeMounts:
```
        - mountPath: /etc/kafka/secrets
          name: secrets
```
volumes:
```
      - name: secrets
        secret:
          secretName: kafka-broker-secrets
```
## kafka connect config (deployment yaml)
command: (add override)
```
      - command:
        - sh
        - -exc
        - |
          export CONNECT_BOOTSTRAP_SERVERS=${CONFLUENT_CP_KAFKA_SERVICE_HOST}:9092 && \
          exec /etc/confluent/docker/run

```
env:
```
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
curl -XPOST -H "Content-type: application/json" http://confluent-cp-kafka-connect.kafka:8083/connectors -d @elasticsearch-sink.json

{
  "name": "elasticsearch-sink",
  "config": {
    "connector.class": "io.confluent.connect.elasticsearch.ElasticsearchSinkConnector",
    "tasks.max": "1",
    "flush.timeout.ms": "30000",
    "read.timeout.ms": "5000",
    "topics.regex": "es_.*",
    "transforms": "TimestampRouter",
    "transforms.TimestampRouter.type": "org.apache.kafka.connect.transforms.TimestampRouter",
    "transforms.TimestampRouter.topic.format": "${topic}-${timestamp}",
    "transforms.TimestampRouter.timestamp.format": "yyyy.MM.dd",
    "key.ignore": "true",
    "schema.ignore": "true",
    "connection.url": "http://elasticsearch.local:9200",
    "type.name": "kafka-connect",
    "name": "elasticsearch-sink"
  }
}
```
## Fluentbit kafka output
volumeMounts:
```
        - mountPath: /certs
          name: kafka-secrets
```
volumes:
```
      - name: kafka-secrets
        secret:
          secretName: kafka-client-cert
```
config:
```
[OUTPUT]
    Name        kafka
    Match       *
    Timestamp_Format iso8601
    Brokers     10.10.10.1:9093,10.10.10.2:9093,10.10.10.3:9093
    Topics      test-elasticsearch-sink
    rdkafka.ssl.key.location         /certs/private-key.pem
    rdkafka.ssl.certificate.location /certs/cert-signed.pem
    rdkafka.ssl.ca.location          /certs/ca-cert.pem
    rdkafka.ssl.key.password         kafka1234
    rdkafka.security.protocol        ssl
```