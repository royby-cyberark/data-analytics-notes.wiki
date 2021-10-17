.# S3
* max size: 5TB, more than 5GB use multi part upload
* up to 10 tags
* strongly consistent as of dec 2020
* Storage classes
  * Standard - 11 9s durability, 4 9s availability, stands 2 concurrent facility failures, 
  * Standard IA - less frequently accessed, 11 9s, 3 9s availability, As a data store for disaster recovery, backups... 
  * One-zone IA - same but with 1 AZ, data lost if AZ is failed. 99.5% availability, low latency, high throughput, cheaper. Storing secondary backup copies of on-premise data, or storing data you can recreate
  * Intelligent Tiering - moves object around tiers,  3 9s availability
  * Glacier - backup, 0.004/gb/mo + retrieval costs, each item called "archive" up to 40TB, stored in "vaults", min 90 days storage
    * retrieval options: Expedited 1-5 min, std 3-5 hrs, bulk 5-12 hrs
  * Glacier Deep-archive - cheaper, min 180 days
    * std (12 hrs)
    * bulk (48 hrs)
* lifecycle rules - per prefix, per tags
* Replication - cross/same region, async, can be in diff accounts
  * must enable versioning
  * no chaining
  *  