# Kafka Best Practices for Spring Boot - Index

## Table of Contents

- [1. Purpose](#1-purpose)
- [2. Scope](#2-scope)

- [3. Core Architecture Principles](#3-core-architecture-principles)
  - [3.1 Treat events as first-class contracts](#31-treat-events-as-first-class-contracts)
  - [3.2 Use explicit delivery semantics](#32-use-explicit-delivery-semantics)
  - [3.3 Design for failure](#33-design-for-failure)
  - [3.4 Keep business logic independent from Kafka details](#34-keep-business-logic-independent-from-kafka-details)

- [4. Topic Design Best Practices](#4-topic-design-best-practices)
  - [4.1 Use clear topic naming](#41-use-clear-topic-naming)
  - [4.2 Decide partition strategy intentionally](#42-decide-partition-strategy-intentionally)
  - [4.3 Start with a moderate number of partitions](#43-start-with-a-moderate-number-of-partitions)
  - [4.4 Use replication for durability](#44-use-replication-for-durability)
  - [4.5 Define retention policy intentionally](#45-define-retention-policy-intentionally)
  - [4.6 Use log compaction for state topics](#46-use-log-compaction-for-state-topics)

- [5. Message Design Best Practices](#5-message-design-best-practices)
  - [5.1 Keep messages small](#51-keep-messages-small)
  - [5.2 Use stable message keys](#52-use-stable-message-keys)
  - [5.3 Include useful headers](#53-include-useful-headers)
  - [5.4 Version events](#54-version-events)
  - [5.5 Avoid tightly coupling services to internal models](#55-avoid-tightly-coupling-services-to-internal-models)

- [6. Spring Boot Kafka Configuration Best Practices](#6-spring-boot-kafka-configuration-best-practices)
  - [6.1 Use Spring Boot autoconfiguration as the baseline](#61-use-spring-boot-autoconfiguration-as-the-baseline)
  - [6.2 Recommended base configuration](#62-recommended-base-configuration)
  - [6.3 Avoid auto-commit for business-critical consumers](#63-avoid-auto-commit-for-business-critical-consumers)
  - [6.4 Use manual immediate acknowledgment for clarity](#64-use-manual-immediate-acknowledgment-for-clarity)

- [7. Producer Best Practices](#7-producer-best-practices)
  - [7.1 Use KafkaTemplate for production code](#71-use-kafkatemplate-for-production-code)
  - [7.2 Always use a message key when ordering matters](#72-always-use-a-message-key-when-ordering-matters)
  - [7.3 Handle send completion asynchronously](#73-handle-send-completion-asynchronously)
  - [7.4 Do not use fire-and-forget for critical events](#74-do-not-use-fire-and-forget-for-critical-events)
  - [7.5 Use idempotent producer settings](#75-use-idempotent-producer-settings)
  - [7.6 Use compression for throughput](#76-use-compression-for-throughput)
  - [7.7 Use the outbox pattern for database plus Kafka consistency](#77-use-the-outbox-pattern-for-database-plus-kafka-consistency)

- [8. Consumer Best Practices](#8-consumer-best-practices)
  - [8.1 Use consumer groups intentionally](#81-use-consumer-groups-intentionally)
  - [8.2 Make consumers idempotent](#82-make-consumers-idempotent)
  - [8.3 Commit offsets after successful processing](#83-commit-offsets-after-successful-processing)
  - [8.4 Keep listener processing fast](#84-keep-listener-processing-fast)
  - [8.5 Match concurrency to partitions](#85-match-concurrency-to-partitions)
  - [8.6 Use batch listeners carefully](#86-use-batch-listeners-carefully)
  - [8.7 Handle rebalancing safely](#87-handle-rebalancing-safely)

- [9. Error Handling and Retry Strategy](#9-error-handling-and-retry-strategy)
  - [9.1 Distinguish retryable and non-retryable errors](#91-distinguish-retryable-and-non-retryable-errors)
  - [9.2 Use a dead-letter topic](#92-use-a-dead-letter-topic)
  - [9.3 Use Spring Kafka CommonErrorHandler](#93-use-spring-kafka-commonerrorhandler)
  - [9.4 Consider non-blocking retry topics](#94-consider-non-blocking-retry-topics)
  - [9.5 Preserve original headers in DLT messages](#95-preserve-original-headers-in-dlt-messages)

- [10. Deserialization and Schema Handling](#10-deserialization-and-schema-handling)
  - [10.1 Use ErrorHandlingDeserializer](#101-use-errorhandlingdeserializer)
  - [10.2 Configure trusted packages for JSON](#102-configure-trusted-packages-for-json)
  - [10.3 Use schema registry for strong contracts](#103-use-schema-registry-for-strong-contracts)
  - [10.4 Treat deserialization errors as poison pills](#104-treat-deserialization-errors-as-poison-pills)

- [11. Reliability and Delivery Semantics](#11-reliability-and-delivery-semantics)
  - [11.1 At-least-once is usually the practical default](#111-at-least-once-is-usually-the-practical-default)
  - [11.2 Exactly-once requires careful design](#112-exactly-once-requires-careful-design)
  - [11.3 Do not mix transactional and non-transactional consumers carelessly](#113-do-not-mix-transactional-and-non-transactional-consumers-carelessly)
  - [11.4 Plan for duplicate messages](#114-plan-for-duplicate-messages)

- [12. Spring Kafka Listener Configuration Example](#12-spring-kafka-listener-configuration-example)

- [13. Topic Creation Example](#13-topic-creation-example)

- [14. Security Best Practices](#14-security-best-practices)
  - [14.1 Use TLS for transport encryption](#141-use-tls-for-transport-encryption)
  - [14.2 Use SASL for authentication](#142-use-sasl-for-authentication)
  - [14.3 Use ACLs for authorization](#143-use-acls-for-authorization)
  - [14.4 Keep secrets out of code](#144-keep-secrets-out-of-code)
  - [14.5 Avoid logging sensitive payloads](#145-avoid-logging-sensitive-payloads)

- [15. Observability Best Practices](#15-observability-best-practices)
  - [15.1 Monitor consumer lag](#151-monitor-consumer-lag)
  - [15.2 Monitor producer health](#152-monitor-producer-health)
  - [15.3 Monitor consumer health](#153-monitor-consumer-health)
  - [15.4 Use Micrometer and Spring Boot Actuator](#154-use-micrometer-and-spring-boot-actuator)
  - [15.5 Propagate correlation IDs](#155-propagate-correlation-ids)

- [16. Testing Best Practices](#16-testing-best-practices)
  - [16.1 Unit test business logic separately](#161-unit-test-business-logic-separately)
  - [16.2 Use integration tests for Kafka flow](#162-use-integration-tests-for-kafka-flow)
  - [16.3 Test failure paths](#163-test-failure-paths)
  - [16.4 Test idempotency](#164-test-idempotency)

- [17. Deployment and Operations Best Practices](#17-deployment-and-operations-best-practices)
  - [17.1 Use graceful shutdown](#171-use-graceful-shutdown)
  - [17.2 Avoid long-running processing between polls](#172-avoid-long-running-processing-between-polls)
  - [17.3 Replay should be safe](#173-replay-should-be-safe)
  - [17.4 Monitor dead-letter topics](#174-monitor-dead-letter-topics)
  - [17.5 Control topic sprawl](#175-control-topic-sprawl)

- [18. Anti-Patterns](#18-anti-patterns)

- [19. Production Readiness Checklist](#19-production-readiness-checklist)
  - [19.1 Producer](#191-producer)
  - [19.2 Consumer](#192-consumer)
  - [19.3 Error Handling](#193-error-handling)
  - [19.4 Schema and Contracts](#194-schema-and-contracts)
  - [19.5 Security](#195-security)
  - [19.6 Observability](#196-observability)

- [20. Architect Decision Guidance](#20-architect-decision-guidance)

- [21. Recommended Ownership Model](#21-recommended-ownership-model)

- [22. Change Log](#22-change-log)

---

## Quick Reference Index

| Topic | Reference |
|---|---|
| Event contract principles | [3. Core Architecture Principles](#3-core-architecture-principles) |
| Delivery semantics | [3.2 Use explicit delivery semantics](#32-use-explicit-delivery-semantics) |
| Failure-aware design | [3.3 Design for failure](#33-design-for-failure) |
| Topic naming | [4.1 Use clear topic naming](#41-use-clear-topic-naming) |
| Partition strategy | [4.2 Decide partition strategy intentionally](#42-decide-partition-strategy-intentionally) |
| Replication and durability | [4.4 Use replication for durability](#44-use-replication-for-durability) |
| Retention policy | [4.5 Define retention policy intentionally](#45-define-retention-policy-intentionally) |
| Compacted topics | [4.6 Use log compaction for state topics](#46-use-log-compaction-for-state-topics) |
| Message size | [5.1 Keep messages small](#51-keep-messages-small) |
| Message keys | [5.2 Use stable message keys](#52-use-stable-message-keys) |
| Message headers | [5.3 Include useful headers](#53-include-useful-headers) |
| Event versioning | [5.4 Version events](#54-version-events) |
| Spring Kafka configuration | [6. Spring Boot Kafka Configuration Best Practices](#6-spring-boot-kafka-configuration-best-practices) |
| Disable auto-commit | [6.3 Avoid auto-commit for business-critical consumers](#63-avoid-auto-commit-for-business-critical-consumers) |
| Manual acknowledgment | [6.4 Use manual immediate acknowledgment for clarity](#64-use-manual-immediate-acknowledgment-for-clarity) |
| KafkaTemplate usage | [7.1 Use KafkaTemplate for production code](#71-use-kafkatemplate-for-production-code) |
| Producer key strategy | [7.2 Always use a message key when ordering matters](#72-always-use-a-message-key-when-ordering-matters) |
| Producer failure handling | [7.3 Handle send completion asynchronously](#73-handle-send-completion-asynchronously) |
| Outbox pattern | [7.7 Use the outbox pattern for database plus Kafka consistency](#77-use-the-outbox-pattern-for-database-plus-kafka-consistency) |
| Consumer groups | [8.1 Use consumer groups intentionally](#81-use-consumer-groups-intentionally) |
| Idempotent consumers | [8.2 Make consumers idempotent](#82-make-consumers-idempotent) |
| Offset commit strategy | [8.3 Commit offsets after successful processing](#83-commit-offsets-after-successful-processing) |
| Listener performance | [8.4 Keep listener processing fast](#84-keep-listener-processing-fast) |
| Consumer concurrency | [8.5 Match concurrency to partitions](#85-match-concurrency-to-partitions) |
| Batch consumption | [8.6 Use batch listeners carefully](#86-use-batch-listeners-carefully) |
| Rebalance handling | [8.7 Handle rebalancing safely](#87-handle-rebalancing-safely) |
| Retry strategy | [9. Error Handling and Retry Strategy](#9-error-handling-and-retry-strategy) |
| Dead-letter topic | [9.2 Use a dead-letter topic](#92-use-a-dead-letter-topic) |
| Error handler configuration | [9.3 Use Spring Kafka CommonErrorHandler](#93-use-spring-kafka-commonerrorhandler) |
| Non-blocking retries | [9.4 Consider non-blocking retry topics](#94-consider-non-blocking-retry-topics) |
| Deserialization handling | [10. Deserialization and Schema Handling](#10-deserialization-and-schema-handling) |
| Schema registry | [10.3 Use schema registry for strong contracts](#103-use-schema-registry-for-strong-contracts) |
| At-least-once delivery | [11.1 At-least-once is usually the practical default](#111-at-least-once-is-usually-the-practical-default) |
| Exactly-once processing | [11.2 Exactly-once requires careful design](#112-exactly-once-requires-careful-design) |
| Duplicate message handling | [11.4 Plan for duplicate messages](#114-plan-for-duplicate-messages) |
| Listener factory example | [12. Spring Kafka Listener Configuration Example](#12-spring-kafka-listener-configuration-example) |
| Topic creation example | [13. Topic Creation Example](#13-topic-creation-example) |
| Kafka security | [14. Security Best Practices](#14-security-best-practices) |
| TLS encryption | [14.1 Use TLS for transport encryption](#141-use-tls-for-transport-encryption) |
| SASL authentication | [14.2 Use SASL for authentication](#142-use-sasl-for-authentication) |
| ACL authorization | [14.3 Use ACLs for authorization](#143-use-acls-for-authorization) |
| Consumer lag monitoring | [15.1 Monitor consumer lag](#151-monitor-consumer-lag) |
| Producer monitoring | [15.2 Monitor producer health](#152-monitor-producer-health) |
| Consumer monitoring | [15.3 Monitor consumer health](#153-monitor-consumer-health) |
| Micrometer and Actuator | [15.4 Use Micrometer and Spring Boot Actuator](#154-use-micrometer-and-spring-boot-actuator) |
| Correlation ID propagation | [15.5 Propagate correlation IDs](#155-propagate-correlation-ids) |
| Kafka testing strategy | [16. Testing Best Practices](#16-testing-best-practices) |
| Failure path testing | [16.3 Test failure paths](#163-test-failure-paths) |
| Idempotency testing | [16.4 Test idempotency](#164-test-idempotency) |
| Graceful shutdown | [17.1 Use graceful shutdown](#171-use-graceful-shutdown) |
| Poll interval safety | [17.2 Avoid long-running processing between polls](#172-avoid-long-running-processing-between-polls) |
| Event replay safety | [17.3 Replay should be safe](#173-replay-should-be-safe) |
| DLT monitoring | [17.4 Monitor dead-letter topics](#174-monitor-dead-letter-topics) |
| Topic governance | [17.5 Control topic sprawl](#175-control-topic-sprawl) |
| Common mistakes | [18. Anti-Patterns](#18-anti-patterns) |
| Production checklist | [19. Production Readiness Checklist](#19-production-readiness-checklist) |
| Architecture decisions | [20. Architect Decision Guidance](#20-architect-decision-guidance) |
| Ownership model | [21. Recommended Ownership Model](#21-recommended-ownership-model) |
| Document history | [22. Change Log](#22-change-log) |
---
id: kafka-spring-boot-best-practices
title: Kafka Best Practices for Spring Boot
owner: Software Architect
status: Draft
created: 2026-08-15
updated: 2026-08-15
version: 1.0
audience:
  - Software Architects
  - Backend Engineers
  - Java Developers
  - Platform Engineers
  - SREs
tags:
  - kafka
  - spring-boot
  - java
  - event-driven-architecture
  - messaging
  - best-practices
---

# Kafka Best Practices for Spring Boot

## 1. Purpose

This document defines architectural best practices for using Apache Kafka with Spring Boot applications.

It provides guidance for:

- Producing and consuming Kafka messages safely
- Designing topics, partitions, and message schemas
- Configuring Spring Kafka producers and consumers
- Handling retries, errors, and dead-letter topics
- Managing reliability, observability, security, and operations
- Building production-ready event-driven services

---

## 2. Scope

This guide applies to:

- Spring Boot services producing Kafka events
- Spring Boot services consuming Kafka events
- Event-driven microservices
- Async integration between services
- Stream-oriented backend workloads
- Kafka topics used by application teams
- Spring Kafka listeners, producers, and operational tooling

---

## 3. Core Architecture Principles

### 3.1 Treat events as first-class contracts

Kafka events are not internal implementation details.

They are integration contracts that may be consumed by:

- Other services
- Analytics pipelines
- Audit systems
- Data platforms
- External integrations

Therefore, events must be:

- Versioned
- Documented
- Backward compatible when possible
- Owned by a clear team
- Tested like APIs

### 3.2 Use explicit delivery semantics

Decide intentionally whether the system requires:

- At-most-once
- At-least-once
- Exactly-once processing

For most Spring Boot business services:

- Use at-least-once delivery
- Make consumers idempotent
- Use retries and dead-letter topics
- Use Kafka transactions only when required

### 3.3 Design for failure

Assume that producers, consumers, brokers, networks, and downstream systems can fail.

Design for:

- Broker unavailability
- Consumer rebalancing
- Poison-pill messages
- Deserialization errors
- Slow downstream systems
- Duplicate messages
- Partition leader changes
- Network timeouts

### 3.4 Keep business logic independent from Kafka details

Application services should depend on business-level abstractions such as:

- Event publisher interfaces
- Event handlers
- Message mappers
- Domain event models

Avoid spreading low-level Kafka code across business logic.

---

## 4. Topic Design Best Practices

### 4.1 Use clear topic naming

Recommended topic naming pattern:

```text
<bounded-context>.<aggregate>.<event-name>.<version>
```

Examples:

```text
orders.order.created.v1
payments.payment.captured.v1
inventory.stock.adjusted.v1
customers.customer.updated.v1
```

Avoid:

- Ambiguous names like `events`, `data`, `topic1`
- Environment names inside topic names unless required by the platform
- Mixing multiple unrelated event types in one topic
- Reusing topics for incompatible schemas

### 4.2 Decide partition strategy intentionally

Kafka partitioning determines:

- Consumer parallelism
- Ordering guarantees
- Throughput distribution
- Rebalance impact

Use the entity identifier as the message key when ordering per entity is required.

Example:

- Use `orderId` as key for order events
- Use `customerId` as key for customer events
- Use `paymentId` as key for payment events

If key is null, Kafka may distribute messages round-robin.

### 4.3 Start with a moderate number of partitions

Partition count should consider:

- Expected throughput
- Number of consumers
- Processing latency
- Retention needs
- Rebalance cost
- Future growth

Guidance:

- Small services: 3 partitions
- Medium services: 6 partitions
- High-throughput services: 12 or more after load testing

Important:

- Partitions can usually be increased, but not decreased easily.
- More partitions increase rebalance and operational complexity.

### 4.4 Use replication for durability

Recommended production topic settings:

| Setting | Recommended Value |
|---|---:|
| Replication factor | 3 |
| `min.insync.replicas` | 2 |
| Producer `acks` | `all` |

This provides strong durability when combined with idempotent producers and proper consumer offset handling.

### 4.5 Define retention policy intentionally

Choose retention based on use case.

Examples:

- Short-lived operational events: 1 to 7 days
- Replayable domain events: 7 to 30 days
- Audit events: longer retention or external archive
- Compacted state topics: use log compaction

Do not use infinite retention by default unless there is a clear business reason.

### 4.6 Use log compaction for state topics

Use compacted topics when the latest record per key is the important state.

Examples:

- Customer master data
- Product catalog state
- Account state
- Feature flag state

Compaction is not a replacement for event history if full audit is required.

---

## 5. Message Design Best Practices

### 5.1 Keep messages small

Kafka is optimized for small to medium messages.

Recommended:

- Keep message payload under 1 MB
- Prefer references or identifiers for large objects
- Use claim-check pattern for large payloads

For large files:

- Store file in object storage
- Send object storage reference in Kafka message

### 5.2 Use stable message keys

Keys should be:

- Stable
- Meaningful
- Evenly distributed
- Related to the partitioning requirement

Avoid:

- Random UUIDs when ordering by entity is required
- Hot keys that concentrate traffic in one partition
- Null keys when per-entity ordering is needed

### 5.3 Include useful headers

Recommended headers:

- `messageId`
- `correlationId`
- `causationId`
- `contentType`
- `schemaVersion`
- `sourceSystem`
- `eventType`
- `occurredAt`

Headers are useful for:

- Tracing
- Debugging
- Routing
- Schema evolution
- Auditing
- Dead-letter analysis

### 5.4 Version events

Use one of these strategies:

- Topic version suffix: `orders.order.created.v1`
- Schema version header
- Backward-compatible schema evolution
- New topic for breaking changes

Prefer backward-compatible evolution when possible.

### 5.5 Avoid tightly coupling services to internal models

Do not publish internal persistence entities directly.

Prefer:

- Domain events
- Public integration events
- Explicit DTOs
- Schema-owned message models

This reduces coupling and improves evolution.

---

## 6. Spring Boot Kafka Configuration Best Practices

### 6.1 Use Spring Boot autoconfiguration as the baseline

Spring Boot provides strong defaults through `spring.kafka.*` properties.

Use explicit configuration when behavior matters, especially for:

- Producer acknowledgements
- Consumer offset commits
- Retries
- Timeouts
- Deserialization
- Concurrency
- Error handling

### 6.2 Recommended base configuration

Example:

```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS}

    producer:
      acks: all
      retries: 2147483647
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        enable.idempotence: true
        max.in.flight.requests.per.connection: 5
        delivery.timeout.ms: 120000
        request.timeout.ms: 30000
        linger.ms: 20
        batch.size: 65536
        compression.type: zstd

    consumer:
      group-id: ${KAFKA_GROUP_ID:order-service}
      auto-offset-reset: earliest
      enable-auto-commit: false
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.trusted.packages: com.example.orders.events
        max.poll.records: 100
        session.timeout.ms: 45000
        heartbeat.interval.ms: 15000
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor

    listener:
      ack-mode: manual_immediate
      missing-topics-fatal: false
```

### 6.3 Avoid auto-commit for business-critical consumers

For important business processing:

```yaml
spring:
  kafka:
    consumer:
      enable-auto-commit: false
```

Then commit offsets only after successful processing.

Auto-commit can cause:

- Lost messages if processing fails after commit
- Duplicate processing if processing succeeds but commit fails
- Unclear offset semantics

Manual acknowledgment provides clearer control.

### 6.4 Use manual immediate acknowledgment for clarity

Recommended listener acknowledgment mode:

```yaml
spring:
  kafka:
    listener:
      ack-mode: manual_immediate
```

Use `Acknowledgment` in the listener and acknowledge only after successful business processing.

---

## 7. Producer Best Practices

### 7.1 Use KafkaTemplate for production code

Use `KafkaTemplate` instead of low-level producer APIs.

Benefits:

- Spring lifecycle management
- Integration with listeners
- Serialization support
- Transaction support
- Observability integration
- Testability

### 7.2 Always use a message key when ordering matters

Example:

```java
kafkaTemplate.send("orders.order.created.v1", event.orderId(), event);
```

If ordering by order is required, use `orderId` as the key.

### 7.3 Handle send completion asynchronously

Do not silently ignore send failures.

Example:

```java
@Service
public class OrderEventPublisher {

    private static final String TOPIC = "orders.order.created.v1";

    private final KafkaTemplate<String, Object> kafkaTemplate;

    public OrderEventPublisher(KafkaTemplate<String, Object> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(OrderCreatedEvent event) {
        kafkaTemplate.send(TOPIC, event.orderId(), event)
            .whenComplete((result, exception) -> {
                if (exception != null) {
                    // Log, alert, retry, or persist to outbox depending on business needs
                    log.error("Failed to publish order event for orderId={}", event.orderId(), exception);
                } else {
                    log.info("Published order event to topic={}, partition={}, offset={}",
                        result.getRecordMetadata().topic(),
                        result.getRecordMetadata().partition(),
                        result.getRecordMetadata().offset());
                }
            });
    }
}
```

### 7.4 Do not use fire-and-forget for critical events

For critical business events, always handle failure.

Options:

- Retry with backoff
- Persist failure to an outbox
- Alert operations
- Return business failure if event publication is mandatory
- Use transactional outbox with CDC

### 7.5 Use idempotent producer settings

Recommended producer settings:

- `acks=all`
- `enable.idempotence=true`
- Safe retry configuration
- Bounded delivery timeout
- Appropriate batch size
- Compression

This reduces duplicates caused by producer retries.

### 7.6 Use compression for throughput

Recommended compression options:

- `zstd`
- `lz4`

Compression can reduce network and storage cost.

Test CPU impact for high-throughput services.

### 7.7 Use the outbox pattern for database plus Kafka consistency

If a service must write to a database and publish an event, avoid dual-write problems.

Preferred patterns:

- Transactional outbox table
- CDC publisher such as Debezium
- Event store with reliable relay

Do not assume that database commit and Kafka send will both succeed without coordination.

---

## 8. Consumer Best Practices

### 8.1 Use consumer groups intentionally

Each consumer group represents a logical application or workload.

Use meaningful group IDs:

```text
order-service
billing-service
notification-service
analytics-consumer
```

Avoid sharing one group across unrelated services.

### 8.2 Make consumers idempotent

At-least-once delivery can produce duplicates.

Make processing idempotent by using:

- Message IDs
- Business IDs
- Deduplication tables
- Upserts
- Conditional updates
- Idempotent API calls
- State checks before action

Idempotency is one of the most important Kafka consumer practices.

### 8.3 Commit offsets after successful processing

With manual acknowledgment:

```java
@KafkaListener(
    topics = "orders.order.created.v1",
    groupId = "order-service",
    containerFactory = "kafkaListenerContainerFactory"
)
public void consume(ConsumerRecord<String, OrderCreatedEvent> record, Acknowledgment acknowledgment) {
    orderService.handle(record.value());
    acknowledgment.acknowledge();
}
```

Only acknowledge after business processing succeeds.

### 8.4 Keep listener processing fast

Kafka consumers must call `poll()` regularly.

If processing takes too long, the consumer may be considered failed and trigger rebalancing.

Recommendations:

- Reduce `max.poll.records`
- Increase `max.poll.interval.ms` only if necessary
- Offload heavy processing to async workers
- Avoid long blocking calls inside listeners
- Monitor processing time per batch

### 8.5 Match concurrency to partitions

Listener concurrency should usually be less than or equal to the number of partitions.

Example:

- 6 partitions
- Consumer concurrency 3 to 6

If concurrency is greater than partitions, extra consumers remain idle.

### 8.6 Use batch listeners carefully

Batch listeners can improve throughput but increase error-handling complexity.

Use batch listeners when:

- Throughput is important
- Processing can be batched
- Failure handling is well defined
- Offset commits are managed carefully

For business-critical event-by-event processing, single-record listeners are often simpler.

### 8.7 Handle rebalancing safely

Rebalances can happen due to:

- Deployment
- Scaling
- Consumer failure
- Broker changes
- Topic metadata changes

Best practices:

- Commit offsets only after processing
- Use cooperative assignor where possible
- Keep processing stateless when possible
- Avoid long-running tasks between polls
- Gracefully shut down consumers

---

## 9. Error Handling and Retry Strategy

### 9.1 Distinguish retryable and non-retryable errors

Retryable:

- Temporary network failures
- Downstream timeout
- Temporary database unavailability
- Lock contention

Non-retryable:

- Validation errors
- Deserialization errors
- Business rule violations
- Missing required data
- Authorization errors

Do not retry poison-pill messages forever.

### 9.2 Use a dead-letter topic

Send unrecoverable failures to a dead-letter topic.

Naming convention:

```text
<original-topic>.DLT
```

Example:

```text
orders.order.created.v1.DLT
```

Dead-letter topics should be:

- Monitored
- Retained
- Inspectable
- Replayable
- Owned by a team

### 9.3 Use Spring Kafka CommonErrorHandler

Example configuration:

```java
@Configuration
public class KafkaErrorConfig {

    @Bean
    public CommonErrorHandler errorHandler(KafkaTemplate<String, Object> kafkaTemplate) {
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(kafkaTemplate);
        return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 3L));
    }
}
```

This example:

- Retries three times with one-second backoff
- Sends failed records to a dead-letter topic
- Prevents infinite retries for bad records

### 9.4 Consider non-blocking retry topics

Spring Kafka supports retry topics with annotations.

Example:

```java
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(delay = 1000, multiplier = 2.0)
)
@KafkaListener(topics = "orders.order.created.v1")
public void listen(OrderCreatedEvent event) {
    orderService.handle(event);
}
```

Retry topics are useful when:

- You do not want to block a partition
- You need non-blocking retries
- You want delayed retries
- You need a structured DLT flow

### 9.5 Preserve original headers in DLT messages

Dead-letter messages should preserve:

- Original topic
- Original key
- Original partition if possible
- Original headers
- Original payload
- Failure reason
- Exception type
- Timestamp
- Correlation ID

This makes debugging and replay much easier.

---

## 10. Deserialization and Schema Handling

### 10.1 Use ErrorHandlingDeserializer

Use `ErrorHandlingDeserializer` to catch deserialization failures and route them to error handling instead of crashing the consumer.

Recommended for JSON consumers:

- Key: `StringDeserializer`
- Value: `ErrorHandlingDeserializer`
- Delegate value deserializer: `JsonDeserializer`

### 10.2 Configure trusted packages for JSON

When using Spring JSON deserialization:

```yaml
spring:
  kafka:
    consumer:
      properties:
        spring.json.trusted.packages: com.example.orders.events
```

Avoid using wildcard trusted packages in production unless explicitly required and reviewed.

### 10.3 Use schema registry for strong contracts

For mature event-driven platforms, prefer:

- Avro
- Protobuf
- JSON Schema
- Schema Registry

Benefits:

- Compatibility checks
- Schema evolution
- Smaller payloads
- Stronger contracts
- Better governance

### 10.4 Treat deserialization errors as poison pills

Deserialization errors should usually go directly to DLT.

Do not retry malformed messages indefinitely.

---

## 11. Reliability and Delivery Semantics

### 11.1 At-least-once is usually the practical default

For many business systems:

- Producer uses `acks=all`
- Consumer processes message
- Consumer commits offset after processing
- Consumer logic is idempotent

This provides reliable delivery with possible duplicates.

### 11.2 Exactly-once requires careful design

Kafka can support exactly-once semantics within Kafka read-process-write flows using transactions.

However, end-to-end exactly-once is difficult when external systems are involved.

Use exactly-once when:

- The flow is Kafka-to-Kafka
- Business correctness requires it
- Operational complexity is acceptable
- Transactions are properly configured

For side effects outside Kafka, prefer:

- Idempotency
- Outbox pattern
- Deduplication
- Compensation logic

### 11.3 Do not mix transactional and non-transactional consumers carelessly

If using transactions:

- Consumers should use `read_committed`
- Producer must be transactional
- Listener container must use a Kafka transaction manager
- Error handling must be tested carefully

### 11.4 Plan for duplicate messages

Duplicates can occur because of:

- Producer retries
- Consumer rebalances
- Offset commit failures
- Network failures
- Timeout errors

Consumers must be safe to process the same message more than once.

---

## 12. Spring Kafka Listener Configuration Example

```java
@Configuration
public class KafkaListenerConfig {

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory(
            ConsumerFactory<String, Object> consumerFactory,
            CommonErrorHandler errorHandler
    ) {
        ConcurrentKafkaListenerContainerFactory<String, Object> factory =
            new ConcurrentKafkaListenerContainerFactory<>();

        factory.setConsumerFactory(consumerFactory);
        factory.setConcurrency(3);
        factory.setCommonErrorHandler(errorHandler);
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);

        return factory;
    }
}
```

---

## 13. Topic Creation Example

Prefer managed topic creation through platform governance, but Spring Kafka can declare topics when appropriate.

```java
@Configuration
public class KafkaTopicConfig {

    @Bean
    public NewTopic ordersOrderCreatedTopic() {
        return TopicBuilder.name("orders.order.created.v1")
            .partitions(6)
            .replicas(3)
            .config("min.insync.replicas", "2")
            .config("retention.ms", String.valueOf(7 * 24 * 60 * 60 * 1000))
            .config("cleanup.policy", "delete")
            .build();
    }
}
```

In large organizations, topic creation may be centralized through:

- Platform team
- Infrastructure as code
- Kafka operator
- Governance pipeline

---

## 14. Security Best Practices

### 14.1 Use TLS for transport encryption

Use encrypted broker communication.

Common settings:

- `security.protocol=SSL` or `SASL_SSL`
- Truststore configuration
- Keystore configuration when mutual TLS is required

### 14.2 Use SASL for authentication

Common mechanisms:

- SCRAM-SHA-256
- SCRAM-SHA-512
- OAUTHBEARER
- AWS IAM where applicable
- Managed Kafka provider authentication

### 14.3 Use ACLs for authorization

Grant least privilege:

- Producer can write only to required topics
- Consumer can read only required topics
- Consumer group can access required group ID
- Admin permissions are restricted

### 14.4 Keep secrets out of code

Do not store credentials in:

- Source code
- Docker images
- Git repositories
- ConfigMaps if not encrypted
- Application logs

Use:

- Secret manager
- Kubernetes Secrets with encryption at rest
- Environment variables injected securely
- Managed Kafka provider credentials

### 14.5 Avoid logging sensitive payloads

Do not log:

- Personal data
- Credentials
- Tokens
- Payment card data
- Full request bodies with sensitive fields

Log:

- Message ID
- Topic
- Partition
- Offset
- Correlation ID
- Error type
- Business-safe identifiers

---

## 15. Observability Best Practices

### 15.1 Monitor consumer lag

Consumer lag is one of the most important Kafka metrics.

Alert when lag:

- Grows continuously
- Exceeds business tolerance
- Indicates consumer failure
- Indicates downstream slowness

### 15.2 Monitor producer health

Important producer metrics:

- Record send rate
- Record error rate
- Request latency
- Retry rate
- Buffer availability
- Failed batch count

### 15.3 Monitor consumer health

Important consumer metrics:

- Records consumed
- Commit rate
- Commit latency
- Rebalance rate
- Poll idle time
- Failed record count
- Listener idle or active state

### 15.4 Use Micrometer and Spring Boot Actuator

Expose:

- JVM metrics
- Kafka listener metrics
- Producer metrics
- Consumer metrics
- Health indicators
- Application info

Recommended stack:

- Micrometer
- Prometheus
- Grafana
- OpenTelemetry for tracing
- Centralized logging

### 15.5 Propagate correlation IDs

Use Kafka headers to propagate:

- Trace ID
- Correlation ID
- Causation ID
- Message ID

This enables end-to-end tracing across services.

---

## 16. Testing Best Practices

### 16.1 Unit test business logic separately

Keep Kafka listeners thin.

Business logic should be testable without Kafka.

Example:

```java
orderService.handle(event);
```

The listener should only:

- Receive record
- Deserialize if needed
- Call service
- Acknowledge or propagate error

### 16.2 Use integration tests for Kafka flow

Use:

- Embedded Kafka for lightweight tests
- Testcontainers for more realistic broker behavior
- Contract tests for schema compatibility
- Retry and DLT tests
- Deserialization failure tests

### 16.3 Test failure paths

Test cases should include:

- Broker unavailable
- Deserialization failure
- Business validation failure
- Downstream timeout
- Duplicate message
- Offset commit failure
- Dead-letter publishing
- Slow consumer behavior

### 16.4 Test idempotency

Send the same message twice and verify:

- No duplicate side effects
- No duplicate database rows
- No duplicate external calls
- No inconsistent state

---

## 17. Deployment and Operations Best Practices

### 17.1 Use graceful shutdown

Kafka consumers should stop cleanly.

In Kubernetes:

- Use `terminationGracePeriodSeconds`
- Use `preStop` hook if needed
- Allow listener containers to stop
- Allow current processing to finish
- Commit final offsets safely

### 17.2 Avoid long-running processing between polls

If processing is too slow:

- Consumer may leave group
- Rebalance may occur
- Duplicate processing may happen

Mitigations:

- Lower `max.poll.records`
- Use async processing
- Use batch optimization carefully
- Increase `max.poll.interval.ms` only when justified

### 17.3 Replay should be safe

Design consumers so events can be replayed.

Replay may be needed for:

- Bug fixes
- Data recovery
- Migration
- New consumer onboarding
- Analytics correction

### 17.4 Monitor dead-letter topics

Dead-letter topics should not be ignored.

Operational expectations:

- Alert when DLT receives messages
- Provide tooling to inspect messages
- Provide replay mechanism
- Define retention policy
- Assign ownership

### 17.5 Control topic sprawl

Avoid uncontrolled creation of topics.

Govern:

- Topic naming
- Ownership
- Retention
- Partition count
- Schema compatibility
- Access control
- Cleanup policies

---

## 18. Anti-Patterns

| Anti-Pattern | Risk | Better Practice |
|---|---|---|
| Fire-and-forget producer | Lost business events | Handle send failures |
| Auto-commit with critical processing | Lost or inconsistent messages | Manual acknowledgment |
| No idempotency | Duplicate side effects | Design idempotent consumers |
| Infinite retry of bad message | Blocked partition | Send to DLT |
| Logging full sensitive payloads | Compliance and security risk | Log safe metadata only |
| Using one topic for all events | Coupling and schema chaos | Use well-scoped topics |
| Random message keys | Lost ordering | Use business entity key |
| Huge messages | Broker and consumer pressure | Use claim-check pattern |
| Shared consumer group across unrelated services | Confusing ownership | Separate consumer groups |
| No DLT monitoring | Silent failures | Alert and replay DLT |
| No schema governance | Breaking consumers | Use versioning and compatibility |
| Hardcoded credentials | Security breach | Use secret manager |
| No consumer lag monitoring | Hidden backlog | Monitor lag and alert |
| Long synchronous listener work | Rebalance and duplicates | Offload or optimize processing |

---

## 19. Production Readiness Checklist

A Kafka Spring Boot service is production-ready when:

### 19.1 Producer

- [ ] Producer uses `acks=all`
- [ ] Idempotence is enabled
- [ ] Send failures are handled
- [ ] Critical events use outbox or reliable retry
- [ ] Message keys are meaningful
- [ ] Headers include trace information
- [ ] Compression is configured if needed

### 19.2 Consumer

- [ ] Consumer group is explicitly defined
- [ ] Auto-commit is disabled for critical flows
- [ ] Offset is committed after successful processing
- [ ] Consumer is idempotent
- [ ] Concurrency matches partition strategy
- [ ] Processing time is safe for poll interval
- [ ] Rebalance behavior is tested

### 19.3 Error Handling

- [ ] Retry policy is defined
- [ ] Non-retryable exceptions are identified
- [ ] Dead-letter topic exists
- [ ] DLT messages preserve context
- [ ] DLT is monitored
- [ ] Replay strategy exists
- [ ] Poison-pill messages are handled

### 19.4 Schema and Contracts

- [ ] Event schema is documented
- [ ] Event versioning strategy exists
- [ ] Backward compatibility is considered
- [ ] Deserialization errors are handled
- [ ] Trusted packages are restricted
- [ ] Schema registry is used where appropriate

### 19.5 Security

- [ ] TLS is enabled
- [ ] Authentication is configured
- [ ] ACLs are least privilege
- [ ] Secrets are externalized
- [ ] Sensitive data is not logged
- [ ] Topic access is restricted

### 19.6 Observability

- [ ] Consumer lag is monitored
- [ ] Producer errors are monitored
- [ ] Listener health is monitored
- [ ] DLT messages trigger alerts
- [ ] Correlation IDs are propagated
- [ ] Logs include business-safe identifiers
- [ ] Dashboards exist

---

## 20. Architect Decision Guidance

| Decision | Default Recommendation | When to Deviate |
|---|---|---|
| Delivery semantics | At-least-once | Exactly-once only when Kafka-to-Kafka flow requires it |
| Offset commit | Manual after processing | Auto-commit only for non-critical workloads |
| Message format | JSON with versioning | Avro/Protobuf when schema governance is mature |
| Retry style | Bounded retry plus DLT | Retry topics for non-blocking delayed retries |
| Key strategy | Business entity ID | Null key only when ordering is irrelevant |
| Partition count | Moderate and tested | High partition count after load testing |
| Concurrency | Less than or equal to partitions | Tune based on consumer lag and CPU |
| Compression | zstd or lz4 | Test CPU impact for high throughput |
| Schema registry | Optional | Recommended for platform-scale integration |
| Transactions | Avoid unless needed | Use for strict Kafka-to-Kafka exactly-once |
| DB plus Kafka | Outbox/CDC | Direct send only for non-critical flows |
| DLT handling | Alert and replay | Never ignore |

---

## 21. Recommended Ownership Model

| Area | Owner |
|---|---|
| Event definition | Domain service team |
| Topic ownership | Domain service team |
| Producer behavior | Application team |
| Consumer behavior | Application team |
| Kafka cluster | Platform team |
| Topic governance | Platform and architecture teams |
| Security policies | Security and platform teams |
| Observability standards | Platform and SRE teams |
| Dead-letter operations | Application team with platform support |

---

## 22. Change Log

| Date | Version | Change | Owner |
|---|---:|---|---|
| 2026-08-15 | 1.0 | Initial Kafka best practices for Spring Boot document | Software Architect |