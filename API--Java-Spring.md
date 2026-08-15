# REST API Best Practices for Java Spring - Index

## Table of Contents

- [1. Purpose](#1-purpose)
- [2. Scope](#2-scope)

- [3. Core REST Principles](#3-core-rest-principles)
  - [3.1 Design around resources](#31-design-around-resources)
  - [3.2 Use HTTP methods correctly](#32-use-http-methods-correctly)
  - [3.3 Use HTTP status codes intentionally](#33-use-http-status-codes-intentionally)
  - [3.4 Keep contracts explicit](#34-keep-contracts-explicit)
  - [3.5 Design for evolution](#35-design-for-evolution)

- [4. Resource and URL Design](#4-resource-and-url-design)
  - [4.1 Use nouns for resources](#41-use-nouns-for-resources)
  - [4.2 Use plural resource names](#42-use-plural-resource-names)
  - [4.3 Use path parameters for identity](#43-use-path-parameters-for-identity)
  - [4.4 Use query parameters for filtering, sorting, and pagination](#44-use-query-parameters-for-filtering-sorting-and-pagination)
  - [4.5 Keep URLs predictable](#45-keep-urls-predictable)
  - [4.6 Avoid deeply nested resources](#46-avoid-deeply-nested-resources)

- [5. HTTP Status Code Guidance](#5-http-status-code-guidance)
  - [5.1 Success codes](#51-success-codes)
  - [5.2 Client error codes](#52-client-error-codes)
  - [5.3 Server error codes](#53-server-error-codes)

- [6. Request and Response Design](#6-request-and-response-design)
  - [6.1 Use DTOs, not entities](#61-use-dtos-not-entities)
  - [6.2 Use records for immutable DTOs](#62-use-records-for-immutable-dtos)
  - [6.3 Use consistent field naming](#63-use-consistent-field-naming)
  - [6.4 Use ISO 8601 for dates](#64-use-iso-8601-for-dates)
  - [6.5 Avoid returning sensitive data](#65-avoid-returning-sensitive-data)

- [7. Versioning](#7-versioning)
  - [7.1 Version APIs from the beginning](#71-version-apis-from-the-beginning)
  - [7.2 Prefer URI versioning for clarity](#72-prefer-uri-versioning-for-clarity)
  - [7.3 Use backward-compatible changes when possible](#73-use-backward-compatible-changes-when-possible)

- [8. Spring Boot Implementation Structure](#8-spring-boot-implementation-structure)
  - [8.1 Use layered architecture](#81-use-layered-architecture)
  - [8.2 Keep controllers thin](#82-keep-controllers-thin)
  - [8.3 Keep business logic in services](#83-keep-business-logic-in-services)

- [9. Controller Best Practices](#9-controller-best-practices)
  - [9.1 Use REST controller annotations](#91-use-rest-controller-annotations)
  - [9.2 Use constructor injection](#92-use-constructor-injection)
  - [9.3 Use validation annotations](#93-use-validation-annotations)
  - [9.4 Return appropriate response types](#94-return-appropriate-response-types)

- [10. Example REST Controller](#10-example-rest-controller)

- [11. Validation Best Practices](#11-validation-best-practices)
  - [11.1 Use Bean Validation](#111-use-bean-validation)
  - [11.2 Validate request bodies](#112-validate-request-bodies)
  - [11.3 Validate path and query parameters when needed](#113-validate-path-and-query-parameters-when-needed)
  - [11.4 Use custom validators for business rules](#114-use-custom-validators-for-business-rules)

- [12. Error Handling Best Practices](#12-error-handling-best-practices)
  - [12.1 Use a consistent error contract](#121-use-a-consistent-error-contract)
  - [12.2 Do not expose internal details](#122-do-not-expose-internal-details)
  - [12.3 Use global exception handling](#123-use-global-exception-handling)
  - [12.4 Use domain exceptions intentionally](#124-use-domain-exceptions-intentionally)

- [13. Pagination, Filtering, and Sorting](#13-pagination-filtering-and-sorting)
  - [13.1 Paginate collection endpoints](#131-paginate-collection-endpoints)
  - [13.2 Use Spring Data Pageable](#132-use-spring-data-pageable)
  - [13.3 Limit maximum page size](#133-limit-maximum-page-size)
  - [13.4 Define stable sorting rules](#134-define-stable-sorting-rules)

- [14. Idempotency and Concurrency](#14-idempotency-and-concurrency)
  - [14.1 Make PUT and DELETE idempotent](#141-make-put-and-delete-idempotent)
  - [14.2 Use idempotency keys for POST when needed](#142-use-idempotency-keys-for-post-when-needed)
  - [14.3 Use ETag for concurrency control](#143-use-etag-for-concurrency-control)

- [15. Security Best Practices](#15-security-best-practices)
  - [15.1 Require HTTPS](#151-require-https)
  - [15.2 Authenticate every protected endpoint](#152-authenticate-every-protected-endpoint)
  - [15.3 Authorize explicitly](#153-authorize-explicitly)
  - [15.4 Configure CORS carefully](#154-configure-cors-carefully)
  - [15.5 Handle CSRF correctly](#155-handle-csrf-correctly)
  - [15.6 Apply rate limiting](#156-apply-rate-limiting)

- [16. Observability Best Practices](#16-observability-best-practices)
  - [16.1 Add request logging](#161-add-request-logging)
  - [16.2 Use correlation IDs](#162-use-correlation-ids)
  - [16.3 Expose metrics](#163-expose-metrics)
  - [16.4 Expose health checks](#164-expose-health-checks)

- [17. Documentation Best Practices](#17-documentation-best-practices)
  - [17.1 Use OpenAPI](#171-use-openapi)
  - [17.2 Document contracts clearly](#172-document-contracts-clearly)
  - [17.3 Provide examples](#173-provide-examples)

- [18. Testing Best Practices](#18-testing-best-practices)
  - [18.1 Test controllers with MockMvc](#181-test-controllers-with-mockmvc)
  - [18.2 Test security rules](#182-test-security-rules)
  - [18.3 Test validation rules](#183-test-validation-rules)
  - [18.4 Test error handling](#184-test-error-handling)
  - [18.5 Use contract tests for API consumers](#185-use-contract-tests-for-api-consumers)

- [19. Performance Best Practices](#19-performance-best-practices)
  - [19.1 Paginate large collections](#191-paginate-large-collections)
  - [19.2 Use projections for read performance](#192-use-projections-for-read-performance)
  - [19.3 Enable compression when useful](#193-enable-compression-when-useful)
  - [19.4 Set timeouts for external calls](#194-set-timeouts-for-external-calls)
  - [19.5 Cache carefully](#195-cache-carefully)

- [20. Configuration Example](#20-configuration-example)

- [21. Anti-Patterns](#21-anti-patterns)

- [22. Production Readiness Checklist](#22-production-readiness-checklist)
  - [22.1 API Design](#221-api-design)
  - [22.2 Implementation](#222-implementation)
  - [22.3 Security](#223-security)
  - [22.4 Observability](#224-observability)
  - [22.5 Testing](#225-testing)
  - [22.6 Documentation](#226-documentation)

- [23. Final Summary](#23-final-summary)

- [24. Change Log](#24-change-log)

---

## Quick Reference Index

| Topic | Reference |
|---|---|
| REST resource design | [3.1 Design around resources](#31-design-around-resources) |
| HTTP method usage | [3.2 Use HTTP methods correctly](#32-use-http-methods-correctly) |
| HTTP status selection | [3.3 Use HTTP status codes intentionally](#33-use-http-status-codes-intentionally) |
| API contract clarity | [3.4 Keep contracts explicit](#34-keep-contracts-explicit) |
| API evolution | [3.5 Design for evolution](#35-design-for-evolution) |
| URL naming rules | [4. Resource and URL Design](#4-resource-and-url-design) |
| Query parameter usage | [4.4 Use query parameters for filtering, sorting, and pagination](#44-use-query-parameters-for-filtering-sorting-and-pagination) |
| Status code tables | [5. HTTP Status Code Guidance](#5-http-status-code-guidance) |
| DTO usage | [6.1 Use DTOs, not entities](#61-use-dtos-not-entities) |
| Java records for DTOs | [6.2 Use records for immutable DTOs](#62-use-records-for-immutable-dtos) |
| Date formatting | [6.4 Use ISO 8601 for dates](#64-use-iso-8601-for-dates) |
| API versioning | [7. Versioning](#7-versioning) |
| Layered Spring architecture | [8.1 Use layered architecture](#81-use-layered-architecture) |
| Thin controllers | [8.2 Keep controllers thin](#82-keep-controllers-thin) |
| Controller examples | [9. Controller Best Practices](#9-controller-best-practices) |
| Full controller sample | [10. Example REST Controller](#10-example-rest-controller) |
| Bean Validation | [11.1 Use Bean Validation](#111-use-bean-validation) |
| Error contract | [12.1 Use a consistent error contract](#121-use-a-consistent-error-contract) |
| Global exception handler | [12.3 Use global exception handling](#123-use-global-exception-handling) |
| Pagination strategy | [13. Pagination, Filtering, and Sorting](#13-pagination-filtering-and-sorting) |
| Idempotent operations | [14.1 Make PUT and DELETE idempotent](#141-make-put-and-delete-idempotent) |
| Idempotency keys | [14.2 Use idempotency keys for POST when needed](#142-use-idempotency-keys-for-post-when-needed) |
| Concurrency control | [14.3 Use ETag for concurrency control](#143-use-etag-for-concurrency-control) |
| HTTPS requirement | [15.1 Require HTTPS](#151-require-https) |
| Authentication | [15.2 Authenticate every protected endpoint](#152-authenticate-every-protected-endpoint) |
| Authorization | [15.3 Authorize explicitly](#153-authorize-explicitly) |
| CORS configuration | [15.4 Configure CORS carefully](#154-configure-cors-carefully) |
| Rate limiting | [15.6 Apply rate limiting](#156-apply-rate-limiting) |
| API observability | [16. Observability Best Practices](#16-observability-best-practices) |
| OpenAPI documentation | [17.1 Use OpenAPI](#171-use-openapi) |
| MockMvc testing | [18.1 Test controllers with MockMvc](#181-test-controllers-with-mockmvc) |
| API performance | [19. Performance Best Practices](#19-performance-best-practices) |
| Spring configuration | [20. Configuration Example](#20-configuration-example) |
---
id: java-spring-rest-api-best-practices
title: REST API Best Practices for Java Spring
owner: Software Architect
status: Draft
created: 2026-08-15
updated: 2026-08-15
version: 1.0
audience:
  - Software Architects
  - Backend Engineers
  - Java Developers
  - API Designers
  - QA Engineers
tags:
  - java
  - spring-boot
  - rest-api
  - best-practices
  - backend
---

# REST API Best Practices for Java Spring

## 1. Purpose

This document defines best practices for designing and implementing REST APIs using Java and Spring Boot.

It covers:

- REST API design
- Resource modeling
- HTTP methods and status codes
- Request and response contracts
- Validation
- Error handling
- Security
- Observability
- Testing
- Documentation
- Production readiness

---

## 2. Scope

This guide applies to:

- Spring Boot REST controllers
- Public and internal REST APIs
- JSON APIs
- Synchronous HTTP integration
- API versioning
- API documentation
- API testing
- API operational support

---

## 3. Core REST Principles

### 3.1 Design around resources

A REST API should expose resources, not operations.

Prefer:

```text
GET    /api/v1/orders
GET    /api/v1/orders/{orderId}
POST   /api/v1/orders
PUT    /api/v1/orders/{orderId}
DELETE /api/v1/orders/{orderId}
```

Avoid:

```text
GET    /api/getOrder
POST   /api/createOrder
POST   /api/deleteOrder
```

### 3.2 Use HTTP methods correctly

| Method | Purpose | Idempotent | Safe |
|---|---|---:|---:|
| GET | Read a resource or collection | Yes | Yes |
| POST | Create a resource or trigger a process | No | No |
| PUT | Replace a resource fully | Yes | No |
| PATCH | Partially update a resource | No | No |
| DELETE | Remove a resource | Yes | No |

### 3.3 Use HTTP status codes intentionally

Do not always return `200 OK`.

Use the correct status code for the outcome.

### 3.4 Keep contracts explicit

API consumers should know:

- Request format
- Required fields
- Optional fields
- Validation rules
- Error format
- Pagination format
- Authentication requirements
- Versioning policy

### 3.5 Design for evolution

Assume the API will change.

Support:

- Versioning
- Backward compatibility
- Deprecation
- Contract testing
- Documentation updates

---

## 4. Resource and URL Design

### 4.1 Use nouns for resources

Use resource names, not verbs.

Good:

```text
/api/v1/customers
/api/v1/orders
/api/v1/products
```

Avoid:

```text
/api/v1/getCustomers
/api/v1/saveOrder
/api/v1/processPayment
```

### 4.2 Use plural resource names

Prefer plural names for collections.

```text
/api/v1/orders
/api/v1/users
/api/v1/payments
```

### 4.3 Use path parameters for identity

```text
GET /api/v1/orders/{orderId}
```

### 4.4 Use query parameters for filtering, sorting, and pagination

```text
GET /api/v1/orders?status=PAID&page=0&size=20&sort=createdAt,desc
```

### 4.5 Keep URLs predictable

Recommended structure:

```text
/api/{version}/{resource}
/api/{version}/{resource}/{id}
/api/{version}/{resource}/{id}/{subresource}
```

Example:

```text
/api/v1/orders/{orderId}/items
```

### 4.6 Avoid deeply nested resources

Prefer shallow resource paths.

Acceptable:

```text
/api/v1/orders/{orderId}/items
```

Avoid excessive nesting:

```text
/api/v1/customers/{customerId}/orders/{orderId}/items/{itemId}/payments/{paymentId}
```

---

## 5. HTTP Status Code Guidance

### 5.1 Success codes

| Status | Use Case |
|---|---|
| 200 OK | Successful GET, PUT, PATCH, or general operation |
| 201 Created | Resource created successfully |
| 202 Accepted | Asynchronous request accepted |
| 204 No Content | Successful DELETE or update with no response body |

### 5.2 Client error codes

| Status | Use Case |
|---|---|
| 400 Bad Request | Malformed request or validation error |
| 401 Unauthorized | Authentication missing or invalid |
| 403 Forbidden | Authenticated but not authorized |
| 404 Not Found | Resource does not exist |
| 409 Conflict | Business conflict or duplicate state |
| 412 Precondition Failed | Concurrency check failed |
| 422 Unprocessable Entity | Semantically invalid request |
| 429 Too Many Requests | Rate limit exceeded |

### 5.3 Server error codes

| Status | Use Case |
|---|---|
| 500 Internal Server Error | Unexpected server failure |
| 502 Bad Gateway | Upstream dependency failure |
| 503 Service Unavailable | Temporary unavailability |
| 504 Gateway Timeout | Upstream timeout |

---

## 6. Request and Response Design

### 6.1 Use DTOs, not entities

Do not expose JPA entities directly.

Use DTOs to control:

- Input fields
- Output fields
- Sensitive data
- API stability
- Mapping logic

### 6.2 Use records for immutable DTOs

Java records are useful for simple DTOs.

Example:

```java
public record CreateOrderRequest(
    @NotBlank String customerId,
    @NotNull @Positive BigDecimal amount,
    @Size(max = 200) String notes
) {}
```

Response example:

```java
public record OrderResponse(
    String id,
    String customerId,
    BigDecimal amount,
    String status,
    Instant createdAt
) {}
```

### 6.3 Use consistent field naming

Prefer camelCase for JSON fields.

Example:

```json
{
  "orderId": "ord_123",
  "customerId": "cust_456",
  "totalAmount": 120.50,
  "createdAt": "2026-08-15T10:30:00Z"
}
```

### 6.4 Use ISO 8601 for dates

Use UTC timestamps:

```json
{
  "createdAt": "2026-08-15T10:30:00Z"
}
```

Configure Jackson to handle Java time correctly:

```yaml
spring:
  jackson:
    serialization:
      write-dates-as-timestamps: false
```

### 6.5 Avoid returning sensitive data

Do not return:

- Passwords
- Tokens
- Internal IDs when not needed
- Full stack traces
- Database error details
- Personal data without business need

---

## 7. Versioning

### 7.1 Version APIs from the beginning

Use versioning to support evolution.

Recommended:

```text
/api/v1/orders
/api/v2/orders
```

### 7.2 Prefer URI versioning for clarity

URI versioning is explicit and easy to route.

Examples:

```text
/api/v1/orders
/api/v1/customers
```

### 7.3 Use backward-compatible changes when possible

Backward-compatible examples:

- Add optional field
- Add new endpoint
- Add new query parameter
- Add new response field

Breaking examples:

- Remove field
- Rename field
- Change field type
- Change validation rules stricter
- Change error contract

---

## 8. Spring Boot Implementation Structure

### 8.1 Use layered architecture

Recommended layers:

```text
Controller
   |
Service
   |
Repository / Client
```

Responsibilities:

| Layer | Responsibility |
|---|---|
| Controller | HTTP mapping, validation, response building |
| Service | Business rules, orchestration, transaction boundaries |
| Repository | Persistence |
| Client | External API calls |
| Mapper | DTO/entity conversion |

### 8.2 Keep controllers thin

Controllers should:

- Receive request
- Validate input
- Call service
- Return response

Controllers should not contain:

- Complex business rules
- Direct SQL
- External HTTP calls
- Transaction orchestration
- Domain calculations

### 8.3 Keep business logic in services

Services should:

- Enforce business rules
- Manage transactions
- Call repositories or clients
- Publish events when needed
- Return domain or application objects

---

## 9. Controller Best Practices

### 9.1 Use REST controller annotations

```java
@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }
}
```

### 9.2 Use constructor injection

Prefer constructor injection over field injection.

Benefits:

- Immutable dependencies
- Easier testing
- Clear required dependencies

### 9.3 Use validation annotations

```java
@PostMapping
public ResponseEntity<OrderResponse> create(@Valid @RequestBody CreateOrderRequest request) {
    OrderResponse response = orderService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).body(response);
}
```

### 9.4 Return appropriate response types

Use:

- `ResponseEntity<T>` when status or headers are dynamic
- Domain DTO directly when status is fixed
- `void` with `@ResponseStatus(HttpStatus.NO_CONTENT)` for some DELETE operations

Example:

```java
@GetMapping("/{id}")
public OrderResponse getById(@PathVariable String id) {
    return orderService.findById(id);
}
```

Example:

```java
@DeleteMapping("/{id}")
@ResponseStatus(HttpStatus.NO_CONTENT)
public void delete(@PathVariable String id) {
    orderService.delete(id);
}
```

---

## 10. Example REST Controller

```java
@RestController
@RequestMapping("/api/v1/orders")
@Validated
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> create(
            @Valid @RequestBody CreateOrderRequest request,
            UriComponentsBuilder uriBuilder
    ) {
        OrderResponse response = orderService.create(request);

        URI location = uriBuilder
            .path("/api/v1/orders/{id}")
            .build(response.id());

        return ResponseEntity.created(location).body(response);
    }

    @GetMapping("/{id}")
    public OrderResponse getById(@PathVariable String id) {
        return orderService.findById(id);
    }

    @GetMapping
    public Page<OrderResponse> search(
            @RequestParam(required = false) String status,
            @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC) Pageable pageable
    ) {
        return orderService.search(status, pageable);
    }

    @PutMapping("/{id}")
    public OrderResponse replace(
            @PathVariable String id,
            @Valid @RequestBody ReplaceOrderRequest request
    ) {
        return orderService.replace(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable String id) {
        orderService.delete(id);
    }
}
```

---

## 11. Validation Best Practices

### 11.1 Use Bean Validation

Add Spring Boot validation starter:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

### 11.2 Validate request bodies

```java
public record CreateOrderRequest(
    @NotBlank String customerId,
    @NotNull @Positive BigDecimal amount,
    @Size(max = 200) String notes
) {}
```

### 11.3 Validate path and query parameters when needed

```java
@GetMapping("/{id}")
public OrderResponse getById(@PathVariable @NotBlank String id) {
    return orderService.findById(id);
}
```

Enable class-level validation:

```java
@Validated
@RestController
public class OrderController {
}
```

### 11.4 Use custom validators for business rules

Use custom validation when:

- Field dependency exists
- Format is complex
- Business invariant must be checked before service logic
- Reusable validation is needed

---

## 12. Error Handling Best Practices

### 12.1 Use a consistent error contract

Recommended error format: RFC 7807 Problem Details.

Example:

```json
{
  "type": "https://example.com/problems/order-not-found",
  "title": "Order Not Found",
  "status": 404,
  "detail": "Order ord_123 was not found.",
  "instance": "/api/v1/orders/ord_123",
  "error": "ORDER_NOT_FOUND"
}
```

### 12.2 Do not expose internal details

Avoid returning:

- Stack traces
- SQL messages
- Internal class names
- File paths
- Configuration details

### 12.3 Use global exception handling

```java
@RestControllerAdvice
public class ApiExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(ResourceNotFoundException.class)
    public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
        problem.setTitle("Resource Not Found");
        problem.setProperty("error", "RESOURCE_NOT_FOUND");
        return problem;
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Request validation failed");
        problem.setTitle("Invalid Request");

        List<Map<String, String>> errors = ex.getBindingResult()
            .getFieldErrors()
            .stream()
            .map(error -> Map.of(
                "field", error.getField(),
                "message", error.getDefaultMessage() != null ? error.getDefaultMessage() : "Invalid value"
            ))
            .toList();

        problem.setProperty("errors", errors);

        return problem;
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception ex) {
        log.error("Unexpected API error", ex);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "An unexpected error occurred"
        );
        problem.setTitle("Internal Server Error");
        problem.setProperty("error", "INTERNAL_ERROR");

        return problem;
    }
}
```

### 12.4 Use domain exceptions intentionally

Examples:

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

```java
public class BusinessException extends RuntimeException {
    public BusinessException(String message) {
        super(message);
    }
}
```

Map domain exceptions to HTTP status codes in the global handler.

---

## 13. Pagination, Filtering, and Sorting

### 13.1 Paginate collection endpoints

Do not return unbounded collections.

Use pagination:

```text
GET /api/v1/orders?page=0&size=20
```

### 13.2 Use Spring Data Pageable

```java
@GetMapping
public Page<OrderResponse> search(Pageable pageable) {
    return orderService.search(pageable);
}
```

### 13.3 Limit maximum page size

Avoid very large page sizes.

Example:

```java
int safeSize = Math.min(pageable.getPageSize(), 100);
```

Or configure globally:

```yaml
spring:
  data:
    web:
      pageable:
        max-page-size: 100
        default-page-size: 20
```

### 13.4 Define stable sorting rules

Allow sorting only on safe fields.

Example:

```text
GET /api/v1/orders?sort=createdAt,desc
```

Do not allow arbitrary sorting on internal or sensitive fields.

---

## 14. Idempotency and Concurrency

### 14.1 Make PUT and DELETE idempotent

PUT and DELETE should be safe to retry.

If the same PUT request is sent twice, the final state should remain consistent.

### 14.2 Use idempotency keys for POST when needed

For important POST operations, support:

```text
Idempotency-Key: 8f1c2a3e-9d4b-4a5e-9f2f-4c2a7d8b1e01
```

Server behavior:

- Store idempotency key
- Process request once
- Return same response for duplicate requests
- Expire old keys after a defined period

### 14.3 Use ETag for concurrency control

For updates:

```text
GET /api/v1/orders/{id}
ETag: "v12"

PUT /api/v1/orders/{id}
If-Match: "v12"
```

If the resource changed, return:

```text
412 Precondition Failed
```

---

## 15. Security Best Practices

### 15.1 Require HTTPS

Production REST APIs must use HTTPS.

Avoid plain HTTP for any sensitive data.

### 15.2 Authenticate every protected endpoint

Use:

- OAuth2
- OpenID Connect
- JWT Bearer tokens
- API keys only for simple internal cases

Example authorization header:

```text
Authorization: Bearer token
```

### 15.3 Authorize explicitly

Use Spring Security:

```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/actuator/health/**").permitAll()
    .anyRequest().authenticated())
```

Use method security for business permissions:

```java
@PreAuthorize("hasAuthority('SCOPE_orders.write')")
public OrderResponse create(CreateOrderRequest request) {
    // business logic
}
```

### 15.4 Configure CORS carefully

Avoid wildcard origins with credentials.

Example:

```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://app.example.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setAllowCredentials(true);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

### 15.5 Handle CSRF correctly

For stateless REST APIs using Bearer tokens, CSRF is often disabled.

For browser session-based applications, keep CSRF enabled.

### 15.6 Apply rate limiting

Protect APIs from abuse.

Use:

- API gateway rate limits
- Bucket4j
- Resilience4j
- Redis-based throttling
- User/token-based limits

---

## 16. Observability Best Practices

### 16.1 Add request logging

Log:

- Request ID
- Method
- Path
- Status code
- Duration
- User or client ID
- Correlation ID

Avoid logging:

- Full request bodies with sensitive data
- Authorization headers
- Tokens
- Secrets

### 16.2 Use correlation IDs

Propagate headers such as:

```text
X-Correlation-ID
traceparent
```

This helps trace requests across services.

### 16.3 Expose metrics

Use Micrometer and Actuator.

Important metrics:

- Request rate
- Error rate
- p95 latency
- p99 latency
- Validation failure count
- Authorization failure count
- External dependency latency

### 16.4 Expose health checks

Use Actuator health:

```text
/actuator/health
```

Protect sensitive actuator endpoints.

---

## 17. Documentation Best Practices

### 17.1 Use OpenAPI

Use SpringDoc OpenAPI for Spring Boot.

Dependency:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.6.0</version>
</dependency>
```

Basic configuration:

```yaml
springdoc:
  api-docs:
    path: /v3/api-docs
  swagger-ui:
    path: /swagger-ui.html
```

### 17.2 Document contracts clearly

Every endpoint should document:

- Purpose
- Authentication
- Request body
- Query parameters
- Path parameters
- Success responses
- Error responses
- Rate limits
- Versioning notes

### 17.3 Provide examples

Use examples in OpenAPI annotations or documentation.

Example response:

```json
{
  "id": "ord_123",
  "customerId": "cust_456",
  "amount": 120.50,
  "status": "CREATED",
  "createdAt": "2026-08-15T10:30:00Z"
}
```

---

## 18. Testing Best Practices

### 18.1 Test controllers with MockMvc

```java
@SpringBootTest
@AutoConfigureMockMvc
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    void shouldCreateOrder() throws Exception {
        CreateOrderRequest request = new CreateOrderRequest(
            "cust_456",
            new BigDecimal("120.50"),
            "Test order"
        );

        mockMvc.perform(post("/api/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").exists())
            .andExpect(jsonPath("$.customerId").value("cust_456"));
    }

    @Test
    void shouldRejectInvalidOrder() throws Exception {
        CreateOrderRequest request = new CreateOrderRequest(
            "",
            new BigDecimal("-10"),
            null
        );

        mockMvc.perform(post("/api/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isBadRequest());
    }
}
```

### 18.2 Test security rules

Test:

- 401 when unauthenticated
- 403 when unauthorized
- 200 when allowed

### 18.3 Test validation rules

Test:

- Missing required fields
- Invalid formats
- Out-of-range values
- Size violations

### 18.4 Test error handling

Test:

- Resource not found
- Business conflict
- Validation failure
- Unexpected exception

### 18.5 Use contract tests for API consumers

Use contract testing when:

- Multiple teams consume the API
- Breaking changes are risky
- API stability is required

---

## 19. Performance Best Practices

### 19.1 Paginate large collections

Avoid returning full tables or unbounded lists.

### 19.2 Use projections for read performance

Return only required fields.

Avoid fetching entire entities when DTO projection is enough.

### 19.3 Enable compression when useful

```yaml
server:
  compression:
    enabled: true
    mime-types: application/json,application/xml,text/html,text/plain
    min-response-size: 1024
```

### 19.4 Set timeouts for external calls

Every HTTP client call should define:

- Connect timeout
- Read timeout
- Retry policy
- Circuit breaker where useful

### 19.5 Cache carefully

Use caching for:

- Reference data
- Expensive reads
- Stable responses

Define:

- TTL
- Invalidation
- Cache key strategy
- Consistency expectations

---

## 20. Configuration Example

```yaml
spring:
  application:
    name: order-api

  jackson:
    default-property-inclusion: non_null
    serialization:
      write-dates-as-timestamps: false

  data:
    web:
      pageable:
        default-page-size: 20
        max-page-size: 100

server:
  error:
    include-stacktrace: never
    include-message: never
  compression:
    enabled: true
    mime-types: application/json
    min-response-size: 1024

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      show-details: when_authorized
```

---

## 21. Anti-Patterns

| Anti-Pattern | Risk | Better Practice |
|---|---|---|
| Verb-based URLs | Poor REST modeling | Use resource-based URLs |
| Returning entities | Data leakage and coupling | Use DTOs |
| Always returning 200 | Confusing error handling | Use correct HTTP status codes |
| No validation | Invalid data enters system | Use Bean Validation |
| Stack traces in responses | Information disclosure | Use safe error contract |
| No pagination | Performance risk | Paginate collections |
| Fire-and-forget POST | Lost business operations | Handle failures and idempotency |
| Hardcoded CORS wildcard | Security risk | Restrict origins |
| No API versioning | Breaking consumers | Version from the start |
| Large payloads | Performance and cost issues | Use pagination and projections |
| Missing timeout | Cascading failures | Configure client timeouts |
| No contract tests | Integration regressions | Use consumer/producer contracts |

---

## 22. Production Readiness Checklist

### 22.1 API Design

- [ ] Resources are clearly defined
- [ ] HTTP methods are used correctly
- [ ] Status codes are correct
- [ ] Versioning is defined
- [ ] Pagination is implemented
- [ ] Filtering and sorting are safe

### 22.2 Implementation

- [ ] Controllers are thin
- [ ] Business logic is in services
- [ ] DTOs are used
- [ ] Validation is enforced
- [ ] Global exception handler exists
- [ ] Error contract is consistent

### 22.3 Security

- [ ] HTTPS enforced
- [ ] Authentication configured
- [ ] Authorization enforced
- [ ] CORS restricted
- [ ] Secrets externalized
- [ ] Sensitive data protected

### 22.4 Observability

- [ ] Request logging configured
- [ ] Correlation IDs supported
- [ ] Metrics exposed
- [ ] Health checks available
- [ ] Error alerts configured

### 22.5 Testing

- [ ] Controller tests exist
- [ ] Validation tests exist
- [ ] Security tests exist
- [ ] Error handling tests exist
- [ ] Integration tests exist

### 22.6 Documentation

- [ ] OpenAPI available
- [ ] Endpoint descriptions complete
- [ ] Error contract documented
- [ ] Authentication documented
- [ ] Deprecation policy defined

---

## 23. Final Summary

```text
+--------------------------------------------------+
|            Spring REST API Rules                 |
+--------------------------------------------------+
| 1. Design around resources                       |
| 2. Use HTTP methods correctly                    |
| 3. Return correct status codes                   |
| 4. Use DTOs, not entities                        |
| 5. Validate all input                            |
| 6. Handle errors consistently                    |
| 7. Paginate collections                          |
| 8. Secure endpoints explicitly                   |
| 9. Make APIs observable                          |
| 10. Test negative scenarios                      |
+--------------------------------------------------+
```

---

## 24. Change Log

| Date | Version | Change | Owner |
|---|---:|---|---|
| 2026-08-15 | 1.0 | Initial REST API best practices for Java Spring document | Software Architect |