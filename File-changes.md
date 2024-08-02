Merkle tree is an interesting structure.  
Maybe we can use this to detect changes of shards. After we get the file synced we can make a Merkle tree with hashes of intervals of data,
we store that, and on another node if the chunks changes they recompute the Merkle tree and we just compare the nodes from root , like a binary search just for several nodes. Like that we identify parts of the file, chunks, which changed.

https://mail.google.com/mail/u/0/#inbox?projector=1