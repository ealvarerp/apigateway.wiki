# Kafka Best Practices - Summary
https://github.com/vishaluplanchwar/KafkaTutorials/tree/master
## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Basic Kafka Flow](#2-basic-kafka-flow)
- [3. Topic Design](#3-topic-design)
- [4. Producer Best Practices](#4-producer-best-practices)
- [5. Consumer Best Practices](#5-consumer-best-practices)
- [6. Message Key Strategy](#6-message-key-strategy)
- [7. Error Handling and Dead-Letter Topic](#7-error-handling-and-dead-letter-topic)
- [8. Delivery Semantics](#8-delivery-semantics)
- [9. Idempotency Pattern](#9-idempotency-pattern)
- [10. Spring Boot Kafka Summary](#10-spring-boot-kafka-summary)
- [11. Security Summary](#11-security-summary)
- [12. Observability Summary](#12-observability-summary)
- [13. Production Checklist](#13-production-checklist)
- [14. Key Takeaways](#14-key-takeaways)

---

## Quick Reference Index

| Topic | Reference |
|---|---|
| Kafka overview | [1. Executive Summary](#1-executive-summary) |
| Producer-topic-consumer flow | [2. Basic Kafka Flow](#2-basic-kafka-flow) |
| Topic naming and partitioning | [3. Topic Design](#3-topic-design) |
| Producer settings and reliability | [4. Producer Best Practices](#4-producer-best-practices) |
| Consumer offset and processing rules | [5. Consumer Best Practices](#5-consumer-best-practices) |
| Message key and ordering strategy | [6. Message Key Strategy](#6-message-key-strategy) |
| Retry and dead-letter handling | [7. Error Handling and Dead-Letter Topic](#7-error-handling-and-dead-letter-topic) |
| At-least-once and exactly-once | [8. Delivery Semantics](#8-delivery-semantics) |
| Duplicate-safe processing | [9. Idempotency Pattern](#9-idempotency-pattern) |
| Spring Kafka integration | [10. Spring Boot Kafka Summary](#10-spring-boot-kafka-summary) |
| TLS, SASL, and ACLs | [11. Security Summary](#11-security-summary) |
| Consumer lag and monitoring | [12. Observability Summary](#12-observability-summary) |
| Go-live checklist | [13. Production Checklist](#13-production-checklist) |
| Final best-practice rules | [14. Key Takeaways](#14-key-takeaways) |

Kafka should be treated as a distributed event platform, not just a simple queue.

The main goals are:

- Design topics intentionally
- Use meaningful message keys
- Make consumers idempotent
- Commit offsets after successful processing
- Handle poison-pill messages with dead-letter topics
- Monitor consumer lag
- Secure topics and credentials
- Treat events as versioned contracts

---

## 2. Basic Kafka Flow

```text
+------------+        +------------------+        +------------+
| Producer   | -----> | Kafka Topic      | -----> | Consumer   |
+------------+        +------------------+        +------------+
                              |
                              v
                       +-------------+
                       | Partitions  |
                       +-------------+
```

Key idea:

- Producers publish messages to topics
- Topics are divided into partitions
- Consumers read from partitions through consumer groups
- Message keys influence partition assignment and ordering

---

## 3. Topic Design

```text
orders.order.created.v1
  |
  +--> Bounded Context: orders
  +--> Aggregate: order
  +--> Event: created
  +--> Version: v1
```

Best practices:

- Use clear and consistent topic names
- Use business entity IDs as message keys when ordering matters
- Choose partition count based on throughput and consumer parallelism
- Use replication factor 3 for production
- Use `min.insync.replicas=2` with `acks=all`
- Define retention intentionally
- Use compacted topics for state-style data

---

## 4. Producer Best Practices

```text
+------------------+       +------------------+       +------------------+
| Business Service | ----> | Kafka Producer   | ----> | Kafka Broker     |
+------------------+       +------------------+       +------------------+
                                   |
                                   v
                           +------------------+
                           | Handle Send Result|
                           +------------------+
```

Producer essentials:

- Use meaningful keys
- Handle send completion
- Do not use fire-and-forget for critical events
- Use `acks=all`
- Enable idempotence
- Use retries safely
- Use compression when useful
- Use the outbox pattern when combining database writes and event publishing

Recommended producer settings:

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true
        max.in.flight.requests.per.connection: 5
        compression.type: zstd
```

---

## 5. Consumer Best Practices

```text
+------------------+       +------------------+       +------------------+
| Kafka Broker     | ----> | Kafka Consumer   | ----> | Business Logic   |
+------------------+       +------------------+       +------------------+
                                     |
                                     v
                            +------------------+
                            | Commit Offset    |
                            +------------------+
```

Consumer essentials:

- Use explicit consumer group IDs
- Disable auto-commit for critical processing
- Commit offsets after successful processing
- Make processing idempotent
- Keep listener processing fast
- Match listener concurrency to partition count
- Handle rebalancing safely

Recommended consumer settings:

```yaml
spring:
  kafka:
    consumer:
      enable-auto-commit: false
      auto-offset-reset: earliest
    listener:
      ack-mode: manual_immediate
```

---

## 6. Message Key Strategy

```text
Key = orderId
   |
   v
Same order always goes to the same partition
   |
   v
Order events are processed in order per order
```

Use keys when:

- Ordering per entity is required
- Related events must be processed together
- Partition affinity matters

Avoid:

- Random keys when ordering is important
- Hot keys that overload one partition
- Null keys when entity ordering is required

---

## 7. Error Handling and Dead-Letter Topic

```text
+-----------+     +-----------+     +-----------+
| Message   | --> | Process   | --> | Success   |
+-----------+     +-----------+     +-----------+
                        |
                        v
                  +-----------+
                  | Failure?  |
                  +-----------+
                     |      |
          Retryable  |      | Non-retryable
                     v      v
               +--------+  +--------+
               | Retry  |  | DLT    |
               +--------+  +--------+
```

Best practices:

- Separate retryable and non-retryable errors
- Use bounded retries
- Send poison-pill messages to a dead-letter topic
- Preserve original headers and payload context
- Monitor DLT topics
- Support replay or manual recovery

Example DLT naming:

```text
orders.order.created.v1.DLT
```

---

## 8. Delivery Semantics

| Semantics | Meaning | Typical Use |
|---|---|---|
| At-most-once | Messages may be lost, no duplicates | Non-critical telemetry |
| At-least-once | Duplicates possible, no loss | Most business workflows |
| Exactly-once | No duplicates within supported scope | Strict Kafka-to-Kafka flows |

Recommended default:

```text
At-least-once + idempotent consumer
```

---

## 9. Idempotency Pattern

```text
Message 1 --------> Processed
Message 1 duplicate -> Detected -> No duplicate side effect
```

Use:

- Message IDs
- Business IDs
- Deduplication tables
- Conditional updates
- Upserts
- Idempotent external calls

Idempotency protects against:

- Producer retries
- Consumer rebalances
- Offset commit failures
- Duplicate delivery

---

## 10. Spring Boot Kafka Summary

```text
+-------------------+       +-------------------+
| Spring Boot App   |       | Spring Kafka      |
|                   | ----> | KafkaTemplate     |
| Business Service  |       +-------------------+
|                   |
|                   |       +-------------------+
| @KafkaListener    | ----> | Listener Container|
+-------------------+       +-------------------+
```

Spring Boot best practices:

- Use `KafkaTemplate` for producing
- Use `@KafkaListener` for consuming
- Use manual acknowledgment for critical consumers
- Configure `CommonErrorHandler`
- Use `ErrorHandlingDeserializer`
- Use trusted packages for JSON deserialization
- Use dead-letter publishing for unrecoverable failures

---

## 11. Security Summary

```text
+------------------+       +------------------+       +------------------+
| Client           | ----> | TLS / SASL       | ----> | Kafka Broker     |
+------------------+       +------------------+       +------------------+
                                                              |
                                                              v
                                                     +------------------+
                                                     | ACLs / Policies  |
                                                     +------------------+
```

Security essentials:

- Use TLS encryption
- Use SASL authentication where required
- Use least-privilege ACLs
- Externalize credentials
- Do not log sensitive payloads
- Restrict topic access by consumer group and producer identity

---

## 12. Observability Summary

```text
+------------------+       +------------------+       +------------------+
| Producer Metrics |       | Consumer Metrics |       | Broker Metrics   |
+------------------+       +------------------+       +------------------+
          \                        |                        /
           \                       v                       /
            +---------------------------------------------+
            |           Dashboards and Alerts             |
            +---------------------------------------------+
```

Monitor:

- Consumer lag
- Producer error rate
- Request latency
- Commit rate
- Rebalance rate
- DLT message volume
- Under-replicated partitions
- JVM metrics
- Business event metrics

---

## 13. Production Checklist

```text
+--------------------------------------------------+
|              Kafka Production Checklist          |
+--------------------------------------------------+
| [ ] Topic naming is standardized                 |
| [ ] Message keys are meaningful                  |
| [ ] Partition strategy is intentional            |
| [ ] Replication factor is production-ready       |
| [ ] Producer acks=all                            |
| [ ] Idempotent producer enabled                  |
| [ ] Consumer is idempotent                       |
| [ ] Auto-commit disabled for critical flows      |
| [ ] Offset committed after processing            |
| [ ] DLT exists and is monitored                  |
| [ ] Deserialization errors are handled           |
| [ ] Consumer lag is monitored                    |
| [ ] Security credentials are externalized        |
| [ ] Replay is safe                               |
| [ ] Graceful shutdown is supported               |
+--------------------------------------------------+
```

---

## 14. Key Takeaways

```text
+--------------------------------------------------+
|                Kafka Success Rules               |
+--------------------------------------------------+
| 1. Design topics intentionally                   |
| 2. Use stable keys                               |
| 3. Commit offsets after processing               |
| 4. Make consumers idempotent                     |
| 5. Handle poison pills                           |
| 6. Monitor consumer lag                          |
| 7. Treat events as contracts                     |
| 8. Plan for replay                               |
| 9. Secure access                                 |
| 10. Do not ignore DLTs                           |
+--------------------------------------------------+
```