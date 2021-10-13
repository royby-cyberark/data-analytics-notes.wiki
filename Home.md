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
  * KPL
  * Kinesis Agent
  * CloudWatch logs, AWS IoT, Kinesis Data Analytics
  * 3rd party: Spark, Log4J, Flume, Kafka connect, NiFi

* ProvisionedThroughputExceeded
  * Retries with backoff
  * scale (more shards)
  * Ensure partition key is a good one

* 
