When user uploads a file the master split the file in shards and distribute the shards and replicas to data nodes. Then data nodes use `DHT` and `BitTorrent` to sync the shards saving the status to `tikv`.
In order for coordinator to catch cases when a data node goes does down we keep a queue of ongoing sync tasks and periodically check in there the status and if a data node is down it allocate the replica to another node.

# BitTorrent over QUIC

To optimize transfer we can implement the transport layer on `BitTorrent` client using `QUIC` and `zero-copy` https://chatgpt.com/share/42962c3a-992f-49d6-a774-478be7faff4a . This helps transferring the data from the disk directly to the network layer without involving the OS's buffer and minimizing CPU usage.

- https://docs.rs/zio-sendfile/latest/zio_sendfile/
- https://crates.io/crates/quinn

Take advantage of `QUIC` and `zero-copy` with `sendfile()`.

- https://lib.rs/crates/rqbit
- https://crates.io/crates/quinn

# libp2p

Instead if implementing our transport layer with QUIC for a BitTorrent client we can use the above as it comes with QUIC, support for DHT and download from multiple sources

https://github.com/libp2p/rust-libp2p

Take advantage of `zero-copy` with `sendfile()`.

- https://en.m.wikipedia.org/wiki/Express_Data_Path
- https://docs.rs/rxdp/latest/rxdp/
- https://github.com/quinn-rs/quinn/issues/1452
- https://github.com/quinn-rs/quinn/issues/915