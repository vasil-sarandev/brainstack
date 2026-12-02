# Apache Kafka

#technology

Apache Kafka is a distributed event streaming platform designed for high-throughput, fault-tolerant, and scalable real-time data pipelines and streaming applications.

---
## Resources

- **Deep Dives**
	- [Confluent.io Kafka Deep Dive Topics](https://developer.confluent.io/learn/)

- **Docs and References**
	- [Kafka Official Documentation](https://kafka.apache.org/documentation/)
	- [Confluent.io - Official Managed Kafka Reference](https://developer.confluent.io/)

---
## Core Concepts

- **Topic**: A named stream of records (like a category or feed name).
- **Producer**: An application that publishes (writes) data to topics.
- **Consumer**: An application that subscribes to topics to read data.
- **Partition**: Topics are split into partitions for parallelism and scalability.
- **Broker**: A Kafka server that stores data and serves clients.
- **Consumer Group**: A group of consumers coordinating to consume topic partitions collectively.
- **Offset**: A unique identifier for each record within a partition, used to track consumption progress.
- **Typical use cases**:
	- **Real-time data pipelines** (ingesting and moving data between systems)
	- **Stream processing** (transforming or enriching data streams)
	- **Event sourcing and messaging** (decoupling microservices)
	- **Log aggregation** and monitoring
	- **High-throughput, fault-tolerant event storage**

---

## Partitions & Consumer Scaling

Partitions are the unit of parallelism in Kafka. A topic with N partitions can be consumed by at most N consumers in parallel — each partition is assigned to exactly one consumer in a group at a time.

```
Topic (20 partitions)
  ├── Partition 0  →  Consumer A
  ├── Partition 1  →  Consumer B
  ├── Partition 2  →  Consumer C
  ...
  └── Partition 19 →  Consumer T
```

If you have fewer consumers than partitions, some consumers handle multiple partitions. If you have more consumers than partitions, the extras sit idle — no benefit beyond the partition count.

**This means partition count = max parallelism ceiling.** You set it when creating the topic and it's expensive to change later, so it's usually set conservatively high upfront.

### How this maps to Kubernetes deployments

Each consumer process runs in its own pod. When a new pod starts, it joins the consumer group and Kafka automatically rebalances — redistributing partitions across all active consumers.

```yaml
replicaCount: 1      # start with 1 pod (1 consumer)
autoscaling:
  maxPods: 20        # matches the topic's partition count
  prometheus:
    metricName: "kafka_consumergroup_lag_sum"
    prometheusLabels:
      topic: "my-topic"
      consumergroup: "my-consumer-group"
    targetValue: 1000   # scale up when this many messages are waiting
```

The scaling loop:
1. Messages pile up → lag exceeds `targetValue`
2. HPA spins up a new pod → pod joins consumer group
3. Kafka rebalances → new pod gets assigned partitions
4. Lag drops → pods scale back down

`maxPods` should always match the partition count. More pods than partitions wastes resources; fewer means you can never fully utilise the topic's parallelism.

### Partition resource cost on brokers

Partitions aren't free — each one has a real cost on the broker side, which is why you can't set partition count arbitrarily high:

- **Disk** — each partition is a physical directory with its own log segment files on the broker, even if mostly empty
- **Memory** — brokers keep an index and metadata per partition in heap
- **File handles** — each segment file is an open file descriptor; brokers can hit OS limits with thousands of partitions
- **Replication overhead** — each partition has a leader + replicas across brokers, generating constant replication traffic
- **Controller recovery time** — during a broker failure, the controller must re-elect leaders for all affected partitions; thousands of partitions means noticeably slower recovery

The trade-off:
```
more partitions  →  higher max throughput / parallelism
                 →  more broker resource usage
                 →  slower rebalances and failure recovery
```

Set partition count to a realistic `maxPods` ceiling — there's no benefit in 200 partitions if you'll never run more than 20 consumers, and you pay the broker cost for all 200 regardless.

---

## Delivery Semantics & Idempotency

Kafka is **at least once** by default: the consumer commits the offset **after** processing, so a crash between processing and commit (or a rebalance) means the message is re-delivered. Consumers should be idempotent — see [System Design — Idempotent Consumers](../../topics/software-engineering/system-design/system-design.md#Idempotent%20Consumers).

- **Producer side** — `enable.idempotence=true` (default since Kafka 3.0) stops producer retries from writing duplicates to the topic.
- **Exactly-once (EOS)** — Kafka transactions (`transactional.id` + `isolation.level=read_committed`) make consume → produce atomic, but only within Kafka. Side effects in a DB or external API still need an idempotent consumer.

---

## Retries & Dead Letter Queues (DLQ)

If a message keeps failing and the offset is never committed, it blocks the whole partition (a **poison pill**). So failures are handled in two steps:

1. **Retry** — retry in-process a few times with backoff for transient errors (network blip, downstream timeout). For longer delays, publish to a **retry topic** (e.g. `my-topic.retry`) consumed with a delay, so the main partition keeps moving.
2. **DLQ** — once retries are exhausted (or the error is clearly permanent: bad schema, validation), publish to `my-topic.dlq`, commit the offset and move on.

```
my-topic  →  fail  →  retry N times / my-topic.retry  →  still failing  →  my-topic.dlq
```

DLQ messages are then inspected, **replayed** to the original topic once the root cause is fixed, or discarded. Alert on DLQ depth — a growing DLQ means something is consistently broken.

---

## KRaft and ZooKeeper

- **ZooKeeper**
	- **Role**: Originally, Kafka relied on **Apache ZooKeeper** to manage cluster metadata such as broker membership, topic configurations, partition assignments, and controller election.
	- **Challenges**:
	    - Operational complexity (separate ZooKeeper cluster).
	    - Latency and inconsistency issues.
	    - Difficult to scale and maintain.
- **KRaft (Kafka Raft Metadata Mode)**
	- **Introduced**: As part of Kafka’s effort to remove the dependency on ZooKeeper.
	- **Based on**: A Raft consensus protocol implementation built into Kafka.
	- **Key Features**:
	    - Kafka brokers themselves manage metadata.
	    - One broker acts as the **controller** (leader), replicating metadata logs to others.
	    - Improved consistency, scalability, and simpler architecture.
	    - Easier deployment (no separate ZooKeeper cluster).

---