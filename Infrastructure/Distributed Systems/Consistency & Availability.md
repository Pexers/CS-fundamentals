<h1 align='center'>Consistency & Availability</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

A distributed system is a collection of independent computers that appears to its users as a single coherent system. Distributing a system brings important benefits, but because the network connecting its nodes is unreliable, it also forces a trade-off between keeping data consistent and keeping the system available.

## Benefits

- **Fault tolerance**: a cluster of ten machines across two data centers tolerates failures much better than a single machine. Even if one data center goes down, the application keeps working.
- **Low latency**: a network packet can't travel faster than the speed of light. For example, a round trip through fiber-optic cable between New York and Sydney takes at least 160 ms. With a node in each city, users are served by the closest one.
- **Scalability**: when the load grows, more machines can be added (horizontal scaling) instead of relying on a single, bigger machine.

## Fallacies of Distributed Computing

The fallacies of distributed computing are false assumptions that engineers new to distributed applications often make:

1. The network is reliable.
2. Latency is zero.
3. Bandwidth is infinite.
4. The network is secure.
5. Topology doesn't change.
6. There is one administrator.
7. Transport cost is zero.
8. The network is homogeneous.

## CAP Theorem

The CAP theorem states that a distributed data store can't provide all three of the following guarantees at the same time:

- **Consistency**: every read receives the most recent write, or an error. All clients see the same data at the same time, as if there were a single copy of it (_linearizability_).
- **Availability**: every request received by a non-failing node gets a non-error response, although it may not contain the most recent write.
- **Partition tolerance**: the system keeps working even if the network drops or delays messages between nodes (a _network partition_).

The theorem is often summarized as _"pick two out of three"_, but partitions can't be avoided in a real network, so partition tolerance isn't optional. The real choice is what to give up **during a partition**:
- **CP**: refuse some requests to keep the data consistent, losing availability. E.g., ZooKeeper, etcd, HBase.
- **AP**: keep answering requests, possibly with stale data, and reconcile the replicas once the partition heals (_eventual consistency_, see [ACID Vs BASE](../../Database%20Systems/Transactions.md#acid-vs-base)). E.g., Cassandra, CouchDB.

When there's no partition, a system can be both consistent and available.

### PACELC Theorem

PACELC extends CAP to cover normal operation: if there's a **P**artition, a system chooses between **A**vailability and **C**onsistency. **E**lse, it chooses between **L**atency and **C**onsistency. Keeping replicas consistent means waiting for other nodes to confirm each write, which adds latency even when the network is healthy.
- **PA/EL**: favor availability and low latency, e.g. Cassandra with its default settings.
- **PC/EC**: always favor consistency, e.g. etcd, ZooKeeper and Google Spanner.

## Consistency Models

A consistency model defines which values a read can return when data is replicated. From strongest to weakest:
- **Strong consistency** (_linearizability_): every read returns the latest write, as if there were a single copy of the data. This is the C in CAP.
- **Causal consistency**: operations that depend on each other (e.g., a comment and the reply to it) are seen in the same order by every node. Unrelated operations may be seen in different orders.
- **Read-your-writes**: a client always sees its own writes, even if other clients don't see them yet.
- **Eventual consistency**: if no new writes are made, all replicas eventually converge to the same value. Until then, reads may return stale data.

Stronger models are easier to program against, but need more coordination between nodes, which costs latency and availability.

## Replication

Replication keeps copies of the same data on several nodes (see [Replication & Partitioning](../../Database%20Systems/Database%20Models.md#replication--partitioning)). Common strategies:
- **Single-leader**: one node (the _leader_ or _primary_) accepts all writes and sends them to the others (_followers_). It avoids write conflicts, but all writes go through one node, and a new leader must be chosen if it fails. E.g., PostgreSQL, MySQL.
- **Multi-leader**: several nodes accept writes, e.g. one per data center, and replicate to each other. Writes are fast locally, but concurrent writes to the same data conflict and must be resolved.
- **Leaderless**: clients send each write and read to several replicas. With _n_ replicas, a write must be confirmed by _w_ of them, and a read must query _r_ of them. If _w + r > n_, every read reaches at least one replica with the latest write (_quorum_). E.g., Cassandra.

Replication can be:
- **Synchronous**: the leader waits for followers to confirm a write before acknowledging it. Followers are always up to date, but a slow follower blocks writes.
- **Asynchronous**: the leader acknowledges a write right away. Writes are faster, but followers lag behind (_replication lag_), and acknowledged writes can be lost if the leader fails.

## Consensus

Consensus lets a group of nodes agree on a single value, such as who the leader is or the order of writes in a log, even when some nodes fail or messages are lost.
- **Quorum**: decisions need the votes of a majority of nodes. Two majorities always overlap, so two conflicting decisions can't both win, which prevents _split brain_ (two leaders at once). A cluster of _2f + 1_ nodes tolerates _f_ failed nodes, which is why clusters usually have 3 or 5 nodes.
- **Paxos**: the classic consensus algorithm, published by Leslie Lamport. It's known for being hard to understand and implement.
- **Raft**: designed to be easier to understand than Paxos. Nodes elect a leader by majority vote, and the leader replicates a log of operations to the followers. An entry is committed once a majority of nodes has stored it. If the leader fails, the others elect a new one. Used by etcd, Consul, CockroachDB, Kafka (KRaft) and RabbitMQ quorum queues.
