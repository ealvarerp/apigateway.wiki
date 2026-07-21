# Microservices Architecture Design Patterns

This catalog contains the structural, transactional, and operational patterns required to design decoupled, resilient, and highly scalable distributed systems.

---

## 🗺️ 1. Decomposition Patterns

These patterns determine how to split a large monolith into manageable microservices.

* **Decomposition by Business Capability:** Microservices are grouped around distinct business units (e.g., `Order Service`, `Shipping Service`).
* **Decomposition by Subdomain (DDD):** Microservices are defined based on Domain-Driven Design concepts, separating distinct contexts into Bounded Contexts.
* **Strangler Fig Pattern:** Gradually migrates a legacy monolithic system to a microservices architecture by replacing old features with new services one by one until the monolith is completely decommissioned.

---

## 🔌 2. Integration & Communication Patterns

These patterns manage how clients interact with microservices and how services talk to each other.

* **API Gateway Pattern:** Provides a single entry point for all client requests. It handles cross-cutting concerns like authentication, routing, rate limiting, and protocol translation.
* **BFF (Backend for Frontends):** A variation of the API Gateway where a custom gateway is built for each specific client type (e.g., one gateway optimized for Mobile Apps and another for Web Desktops).
* **Aggregator Pattern:** The API Gateway or a specialized service takes a client request, calls multiple underlying microservices in parallel, combines their JSON responses, and returns a unified payload to the client.

---

## 💾 3. Data Management Patterns

Distributed architectures break the shared-database model, creating challenges for data consistency.

* **Database-per-Service:** Each microservice has its own private database. Other services cannot access this database directly; they can only query it through public API endpoints.
* **CQRS (Command Query Responsibility Segregation):** Separates read operations from write operations. The write database optimizes data updates, while the read database optimizes complex analytical queries, synchronized via async events.
* **Event Sourcing:** Instead of storing just the current state of an object, this pattern stores every state change as a sequential sequence of immutable events in an Append-Only Event Store.

---

## 🔄 4. Distributed Transaction Patterns

Managing transactions across multiple isolated databases without blocking performance.

* **Saga Pattern:** Manages distributed data consistency across multiple services through a sequence of local transactions.
  * **Choreography:** Each service executes a local transaction and publishes an event that triggers the next service. There is no central controller.
  * **Orchestration:** A central coordinator orchestrates the exact workflow, telling each microservice which local transaction to execute next.
  * **Compensating Transactions:** If any step fails, the Saga executes reverse transactions to rollback and clean up all previous successful steps.

---

## 🛡️ 5. Observability & Resilience Patterns

Distributed networks are prone to failures. These patterns isolate issues to guarantee continuous platform uptime.

* **Circuit Breaker:** Prevents a microservice from repeatedly calling a failing downstream dependency. Once a failure threshold is crossed, the circuit opens, instantly failing fast or returning default fallback data to save system resources.
* **Bulkhead Pattern:** Isolates resources (like CPU, memory, or thread pools) into bounded compartments. If one service crashes under heavy load, the failure is contained, and the rest of the application remains stable.
* **Log Aggregation & Distributed Tracing:** Collects distributed logs into a central index (OpenSearch/ELK) and uses unique Trace IDs to track a user request across multiple asynchronous microservice boundaries.


# Microservices Design Patterns Map

This structural diagram categorizes the essential microservices patterns into five core architectural operational groups.

```mermaid
mindmap
  root((Microservices<br/>Design Patterns))
    Decomposition Patterns
      Decomposition by Business Capability
      Decomposition by Subdomain (DDD)
      Strangler Fig Pattern
    Integration & Comm
      API Gateway
      BFF (Backend for Frontends)
      Aggregator Pattern
    Data Management
      Database-per-Service
      CQRS (Command Query Segregation)
      Event Sourcing
    Distributed Transactions
      Saga Orchestration
      Saga Choreography
      Compensating Transactions
    Observability & Resilience
      Circuit Breaker
      Bulkhead Isolation
      Distributed Tracing
```
