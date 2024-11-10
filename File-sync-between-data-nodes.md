When user uploads a file the master split the file in shards and distribute the shards and replicas to data nodes. Then data nodes use `DHT` and `BitTorrent` to sync the shards saving the status to `tikv`.
In order for coordinator to catch cases when a data node goes does down we keep a queue of ongoing sync tasks and periodically check in there the status and if a data node is down it allocate the replica to another node.

Have an abstract transport layer, make 2 impl, one with iroh and another with plain quic https://crates.io/crates/quinn
- for internal client quinn
- for external iroh

# BitTorrent over QUIC

To optimize transfer we can implement the transport layer on `BitTorrent` client using `QUIC` and [zero-copy](https://github.com/google/zerocopy) https://chatgpt.com/share/42962c3a-992f-49d6-a774-478be7faff4a . This helps transferring the data from the disk directly to the network layer without involving the OS's buffer and minimizing CPU usage.

- https://lib.rs/crates/rqbit
- https://lib.rs/crates/rustybit
- https://lib.rs/crates/transmission_rs
- https://lib.rs/crates/xerus
- https://docs.rs/zio-sendfile/latest/zio_sendfile/
- https://crates.io/crates/quinn

# Take advantage of `QUIC` and `zero-copy` with `sendfile()`.

- https://yusufonlinux.blogspot.com/2010/11/data-link-access-and-zero-copy.html?m=1
- https://lwn.net/Articles/655299/
- https://lib.rs/crates/rqbit
- https://crates.io/crates/quinn

Check if this is for DHT, it's interesting as it's UDP trcker https://lib.rs/crates/aquatic_udp_protocol

Implementing a BitTorrent in Rust

https://www.youtube.com/watch?v=r0srf3kfZbs
https://www.youtube.com/watch?v=jf_ddGnum_4

# libp2p

Instead if implementing our transport layer with QUIC for a BitTorrent client we can use the above as it comes with QUIC, support for DHT and download from multiple sources

https://github.com/libp2p/rust-libp2p

Take advantage of `zero-copy` with `sendfile()`.

- https://en.m.wikipedia.org/wiki/Express_Data_Path
- https://docs.rs/rxdp/latest/rxdp/
- https://github.com/quinn-rs/quinn/issues/1452
- https://github.com/quinn-rs/quinn/issues/915

# [iroh](https://www.iroh.computer/)

This is the crate for composing protocols. It will change a bit, but not much, until 1.0. It is a very thin layer above iroh-net for when you want composable protocols.  
https://docs.rs/iroh-router/0.28.0/iroh_router/

https://docs.rs/iroh-router/0.28.0/iroh_router/trait.ProtocolHandler.html is the trait you need to impl for a custom protocol.

[blobs](https://www.iroh.computer/docs/components/blobs)

# [tailscale](https://tailscale.com/blog/new-internet)