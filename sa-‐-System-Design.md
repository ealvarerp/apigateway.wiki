# System Design and Software Architecture Best Practices - Index

## Table of Contents

- [1. Purpose](#1-purpose)
- [2. Scope](#2-scope)

- [3. Core Architecture Principles](#3-core-architecture-principles)
  - [3.1 Architecture must serve the business](#31-architecture-must-serve-the-business)
  - [3.2 Prefer simplicity](#32-prefer-simplicity)
  - [3.3 Design for change](#33-design-for-change)
  - [3.4 Optimize for maintainability](#34-optimize-for-maintainability)
  - [3.5 Make coupling and cohesion explicit](#35-make-coupling-and-cohesion-explicit)
  - [3.6 Design for failure](#36-design-for-failure)
  - [3.7 Make security part of the architecture](#37-make-security-part-of-the-architecture)
  - [3.8 Design for observability](#38-design-for-observability)
  - [3.9 Use evidence-based architecture](#39-use-evidence-based-architecture)

- [4. Architecture Decision Process](#4-architecture-decision-process)
  - [4.1 Define the problem clearly](#41-define-the-problem-clearly)
  - [4.2 Identify architectural drivers](#42-identify-architectural-drivers)
  - [4.3 Evaluate options](#43-evaluate-options)
  - [4.4 Record decisions using ADRs](#44-record-decisions-using-adrs)
  - [4.5 ADR Template](#45-adr-template)
  - [4.6 Review decisions periodically](#46-review-decisions-periodically)

- [5. Requirements and Architectural Drivers](#5-requirements-and-architectural-drivers)
  - [5.1 Functional requirements](#51-functional-requirements)
  - [5.2 Non-functional requirements](#52-non-functional-requirements)
  - [5.3 Define measurable quality attribute scenarios](#53-define-measurable-quality-attribute-scenarios)
  - [5.4 Prioritize conflicting requirements](#54-prioritize-conflicting-requirements)

- [6. System Design Process](#6-system-design-process)
  - [6.1 Start with system context](#61-start-with-system-context)
  - [6.2 Define containers and services](#62-define-containers-and-services)
  - [6.3 Define component boundaries](#63-define-component-boundaries)
  - [6.4 Define data flows](#64-define-data-flows)
  - [6.5 Define failure scenarios](#65-define-failure-scenarios)
  - [6.6 Define operational scenarios](#66-define-operational-scenarios)

- [7. Architecture Styles and Patterns](#7-architecture-styles-and-patterns)
  - [7.1 Monolithic Architecture](#71-monolithic-architecture)
  - [7.2 Modular Monolith](#72-modular-monolith)
  - [7.3 Microservices](#73-microservices)
  - [7.4 Event-Driven Architecture](#74-event-driven-architecture)
  - [7.5 Serverless Architecture](#75-serverless-architecture)
  - [7.6 Layered Architecture](#76-layered-architecture)
  - [7.7 Hexagonal Architecture / Ports and Adapters](#77-hexagonal-architecture-ports-and-adapters)
  - [7.8 CQRS](#78-cqrs)
  - [7.9 Event Sourcing](#79-event-sourcing)

- [8. Domain-Driven Design](#8-domain-driven-design)
  - [8.1 Use bounded contexts](#81-use-bounded-contexts)
  - [8.2 Use ubiquitous language](#82-use-ubiquitous-language)
  - [8.3 Model aggregates intentionally](#83-model-aggregates-intentionally)
  - [8.4 Use domain events](#84-use-domain-events)
  - [8.5 Use anti-corruption layers](#85-use-anti-corruption-layers)

- [9. API Design Best Practices](#9-api-design-best-practices)
  - [9.1 Choose the right API style](#91-choose-the-right-api-style)
  - [9.2 Design explicit contracts](#92-design-explicit-contracts)
  - [9.3 Use versioning carefully](#93-use-versioning-carefully)
  - [9.4 Design safe and idempotent APIs](#94-design-safe-and-idempotent-apis)
  - [9.5 Use consistent error contracts](#95-use-consistent-error-contracts)
  - [9.6 Use pagination for collections](#96-use-pagination-for-collections)
  - [9.7 Protect APIs](#97-protect-apis)

- [10. Data Architecture Best Practices](#10-data-architecture-best-practices)
  - [10.1 Choose the right data model](#101-choose-the-right-data-model)
  - [10.2 Normalize and denormalize intentionally](#102-normalize-and-denormalize-intentionally)
  - [10.3 Define ownership of data](#103-define-ownership-of-data)
  - [10.4 Avoid shared databases between services](#104-avoid-shared-databases-between-services)
  - [10.5 Design for schema evolution](#105-design-for-schema-evolution)
  - [10.6 Use caching carefully](#106-use-caching-carefully)
  - [10.7 Define consistency requirements](#107-define-consistency-requirements)

- [11. Integration and Messaging Best Practices](#11-integration-and-messaging-best-practices)
  - [11.1 Choose synchronous or asynchronous communication intentionally](#111-choose-synchronous-or-asynchronous-communication-intentionally)
  - [11.2 Make message consumers idempotent](#112-make-message-consumers-idempotent)
  - [11.3 Use dead-letter queues](#113-use-dead-letter-queues)
  - [11.4 Use the outbox pattern](#114-use-the-outbox-pattern)
  - [11.5 Use sagas for distributed workflows](#115-use-sagas-for-distributed-workflows)
  - [11.6 Avoid chatty integration](#116-avoid-chatty-integration)

- [12. Scalability and Performance Best Practices](#12-scalability-and-performance-best-practices)
  - [12.1 Define performance targets](#121-define-performance-targets)
  - [12.2 Design stateless services where possible](#122-design-stateless-services-where-possible)
  - [12.3 Partition work](#123-partition-work)
  - [12.4 Use caching strategically](#124-use-caching-strategically)
  - [12.5 Use backpressure](#125-use-backpressure)
  - [12.6 Test performance early](#126-test-performance-early)

- [13. Reliability and Resilience Best Practices](#13-reliability-and-resilience-best-practices)
  - [13.1 Define SLIs, SLOs, and SLAs](#131-define-slis-slos-and-slas)
  - [13.2 Design redundancy](#132-design-redundancy)
  - [13.3 Use timeouts everywhere](#133-use-timeouts-everywhere)
  - [13.4 Use retries safely](#134-use-retries-safely)
  - [13.5 Use circuit breakers](#135-use-circuit-breakers)
  - [13.6 Use graceful degradation](#136-use-graceful-degradation)
  - [13.7 Define disaster recovery](#137-define-disaster-recovery)

- [14. Security and Compliance Best Practices](#14-security-and-compliance-best-practices)
  - [14.1 Apply least privilege](#141-apply-least-privilege)
  - [14.2 Use strong authentication](#142-use-strong-authentication)
  - [14.3 Use explicit authorization](#143-use-explicit-authorization)
  - [14.4 Encrypt data in transit and at rest](#144-encrypt-data-in-transit-and-at-rest)
  - [14.5 Manage secrets properly](#145-manage-secrets-properly)
  - [14.6 Model threats](#146-model-threats)

- [15. Observability Best Practices](#15-observability-best-practices)
  - [15.1 Use logs, metrics, and traces together](#151-use-logs-metrics-and-traces-together)
  - [15.2 Define golden signals](#152-define-golden-signals)
  - [15.3 Make alerts actionable](#153-make-alerts-actionable)
  - [15.4 Include business observability](#154-include-business-observability)
  - [15.5 Use correlation IDs](#155-use-correlation-ids)

- [16. Delivery and Evolution Best Practices](#16-delivery-and-evolution-best-practices)
  - [16.1 Prefer incremental delivery](#161-prefer-incremental-delivery)
  - [16.2 Use trunk-based development](#162-use-trunk-based-development)
  - [16.3 Use feature flags](#163-use-feature-flags)
  - [16.4 Manage technical debt consciously](#164-manage-technical-debt-consciously)
  - [16.5 Design for deprecation](#165-design-for-deprecation)

- [17. Testing Strategy Best Practices](#17-testing-strategy-best-practices)
  - [17.1 Use a balanced test pyramid](#171-use-a-balanced-test-pyramid)
  - [17.2 Test architectural boundaries](#172-test-architectural-boundaries)
  - [17.3 Use contract testing](#173-use-contract-testing)
  - [17.4 Test failure scenarios](#174-test-failure-scenarios)
  - [17.5 Test migrations and data changes](#175-test-migrations-and-data-changes)

- [18. Deployment and Operations Best Practices](#18-deployment-and-operations-best-practices)
  - [18.1 Use CI/CD](#181-use-cicd)
  - [18.2 Use progressive delivery](#182-use-progressive-delivery)
  - [18.3 Make rollback safe](#183-make-rollback-safe)
  - [18.4 Use infrastructure as code](#184-use-infrastructure-as-code)
  - [18.5 Define runbooks](#185-define-runbooks)

- [19. Documentation Best Practices](#19-documentation-best-practices)
  - [19.1 Keep documentation close to code](#191-keep-documentation-close-to-code)
  - [19.2 Use C4 model views](#192-use-c4-model-views)
  - [19.3 Document decisions, not just diagrams](#193-document-decisions-not-just-diagrams)
  - [19.4 Maintain an architecture catalog](#194-maintain-an-architecture-catalog)
  - [19.5 Keep documentation current](#195-keep-documentation-current)

- [20. Governance Best Practices](#20-governance-best-practices)
  - [20.1 Use lightweight governance](#201-use-lightweight-governance)
  - [20.2 Define architectural guardrails](#202-define-architectural-guardrails)
  - [20.3 Use fitness functions](#203-use-fitness-functions)
  - [20.4 Review high-risk changes](#204-review-high-risk-changes)

- [21. Common Architectural Trade-offs](#21-common-architectural-trade-offs)
  - [21.1 Consistency vs Availability](#211-consistency-vs-availability)
  - [21.2 Latency vs Durability](#212-latency-vs-durability)
  - [21.3 Monolith vs Microservices](#213-monolith-vs-microservices)
  - [21.4 Synchronous vs Asynchronous](#214-synchronous-vs-asynchronous)
  - [21.5 Simplicity vs Flexibility](#215-simplicity-vs-flexibility)
  - [21.6 Security vs Usability](#216-security-vs-usability)
  - [21.7 Cost vs Resilience](#217-cost-vs-resilience)

- [22. Anti-Patterns](#22-anti-patterns)

- [23. Architecture Review Checklist](#23-architecture-review-checklist)
  - [23.1 Business Alignment](#231-business-alignment)
  - [23.2 Requirements](#232-requirements)
  - [23.3 Structure](#233-structure)
  - [23.4 Data](#234-data)
  - [23.5 Integration](#235-integration)
  - [23.6 Reliability](#236-reliability)
  - [23.7 Security](#237-security)
  - [23.8 Observability](#238-observability)
  - [23.9 Delivery](#239-delivery)

- [24. Production Readiness Checklist](#24-production-readiness-checklist)
  - [24.1 Functional](#241-functional)
  - [24.2 Operational](#242-operational)
  - [24.3 Reliability](#243-reliability)
  - [24.4 Security](#244-security)
  - [24.5 Performance](#245-performance)
  - [24.6 Compliance](#246-compliance)

- [25. Architect Decision Guidance](#25-architect-decision-guidance)

- [26. Change Log](#26-change-log)

---

## Quick Reference Index

| Topic | Reference |
|---|---|
| Business-aligned architecture | [3.1 Architecture must serve the business](#31-architecture-must-serve-the-business) |
| Simplicity | [3.2 Prefer simplicity](#32-prefer-simplicity) |
| Evolutionary design | [3.3 Design for change](#33-design-for-change) |
| Maintainability | [3.4 Optimize for maintainability](#34-optimize-for-maintainability) |
| Coupling and cohesion | [3.5 Make coupling and cohesion explicit](#35-make-coupling-and-cohesion-explicit) |
| Failure-aware design | [3.6 Design for failure](#36-design-for-failure) |
| Security by design | [3.7 Make security part of the architecture](#37-make-security-part-of-the-architecture) |
| Observability by design | [3.8 Design for observability](#38-design-for-observability) |
| Evidence-based decisions | [3.9 Use evidence-based architecture](#39-use-evidence-based-architecture) |
| Architecture decision process | [4. Architecture Decision Process](#4-architecture-decision-process) |
| ADR template | [4.5 ADR Template](#45-adr-template) |
| Functional requirements | [5.1 Functional requirements](#51-functional-requirements) |
| Non-functional requirements | [5.2 Non-functional requirements](#52-non-functional-requirements) |
| Quality attribute scenarios | [5.3 Define measurable quality attribute scenarios](#53-define-measurable-quality-attribute-scenarios) |
| Requirement prioritization | [5.4 Prioritize conflicting requirements](#54-prioritize-conflicting-requirements) |
| System context design | [6.1 Start with system context](#61-start-with-system-context) |
| Container and service design | [6.2 Define containers and services](#62-define-containers-and-services) |
| Component boundaries | [6.3 Define component boundaries](#63-define-component-boundaries) |
| Data flow design | [6.4 Define data flows](#64-define-data-flows) |
| Failure scenario design | [6.5 Define failure scenarios](#65-define-failure-scenarios) |
| Operational scenario design | [6.6 Define operational scenarios](#66-define-operational-scenarios) |
| Monolith guidance | [7.1 Monolithic Architecture](#71-monolithic-architecture) |
| Modular monolith guidance | [7.2 Modular Monolith](#72-modular-monolith) |
| Microservices guidance | [7.3 Microservices](#73-microservices) |
| Event-driven architecture | [7.4 Event-Driven Architecture](#74-event-driven-architecture) |
| Serverless architecture | [7.5 Serverless Architecture](#75-serverless-architecture) |
| Layered architecture | [7.6 Layered Architecture](#76-layered-architecture) |
| Hexagonal architecture | [7.7 Hexagonal Architecture / Ports and Adapters](#77-hexagonal-architecture-ports-and-adapters) |
| CQRS | [7.8 CQRS](#78-cqrs) |
| Event sourcing | [7.9 Event Sourcing](#79-event-sourcing) |
| Bounded contexts | [8.1 Use bounded contexts](#81-use-bounded-contexts) |
| Ubiquitous language | [8.2 Use ubiquitous language](#82-use-ubiquitous-language) |
| Aggregate design | [8.3 Model aggregates intentionally](#83-model-aggregates-intentionally) |
| Domain events | [8.4 Use domain events](#84-use-domain-events) |
| Anti-corruption layer | [8.5 Use anti-corruption layers](#85-use-anti-corruption-layers) |
| API style selection | [9.1 Choose the right API style](#91-choose-the-right-api-style) |
| API contracts | [9.2 Design explicit contracts](#92-design-explicit-contracts) |
| API versioning | [9.3 Use versioning carefully](#93-use-versioning-carefully) |
| Idempotent APIs | [9.4 Design safe and idempotent APIs](#94-design-safe-and-idempotent-apis) |
| API error contract | [9.5 Use consistent error contracts](#95-use-consistent-error-contracts) |
| API pagination | [9.6 Use pagination for collections](#96-use-pagination-for-collections) |
| API protection | [9.7 Protect APIs](#97-protect-apis) |
| Data model selection | [10.1 Choose the right data model](#101-choose-the-right-data-model) |
| Normalization and denormalization | [10.2 Normalize and denormalize intentionally](#102-normalize-and-denormalize-intentionally) |
| Data ownership | [10.3 Define ownership of data](#103-define-ownership-of-data) |
| Avoid shared databases | [10.4 Avoid shared databases between services](#104-avoid-shared-databases-between-services) |
| Schema evolution | [10.5 Design for schema evolution](#105-design-for-schema-evolution) |
| Caching strategy | [10.6 Use caching carefully](#106-use-caching-carefully) |
| Consistency strategy | [10.7 Define consistency requirements](#107-define-consistency-requirements) |
| Sync vs async integration | [11.1 Choose synchronous or asynchronous communication intentionally](#111-choose-synchronous-or-asynchronous-communication-intentionally) |
| Idempotent consumers | [11.2 Make message consumers idempotent](#112-make-message-consumers-idempotent) |
| Dead-letter queues | [11.3 Use dead-letter queues](#113-use-dead-letter-queues) |
| Outbox pattern | [11.4 Use the outbox pattern](#114-use-the-outbox-pattern) |
| Saga pattern | [11.5 Use sagas for distributed workflows](#115-use-sagas-for-distributed-workflows) |
| Avoid chatty integration | [11.6 Avoid chatty integration](#116-avoid-chatty-integration) |
| Performance targets | [12.1 Define performance targets](#121-define-performance-targets) |
| Stateless services | [12.2 Design stateless services where possible](#122-design-stateless-services-where-possible) |
| Partitioning | [12.3 Partition work](#123-partition-work) |
| Strategic caching | [12.4 Use caching strategically](#124-use-caching-strategically) |
| Backpressure | [12.5 Use backpressure](#125-use-backpressure) |
| Performance testing | [12.6 Test performance early](#126-test-performance-early) |
| SLIs, SLOs, and SLAs | [13.1 Define SLIs, SLOs, and SLAs](#131-define-slis-slos-and-slas) |
| Redundancy | [13.2 Design redundancy](#132-design-redundancy) |
| Timeouts | [13.3 Use timeouts everywhere](#133-use-timeouts-everywhere) |
| Safe retries | [13.4 Use retries safely](#134-use-retries-safely) |
| Circuit breakers | [13.5 Use circuit breakers](#135-use-circuit-breakers) |
| Graceful degradation | [13.6 Use graceful degradation](#136-use-graceful-degradation) |
| Disaster recovery | [13.7 Define disaster recovery](#137-define-disaster-recovery) |
| Least privilege | [14.1 Apply least privilege](#141-apply-least-privilege) |
| Authentication | [14.2 Use strong authentication](#142-use-strong-authentication) |
| Authorization | [14.3 Use explicit authorization](#143-use-explicit-authorization) |
| Encryption | [14.4 Encrypt data in transit and at rest](#144-encrypt-data-in-transit-and-at-rest) |
| Secrets management | [14.5 Manage secrets properly](#145-manage-secrets-properly) |
| Threat modeling | [14.6 Model threats](#146-model-threats) |
| Logs, metrics, and traces | [15.1 Use logs, metrics, and traces together](#151-use-logs-metrics-and-traces-together) |
| Golden signals | [15.2 Define golden signals](#152-define-golden-signals) |
| Actionable alerts | [15.3 Make alerts actionable](#153-make-alerts-actionable) |
| Business observability | [15.4 Include business observability](#154-include-business-observability) |
| Correlation IDs | [15.5 Use correlation IDs](#155-use-correlation-ids) |
| Incremental delivery | [16.1 Prefer incremental delivery](#161-prefer-incremental-delivery) |
| Trunk-based development | [16.2 Use trunk-based development](#162-use-trunk-based-development) |
| Feature flags | [16.3 Use feature flags](#163-use-feature-flags) |
| Technical debt | [16.4 Manage technical debt consciously](#164-manage-technical-debt-consciously) |
| Deprecation strategy | [16.5 Design for deprecation](#165-design-for-deprecation) |
| Test pyramid | [17.1 Use a balanced test pyramid](#171-use-a-balanced-test-pyramid) |
| Boundary testing | [17.2 Test architectural boundaries](#172-test-architectural-boundaries) |
| Contract testing | [17.3 Use contract testing](#173-use-contract-testing) |
| Failure testing | [17.4 Test failure scenarios](#174-test-failure-scenarios) |
| Migration testing | [17.5 Test migrations and data changes](#175-test-migrations-and-data-changes) |
| CI/CD | [18.1 Use CI/CD](#181-use-cicd) |
| Progressive delivery | [18.2 Use progressive delivery](#182-use-progressive-delivery) |
| Safe rollback | [18.3 Make rollback safe](#183-make-rollback-safe) |
| Infrastructure as code | [18.4 Use infrastructure as code](#184-use-infrastructure-as-code) |
| Runbooks | [18.5 Define runbooks](#185-define-runbooks) |
| Documentation near code | [19.1 Keep documentation close to code](#191-keep-documentation-close-to-code) |
| C4 model | [19.2 Use C4 model views](#192-use-c4-model-views) |
| ADR documentation | [19.3 Document decisions, not just diagrams](#193-document-decisions-not-just-diagrams) |
| Architecture catalog | [19.4 Maintain an architecture catalog](#194-maintain-an-architecture-catalog) |
| Lightweight governance | [20.1 Use lightweight governance](#201-use-lightweight-governance) |
| Architectural guardrails | [20.2 Define architectural guardrails](#202-define-architectural-guardrails) |
| Fitness functions | [20.3 Use fitness functions](#203-use-fitness-functions) |
| High-risk review | [20.4 Review high-risk changes](#204-review-high-risk-changes) |
| Trade-off analysis | [21. Common Architectural Trade-offs](#21-common-architectural-trade-offs) |
| Consistency vs availability | [21.1 Consistency vs Availability](#211-consistency-vs-availability) |
| Monolith vs microservices | [21.3 Monolith vs Microservices](#213-monolith-vs-microservices) |
| Sync vs async | [21.4 Synchronous vs Asynchronous](#214-synchronous-vs-asynchronous) |
| Anti-patterns | [22. Anti-Patterns](#22-anti-patterns) |
| Architecture review checklist | [23. Architecture Review Checklist](#23-architecture-review-checklist) |
| Production readiness checklist | [24. Production Readiness Checklist](#24-production-readiness-checklist) |
| Decision guidance | [25. Architect Decision Guidance](#25-architect-decision-guidance) |
| Change log | [26. Change Log](#26-change-log) |
---
id: system-design-software-architecture-best-practices
title: System Design and Software Architecture Best Practices
owner: Software Architect
status: Draft
created: 2026-08-15
updated: 2026-08-15
version: 1.0
audience:
  - Software Architects
  - Tech Leads
  - Engineering Managers
  - Backend Engineers
  - Platform Engineers
  - Product Managers
tags:
  - system-design
  - software-architecture
  - best-practices
  - architecture
  - engineering
---

# System Design and Software Architecture Best Practices

## 1. Purpose

This document defines best practices for system design and software architecture.

Its goal is to help teams design systems that are:

- Aligned with business needs
- Maintainable
- Scalable
- Secure
- Observable
- Resilient
- Cost-aware
- Easy to evolve
- Operable in production

This guide is intended to support architectural decision-making, design reviews, and long-term system evolution.

---

## 2. Scope

This guide applies to:

- Greenfield system design
- Brownfield modernization
- Microservices and modular monoliths
- Event-driven architectures
- API design
- Data architecture
- Cloud and hybrid systems
- Integration architecture
- Platform engineering
- Architecture reviews
- Technical decision records
- Non-functional requirement definition

---

## 3. Core Architecture Principles

### 3.1 Architecture must serve the business

Software architecture exists to enable business outcomes.

Every architectural decision should consider:

- Business goals
- Time to market
- Cost
- Risk
- Compliance
- Customer experience
- Operational capability
- Team structure

Avoid architecture for architecture’s sake.

### 3.2 Prefer simplicity

Choose the simplest design that satisfies current requirements and allows controlled evolution.

Avoid:

- Premature microservices
- Excessive abstraction
- Unnecessary distributed systems
- Over-engineered data platforms
- Resume-driven technology selection

Simple systems are easier to:

- Understand
- Test
- Deploy
- Debug
- Operate
- Evolve

### 3.3 Design for change

Requirements will change.

Good architecture enables change by:

- Isolating business rules
- Using clear boundaries
- Reducing coupling
- Supporting incremental delivery
- Allowing feature flags
- Enabling safe refactoring
- Keeping deployment risk low

### 3.4 Optimize for maintainability

Most system cost occurs after initial delivery.

Prefer designs that are easy to maintain by:

- Keeping code readable
- Defining clear module boundaries
- Avoiding hidden dependencies
- Minimizing shared mutable state
- Automating tests
- Documenting key decisions
- Reducing operational complexity

### 3.5 Make coupling and cohesion explicit

High cohesion and low coupling are fundamental.

Prefer:

- Modules that own their behavior
- Clear interfaces
- Minimal shared models
- Limited cross-context dependencies
- Explicit integration contracts

Avoid:

- Shared databases across services
- Chatty services
- Distributed monoliths
- Implicit dependencies
- Circular dependencies

### 3.6 Design for failure

Assume that systems will fail.

Design for:

- Partial failures
- Timeouts
- Retries
- Backpressure
- Degradation
- Failover
- Data inconsistency
- Deployment errors
- Dependency outages

A good design is not only correct under success conditions, but safe under failure conditions.

### 3.7 Make security part of the architecture

Security cannot be added at the end.

Include security from the beginning:

- Authentication
- Authorization
- Encryption
- Least privilege
- Secrets management
- Auditability
- Threat modeling
- Compliance requirements

### 3.8 Design for observability

A system that cannot be observed cannot be operated safely.

Every important system should expose:

- Metrics
- Logs
- Traces
- Health checks
- Business indicators
- Error context
- Dependency status

### 3.9 Use evidence-based architecture

Architecture decisions should be based on:

- Requirements
- Constraints
- Trade-offs
- Experiments
- Load tests
- Production evidence
- Operational experience

Avoid decisions based only on opinion, trends, or assumptions.

---

## 4. Architecture Decision Process

### 4.1 Define the problem clearly

Before choosing a solution, define:

- Business problem
- Technical problem
- Constraints
- Stakeholders
- Current pain points
- Desired outcomes
- Success metrics

A poorly defined problem leads to incorrect architecture.

### 4.2 Identify architectural drivers

Architectural drivers are forces that shape the design.

Examples:

- Required availability
- Latency targets
- Data volume
- Compliance
- Team size
- Delivery speed
- Cost ceiling
- Security level
- Regulatory constraints

### 4.3 Evaluate options

For each major decision, evaluate at least two options.

Compare options using:

- Benefits
- Costs
- Risks
- Complexity
- Reversibility
- Operational impact
- Team capability
- Time to market

### 4.4 Record decisions using ADRs

Important decisions should be documented.

Use Architecture Decision Records for:

- Technology selection
- Architecture style
- Data model strategy
- Integration patterns
- API contract strategy
- Security model
- Scalability approach
- Migration strategy

### 4.5 ADR Template

Use the following structure for architectural decisions:

```markdown
# ADR-XXX: Title

## Status

Proposed | Accepted | Rejected | Deprecated | Superseded by ADR-YYY

## Context

Describe the forces, constraints, and situation requiring a decision.

## Decision

Describe the decision made.

## Alternatives Considered

### Option A

Pros:
- ...

Cons:
- ...

### Option B

Pros:
- ...

Cons:
- ...

## Consequences

### Positive

- ...

### Negative

- ...

### Risks

- ...

## Compliance and Security Impact

Describe security, compliance, or regulatory impact.

## Operational Impact

Describe monitoring, deployment, and support impact.

## Review Date

YYYY-MM-DD
```

### 4.6 Review decisions periodically

Architecture decisions should be revisited when:

- Requirements change
- Scale changes
- Team structure changes
- Costs change
- Production incidents reveal weaknesses
- Technology becomes deprecated
- New compliance constraints appear

---

## 5. Requirements and Architectural Drivers

### 5.1 Functional requirements

Functional requirements describe what the system must do.

Examples:

- Create orders
- Process payments
- Send notifications
- Generate reports
- Manage users
- Audit changes

Functional requirements are important, but architecture is often driven by non-functional requirements.

### 5.2 Non-functional requirements

Non-functional requirements define quality attributes.

Common categories:

| Category | Examples |
|---|---|
| Performance | Latency, throughput, response time |
| Scalability | Users, transactions, data volume growth |
| Availability | Uptime, failover, maintenance windows |
| Reliability | Error rate, data durability, recovery |
| Security | Authentication, authorization, encryption |
| Compliance | GDPR, PCI-DSS, HIPAA, SOC 2 |
| Maintainability | Modularity, testability, readability |
| Observability | Logs, metrics, traces, alerts |
| Usability | UX, accessibility, latency perception |
| Cost | Infrastructure, licensing, support |
| Portability | Cloud provider, runtime, environment |

### 5.3 Define measurable quality attribute scenarios

Avoid vague requirements such as:

- The system must be fast
- The system must be scalable
- The system must be secure

Prefer measurable scenarios:

| Attribute | Scenario |
|---|---|
| Performance | API p95 latency under 300 ms at 1,000 requests per second |
| Availability | Service available 99.9% monthly excluding planned maintenance |
| Scalability | Support 10x traffic increase without architectural redesign |
| Reliability | No data loss for committed payment events |
| Security | All API access requires authenticated and authorized tokens |
| Recovery | Recover critical service within 30 minutes after failure |

### 5.4 Prioritize conflicting requirements

Most architecture is about trade-offs.

When requirements conflict, prioritize explicitly.

Examples:

- Consistency vs availability
- Latency vs durability
- Security vs usability
- Delivery speed vs quality
- Cost vs redundancy
- Flexibility vs simplicity

Document the priority and reason.

---

## 6. System Design Process

### 6.1 Start with system context

Before designing internals, define the system boundary.

Identify:

- Users
- External systems
- Third-party services
- Data sources
- Regulatory boundaries
- Channels
- Business processes

A context view answers:

- Who uses the system?
- What systems interact with it?
- What data enters and leaves?
- What failures matter?
- What boundaries exist?

### 6.2 Define containers and services

After context, define major deployable units.

Examples:

- Web frontend
- Mobile backend
- API service
- Worker service
- Batch processor
- Event consumer
- Reporting service
- Data pipeline
- Integration adapter

For each container, define:

- Responsibility
- Technology
- Data ownership
- Dependencies
- API contract
- Failure behavior
- Scaling model
- Observability needs

### 6.3 Define component boundaries

Inside each service or application, define components.

Good component boundaries:

- Reflect business capabilities
- Own related behavior
- Reduce coupling
- Support independent testing
- Make code easier to navigate

### 6.4 Define data flows

For each critical capability, describe:

- Where data originates
- Where it is stored
- How it is transformed
- Who consumes it
- How failures are handled
- How consistency is maintained

### 6.5 Define failure scenarios

Design reviews should include failure cases.

Examples:

- Database unavailable
- Message broker unavailable
- Third-party timeout
- Duplicate message
- Deployment failure
- Traffic spike
- Data corruption
- Security breach
- Configuration error

### 6.6 Define operational scenarios

Design must include operations.

Consider:

- Deployment
- Rollback
- Scaling
- Monitoring
- Alerting
- Debugging
- Data repair
- Incident response
- Disaster recovery

---

## 7. Architecture Styles and Patterns

### 7.1 Monolithic Architecture

A monolith can be a good starting point.

Use when:

- Team is small
- Domain is not well understood
- Delivery speed is important
- Operational simplicity matters
- Scaling requirements are moderate

Best practices:

- Use modular structure
- Define internal boundaries
- Avoid shared mutable domain models
- Keep deployment pipeline simple
- Prepare extraction points if needed

### 7.2 Modular Monolith

A modular monolith is often the best default for many teams.

Benefits:

- Simpler deployment
- Easier debugging
- Faster local development
- Lower operational cost
- Clear module boundaries
- Easier evolution into services later

Best practices:

- Enforce module boundaries
- Use explicit module APIs
- Avoid cross-module database joins where possible
- Use events for decoupling where useful
- Keep modules independently testable

### 7.3 Microservices

Microservices are useful but costly.

Use when:

- Domain boundaries are clear
- Teams are independent
- Scaling needs differ by service
- Deployment independence is required
- Operational maturity is high
- Platform support exists

Avoid microservices when:

- Domain is unclear
- Team is small
- Operational maturity is low
- Distributed tracing is not available
- Data ownership is unclear
- Delivery speed is more important than independent scaling

Microservice best practices:

- Own data per service
- Define clear APIs
- Avoid shared databases
- Use asynchronous integration where possible
- Implement observability
- Use contract testing
- Design for failure
- Avoid distributed monoliths

### 7.4 Event-Driven Architecture

Event-driven architecture supports decoupling and scalability.

Use when:

- Events are meaningful business facts
- Consumers can process asynchronously
- Temporal coupling must be reduced
- Multiple consumers need the same events
- Event replay is useful

Best practices:

- Treat events as contracts
- Version events
- Make consumers idempotent
- Use dead-letter queues
- Monitor consumer lag
- Preserve correlation IDs
- Document ownership

### 7.5 Serverless Architecture

Serverless can reduce operational burden.

Use when:

- Workload is event-driven
- Traffic is variable
- Scale-to-zero is valuable
- Infrastructure management should be minimized

Considerations:

- Cold starts
- Vendor lock-in
- Observability
- Cost at scale
- Timeout limits
- Testing complexity

### 7.6 Layered Architecture

Layered architecture separates concerns vertically.

Common layers:

- Presentation
- Application
- Domain
- Infrastructure

Best practices:

- Keep domain logic independent
- Avoid infrastructure leakage into domain
- Keep layers consistent
- Do not bypass layers for convenience

### 7.7 Hexagonal Architecture / Ports and Adapters

Hexagonal architecture isolates business logic from external systems.

Use when:

- Domain logic is complex
- External integrations change often
- Testability is important
- Technology independence matters

Best practices:

- Define ports for use cases
- Use adapters for frameworks
- Keep domain model pure
- Avoid framework annotations in core domain where possible

### 7.8 CQRS

Command Query Responsibility Segregation separates write and read models.

Use when:

- Read and write needs differ significantly
- Scaling reads and writes independently is needed
- Queries are complex
- Event sourcing is used

Avoid when:

- System is simple
- Team is unfamiliar with the pattern
- Consistency requirements are not well understood

### 7.9 Event Sourcing

Event sourcing stores state changes as events.

Use when:

- Audit history is critical
- Temporal queries are needed
- Replay is valuable
- Domain events are first-class concepts

Considerations:

- Complexity increases
- Query models need projections
- Schema evolution is harder
- Operational tooling is required

---

## 8. Domain-Driven Design

### 8.1 Use bounded contexts

A bounded context defines the boundary of a model.

Use bounded contexts to avoid:

- Ambiguous terms
- Shared models that become coupled
- Conflicting business rules
- Over-centralized domain models

Examples:

- Sales context
- Billing context
- Inventory context
- Identity context
- Notification context
- Analytics context

### 8.2 Use ubiquitous language

Developers, product managers, and domain experts should use the same language.

This language should appear in:

- Code
- Events
- APIs
- Documentation
- Database names
- Dashboards
- Error messages

### 8.3 Model aggregates intentionally

Aggregates protect business invariants.

Best practices:

- Keep aggregates small
- Reference other aggregates by ID
- Avoid large object graphs
- Prefer eventual consistency across aggregates
- Protect invariants inside the aggregate

### 8.4 Use domain events

Domain events represent meaningful business facts.

Examples:

- OrderPlaced
- PaymentCaptured
- InventoryReserved
- CustomerRegistered
- SubscriptionCancelled

Best practices:

- Use past-tense names
- Keep events immutable
- Version event schemas
- Avoid leaking internal implementation
- Document ownership

### 8.5 Use anti-corruption layers

When integrating with legacy or external systems, use an anti-corruption layer.

It prevents external models from damaging internal domain models.

Use when:

- Integrating legacy systems
- Consuming third-party APIs
- Migrating between systems
- Working with poorly designed contracts

---

## 9. API Design Best Practices

### 9.1 Choose the right API style

| Style | Use When |
|---|---|
| REST | General-purpose resource APIs, broad ecosystem |
| GraphQL | Client-driven queries, flexible frontend needs |
| gRPC | High-performance internal service communication |
| Async events | Decoupled, eventual-consistency workflows |
| Webhooks | External notification delivery |
| Batch APIs | Bulk processing or imports |

Do not choose technology before understanding communication needs.

### 9.2 Design explicit contracts

APIs should define:

- Resources or operations
- Request models
- Response models
- Error contract
- Versioning
- Authentication
- Authorization
- Rate limits
- Idempotency
- Pagination
- Sorting
- Filtering

### 9.3 Use versioning carefully

Prefer backward-compatible changes when possible.

Use versioning when breaking changes are unavoidable.

Common strategies:

- URL version: `/v1/orders`
- Header version
- Schema version
- Event version: `orders.order.created.v1`

Avoid silently breaking consumers.

### 9.4 Design safe and idempotent APIs

Important for reliability and retries.

Use:

- Idempotency keys for POST operations
- Conditional updates for PATCH/PUT
- Optimistic concurrency where needed
- Retry-safe operations

### 9.5 Use consistent error contracts

Errors should be predictable.

Include:

- Error code
- Message safe for clients
- Validation details
- Request ID
- Timestamp
- Documentation link

Do not expose:

- Stack traces
- Internal class names
- SQL errors
- Secrets
- Sensitive data

### 9.6 Use pagination for collections

Avoid returning unbounded collections.

Prefer:

- Cursor-based pagination for large datasets
- Offset pagination for simple use cases
- Explicit page size limits

### 9.7 Protect APIs

Every API should define:

- Authentication
- Authorization
- Rate limiting
- Input validation
- Audit logging
- Threat model
- Tenant isolation

---

## 10. Data Architecture Best Practices

### 10.1 Choose the right data model

Different data needs require different stores.

Examples:

| Need | Possible Technology |
|---|---|
| Transactional data | PostgreSQL, MySQL |
| Document data | MongoDB, Cosmos DB |
| Key-value data | Redis, DynamoDB |
| Search | Elasticsearch, OpenSearch |
| Analytics | BigQuery, Snowflake, Redshift |
| Time-series | InfluxDB, TimescaleDB |
| Graph relationships | Neo4j, Neptune |

Avoid using one database for every problem by default.

### 10.2 Normalize and denormalize intentionally

Normalization helps consistency.

Denormalization helps read performance and scalability.

Use denormalization when:

- Read volume is high
- Query latency is critical
- Data duplication is acceptable
- Update complexity is controlled

Document the trade-off.

### 10.3 Define ownership of data

Every important data entity should have an owner.

Data ownership includes:

- Schema
- Quality
- Access
- Lifecycle
- Documentation
- Compliance
- Migration strategy

Avoid shared ownership without accountability.

### 10.4 Avoid shared databases between services

Shared databases create coupling.

Prefer:

- Service-owned data
- API access
- Event publication
- Read replicas for reporting where appropriate
- Data contracts for analytics

### 10.5 Design for schema evolution

Schemas will change.

Plan for:

- Backward compatibility
- Forward compatibility
- Migration steps
- Dual-write periods
- Feature flags
- Versioned schemas
- Data backfills

### 10.6 Use caching carefully

Caching improves performance but adds complexity.

Consider:

- TTL
- Invalidation
- Cache stampede
- Consistency
- Serialization
- Sensitive data
- Observability

Use caches for hot paths, not as a substitute for good data design.

### 10.7 Define consistency requirements

Not all data requires strong consistency.

Classify data by need:

- Strong consistency
- Read-your-writes
- Eventual consistency
- Stale-read tolerance
- Compensating transactions

Make the choice explicit.

---

## 11. Integration and Messaging Best Practices

### 11.1 Choose synchronous or asynchronous communication intentionally

| Communication | Use When |
|---|---|
| Synchronous | Immediate answer required, simple flow |
| Asynchronous | Decoupling, scaling, retries, event processing |
| Batch | Large volume, non-real-time |
| Streaming | Continuous high-volume processing |

Do not make everything synchronous by default.

### 11.2 Make message consumers idempotent

Duplicates can happen.

Use:

- Message IDs
- Business keys
- Deduplication tables
- Upserts
- Conditional updates

### 11.3 Use dead-letter queues

Unprocessable messages should not block systems.

Send to DLQ when:

- Deserialization fails
- Validation fails permanently
- Business rules reject message
- Retry limit exceeded

DLQs must be monitored.

### 11.4 Use the outbox pattern

When writing to a database and publishing an event, use an outbox pattern or CDC.

This avoids dual-write inconsistency.

### 11.5 Use sagas for distributed workflows

For long-running business processes, use sagas.

Choose:

- Choreography for simpler flows
- Orchestration for complex flows with clear coordination

Define compensation actions.

### 11.6 Avoid chatty integration

Avoid designs with too many small remote calls.

Prefer:

- Coarse-grained APIs
- Event publication
- Batch operations
- Local caching
- Materialized views

---

## 12. Scalability and Performance Best Practices

### 12.1 Define performance targets

Use measurable targets:

- p50 latency
- p95 latency
- p99 latency
- Requests per second
- Concurrent users
- Batch processing window
- Data volume growth

### 12.2 Design stateless services where possible

Stateless services are easier to scale.

Move state to:

- Database
- Cache
- Session store
- Object storage

### 12.3 Partition work

Use partitioning when volume grows.

Options:

- Horizontal service scaling
- Database sharding
- Queue partitioning
- Tenant partitioning
- Regional partitioning

Partitioning should be aligned with business keys.

### 12.4 Use caching strategically

Cache:

- Reference data
- Session data
- Computed results
- API responses
- Database query results

Do not cache sensitive data without protection.

### 12.5 Use backpressure

Protect systems from overload.

Use:

- Rate limiting
- Queue buffering
- Load shedding
- Timeout enforcement
- Retry budgets
- Circuit breakers

### 12.6 Test performance early

Performance should be validated with:

- Load tests
- Stress tests
- Soak tests
- Spike tests
- Failure injection

Do not wait for production incidents.

---

## 13. Reliability and Resilience Best Practices

### 13.1 Define SLIs, SLOs, and SLAs

| Term | Meaning |
|---|---|
| SLI | Service Level Indicator |
| SLO | Service Level Objective |
| SLA | Service Level Agreement |

Examples of SLIs:

- Availability
- Latency
- Error rate
- Freshness
- Data durability

### 13.2 Design redundancy

Avoid single points of failure.

Use:

- Multiple instances
- Multiple zones
- Managed databases with failover
- Replicated storage
- Load balancers
- Graceful degradation

### 13.3 Use timeouts everywhere

Every remote call should have a timeout.

This includes:

- HTTP clients
- Database queries
- Message broker calls
- gRPC calls
- Cache calls
- External APIs

### 13.4 Use retries safely

Retry only safe operations.

Use:

- Exponential backoff
- Jitter
- Retry limits
- Idempotency
- Retry budgets

Do not retry:

- Invalid requests
- Authorization failures
- Validation failures
- Non-idempotent operations without protection

### 13.5 Use circuit breakers

Circuit breakers prevent cascading failures.

Use when calling:

- External APIs
- Databases
- Message brokers
- Legacy systems
- Third-party services

### 13.6 Use graceful degradation

If a dependency fails, decide what still works.

Examples:

- Show cached data
- Disable non-critical feature
- Queue work for later
- Return partial response
- Show informative error

### 13.7 Define disaster recovery

Critical systems need:

- Backup strategy
- Restore testing
- RPO
- RTO
- Failover plan
- Communication plan
- Recovery runbooks

---

## 14. Security and Compliance Best Practices

### 14.1 Apply least privilege

Grant only required permissions to:

- Users
- Services
- Containers
- Pipelines
- Databases
- Cloud roles

### 14.2 Use strong authentication

Prefer:

- OAuth2
- OpenID Connect
- Managed identity providers
- MFA for sensitive access

Avoid:

- Shared accounts
- Hardcoded credentials
- Weak password policies

### 14.3 Use explicit authorization

Enforce authorization at:

- API boundary
- Service method
- Data access layer
- Tenant boundary
- Administrative operations

### 14.4 Encrypt data in transit and at rest

Use:

- TLS for transit
- Managed encryption for storage
- Secure key management
- Certificate rotation

### 14.5 Manage secrets properly

Never store secrets in:

- Code
- Docker images
- Logs
- Git repositories
- CI output
- ConfigMaps without protection

Use:

- Secret manager
- Vault
- Cloud KMS
- Rotating credentials

### 14.6 Model threats

For critical systems, perform threat modeling.

Consider:

- Spoofing
- Tampering
- Repudiation
- Information disclosure
- Denial of service
- Elevation of privilege

---

## 15. Observability Best Practices

### 15.1 Use logs, metrics, and traces together

| Signal | Purpose |
|---|---|
| Logs | Detailed event context |
| Metrics | Aggregated system health |
| Traces | Request flow across services |

Use all three for distributed systems.

### 15.2 Define golden signals

For services, monitor:

- Latency
- Traffic
- Errors
- Saturation

For queues:

- Queue depth
- Consumer lag
- Dead-letter count

For databases:

- Connection pool usage
- Query latency
- Replication lag
- Lock contention

### 15.3 Make alerts actionable

Alert only when:

- A user is affected
- A business process is affected
- An operator must act
- A threshold indicates risk

Avoid alert fatigue.

### 15.4 Include business observability

Technical metrics are not enough.

Monitor business indicators:

- Orders created
- Payments completed
- Failed payments
- Signups
- Notification delivery
- Fraud checks
- Retry volume
- SLA breaches

### 15.5 Use correlation IDs

Trace requests across:

- APIs
- Queues
- Workers
- Databases
- External calls

Correlation IDs help debugging and incident response.

---

## 16. Delivery and Evolution Best Practices

### 16.1 Prefer incremental delivery

Deliver in small increments.

Benefits:

- Faster feedback
- Lower risk
- Easier rollback
- Better learning
- Reduced batch size

### 16.2 Use trunk-based development

Trunk-based development supports fast delivery.

Use:

- Small branches
- Continuous integration
- Feature flags
- Automated tests
- Frequent merges

### 16.3 Use feature flags

Feature flags support:

- Incomplete work hiding
- Canary release
- A/B testing
- Emergency kill switches
- Progressive rollout

Ensure flags are cleaned up.

### 16.4 Manage technical debt consciously

Technical debt is not always bad.

Track:

- Why debt was taken
- Impact
- Cost of delay
- Remediation plan
- Risk exposure

Avoid invisible debt.

### 16.5 Design for deprecation

Systems and APIs should have exit strategies.

Define:

- Deprecation policy
- Communication plan
- Migration path
- Sunset timeline
- Monitoring of legacy usage

---

## 17. Testing Strategy Best Practices

### 17.1 Use a balanced test pyramid

| Test Type | Purpose | Volume |
|---|---|---:|
| Unit Tests | Isolated logic | High |
| Integration Tests | Boundaries and dependencies | Medium |
| Contract Tests | API and event compatibility | Medium |
| End-to-End Tests | Critical journeys | Low |
| Performance Tests | Scalability and latency | As needed |
| Security Tests | Vulnerabilities and misuse | As needed |

### 17.2 Test architectural boundaries

Important boundaries to test:

- Database access
- Message producers
- Message consumers
- External APIs
- Authentication
- Authorization
- Configuration loading
- File storage
- Cache access

### 17.3 Use contract testing

Contract testing prevents integration regressions.

Use for:

- REST APIs
- gRPC contracts
- Kafka events
- Webhooks
- Internal SDKs

### 17.4 Test failure scenarios

Do not test only success paths.

Test:

- Timeouts
- Retries
- Duplicate messages
- Invalid input
- Authorization failure
- Broker failure
- Database failure
- Partial failures

### 17.5 Test migrations and data changes

Data migrations must be tested for:

- Correctness
- Rollback
- Performance
- Idempotency
- Backward compatibility
- Data integrity

---

## 18. Deployment and Operations Best Practices

### 18.1 Use CI/CD

Every production change should go through:

- Build
- Test
- Security scan
- Artifact publishing
- Deployment
- Verification

Avoid manual production deployments.

### 18.2 Use progressive delivery

For critical systems, use:

- Canary deployments
- Blue/green deployments
- Rolling updates
- Feature-flag rollout
- Automated rollback

### 18.3 Make rollback safe

Every deployment should have a rollback plan.

Consider:

- Code rollback
- Database migration compatibility
- Feature flag disablement
- Configuration rollback
- Data repair plan

### 18.4 Use infrastructure as code

Infrastructure should be reproducible.

Use IaC for:

- Networks
- Clusters
- Databases
- Permissions
- Secrets references
- Pipelines
- Monitoring

### 18.5 Define runbooks

Critical services need runbooks for:

- Deployment
- Rollback
- Incident response
- Data recovery
- Scaling
- Failover
- Debugging
- Alert investigation

---

## 19. Documentation Best Practices

### 19.1 Keep documentation close to code

Documentation should be maintained with the system.

Store near code:

- README
- ADRs
- Runbooks
- Architecture diagrams
- API contracts
- Deployment notes
- Testing strategy

### 19.2 Use C4 model views

Useful architecture views:

| View | Purpose |
|---|---|
| Context | System boundary and external actors |
| Container | Deployable units and interactions |
| Component | Internal module structure |
| Code | Detailed implementation view |

Do not over-document low-value details.

### 19.3 Document decisions, not just diagrams

Diagrams show structure.

ADRs explain:

- Why a decision was made
- What alternatives were considered
- What trade-offs were accepted
- When the decision should be revisited

### 19.4 Maintain an architecture catalog

For each system, keep:

- Owner
- Purpose
- Dependencies
- Data ownership
- APIs
- Events
- Dashboards
- Alerts
- Runbooks
- ADRs
- Risk register

### 19.5 Keep documentation current

Outdated documentation can be dangerous.

Update documentation when:

- Architecture changes
- Incidents reveal gaps
- APIs change
- Data models change
- Ownership changes
- Compliance requirements change

---

## 20. Governance Best Practices

### 20.1 Use lightweight governance

Governance should enable good decisions, not block delivery.

Use:

- Architecture review for high-risk changes
- ADRs for important decisions
- Quality gates in CI
- Fitness functions where useful
- Platform standards
- Reusable patterns

Avoid:

- Ivory-tower architecture
- Excessive approval layers
- Documentation without value
- Governance disconnected from delivery

### 20.2 Define architectural guardrails

Guardrails are reusable constraints.

Examples:

- All services must expose health checks
- All APIs must authenticate
- All events must include correlation ID
- All secrets must come from secret manager
- All databases must have backups
- All deployments must be reversible

### 20.3 Use fitness functions

Fitness functions validate architectural properties.

Examples:

- No circular dependencies
- Test coverage threshold
- Dependency vulnerability scan passes
- API breaking change check passes
- Accessibility check passes
- Performance test passes
- Container image scan passes

### 20.4 Review high-risk changes

Require architecture review for:

- New public APIs
- Major data model changes
- New integration patterns
- Security model changes
- Cloud account or network changes
- High-cost infrastructure
- Critical performance requirements
- Compliance-sensitive features

---

## 21. Common Architectural Trade-offs

### 21.1 Consistency vs Availability

| Choice | Benefit | Cost |
|---|---|---|
| Strong consistency | Data correctness | Reduced availability under partition |
| Eventual consistency | Higher availability | Temporary inconsistency, compensation complexity |

Use strong consistency for critical invariants. Use eventual consistency where acceptable.

### 21.2 Latency vs Durability

| Choice | Benefit | Cost |
|---|---|---|
| Synchronous write | Simpler correctness | Higher latency |
| Async write | Lower latency | Risk of loss without safeguards |

Use durable queues or outbox patterns when async durability matters.

### 21.3 Monolith vs Microservices

| Choice | Benefit | Cost |
|---|---|---|
| Monolith | Simplicity, speed | Scaling and coupling limits |
| Microservices | Independence, scaling | Operational complexity |

Start modular unless there is strong evidence for distributed services.

### 21.4 Synchronous vs Asynchronous

| Choice | Benefit | Cost |
|---|---|---|
| Synchronous | Simple request/response | Temporal coupling |
| Asynchronous | Decoupling, resilience | Eventual consistency complexity |

Use async for decoupling and scalability, not by default.

### 21.5 Simplicity vs Flexibility

| Choice | Benefit | Cost |
|---|---|---|
| Simple design | Fast delivery | May require redesign |
| Flexible design | Supports future cases | Early complexity |

Avoid speculative flexibility.

### 21.6 Security vs Usability

| Choice | Benefit | Cost |
|---|---|---|
| Strong security | Reduced risk | User friction |
| Smooth UX | Easier use | Potential risk |

Apply risk-based security, especially for sensitive operations.

### 21.7 Cost vs Resilience

| Choice | Benefit | Cost |
|---|---|---|
| High redundancy | High availability | Higher infrastructure cost |
| Lower redundancy | Lower cost | Higher outage risk |

Align with business criticality.

---

## 22. Anti-Patterns

| Anti-Pattern | Risk | Better Practice |
|---|---|---|
| Distributed monolith | Coupling and deployment pain | Define bounded contexts and ownership |
| Shared database | Tight coupling | Service-owned data or contracts |
| Big ball of mud | Poor maintainability | Modular boundaries |
| Resume-driven design | Unnecessary complexity | Fit technology to problem |
| Premature microservices | Operational overhead | Start modular monolith |
| Golden hammer | Poor fit for all problems | Choose pattern by context |
| No NFRs | Unmeasurable architecture | Define quality attributes |
| Chatty services | Latency and fragility | Coarse-grained APIs/events |
| Invisible technical debt | Hidden risk | Track and prioritize debt |
| No failure design | Outages cascade | Design timeouts, retries, degradation |
| Over-centralized governance | Slow delivery | Use guardrails and lightweight review |
| Missing observability | Slow incident response | Add metrics, logs, traces |
| Ignoring team topology | Architecture friction | Align architecture to team boundaries |
| Unversioned contracts | Breaking consumers | Version and test contracts |

---

## 23. Architecture Review Checklist

Use this checklist before approving a design.

### 23.1 Business Alignment

- [ ] Problem is clearly defined
- [ ] Business value is clear
- [ ] Stakeholders identified
- [ ] Success metrics defined
- [ ] Cost and risk understood

### 23.2 Requirements

- [ ] Functional requirements captured
- [ ] Non-functional requirements defined
- [ ] Quality attributes measurable
- [ ] Conflicting requirements prioritized
- [ ] Constraints documented

### 23.3 Structure

- [ ] System context defined
- [ ] Containers/services identified
- [ ] Boundaries are clear
- [ ] Dependencies mapped
- [ ] Data ownership defined

### 23.4 Data

- [ ] Data model supports requirements
- [ ] Consistency model defined
- [ ] Migration strategy defined
- [ ] Backup and recovery defined
- [ ] Sensitive data protected

### 23.5 Integration

- [ ] API contracts defined
- [ ] Events documented
- [ ] Idempotency considered
- [ ] Error handling defined
- [ ] Versioning strategy defined

### 23.6 Reliability

- [ ] Failure modes analyzed
- [ ] Timeouts configured
- [ ] Retry policy defined
- [ ] Circuit breakers considered
- [ ] Degradation strategy defined

### 23.7 Security

- [ ] Authentication defined
- [ ] Authorization defined
- [ ] Secrets managed
- [ ] Encryption considered
- [ ] Audit logging defined

### 23.8 Observability

- [ ] Metrics defined
- [ ] Logs structured
- [ ] Tracing supported
- [ ] Alerts actionable
- [ ] Dashboards available

### 23.9 Delivery

- [ ] CI/CD path defined
- [ ] Rollback plan exists
- [ ] Testing strategy defined
- [ ] Deployment risk understood
- [ ] Feature flags used where useful

---

## 24. Production Readiness Checklist

A system is production-ready when:

### 24.1 Functional

- [ ] Core business flows tested
- [ ] Edge cases tested
- [ ] Error handling implemented
- [ ] Data integrity verified

### 24.2 Operational

- [ ] Health checks exposed
- [ ] Metrics exposed
- [ ] Logs are structured
- [ ] Alerts are actionable
- [ ] Runbooks exist

### 24.3 Reliability

- [ ] Timeouts configured
- [ ] Retries are safe
- [ ] Circuit breakers configured
- [ ] Backups tested
- [ ] Recovery tested

### 24.4 Security

- [ ] Authentication enforced
- [ ] Authorization enforced
- [ ] Secrets externalized
- [ ] Dependencies scanned
- [ ] Sensitive data protected

### 24.5 Performance

- [ ] Load tested
- [ ] Latency targets validated
- [ ] Scaling tested
- [ ] Resource limits defined
- [ ] Cost monitored

### 24.6 Compliance

- [ ] Audit trail available
- [ ] Data retention defined
- [ ] Access controls verified
- [ ] Regulatory requirements reviewed

---

## 25. Architect Decision Guidance

| Decision Area | Default Recommendation | When to Deviate |
|---|---|---|
| Architecture style | Modular monolith | Microservices when teams, scale, and boundaries justify it |
| Communication | API + events | Event-heavy when decoupling is critical |
| Data ownership | Service-owned data | Shared analytics store with clear contracts |
| Consistency | Strong for invariants | Eventual where acceptable |
| API style | REST for general APIs | GraphQL/gRPC when needs match |
| Deployment | CI/CD with rollback | Manual only for controlled exceptions |
| Observability | Metrics, logs, traces | More specialized signals when needed |
| Security | Least privilege, OAuth2/OIDC | Custom only with security review |
| Documentation | ADR + C4 + runbooks | Additional detail for critical systems |
| Governance | Lightweight guardrails | Stronger review for high-risk systems |

---

## 26. Change Log

| Date | Version | Change | Owner |
|---|---:|---|---|
| 2026-08-15 | 1.0 | Initial System Design and Software Architecture Best Practices document | Software Architect |id deparmetn


