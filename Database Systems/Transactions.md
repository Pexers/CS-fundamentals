<h1 align='center'>Transactions</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

A transaction is a group of operations that the database executes as a single unit of work. For example, a bank transfer must debit one account and credit another, or do neither:

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;  -- Or ROLLBACK to undo both updates
```

## ACID Properties

ACID is a set of properties that guarantee reliable processing of database transactions:

- **Atomicity:** Either all operations in a transaction succeed, or none of them are applied (rollback).
- **Consistency:** A transaction moves the database from one valid state to another, respecting all constraints (e.g., keys and checks).
- **Isolation:** Concurrent transactions don't interfere with each other. How strictly this holds depends on the [isolation level](#isolation-levels).
- **Durability:** Once a transaction is committed, its changes survive system failures, e.g., because they are first written to a log on disk.

## Isolation Levels

Fully isolating every transaction is expensive, so databases offer isolation levels that trade consistency for performance. The weaker the level, the more of the following _read phenomena_ can happen:
- **Dirty read**: a transaction reads data written by another transaction that hasn't been committed yet (and may be rolled back).
- **Non-repeatable read**: a transaction reads the same row twice and gets different values, because another transaction modified it in between.
- **Phantom read**: a transaction runs the same query twice and gets a different set of rows, because another transaction inserted or deleted rows in between.

| Isolation level  | Dirty read | Non-repeatable read | Phantom read |
| ---------------- | :--------: | :-----------------: | :----------: |
| Read Uncommitted |  Possible  |      Possible       |   Possible   |
| Read Committed   | Prevented  |      Possible       |   Possible   |
| Repeatable Read  | Prevented  |      Prevented      |   Possible   |
| Serializable     | Prevented  |      Prevented      |  Prevented   |

The table follows the SQL standard; some databases prevent more phenomena than required (e.g., PostgreSQL's _Repeatable Read_ also prevents phantom reads). Most databases default to _Read Committed_ (e.g., PostgreSQL, Oracle, SQL Server) or _Repeatable Read_ (e.g., MySQL with InnoDB).

## Concurrency Control

- **Pessimistic locking**: a transaction locks the rows it reads or writes, so other transactions have to wait. Safe, but can reduce throughput and cause _deadlocks_.
- **Optimistic locking**: transactions don't lock data. Instead, each row carries a version, and a write fails if the version changed since it was read, so the application can retry. Works well when conflicts are rare.
- **MVCC** (Multi-Version Concurrency Control): the database keeps multiple versions of each row, so readers see a consistent snapshot without blocking writers. Used by PostgreSQL, MySQL (InnoDB) and Oracle.

## ACID Vs BASE

Many distributed NoSQL databases (see [Database Models](./Database%20Models.md)) favor availability over strong consistency, following the **BASE** model instead:
- **Basically Available**: the system stays available, even if some data is temporarily stale.
- **Soft state**: the state of the system may change over time, even without new input, as replicas synchronize.
- **Eventual consistency**: if no new updates are made, all replicas will eventually converge to the same value.

This trade-off is a direct consequence of the [CAP theorem](../Infrastructure/Distributed%20Systems/Consistency%20%26%20Availability.md#cap-theorem).
