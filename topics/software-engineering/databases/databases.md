# Databases

#topic

How data is stored, kept consistent, and scaled — relational and NoSQL models, transactions, concurrency, and schema evolution.

Engine-specific detail lives under [Technologies](../../../technologies/technologies.md); distributed-systems theory (CAP, consistency models, replication) under [System Design](../system-design/system-design.md).

---

## Resources

- **Deep Dives**
  - [Database Normalization](deep-dives/database-normalization.md)
  - [Scaling Databases](deep-dives/scaling-databases.md) — indexes, caching, read replicas, sharding

- **Related**
  - [SQL](../../../languages/structured-query-language/structured-query-language.md) — query language cheatsheet
  - [PostgreSQL](../../../technologies/postgresql/postgresql.md) · [MongoDB](../../../technologies/mongodb/mongodb.md) · [Redis](../../../technologies/redis/redis.md)
  - [TypeORM](../../../technologies/typeorm/typeorm.md) · [AWS RDS](../../../technologies/aws/services/rds.md)

---

## Relational Databases

Organize data in structured tables with schemas (defined columns and data types), using **Primary keys and Constraints** for integrity, and **Foreign Keys** to define relationships.

### Transactions

A **transaction** is a group of operations that execute as a single unit. Follows the **ACID** model.

### ACID Model

| Property        | Description                                    |
| --------------- | ---------------------------------------------- |
| **Atomicity**   | The transaction is all-or-nothing.             |
| **Consistency** | Database remains valid before and after.       |
| **Isolation**   | Transactions don't interfere with each other.  |
| **Durability**  | Committed changes persist even after failures. |

### Database Normalization

Deep dive with examples: [Database Normalization](deep-dives/database-normalization.md).

Improves integrity and reduces redundancy:

- **1NF:** Atomic values, unique rows
- **2NF:** No partial dependencies
- **3NF:** No transitive dependencies
- **4NF+:** Advanced refinements

### Data Access & Performance

- **Locking** – Prevents concurrent modifications to the same data.
- **Indexes** – Indexes improve lookup speed by avoiding full-table scans, but slow down writes because indexes must also be updated.
- **Stored Procedures** – Reusable SQL blocks with optional inputs/outputs.

### Optimistic vs Pessimistic Locking

Two strategies for handling concurrent updates to the same row (e.g. two requests decrementing the same stock count).

- **Pessimistic** — lock the row up front so nobody else can change it until the transaction ends (`SELECT ... FOR UPDATE`). Safe, but other writers block and wait, and deadlocks are possible. Good for **high contention** or when a conflict is expensive (payments, inventory).
- **Optimistic** — don't lock; add a `version` column and check it on write. If someone else updated the row first, 0 rows are affected and the app retries or returns a conflict (e.g. HTTP 409). No blocking, but retries under contention. Good for **low contention**, read-heavy workloads (most CRUD).

```sql
-- pessimistic
BEGIN;
SELECT * FROM products WHERE id = 1 FOR UPDATE;   -- row locked until COMMIT
UPDATE products SET stock = stock - 1 WHERE id = 1;
COMMIT;

-- optimistic
UPDATE products SET stock = 9, version = 4
WHERE id = 1 AND version = 3;                      -- 0 rows updated = conflict, retry
```

ORMs support both: e.g. `@Version` in Hibernate/JPA and `@VersionColumn` in TypeORM for optimistic, `lock: { mode: "pessimistic_write" }` in TypeORM for pessimistic.

### Connection Pools

Apps keep a pool of open DB connections and reuse them instead of opening one per query (e.g. _HikariCP_ in Java, _pg.Pool_ in Node, _r2dbc-pool_ for reactive apps).

- The DB has a hard `max_connections` limit shared by every app instance: total ≈ instances × pool size.
- Idle connections still count against the limit, so size pools to real concurrency (HikariCP keeps 10 open per instance by default).

## Scaling Databases

Deep dive: [Scaling Databases](deep-dives/scaling-databases.md). Replication and fail-over patterns: [System Design — Availability Patterns](../system-design/system-design.md#Availability%20Patterns).

- **Vertical Scaling** - Adding more resources (CPU, RAM, etc.) to a single server to handle increased load.
- **Horizontal Scaling** - Adding more servers to handle the load. This can be done through:
  - **Sharding**: A method where a database is split into smaller, more manageable parts (shards), which are distributed across multiple servers, enhancing search efficiency and overall performance.
  - **Read Replicas**: A form of horizontal scaling where copies of a primary database are made. These replicas handle read traffic, distributing the load, and increasing the system’s capacity to handle read requests.
- **Database Federation** - Treating multiple databases (possibly with different engines too) as a single database.
- **Database Partitioning** - Divides data within a single database.

## NoSQL Databases

NoSQL databases are a category of database management systems designed for handling unstructured, semi-structured, or rapidly changing data.

- **Features**
  - **Flexible schemas** (good for fast-evolving applications)
  - **Horizontal scalability** (better for large-scale systems)
  - Optimized for **read/write performance** and **availability**
  - Often support **eventual consistency** over strong consistency
- **Types of NoSQL databases**
  - **Key-Value stores** - A key-value store generally allows for `O(1)` reads and writes and is often backed by memory or SSD; e.g: _Redis_, _DynamoDB_
  - **Document databases** - Instead of storing data in fixed rows and columns, the data is stored in documents. e.g: _MongoDB_, _CouchDB_
  - **Wide-column**: each row can have a different set of columns. e.g _Apache Cassandra_
  - **Graph**: used for data with complex relationships - like Social Media. e.g _Neo4j_, _ArangoDB_

### BASE Model (for NoSQL/Distributed DBs)

The trade-off most NoSQL stores make under the [CAP theorem](../system-design/system-design.md#CAP%20Theorem): favour availability over strong consistency.

| Property                 | Description                                                  |
| ------------------------ | ------------------------------------------------------------ |
| **Basically Available**  | System always responds (even if data is stale).              |
| **Soft State**           | State can change over time, even without new input.          |
| **Eventual Consistency** | System becomes consistent _eventually_, but not immediately. |

## Choosing SQL vs NoSQL

- **SQL database**
  - The application needs **reliable transactions** (e.g. banking, e-commerce checkout)
  - Relationships between entities are complex (foreign keys, joins)
  - There's a need for strict data validation and integrity
- **NoSQL database**
  - Schema is dynamic or **changes frequently**
  - **Speed and availability are prioritized over consistency**
  - Relationships between data are simple or irrelevant
  - You need to handle **big data / high-throughput workloads**
  - You need to scale horizontally (which is native to MongoDB for example)

## ORM (Object-Relational Mapping)

Maps DB tables to classes (e.g., Sequelize, Hibernate, TypeORM) for easier data manipulation.

## Migrations

Version-controlled schema changes using tools like TypeORM, Flyway, or Liquibase.
