# Spring Boot Annotations Reference for Large-Scale Systems

This document serves as a comprehensive reference for Spring Boot annotations, tailored for high-scale, enterprise-grade backend architectures. It focuses not just on what the annotations do, but on **how to use them correctly in production environments**.

## 📑 Table of Contents

1. [Core & Dependency Injection (IoC)](#1-core--dependency-injection-ioc)
2. [Web & REST APIs](#2-web--rest-apis)
3. [Data Access & Persistence (JPA)](#3-data-access--persistence-jpa)
4. [Transactions, Concurrency & Tasks](#4-transactions-concurrency--tasks)
5. [Security](#5-security)
6. [Caching & AOP](#6-caching--aop)
7. [Testing](#7-testing)

---

## 1. Core & Dependency Injection (IoC)

### `@SpringBootApplication`
- **Synthesis:** Meta-annotation combining `@Configuration`, `@EnableAutoConfiguration`, and `@ComponentScan`.
- **Use Case:** Main entry point of the Spring Boot application.
- 💡 **Enterprise Tip:** Use `scanBasePackages` carefully. In large monorepos, restrict scanning to avoid loading unintended beans and slowing down startup time.

### `@Component`, `@Service`, `@Repository`, `@Controller`
- **Synthesis:** Stereotypes that register classes as Spring-managed beans.
- **Use Case:** Layered architecture mapping. `@Service` for business logic, `@Repository` for data access (enables exception translation), `@Controller` for web routing.

### `@Autowired`
- **Synthesis:** Injects dependencies automatically by type.
- 💡 **Enterprise Tip:** **Avoid field injection.** Always use **Constructor Injection** (no `@Autowired` needed if there's only one constructor). This ensures immutability (`final` fields), prevents `NullPointerException` during startup, and makes unit testing trivial.

### `@Qualifier`
- **Synthesis:** Disambiguates beans when multiple implementations of an interface exist.
- **Use Case:** Strategy pattern implementations (e.g., `@Qualifier("stripePayment")` vs `@Qualifier("paypalPayment")`).

### `@Value` vs `@ConfigurationProperties`
- **Synthesis:** `@Value` injects single properties; `@ConfigurationProperties` binds a whole prefix to a Java object.
- 💡 **Enterprise Tip:** **Prefer `@ConfigurationProperties`** for complex configurations. It allows validation (`@Validated`), type safety, and easier testing compared to scattering `@Value` across the codebase.

### `@Bean` & `@Configuration`
- **Synthesis:** `@Configuration` marks a class declaring beans; `@Bean` marks the method producing the bean.
- **Use Case:** Integrating third-party libraries (e.g., configuring `RestTemplate`, `ObjectMapper`, Kafka producers).

### `@Profile`
- **Synthesis:** Restricts bean registration to specific active profiles (e.g., `dev`, `prod`).
- **Use Case:** Loading an in-memory DB for `dev`, or a mock external service for `test`.

---

## 2. Web & REST APIs

### `@RestController`
- **Synthesis:** Combines `@Controller` and `@ResponseBody`.
- **Use Case:** Base class for RESTful API controllers.

### `@RequestMapping` (and `@GetMapping`, `@PostMapping`, etc.)
- **Synthesis:** Maps HTTP requests to handler methods.
- 💡 **Enterprise Tip:** Use specific mappings (`@GetMapping`) over `@RequestMapping(method=...)` for readability. Always define explicit `produces` and `consumes` (e.g., `MediaType.APPLICATION_JSON_VALUE`) to prevent content negotiation issues.

### `@PathVariable` & `@RequestParam`
- **Synthesis:** Extracts values from the URI path and query string, respectively.
- **Use Case:** Resource identification (`/users/{id}`) and filtering/pagination (`?status=ACTIVE&page=0`).

### `@RequestBody`
- **Synthesis:** Deserializes the HTTP request body (JSON/XML) into a Java object.
- 💡 **Enterprise Tip:** Always bind to a **DTO (Data Transfer Object)**, never directly to an `@Entity`. This prevents mass assignment vulnerabilities and decouples the API contract from the database schema.

### `@Valid` / `@Validated`
- **Synthesis:** Triggers JSR-380 bean validation.
- 💡 **Enterprise Tip:** Apply at the Controller layer for **fail-fast** validation. Use `@Validated` on the class level if you need method-level validation or group validation.

### `@RestControllerAdvice` & `@ExceptionHandler`
- **Synthesis:** Global exception handling for controllers.
- 💡 **Enterprise Tip:** Mandatory for large systems. Centralize error responses, map internal exceptions to standard HTTP status codes (400, 404, 409, 500), and ensure no stack traces are leaked to the client.

---

## 3. Data Access & Persistence (JPA)

### `@Entity` & `@Table`
- **Synthesis:** Maps a Java class to a relational database table.
- 💡 **Enterprise Tip:** Always specify the `name` in `@Table(name = "...")` to avoid relying on default naming strategies which might change between environments.

### `@Repository`
- **Synthesis:** In Spring Data, marks an interface for automatic DAO implementation generation.

### `@Query`
- **Synthesis:** Defines custom JPQL or native SQL queries.
- 💡 **Enterprise Tip:** For native queries, always use `nativeQuery = true`. For complex queries, consider moving them to a query DSL (like QueryDSL or jOOQ) rather than hardcoding massive strings in annotations.

### `@EntityGraph`
- **Synthesis:** Defines the fetch plan for entity associations.
- 💡 **Enterprise Tip:** **Crucial for performance.** Use `@EntityGraph(attributePaths = {"orders", "address"})` to solve the **N+1 select problem** by forcing Hibernate to use `FETCH JOIN` in a single SQL query.

---

## 4. Transactions, Concurrency & Tasks

### `@Transactional`
- **Synthesis:** Declarative transaction management (commit/rollback).
- 💡 **Enterprise Tips:**
  1. Place it on the **Service layer**, never on Controllers or Repositories.
  2. Use `readOnly = true` for read-only methods to optimize Hibernate flushing and database routing (read replicas).
  3. Understand `propagation`. Use `REQUIRES_NEW` for audit logs that must be saved even if the main transaction fails.

### `@Async`
- **Synthesis:** Executes the method asynchronously in a separate thread.
- 💡 **Enterprise Tip:** **Never use the default thread pool** (it creates a new thread per task and will crash the JVM under load). Always configure a custom `ThreadPoolTaskExecutor` with core/max pool sizes and a bounded queue. Return `CompletableFuture` to handle results and exceptions.

### `@Scheduled`
- **Synthesis:** Executes methods at fixed intervals or cron expressions.
- 💡 **Enterprise Tip:** In a scaled environment (multiple pods/instances), this will run on *every* instance. Use **ShedLock** or Spring Batch to ensure the job executes exactly once across the cluster.

---

## 5. Security

### `@EnableWebSecurity` & `@EnableMethodSecurity`
- **Synthesis:** Activates Spring Security web features and method-level security, respectively.
- 💡 **Enterprise Tip:** `@EnableMethodSecurity` replaces the deprecated `@EnableGlobalMethodSecurity` in Spring Security 5.6+.

### `@PreAuthorize` & `@PostAuthorize`
- **Synthesis:** Evaluates SpEL expressions before/after method execution for authorization.
- **Use Case:** Fine-grained RBAC/ABAC. Example: `@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")`.
- 💡 **Enterprise Tip:** Apply these in the **Service layer** to ensure business logic is protected regardless of the entry point (REST, gRPC, or internal jobs).

---

## 6. Caching & AOP

### `@Cacheable`, `@CachePut`, `@CacheEvict`
- **Synthesis:** Declarative cache management. `@Cacheable` checks cache first; `@CacheEvict` removes entries.
- 💡 **Enterprise Tip:** Use with Redis or Caffeine. Always use `@CacheEvict` on write operations to maintain eventual consistency. Be careful with caching mutable objects; prefer immutable DTOs or Records.

### `@Aspect`, `@Around`, `@Before`, `@After`
- **Synthesis:** Aspect-Oriented Programming (AOP) to intercept method execution.
- **Use Case:** Cross-cutting concerns like custom logging, masking PII (Personally Identifiable Information) in logs, or custom metrics.
- 💡 **Enterprise Tip:** Keep business logic out of Aspects. Use them strictly for observability and transversal rules.

---

## 7. Testing

### `@SpringBootTest`
- **Synthesis:** Loads the full application context for integration testing.
- 💡 **Enterprise Tip:** Use `webEnvironment = RANDOM_PORT` to test actual HTTP interactions. For faster feedback loops, prefer sliced tests.

### `@WebMvcTest` & `@DataJpaTest`
- **Synthesis:** "Sliced" tests that load only the Web layer or the JPA layer, respectively.
- 💡 **Enterprise Tip:** Essential for CI/CD pipelines. They run significantly faster than `@SpringBootTest` and provide highly focused test coverage.

### `@MockBean` & `@SpyBean`
- **Synthesis:** `@MockBean` replaces a bean in the context with a Mockito mock; `@SpyBean` wraps it.
- 💡 **Enterprise Tip:** Use `@MockBean` to isolate external dependencies (e.g., Kafka, third-party APIs) during integration tests to prevent flaky tests.