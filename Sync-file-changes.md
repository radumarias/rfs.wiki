[Merkle tree](https://en.wikipedia.org/wiki/Merkle_tree) is an interesting structure.  
Maybe we can use this to detect changes of shards. After we get the file synced we can make a `Merkle` tree with hashes of intervals of data,
we store that, and on another node if the chunks changes they recompute the `Merkle` tree and we just compare the nodes from root , like a binary search just for several nodes. Like that we identify parts of the file, chunks, which changed.

Just need to be careful in append, we need to detect new branches and nodes, and on file shrink we need to detect removed nodes and branches.  
There will be no inserts in the middle.

# BLAKE3

BLAKE3 is a hash function that has an internal implicit merkle tree, with a leaf size of 1024 bytes.