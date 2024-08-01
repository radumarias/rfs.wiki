We can use Kafka to communicate with data nodes, each data node will have its own topic. This is similar to Actor pattern.

Alternatively we can communicate directly with gRPC but this could create congestion.

When user uploads a file the master split the file in shards and distribute the shards and replicas to data nodes. Then data nodes use DHT and BitTorrent to sync the shards saving the status to tikv.
In order for coordinator to catch cases when a data node goes does down we keep a queue of ongoing sync tasks and periodically check in there the status and if a data node is down it allocate the replica to another node.