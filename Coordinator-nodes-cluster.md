# Master cluster

We will have a cluster of coordinator nodes in `Raft`.

- https://crates.io/crates/ng-storage-rocksdb
- https://docs.rs/datacake/latest/datacake/
- https://en.m.wikipedia.org/wiki/Riak
https://inria.hal.science/hal-03278658/document
- https://www.youtube.com/watch?v=x7drE24geUw
- https://www.youtube.com/watch?v=vBU70EjwGfw
- https://www.bartoszsypytkowski.com/the-state-of-a-state-based-crdts/
- https://jakelazaroff.com/words/an-interactive-intro-to-crdts/
- https://crdt.tech/
- https://github.com/znx3p0/canary
- https://github.com/juicedata/juicefs
- https://wiki.iota.org/

# Master-less cluster

If we don't want the penalty of a single master at a time we might explore `CRDTs` with `Redis Sets` to enforce constraints like uniqueness of filenames in same folder.

- https://github.com/lnx-search/datacake
- https://docs.rs/crdts/latest/crdts/
- https://github.com/patreu22/react-crdt