[Types of failures](https://github.com/radumarias/rfs/wiki/Types-of-failures).

From https://en.wikipedia.org/wiki/CAP_theorem I think we should target [Consistency](https://en.wikipedia.org/wiki/Consistency_model) and [Availability](https://en.wikipedia.org/wiki/Availability). `Availability` is also affected by `Network partition` so in that case we will choose Consistence.

We need some kind of distributed health check to determine when nodes goes down and execute several actions like copy shards to other nodes to keep the replica count.

https://crates.io/crates/gossip
https://highscalability.com/using-gossip-protocols-for-failure-detection-monitoring-mess/
https://www.youtube.com/watch?v=MnYlwjuGcg8&list=PLOE1GTZ5ouRPbpTnrZ3Wqjamfwn_Q5Y9A&index=7
https://wiki.polkadot.network/docs/maintain-guides-how-to-monitor-your-node

Phi Accrual failure detector
https://edward-huang.com/distributed-system/2022/03/17/how-to-detect-a-dead-node-in-a-distributed-system/