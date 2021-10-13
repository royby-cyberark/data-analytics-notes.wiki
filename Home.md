# Kinesis Streams
* low latency streaming ingest at scale
* Real-time processing with scale of throughput
* data is immutable 
* Data retention is 24 hours by default, can go up to 7 days, one year (long term retention)
* reply
* multiple concurrent consumers
* stream = many shards
* Records:
  * key = shard (think about hot shards)
  * blob to to 1mb
  * record key (= shard (think about hot shards))
  * sequence no. uid for record, added by kinesis after ingestion 
* Limits
  * Producer: 1MB/s or 1000 messages/s at write PER SHARD, “ProvisionedThroughputException” otherwise
  * Consumer Classic:
    * 2MB/s at read PER SHARD across all consumers
    * 5 API calls per second PER SHARD across all consumers
  * Consumer Enhanced Fan-Out:
    * 2MB/s at read PER SHARD, PER ENHANCED CONSUMER
    * No API calls needed (push model)

* Producers: 
  * SDK
  * KPL - C++/Java, auto retries, sync/async, batching (aggregate records, collect and write to multiple shards), no compression, must be read with KCP helper lib. 
    * batching - aggregate into one record < 1mb, collection with PutRecords.
    * influence efficiency with delay with RecordMaxBufferedTime (default 100ms)
    * Larger values of RecordMaxBufferedTime results in higher packing
efficiencies and better performance
    * **Applications that cannot tolerate this additional delay may need to use the AWS SDK directly**
    * keeps data if offline
  * Kinesis Agent
    * monitor logs on linux machines and send to kds, java, uses KPL
    * pre processing data
    * file rotation, checkpointing, retries
    * metrics to cloudwatch for monitoring
  * CloudWatch logs, AWS IoT, Kinesis Data Analytics
  * 3rd party: Spark, Log4J, Flume, Kafka connect, NiFi

* ProvisionedThroughputExceeded
  * Retries with backoff
  * scale (more shards)
  * Ensure partition key is a good one

* Consumers
  * SDK
  * KCL (Kinesis client library) - Java but also go, py, ruby, node, .net
    * reads what KPL wrote
    * shard discovery, checkpointing
    * uses dynamodb for coordination and checkpoints (share multiple shards w/ consumers in a group)
       * verify your WCU, RCU or on demand, otherwise it will slow it down.
       * ExpiredIteratorException - increase WCU
  * Kinesis Connector Library: Java, old, deprecated. writes to s3, ES, DDB, Redshift, replace w/ KFH, Lambda
  * 3rd party - spark, log4j appenders, flume, kafka connect
  * kinesis firehose
  * Lambda 
  * Kinesis consumer enhanced fan-out

* Limits
  * Each shard 2 mb total aggregated throughput 
  * GetRecords returns up to 10mb of data, then throttled for 5 seconds, or up to 10k records
  * max 5 GetRecords api calls / shard / second = 200ms latency
 

