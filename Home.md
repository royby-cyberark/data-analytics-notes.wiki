# Processing

## Kinesis Streams

* Data retention is 24 hours by default, can go up to 7 days, one year (long term retention)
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

* ProvisionedThroughputExceeded
  * Retries with backoff
  * scale (more shards)
  * Ensure partition key is a good one

* Classic Consumer Limits
  * Each shard 2 mb total aggregated throughput 
  * GetRecords returns up to 10mb of data, then throttled for 5 seconds, or up to 10k records
  * max 5 GetRecords api calls / shard / second = 200ms latency
 
* Enhanced fan-out Consumer Limits
  * 2mb/s throughput per consumer per shard -> e.g. 20 consumers will get 40mb/s aggregated
  * no 2mb/s limit!
  * reduced latency ~70mb
  * default limit of 5 consumers/stream 

## Kinesis Firehose
* buffer size 1-128mb, time: 60-900sec
* Producers: SDK, Kinesis agent, KDS, Cloudwatch logs+events, IoT rule actions

## SQS
* default retention 4d, up to 14d
* no max queue size
* < 10ms latency
* up to 256k message (can point to s3)
* delayed deliver
* visibility timeout: min 0, default 30 sec, max 12 hr
* 10,000s messages/sec

### SQS FIFO
* no dups, in order
* 3000 messages/sec w/ batching, 300/sec without batching


### SQS Securty
* supports SSE, with customer key. only body, not metadata

## Direct Connect (DX)
* Provides a dedicated private connection from a remote network to your VPC
* You need to setup a Virtual Private Gateway on your VPC
* Dedicated connection: 1Gbps and 10 Gbps capacity
* Hosted Connections: 50Mbps, 500 Mbps, to 10 Gbps
* Lead times are often longer than 1 month to establish a new connection

## Snow family
* If more than week, use snowX to transfer data
* snowcone - 8TB, up to 24TB
* snowball edge - 80TB, up to petabygtes
* snowmobile < 100PB, up to exabytes, offline

## Amazon Managed Streaming for Apache Kafka (Amazon MSK)
* multi AZ, up to 3 for HA
* data on ebs
* default message size 1mb, up to 10mb
* AuthN, AuthZ:
  * Mutual TLS - AuthN, + Kafka ACLs (AuthZ)
  * SASL/SCRAM (AuthN) + Kafka ACLs (AuthZ) - username/password
  * IAM Access Control - AuthN, AuthZ

* KDS vs MSK:
  * 1mb smg limit VS 1mb default up to 10mb
  * data streams with shards VS Kafaka topics with partitions
  * shard splitting, merging VS only add partitions to a topic
  * TLS in flights VS TLS or Plaintext
  * KMS at rest for both
  * Security: IAM for all vs the MSK stuff







