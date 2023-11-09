https://kafka.apache.org/documentation/#quickstart

### Run on kafka-demo vm-broker instance
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
```

#### Get Kafka
```
wget https://dlcdn.apache.org/kafka/3.6.0/kafka_2.13-3.6.0.tgz
tar -xzf kafka_2.13-3.6.0.tgz
cd kafka_2.13-3.6.0
```

#### Get Java
```
sudo apt update
sudo apt install default-jre
java -version
```
Output
```
openjdk version "17.0.8.1" 2023-08-24
OpenJDK Runtime Environment (build 17.0.8.1+1-Ubuntu-0ubuntu123.04)
OpenJDK 64-Bit Server VM (build 17.0.8.1+1-Ubuntu-0ubuntu123.04, mixed mode, sharing)
```

#### Start the Kafka Environment
Kafka with ZooKeeper
```
bin/zookeeper-server-start.sh config/zookeeper.properties
```

New terminal
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
cd kafka_2.13-3.6.0
bin/kafka-server-start.sh config/server.properties
```

#### Create a topic to store your events
New terminal
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
cd kafka_2.13-3.6.0
bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server localhost:9092
```
Output
```
Created topic quickstart-events.
```

#### Describe topic
```
bin/kafka-topics.sh --describe --topic quickstart-events --bootstrap-server localhost:9092
```

#### Write Some Events Into The Topic
```
bin/kafka-console-producer.sh --topic quickstart-events --bootstrap-server localhost:9092
First event
Second event
Final event
```
Hit Ctrl-C

#### Read The Events
```
bin/kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server localhost:9092
```
Output
```
First event
Second event
Final event
```

### Import/export Your Data As Streams Of Events With Kafka Connect
```
vi config/connect-standalone.properties
> echo "plugin.path=libs/connect-file-3.6.0.jar"
```

#### Create seed data
```
echo -e "foo\nbar" > test.txt
```

#### Start two connectors
```
bin/connect-standalone.sh config/connect-standalone.properties \
config/connect-file-source.properties \
config/connect-file-sink.properties
```

Verify data delivered
New terminal
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
cd kafka_2.13-3.6.0
more test.sink.txt
```
Output
```
foo
bar
```

#### Use consumer to check data in topic
```
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic connect-test --from-beginning
```
Output
```
{"schema":{"type":"string","optional":false},"payload":"foo"}
{"schema":{"type":"string","optional":false},"payload":"bar"}
^CProcessed a total of 2 messages
```

#### Observe delivery
New terminal
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
cd kafka_2.13-3.6.0
echo Another line>> test.txt
Output in consumer
{"schema":{"type":"string","optional":false},"payload":"foo"}
{"schema":{"type":"string","optional":false},"payload":"bar"}
{"schema":{"type":"string","optional":false},"payload":"Another line"}
```

Stop all processes


### Minio integration
#### Start kafka with ZooKeeper
Terminal 1
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
cd ~/kafka_2.13-3.6.0 && bin/zookeeper-server-start.sh config/zookeeper.properties
```

Terminal 2
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
cd ~/kafka_2.13-3.6.0 && bin/kafka-server-start.sh config/server.properties
```

Create a topic
Terminal 3
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
cd ~/kafka_2.13-3.6.0 && bin/kafka-topics.sh --create --topic minio-events --bootstrap-server localhost:9092
```
Output
```
Created topic minio-events.
```

#### Start consuming events
```
bin/kafka-console-consumer.sh --topic minio-events --from-beginning --bootstrap-server localhost:9092
```

### Minio Integration
Terminal 3
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
```

#### Make certs
```
mkdir -p $HOME/.minio/certs
cd $HOME/.minio/certs
wget https://github.com/minio/certgen/releases/latest/download/certgen-linux-amd64
chmod +x certgen-linux-amd64
./certgen-linux-amd64 -host "127.0.0.1"
cd $HOME 
```

#### Install and run minio
```
wget https://dl.min.io/server/minio/release/linux-amd64/minio
chmod +x minio
CI=on ./minio server /tmp/data --certs-dir $HOME/.minio/certs --address :9000 --console-address :9090
```

#### Install mc and configure kafka
Terminal 4
```
ssh -p 20058 ubuntu@65.49.37.22 -o "ServerAliveInterval=5" -o "ServerAliveCountMax=100000" -o "StrictHostKeyChecking=off"
mkdir ~/mc && cd ~/mc && wget https://dl.min.io/client/mc/release/linux-amd64/mc
chmod +x mc
./mc alias set minio-kafka https://kafka-demo.lab.min.dev:9000 minioadmin minioadmin
```

#### Add the Kafka Endpoint to MinIO
```
./mc admin config set minio-kafka/ notify_kafka:PRIMARY \
   brokers="127.0.0.1:9092" \
   topic="minio-events" \
   queue_dir="/tmp/minio/events" \
   queue_limit="10" \
   comment="initial"
```

#### Obtain ARN from minio startup or from `./mc admin info --json minio-kafka`
```
SQS ARNs: arn:minio:sqs::PRIMARY:kafka 
OR
./mc admin info --json minio-kafka
```

#### Create bucket in UI
```
kafka-demo
```

#### Configure bucket notifications
```
./mc event add minio-kafka/kafka-demo-tls arn:minio:sqs::PRIMARY:kafka --event "put,delete,get,replica,ilm,scanner"
```
Output
```
Successfully added arn:minio:sqs::PRIMARY:kafka
```
OR in UI
<img width="1728" alt="image" src="https://github.com/allanrogerr/public/assets/16472240/5e6c5cc3-b072-4d0d-9d70-82baa36eabc1">


#### Modify bucket and observe events in Terminal 3 e.g.
```
{"EventName":"s3:ObjectCreated:Put","Key":"kafka-demo/pics/13831046844_5421608d78_o.jpg","Records":[{"eventVersion":"2.0","eventSource":"minio:s3","awsRegion":"","eventTime":"2023-11-08T05:27:31.037Z","eventName":"s3:ObjectCreated:Put","userIdentity":{"principalId":"minioadmin"},"requestParameters":{"principalId":"minioadmin","region":"","sourceIPAddress":"73.241.137.176"},"responseElements":{"x-amz-id-2":"dd9025bab4ad464b049177c95eb6ebf374d3b3fd1af9251148b658df7ac2e3e8","x-amz-request-id":"17958E9FB4CC6E6D","x-minio-deployment-id":"c0d5bf4f-8513-436d-a9ba-11cb11349220","x-minio-origin-endpoint":"https://10.212.97.192:9000"},"s3":{"s3SchemaVersion":"1.0","configurationId":"Config","bucket":{"name":"kafka-demo","ownerIdentity":{"principalId":"minioadmin"},"arn":"arn:aws:s3:::kafka-demo"},"object":{"key":"pics%2F13831046844_5421608d78_o.jpg","size":2339314,"eTag":"9072c72d7571ae7ebbeee27f005f8655","contentType":"image/jpeg","userMetadata":{"content-type":"image/jpeg"},"sequencer":"17958E9FB79C6220"}},"source":{"host":"73.241.137.176","port":"","userAgent":"MinIO (linux; amd64) minio-go/v7.0.64 MinIO Console/(dev)"}}]}
```