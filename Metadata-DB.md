# Metadata DB

We should create an abstraction layer and have implementations for:
- tikv, tidb
- redis
- postgresql
- mysql

## Distributed db

- https://surrealdb.com/features Distributed (TiKV)
- https://github.com/tikv
- https://github.com/pingcap/tidb
- https://ditto.live/

## Masterless cluster

- https://riak.com/index.html it's using `CRDTs`. Unfortunately is not in Rust, but maybe we could create something similar using CRDTs in Rust