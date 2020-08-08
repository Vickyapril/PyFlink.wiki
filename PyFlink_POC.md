**# Welcome to the PyFlink wiki!**
Apache Flink streaming is a distributed stream processing system supporting high fault-tolerance.

In our pipeline we use two technologies (Kafka & Flink) to build a pipeline. We use Kafka as a source (Data producer) and a database (DB) as a sink (Save Data)

![P2](https://user-images.githubusercontent.com/50442839/89716344-6b898b80-d9ac-11ea-91f7-97d665534c0d.png)


Kafka
 The following steps, in Kafka Source, are
Install and launch Kafka locally
Start the Zoo-Keeper
Start the Kafka broker which acts as Kafka server
Create a Kafka topic
Connect to the Kafka topic
Start the Kafka producer (To enter the data)

Flink 
Apache Flink allows a real-time stream processing technology. The framework allows using multiple third-party systems as stream sources or sinks.
In Flink – there are various connectors available :
Apache Kafka (source/sink)
Apache Cassandra (sink)
Amazon Kinesis Streams (source/sink)
Elasticsearch (sink)
Hadoop FileSystem (sink)
RabbitMQ (source/sink)
Apache NiFi (source/sink)
Twitter Streaming API (source)

The following steps, in Flink, are 

Create a Stream Execution Environment
Add source with Flink Kafka consumer
Set the three parameters below
Name of the topic

Deserializer
Properties òbject
The Properties object are
Boot strap servers
Zookeeper connect
Group id - for the consumer group
Topic - Name of the Topic