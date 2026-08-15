# Spring Boot Security Best Practices - Summary


# Spring Boot Security Best Practices - Summary Index

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Layered Security Model](#2-layered-security-model)
- [3. Request Security Flow](#3-request-security-flow)
- [4. Core Security Rules](#4-core-security-rules)
- [5. Authentication Best Practices](#5-authentication-best-practices)
- [6. Authorization Best Practices](#6-authorization-best-practices)
- [7. Spring Security Configuration Summary](#7-spring-security-configuration-summary)
- [8. API Security Summary](#8-api-security-summary)
- [9. CSRF, CORS, and Cookies](#9-csrf-cors-and-cookies)
- [10. Secrets and Configuration](#10-secrets-and-configuration)
- [11. Input Validation and Safe Errors](#11-input-validation-and-safe-errors)
- [12. Actuator Security](#12-actuator-security)
- [13. Logging, Auditing, and Monitoring](#13-logging-auditing-and-monitoring)
- [14. Security Testing Summary](#14-security-testing-summary)
- [15. Production Security Checklist](#15-production-security-checklist)
- [16. Key Takeaways](#16-key-takeaways)

---

## Quick Reference Index

| Topic | Reference |
|---|---|
| Security overview | [1. Executive Summary](#1-executive-summary) |
| Defense in depth | [2. Layered Security Model](#2-layered-security-model) |
| Request protection flow | [3. Request Security Flow](#3-request-security-flow) |
| Default security rules | [4. Core Security Rules](#4-core-security-rules) |
| Authentication guidance | [5. Authentication Best Practices](#5-authentication-best-practices) |
| Authorization guidance | [6. Authorization Best Practices](#6-authorization-best-practices) |
| SecurityFilterChain setup | [7. Spring Security Configuration Summary](#7-spring-security-configuration-summary) |
| REST API protection | [8. API Security Summary](#8-api-security-summary) |
| CSRF and CORS policy | [9. CSRF, CORS, and Cookies](#9-csrf-cors-and-cookies) |
| Secret management | [10. Secrets and Configuration](#10-secrets-and-configuration) |
| Input validation and error safety | [11. Input Validation and Safe Errors](#11-input-validation-and-safe-errors) |
| Actuator endpoint protection | [12. Actuator Security](#12-actuator-security) |
| Security logging and alerts | [13. Logging, Auditing, and Monitoring](#13-logging-auditing-and-monitoring) |
| Security test strategy | [14. Security Testing Summary](#14-security-testing-summary) |
| Go-live security checklist | [15. Production Security Checklist](#15-production-security-checklist) |
| Final security rules | [16. Key Takeaways](#16-key-takeaways) |
Spring Boot security should be explicit, layered, and production-ready by default.
## 1. Executive Summary
The main goals are:

- Deny access by default
- Use strong authentication
- Enforce authorization at API and method level
- Protect secrets and configuration
- Validate all input
- Return safe error responses
- Expose only required Actuator endpoints
- Monitor security events
- Test security behavior continuously

---

## 2. Layered Security Model

```text
+--------------------------------------------------+
|                   Network Layer                  |
|  Firewall, TLS, API Gateway, Rate Limiting       |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|                Application Layer                 |
|  Authentication, Authorization, Validation       |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|                    Data Layer                    |
|  Least Privilege, Encryption, Auditing           |
+--------------------------------------------------+
```

Security should not depend on only one control.

Use multiple layers:

- Network protection
- Transport encryption
- Identity verification
- Access control
- Input validation
- Secure configuration
- Observability
- Dependency scanning

---

## 3. Request Security Flow

```text
HTTP Request
     |
     v
+----------+
| TLS      |
+----------+
     |
     v
+----------------+
| Security Filter|
| Chain          |
+----------------+
     |
     v
+----------------+
| Authentication |
+----------------+
     |
     v
+----------------+
| Authorization  |
+----------------+
     |
     v
+----------------+
| Controller     |
+----------------+
     |
     v
+----------------+
| Service Layer  |
+----------------+
     |
     v
+----------------+
| Safe Response  |
+----------------+
```

Every request should pass through:

- Transport protection
- Authentication
- Authorization
- Validation
- Business rules
- Safe error handling

---

## 4. Core Security Rules

```text
+--------------------------------------+
| Default Security Rules               |
+--------------------------------------+
| 1. Deny by default                   |
| 2. Authenticate every request        |
| 3. Authorize every operation         |
| 4. Validate all input                |
| 5. Do not expose internal errors     |
| 6. Protect secrets                   |
| 7. Log security events               |
| 8. Keep dependencies updated         |
+--------------------------------------+
```

---

## 5. Authentication Best Practices

Prefer standards-based authentication:

- OAuth2
- OpenID Connect
- JWT validation
- Central identity provider
- MFA for sensitive operations

Avoid:

- Hardcoded users
- Custom authentication protocols
- Weak password hashing
- Long-lived unrevocable tokens

Password encoding recommendation:

```java
@Bean
static PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

Use strong password encoders such as:

- BCrypt
- Argon2
- SCrypt

---

## 6. Authorization Best Practices

```text
+------------------+       +------------------+       +------------------+
| Authenticated    | ----> | URL Authorization| ----> | Method Security  |
| User or Service  |       +------------------+       +------------------+
+------------------+
```

Use:

- URL-level authorization for coarse control
- Method-level authorization for business rules
- Least-privilege roles, scopes, or authorities

Example:

```java
@PreAuthorize("hasAuthority('SCOPE_orders.write')")
public void createOrder(CreateOrderRequest request) {
    orderService.create(request);
}
```

Avoid:

- Shared admin accounts
- Overly broad roles
- Hardcoded permissions
- Missing tenant checks

---

## 7. Spring Security Configuration Summary

Use modern `SecurityFilterChain` configuration.

Example for stateless API:

```java
@Bean
SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
    http
        .csrf(csrf -> csrf.disable()) // Only for stateless token-based APIs
        .sessionManagement(session -> session
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/actuator/health/**").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));

    return http.build();
}
```

Important:

- Disable CSRF only for stateless APIs using Bearer tokens
- Keep CSRF enabled for browser session-based applications
- Use explicit authorization rules
- Prefer deny-by-default

---

## 8. API Security Summary

```text
+------------------+       +------------------+       +------------------+
| Client           | ----> | HTTPS            | ----> | API Security     |
+------------------+       +------------------+       +------------------+
                                                             |
                                                             v
                                                     +------------------+
                                                     | AuthN + AuthZ    |
                                                     +------------------+
```

API essentials:

- Require HTTPS
- Validate input
- Use pagination
- Apply rate limiting
- Use idempotency keys for unsafe operations
- Return safe error messages
- Restrict CORS explicitly
- Protect against brute-force attacks

Avoid:

- Wildcard CORS with credentials
- Stack traces in responses
- Unbounded query results
- Sensitive data in logs

---

## 9. CSRF, CORS, and Cookies

### CSRF

```text
Browser Session + Cookies --> Keep CSRF enabled
Stateless Bearer Token API --> CSRF may be disabled
```

### CORS

Use explicit allowed origins.

Avoid:

```text
Allowed-Origin: *
Allow-Credentials: true
```

### Cookies

Use secure cookie flags:

```yaml
server:
  servlet:
    session:
      cookie:
        secure: true
        http-only: true
        same-site: lax
```

Recommended cookie flags:

- Secure
- HttpOnly
- SameSite

---

## 10. Secrets and Configuration

```text
+------------------+       +------------------+       +------------------+
| Application      | ----> | Secret Manager   | ----> | External Secrets |
+------------------+       +------------------+       +------------------+
```

Do not store secrets in:

- Source code
- Git
- Docker images
- Logs
- CI output
- Plain ConfigMaps

Use:

- HashiCorp Vault
- AWS Secrets Manager
- Azure Key Vault
- Google Secret Manager
- Kubernetes Secrets with encryption at rest

Example externalized configuration:

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

---

## 11. Input Validation and Safe Errors

Use validation annotations:

```java
public record CreateOrderRequest(
    @NotBlank String customerId,
    @NotNull @Positive BigDecimal amount
) {}
```

Use:

- `@Valid`
- `@NotNull`
- `@NotBlank`
- `@Size`
- `@Pattern`
- Custom validators

Safe error configuration:

```yaml
server:
  error:
    include-stacktrace: never
    include-message: never
```

Return:

- Validation details only when safe
- Generic error messages to clients
- Request ID for traceability
- ProblemDetail or consistent error contract

---

## 12. Actuator Security

```text
+------------------------------------------+
| Public Exposure                          |
| /actuator/health                         |
| /actuator/info                           |
+------------------------------------------+

+------------------------------------------+
| Internal or Protected Exposure           |
| /actuator/prometheus                     |
| /actuator/metrics                        |
+------------------------------------------+

+------------------------------------------+
| Restricted / Admin Only                  |
| /actuator/env                            |
| /actuator/configprops                    |
| /actuator/heapdump                       |
| /actuator/threaddump                     |
+------------------------------------------+
```

Recommended minimal exposure:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
```

Best practices:

- Do not expose all endpoints
- Protect sensitive endpoints
- Use separate management port if possible
- Hide health details from anonymous users

---

## 13. Logging, Auditing, and Monitoring

Log security events:

- Authentication success
- Authentication failure
- Authorization failure
- Token validation failure
- Privileged operations
- Sensitive data access
- Admin actions
- Password changes

Do not log:

- Passwords
- Tokens
- Cookies
- API keys
- Credit card numbers
- Sensitive personal data

Monitor:

- Failed login rate
- Access denied rate
- Suspicious IP activity
- Token validation errors
- Actuator access
- Privilege escalation attempts

---

## 14. Security Testing Summary

```text
+-------------------+     +-------------------+     +-------------------+
| Unit Tests        | --> | Integration Tests | --> | Security Scans    |
+-------------------+     +-------------------+     +-------------------+
```

Test:

- Unauthenticated access returns 401
- Unauthorized access returns 403
- Valid user gets expected access
- Invalid token is rejected
- Expired token is rejected
- Wrong audience is rejected
- CSRF is enforced when enabled
- Validation failures return safe errors
- Actuator endpoints are protected

Spring Security Test examples:

```java
@WithMockUser(authorities = "SCOPE_orders.read")
```

```java
mockMvc.perform(get("/api/orders")
    .with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_orders.read"))));
```

---

## 15. Production Security Checklist

```text
+--------------------------------------------------+
|        Spring Boot Security Checklist            |
+--------------------------------------------------+
| [ ] Deny by default                              |
| [ ] HTTPS enforced                               |
| [ ] Authentication configured                    |
| [ ] Authorization enforced                       |
| [ ] CSRF policy explicit                         |
| [ ] CORS restricted                              |
| [ ] Cookies secured                              |
| [ ] Input validation enabled                     |
| [ ] Safe error responses                         |
| [ ] Secrets externalized                         |
| [ ] Actuator minimized                           |
| [ ] Security events logged                       |
| [ ] Dependencies scanned                         |
| [ ] Security tests included                      |
| [ ] Sensitive data protected                     |
+--------------------------------------------------+
```

---

## 16. Key Takeaways

```text
+--------------------------------------------------+
|         Spring Boot Security Rules               |
+--------------------------------------------------+
| 1. Deny by default                               |
| 2. Use standards for authentication              |
| 3. Enforce least privilege                       |
| 4. Validate every input                          |
| 5. Protect every secret                          |
| 6. Expose minimal Actuator endpoints             |
| 7. Log security events safely                    |
| 8. Test negative scenarios                       |
| 9. Keep dependencies patched                     |
| 10. Make security explicit, not accidental       |
+--------------------------------------------------+
```