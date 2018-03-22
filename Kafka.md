# Read topic with console consumer

```
export JMX_PORT=9999
export KAFKA_HOME=/opt/kafka
export KAFKA_SERVER=kafka:9092
$KAFKA_HOME/bin/kafka-console-consumer.sh --bootstrap-server $KAFKA_SERVER --topic my-topic-name
```

* The JMX_PORT thing may or may not be necessary
* Other args:
    * ```--from-beginning```

# List topics

```
export JMX_PORT=9999
export KAFKA_HOME=/opt/kafka
export ZOOKEEPER_SERVER=zookeeper:2181
$KAFKA_HOME/bin/kafka-topics.sh --zookeeper $ZOOKEEPER_SERVER --list
```