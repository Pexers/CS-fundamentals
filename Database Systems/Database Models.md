<h1 align='center'>Database Models</h1>

Copyright &copy; 2026, [Pexers](https://github.com/Pexers)

A database model defines how data is structured, stored and queried. Choosing the right model depends on the shape of the data, how it's accessed, and the consistency and scalability requirements of the system.

## Relational Databases

Relational databases organize data into **tables** (relations) made of rows and columns, with a predefined **schema**. They are queried using **SQL** (Structured Query Language) and guarantee [ACID transactions](./Transactions.md#acid-properties). Common examples include PostgreSQL, MySQL, MariaDB, Oracle Database, Microsoft SQL Server and SQLite.

- **Primary key**: uniquely identifies each row of a table.
- **Foreign key**: references the primary key of another table, creating a relationship between them.
- **Join**: combines rows from multiple tables based on related columns.
- **Normalization**: organizing tables to reduce data duplication (e.g., storing a customer's address once, instead of on every order).
- **Index**: a data structure, usually a B-tree, that speeds up lookups on a column at the cost of extra storage and slower writes (see [Trees](../Development/Data%20Structures.md#trees)).

```sql
SELECT customers.name, COUNT(orders.id) AS total_orders
FROM customers
JOIN orders ON orders.customer_id = customers.id
WHERE orders.created_at >= '2026-01-01'
GROUP BY customers.id, customers.name
ORDER BY total_orders DESC;
```

## Non-Relational (NoSQL) Databases

NoSQL databases relax the rigid tabular schema to favor flexibility, horizontal scalability or performance for specific access patterns. Many of them trade strong consistency for availability, following the BASE model (see [ACID Vs BASE](./Transactions.md#acid-vs-base)).

| Model       | How data is stored                                                  | Common use cases                          | Examples                  |
| ----------- | ------------------------------------------------------------------- | ----------------------------------------- | ------------------------- |
| Key-value   | A value (of any shape) identified by a unique key                   | Caching, sessions, feature flags          | Redis, Amazon DynamoDB    |
| Document    | Self-contained documents, usually JSON or [BSON](../Development/Data%20Serialization%20Languages.md) | Content management, catalogs, user profiles | MongoDB, Couchbase |
| Wide-column | Rows with a dynamic set of columns, grouped into column families    | High write throughput, IoT, event logging | Apache Cassandra, HBase   |
| Graph       | Nodes and the relationships (edges) between them                    | Social networks, recommendations, fraud detection | Neo4j, Amazon Neptune |
| Time-series | Values indexed by timestamp                                         | Metrics and [monitoring](../Infrastructure/Observability/Monitoring.md), sensor data | InfluxDB, Prometheus, TimescaleDB |
| Search      | Inverted indexes optimized for full-text search                     | Search engines, log analysis              | Elasticsearch, OpenSearch |

## SQL Vs NoSQL

|              | SQL (relational)                                   | NoSQL (non-relational)                                  |
| ------------ | -------------------------------------------------- | ------------------------------------------------------- |
| Schema       | Fixed, defined upfront                             | Flexible, can change per record                         |
| Relationships| Natively supported through joins                   | Usually denormalized or handled by the application      |
| Consistency  | Strong, ACID transactions                          | Often eventual, though many support ACID transactions   |
| Scaling      | Mostly vertical; horizontal scaling is harder      | Designed to scale horizontally                          |
| Best for     | Structured data with complex queries and relations | Large volumes of data with simple, known access patterns |

Relational databases remain the default choice for most applications. NoSQL databases shine when a specific access pattern, scale or data shape doesn't fit well into tables.

## Replication & Partitioning

As databases grow, a single machine is no longer enough. Two techniques distribute them across machines (see [Consistency & Availability](../Infrastructure/Distributed%20Systems/Consistency%20%26%20Availability.md)):
- **Replication**: copies the same data across multiple nodes. A common setup has a single _primary_ that accepts writes and multiple _replicas_ that serve reads and can take over if the primary fails.
- **Partitioning**: splits the data into subsets (e.g., customers A-M and N-Z). When the partitions are spread across multiple nodes, it's called **sharding**. This allows scaling writes and storage beyond a single machine.
