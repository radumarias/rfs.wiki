It's possible that in time the disk to get. corrupted and some data to be lost. For such cases replicas helps too, we can uses a consensus to determine which is the correct version of the file and replace the broken one.

Additionally we can use error-correcting codes like https://en.m.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction wish helps recover the data ok some cases.

We can also use Merkle trees [https://en.wikipedia.org/wiki/Merkle_tree] to check file integrity.

We need to have some processes that periodically check the data if it got corrupted. It does that by obtaining a consensus on the Merkle tree of the valid file and comparing it to replicas in all nodes. If a shard ia corrupted it will be replaced by triggering a sync with other nodes.