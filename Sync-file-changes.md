[Merkle tree](https://en.wikipedia.org/wiki/Merkle_tree) is an interesting structure.  
Maybe we can use this to detect changes of shards. After we get the file synced we can make a `Merkle` tree with hashes of intervals of data,
we store that, and on another node if the chunks changes they recompute the `Merkle` tree and we just compare the nodes from root , like a binary search just for several nodes. Like that we identify parts of the file, chunks, which changed.

Just need to be careful in append, we need to detect new branches and nodes, and on file shrink we need to detect removed nodes and branches.  
There will be no inserts in the middle.

# [BLAKE3](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf)

BLAKE3 is a hash function that has an internal implicit merkle tree, with a leaf size of 1024 bytes.

[bao](https://github.com/oconnor663/bao)

Bao is an implementation of [BLAKE3](https://github.com/BLAKE3-team/BLAKE3) verified streaming, as described in Section 6.4 of the [BLAKE3 spec](https://github.com/BLAKE3-team/BLAKE3-specs/blob/master/blake3.pdf). Tree hashes like BLAKE3 make it possible to verify part of a file without re-hashing the entire thing, using an encoding format that stores the bytes of the file together with all the nodes of its hash tree. Clients can stream this encoding, or do random seeks into it, while verifying that every byte they read matches the root hash. For the details of how this works, see the [Bao spec](https://github.com/oconnor663/bao/blob/master/docs/spec.md).