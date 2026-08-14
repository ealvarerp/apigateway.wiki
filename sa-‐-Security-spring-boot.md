# Spring Boot Security Best Practices - Index

## Table of Contents

- [1. Purpose](#1-purpose)
- [2. Scope](#2-scope)

- [3. Core Security Principles](#3-core-security-principles)
  - [3.1 Deny by default](#31-deny-by-default)
  - [3.2 Use layered security](#32-use-layered-security)
  - [3.3 Keep security configuration explicit](#33-keep-security-configuration-explicit)
  - [3.4 Minimize attack surface](#34-minimize-attack-surface)

- [4. Dependency Management](#4-dependency-management)
  - [4.1 Use supported Spring Boot versions](#41-use-supported-spring-boot-versions)
  - [4.2 Use Spring Boot managed dependencies](#42-use-spring-boot-managed-dependencies)
  - [4.3 Include only required security dependencies](#43-include-only-required-security-dependencies)
  - [4.4 Scan dependencies continuously](#44-scan-dependencies-continuously)

- [5. Spring Security Configuration Best Practices](#5-spring-security-configuration-best-practices)
  - [5.1 Use SecurityFilterChain beans](#51-use-securityfilterchain-beans)
  - [5.2 Use method security for business authorization](#52-use-method-security-for-business-authorization)
  - [5.3 Avoid hardcoded roles and permissions](#53-avoid-hardcoded-roles-and-permissions)

- [6. Authentication Best Practices](#6-authentication-best-practices)
  - [6.1 Prefer standards-based authentication](#61-prefer-standards-based-authentication)
  - [6.2 Use strong password encoding](#62-use-strong-password-encoding)
  - [6.3 Use multi-factor authentication for sensitive access](#63-use-multi-factor-authentication-for-sensitive-access)
  - [6.4 Protect against brute-force attacks](#64-protect-against-brute-force-attacks)
  - [6.5 Use short-lived access tokens](#65-use-short-lived-access-tokens)

- [7. OAuth2 and JWT Best Practices](#7-oauth2-and-jwt-best-practices)
  - [7.1 Validate JWT signatures and claims](#71-validate-jwt-signatures-and-claims)
  - [7.2 Do not trust unverified JWT claims](#72-do-not-trust-unverified-jwt-claims)
  - [7.3 Map scopes or roles explicitly](#73-map-scopes-or-roles-explicitly)
  - [7.4 Use audience restriction](#74-use-audience-restriction)
  - [7.5 Avoid storing sensitive data in JWTs](#75-avoid-storing-sensitive-data-in-jwts)

- [8. API Security Best Practices](#8-api-security-best-practices)
  - [8.1 Require HTTPS](#81-require-https)
  - [8.2 Validate all input](#82-validate-all-input)
  - [8.3 Return safe error responses](#83-return-safe-error-responses)
  - [8.4 Use explicit CORS policies](#84-use-explicit-cors-policies)
  - [8.5 Use idempotency for unsafe operations](#85-use-idempotency-for-unsafe-operations)
  - [8.6 Apply rate limiting](#86-apply-rate-limiting)

- [9. CSRF Protection](#9-csrf-protection)
  - [9.1 Enable CSRF for browser session applications](#91-enable-csrf-for-browser-session-applications)
  - [9.2 Disable CSRF only for stateless APIs](#92-disable-csrf-only-for-stateless-apis)

- [10. Session and Cookie Security](#10-session-and-cookie-security)
  - [10.1 Use secure cookies](#101-use-secure-cookies)
  - [10.2 Use short session timeouts](#102-use-short-session-timeouts)
  - [10.3 Protect session fixation](#103-protect-session-fixation)
  - [10.4 Avoid storing sensitive objects in session](#104-avoid-storing-sensitive-objects-in-session)

- [11. Security Headers](#11-security-headers)

- [12. Secrets and Configuration Security](#12-secrets-and-configuration-security)
  - [12.1 Do not store secrets in code](#121-do-not-store-secrets-in-code)
  - [12.2 Externalize secrets](#122-externalize-secrets)
  - [12.3 Separate configuration from secrets](#123-separate-configuration-from-secrets)
  - [12.4 Avoid logging secrets](#124-avoid-logging-secrets)

- [13. Database Security](#13-database-security)
  - [13.1 Use parameterized queries](#131-use-parameterized-queries)
  - [13.2 Apply least-privilege database users](#132-apply-least-privilege-database-users)
  - [13.3 Encrypt sensitive data at rest](#133-encrypt-sensitive-data-at-rest)
  - [13.4 Protect sensitive columns](#134-protect-sensitive-columns)

- [14. Input Handling and Injection Prevention](#14-input-handling-and-injection-prevention)
  - [14.1 Prevent SQL injection](#141-prevent-sql-injection)
  - [14.2 Prevent XSS](#142-prevent-xss)
  - [14.3 Prevent path traversal](#143-prevent-path-traversal)
  - [14.4 Prevent SSRF](#144-prevent-ssrf)
  - [14.5 Harden Jackson deserialization](#145-harden-jackson-deserialization)

- [15. File Upload Security](#15-file-upload-security)

- [16. Actuator Security](#16-actuator-security)
  - [16.1 Expose only required endpoints](#161-expose-only-required-endpoints)
  - [16.2 Protect sensitive endpoints](#162-protect-sensitive-endpoints)
  - [16.3 Use a separate management port when possible](#163-use-a-separate-management-port-when-possible)
  - [16.4 Control health details](#164-control-health-details)

- [17. Logging, Auditing, and Monitoring](#17-logging-auditing-and-monitoring)
  - [17.1 Log security-relevant events](#171-log-security-relevant-events)
  - [17.2 Do not log secrets](#172-do-not-log-secrets)
  - [17.3 Use correlation IDs](#173-use-correlation-ids)
  - [17.4 Alert on abnormal security patterns](#174-alert-on-abnormal-security-patterns)

- [18. Secure Communication](#18-secure-communication)
  - [18.1 Use TLS everywhere](#181-use-tls-everywhere)
  - [18.2 Disable weak protocols](#182-disable-weak-protocols)
  - [18.3 Validate certificates](#183-validate-certificates)

- [19. Authorization and Privilege Management](#19-authorization-and-privilege-management)
  - [19.1 Use least privilege](#191-use-least-privilege)
  - [19.2 Separate duties](#192-separate-duties)
  - [19.3 Avoid super-admin endpoints](#193-avoid-super-admin-endpoints)
  - [19.4 Protect tenant isolation](#194-protect-tenant-isolation)

- [20. Secure Coding Practices](#20-secure-coding-practices)
  - [20.1 Keep controllers thin](#201-keep-controllers-thin)
  - [20.2 Use DTOs for API contracts](#202-use-dtos-for-api-contracts)
  - [20.3 Avoid dangerous reflection or expression evaluation](#203-avoid-dangerous-reflection-or-expression-evaluation)
  - [20.4 Avoid command injection](#204-avoid-command-injection)

- [21. Security Testing](#21-security-testing)
  - [21.1 Unit test authorization rules](#211-unit-test-authorization-rules)
  - [21.2 Use Spring Security Test](#212-use-spring-security-test)
  - [21.3 Test CSRF when enabled](#213-test-csrf-when-enabled)
  - [21.4 Include negative security tests](#214-include-negative-security-tests)

- [22. Production Hardening Checklist](#22-production-hardening-checklist)
  - [22.1 Authentication](#221-authentication)
  - [22.2 Authorization](#222-authorization)
  - [22.3 API Security](#223-api-security)
  - [22.4 Secrets](#224-secrets)
  - [22.5 Dependencies](#225-dependencies)
  - [22.6 Observability](#226-observability)

- [23. Anti-Patterns](#23-anti-patterns)

- [24. Architect Decision Guidance](#24-architect-decision-guidance)

- [25. Change Log](#25-change-log)

---

## Quick Reference Index

| Topic | Reference |
|---|---|
| Security principles | [3. Core Security Principles](#3-core-security-principles) |
| Deny by default | [3.1 Deny by default](#31-deny-by-default) |
| Layered security | [3.2 Use layered security](#32-use-layered-security) |
| Explicit security configuration | [3.3 Keep security configuration explicit](#33-keep-security-configuration-explicit) |
| Attack surface reduction | [3.4 Minimize attack surface](#34-minimize-attack-surface) |
| Dependency updates | [4.1 Use supported Spring Boot versions](#41-use-supported-spring-boot-versions) |
| Managed dependencies | [4.2 Use Spring Boot managed dependencies](#42-use-spring-boot-managed-dependencies) |
| Security dependencies | [4.3 Include only required security dependencies](#43-include-only-required-security-dependencies) |
| Dependency scanning | [4.4 Scan dependencies continuously](#44-scan-dependencies-continuously) |
| SecurityFilterChain configuration | [5.1 Use SecurityFilterChain beans](#51-use-securityfilterchain-beans) |
| Method security | [5.2 Use method security for business authorization](#52-use-method-security-for-business-authorization) |
| Permission modeling | [5.3 Avoid hardcoded roles and permissions](#53-avoid-hardcoded-roles-and-permissions) |
| Authentication standards | [6.1 Prefer standards-based authentication](#61-prefer-standards-based-authentication) |
| Password encoding | [6.2 Use strong password encoding](#62-use-strong-password-encoding) |
| Multi-factor authentication | [6.3 Use multi-factor authentication for sensitive access](#63-use-multi-factor-authentication-for-sensitive-access) |
| Brute-force protection | [6.4 Protect against brute-force attacks](#64-protect-against-brute-force-attacks) |
| Short-lived tokens | [6.5 Use short-lived access tokens](#65-use-short-lived-access-tokens) |
| JWT validation | [7.1 Validate JWT signatures and claims](#71-validate-jwt-signatures-and-claims) |
| JWT claim trust | [7.2 Do not trust unverified JWT claims](#72-do-not-trust-unverified-jwt-claims) |
| Scope mapping | [7.3 Map scopes or roles explicitly](#73-map-scopes-or-roles-explicitly) |
| Audience restriction | [7.4 Use audience restriction](#74-use-audience-restriction) |
| JWT sensitive data | [7.5 Avoid storing sensitive data in JWTs](#75-avoid-storing-sensitive-data-in-jwts) |
| HTTPS requirement | [8.1 Require HTTPS](#81-require-https) |
| Input validation | [8.2 Validate all input](#82-validate-all-input) |
| Safe error handling | [8.3 Return safe error responses](#83-return-safe-error-responses) |
| CORS configuration | [8.4 Use explicit CORS policies](#84-use-explicit-cors-policies) |
| Idempotency | [8.5 Use idempotency for unsafe operations](#85-use-idempotency-for-unsafe-operations) |
| Rate limiting | [8.6 Apply rate limiting](#86-apply-rate-limiting) |
| CSRF policy | [9. CSRF Protection](#9-csrf-protection) |
| Session cookie security | [10.1 Use secure cookies](#101-use-secure-cookies) |
| Session timeout | [10.2 Use short session timeouts](#102-use-short-session-timeouts) |
| Session fixation protection | [10.3 Protect session fixation](#103-protect-session-fixation) |
| Security headers | [11. Security Headers](#11-security-headers) |
| Secret externalization | [12.2 Externalize secrets](#122-externalize-secrets) |
| Secret logging prevention | [12.4 Avoid logging secrets](#124-avoid-logging-secrets) |
| SQL injection prevention | [13.1 Use parameterized queries](#131-use-parameterized-queries) |
| Database least privilege | [13.2 Apply least-privilege database users](#132-apply-least-privilege-database-users) |
| Encryption at rest | [13.3 Encrypt sensitive data at rest](#133-encrypt-sensitive-data-at-rest) |
| XSS prevention | [14.2 Prevent XSS](#142-prevent-xss) |
| Path traversal prevention | [14.3 Prevent path traversal](#143-prevent-path-traversal) |
| SSRF prevention | [14.4 Prevent SSRF](#144-prevent-ssrf) |
| Jackson hardening | [14.5 Harden Jackson deserialization](#145-harden-jackson-deserialization) |
| File upload security | [15. File Upload Security](#15-file-upload-security) |
| Actuator exposure | [16.1 Expose only required endpoints](#161-expose-only-required-endpoints) |
| Actuator protection | [16.2 Protect sensitive endpoints](#162-protect-sensitive-endpoints) |
| Management port isolation | [16.3 Use a separate management port when possible](#163-use-a-separate-management-port-when-possible) |
| Security logging | [17.1 Log security-relevant events](#171-log-security-relevant-events) |
| Secret-safe logging | [17.2 Do not log secrets](#172-do-not-log-secrets) |
| Correlation IDs | [17.3 Use correlation IDs](#173-use-correlation-ids) |
| Security alerting | [17.4 Alert on abnormal security patterns](#174-alert-on-abnormal-security-patterns) |
| TLS usage | [18.1 Use TLS everywhere](#181-use-tls-everywhere) |
| Weak protocol removal | [18.2 Disable weak protocols](#182-disable-weak-protocols) |
| Certificate validation | [18.3 Validate certificates](#183-validate-certificates) |
| Least privilege | [19.1 Use least privilege](#191-use-least-privilege) |
| Tenant isolation | [19.4 Protect tenant isolation](#194-protect-tenant-isolation) |
| DTO usage | [20.2 Use DTOs for API contracts](#202-use-dtos-for-api-contracts) |
| Command injection prevention | [20.4 Avoid command injection](#204-avoid-command-injection) |
| Security tests | [21. Security Testing](#21-security-testing) |
| CSRF testing | [21.3 Test CSRF when enabled](#213-test-csrf-when-enabled) |
| Negative security tests | [21.4 Include negative security tests](#214-include-negative-security-tests) |
| Production checklist | [22. Production Hardening Checklist](#22-production-hardening-checklist) |
| Anti-patterns | [23. Anti-Patterns](#23-anti-patterns) |
| Architecture decisions | [24. Architect Decision Guidance](#24-architect-decision-guidance) |
| Document history | [25. Change Log](#25-change-log) |
---
id: spring-boot-security-best-practices
title: Spring Boot Security Best Practices
owner: Software Architect
status: Draft
created: 2026-08-15
updated: 2026-08-15
version: 1.0
audience:
  - Software Architects
  - Backend Engineers
  - Java Developers
  - Security Engineers
  - DevOps Engineers
tags:
  - spring-boot
  - spring-security
  - java
  - security
  - best-practices
---

# Spring Boot Security Best Practices

## 1. Purpose

This document defines security best practices for building Spring Boot applications.

It provides guidance for:

- Authentication and authorization
- API security
- Session and cookie security
- Secrets and configuration
- Input validation
- Dependency security
- Observability and auditing
- Production hardening
- Security testing

---

## 2. Scope

This guide applies to:

- Spring Boot REST APIs
- Spring MVC web applications
- OAuth2 resource servers
- OAuth2 clients
- Microservices
- Backend services deployed to Kubernetes or cloud platforms
- Internal and external-facing Spring Boot applications

---

## 3. Core Security Principles

### 3.1 Deny by default

Every endpoint should require authentication and authorization unless explicitly public.

Avoid configurations that expose application behavior unintentionally.

Prefer:

```java
.anyRequest().authenticated()
```

Instead of broad permit-all rules.

### 3.2 Use layered security

Do not rely on one control only.

Use multiple layers:

- Network security
- TLS
- Authentication
- Authorization
- Input validation
- Secure headers
- Secrets management
- Logging and monitoring
- Dependency scanning
- Runtime protection

### 3.3 Keep security configuration explicit

Avoid relying on implicit behavior for security-critical features.

Explicitly configure:

- CSRF policy
- CORS policy
- Session policy
- Password encoding
- Token validation
- Error handling
- Actuator exposure
- Secure cookies
- Security headers

### 3.4 Minimize attack surface

Expose only what is required.

Reduce:

- Public endpoints
- Actuator endpoints
- Enabled features
- Dependencies
- Permissions
- Outbound network access
- Error details
- Logged data

---

## 4. Dependency Management

### 4.1 Use supported Spring Boot versions

Use a supported and patched Spring Boot version.

Prefer:

- Latest supported minor release
- Regular dependency upgrades
- Security patch updates

### 4.2 Use Spring Boot managed dependencies

Let Spring Boot manage compatible library versions whenever possible.

Avoid manually overriding critical libraries unless required:

- Spring Security
- Spring Framework
- Jackson
- Tomcat or Netty
- Hibernate
- Micrometer
- Logback or Log4j2

### 4.3 Include only required security dependencies

Common dependencies:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

Remove unused dependencies.

### 4.4 Scan dependencies continuously

Use dependency scanning tools such as:

- OWASP Dependency-Check
- GitHub Dependabot
- Snyk
- Trivy
- Grype
- Artifactory security scans
- GitLab dependency scanning

Blocking policy recommendation:

- Block critical vulnerabilities unless approved
- Block high vulnerabilities with exploitable paths
- Require remediation SLAs
- Track transitive dependencies

---

## 5. Spring Security Configuration Best Practices

### 5.1 Use SecurityFilterChain beans

Use the modern Spring Security configuration style.

Avoid deprecated approaches such as extending old adapter classes.

Example:

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain apiSecurityFilterChain(HttpSecurity http) throws Exception {
        http
            .cors(Customizer.withDefaults())
            .csrf(csrf -> csrf.disable()) // Only for stateless token-based APIs
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(
                    "/actuator/health/**",
                    "/actuator/info",
                    "/v3/api-docs/**",
                    "/swagger-ui/**"
                ).permitAll()
                .requestMatchers("/actuator/**").hasRole("ACTUATOR")
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(Customizer.withDefaults()))
            .headers(headers -> headers
                .frameOptions(frame -> frame.deny())
                .contentSecurityPolicy(csp -> csp
                    .policyDirectives("default-src 'self'; frame-ancestors 'none'"))
                .httpStrictTransportSecurity(hsts -> hsts
                    .includeSubDomains(true)
                    .maxAgeInSeconds(31536000)))
            .exceptionHandling(exception -> exception
                .authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)));

        return http.build();
    }
}
```

Important:

Disabling CSRF is acceptable for stateless APIs that use Bearer tokens.  
For browser session-based applications, keep CSRF protection enabled.

### 5.2 Use method security for business authorization

Enable method-level security:

```java
@EnableMethodSecurity
```

Use annotations to protect operations:

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @GetMapping
    @PreAuthorize("hasAuthority('SCOPE_orders.read')")
    public List<OrderDto> listOrders() {
        return orderService.findAll();
    }

    @PostMapping
    @PreAuthorize("hasAuthority('SCOPE_orders.write')")
    public ResponseEntity<Void> create(@Valid @RequestBody CreateOrderRequest request) {
        orderService.create(request);
        return ResponseEntity.status(HttpStatus.CREATED).build();
    }
}
```

Prefer:

- Coarse authorization at URL level
- Fine-grained authorization at method level
- Domain-level checks in service layer when needed

### 5.3 Avoid hardcoded roles and permissions

Use permissions, scopes, or authorities that map to business capabilities.

Examples:

- `orders.read`
- `orders.write`
- `payments.execute`
- `reports.export`
- `customers.pii.read`

Avoid embedding sensitive business logic directly in security expressions when it becomes complex. Move complex checks into service methods.

---

## 6. Authentication Best Practices

### 6.1 Prefer standards-based authentication

Use proven protocols and libraries.

Prefer:

- OAuth2
- OpenID Connect
- JWT validation
- SAML where enterprise integration requires it
- Central identity provider

Avoid:

- Custom authentication protocols
- Custom token formats without review
- Homemade cryptography
- Hardcoded users for production

### 6.2 Use strong password encoding

If username/password authentication is required, use a strong adaptive password encoder.

Recommended:

- BCrypt
- Argon2
- SCrypt
- DelegatingPasswordEncoder for migration scenarios

Example:

```java
@Bean
static PasswordEncoder passwordEncoder() {
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}
```

Stored passwords should look like:

```text
{bcrypt}$2a$12$...
```

Never store:

- Plain text passwords
- Reversible encrypted passwords
- Weak hashes such as MD5 or SHA-1 without salting

### 6.3 Use multi-factor authentication for sensitive access

For admin consoles, internal tools, or sensitive applications, require MFA.

MFA is especially important for:

- Admin endpoints
- User profile changes
- Payment operations
- Data export
- Privileged roles

### 6.4 Protect against brute-force attacks

Use controls such as:

- Rate limiting
- Failed login throttling
- Progressive delays
- Temporary lockout
- CAPTCHA when appropriate
- IP reputation controls
- Alerting on abnormal authentication patterns

### 6.5 Use short-lived access tokens

For token-based architectures:

- Access tokens should be short-lived
- Refresh tokens should be rotated
- Refresh tokens should be revocable
- Token reuse should be detected when possible

Do not rely on long-lived bearer tokens without revocation strategy.

---

## 7. OAuth2 and JWT Best Practices

### 7.1 Validate JWT signatures and claims

Always validate:

- Signature
- Issuer
- Audience
- Expiration
- Not-before claim when used
- Token type
- Scopes or authorities

Example Spring Boot configuration:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/example
          audiences: order-api
```

### 7.2 Do not trust unverified JWT claims

Claims must be validated before use.

Do not trust:

- `sub`
- `email`
- `tenantId`
- `roles`
- `scope`
- Custom claims

Unless token validation and claim mapping are controlled.

### 7.3 Map scopes or roles explicitly

Map identity provider claims to application authorities intentionally.

Avoid assuming that all identity provider roles match application permissions.

### 7.4 Use audience restriction

Each API should accept tokens issued for its own audience.

This prevents token reuse across multiple services.

### 7.5 Avoid storing sensitive data in JWTs

JWTs are often base64-encoded, not encrypted.

Do not put sensitive data in JWT claims:

- Passwords
- National IDs
- Payment card numbers
- Secret keys
- Sensitive personal data

Use references or fetch data securely when needed.

---

## 8. API Security Best Practices

### 8.1 Require HTTPS

All production APIs should be served over HTTPS.

If TLS is terminated at a gateway:

- Ensure backend traffic is protected according to platform policy
- Forward original protocol headers correctly
- Enforce HSTS where appropriate

### 8.2 Validate all input

Use Bean Validation:

```java
public record CreateOrderRequest(
    @NotBlank String customerId,
    @NotNull @Positive BigDecimal amount,
    @Size(max = 200) String note
) {}
```

Use:

- `@Valid`
- `@NotNull`
- `@NotBlank`
- `@Size`
- `@Pattern`
- `@Email`
- `@Positive`
- Custom validators for complex rules

Never trust client input.

### 8.3 Return safe error responses

Do not expose:

- Stack traces
- SQL errors
- Internal class names
- File paths
- Configuration details
- Sensitive validation context

Use RFC 7807 problem responses or a consistent error contract.

Example:

```yaml
server:
  error:
    include-stacktrace: never
    include-message: never
```

### 8.4 Use explicit CORS policies

Avoid wildcard CORS with credentials.

Example:

```java
@Bean
CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration configuration = new CorsConfiguration();

    configuration.setAllowedOrigins(List.of("https://app.example.com"));
    configuration.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
    configuration.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-Requested-With"));
    configuration.setExposedHeaders(List.of("Location"));
    configuration.setAllowCredentials(true);
    configuration.setMaxAge(3600L);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", configuration);

    return source;
}
```

Avoid:

```java
configuration.setAllowedOrigins(List.of("*"));
configuration.setAllowCredentials(true);
```

### 8.5 Use idempotency for unsafe operations

For POST, PATCH, or DELETE operations that can be retried, consider idempotency keys.

This helps with:

- Network retries
- Client retries
- Gateway retries
- Duplicate submissions

### 8.6 Apply rate limiting

Use rate limiting at:

- API gateway
- Application layer
- IP level
- User level
- Token level
- Endpoint level

Libraries and options:

- Bucket4j
- Resilience4j
- Spring Cloud Gateway filters
- API gateway policies

---

## 9. CSRF Protection

### 9.1 Enable CSRF for browser session applications

If the application uses browser sessions and cookies, CSRF protection should usually remain enabled.

Spring Security enables CSRF by default.

### 9.2 Disable CSRF only for stateless APIs

Disabling CSRF can be acceptable when:

- The API is stateless
- Authentication uses Bearer tokens
- Cookies are not used for authentication
- CORS is tightly controlled

Example:

```java
.csrf(csrf -> csrf.disable())
```

Do not disable CSRF by default without understanding the consequences.

---

## 10. Session and Cookie Security

### 10.1 Use secure cookies

For session-based applications:

```yaml
server:
  servlet:
    session:
      cookie:
        secure: true
        http-only: true
        same-site: lax
      timeout: 30m
```

Recommended cookie flags:

- `Secure`
- `HttpOnly`
- `SameSite=Lax` or `Strict`

### 10.2 Use short session timeouts

Use a timeout appropriate for the risk level of the application.

Examples:

- Public low-risk app: 30 to 60 minutes
- Sensitive internal app: 15 to 30 minutes
- High-risk app: shorter timeout with reauthentication

### 10.3 Protect session fixation

Spring Security provides session fixation protection by default.

Do not disable it without strong justification.

### 10.4 Avoid storing sensitive objects in session

Store only what is required.

Avoid storing:

- Passwords
- Tokens
- Credit card data
- Sensitive personal data
- Large object graphs

---

## 11. Security Headers

Spring Security provides default security headers. Review and strengthen them.

Recommended headers:

| Header | Purpose |
|---|---|
| Content-Security-Policy | Reduce XSS risk |
| X-Content-Type-Options | Prevent MIME sniffing |
| X-Frame-Options | Prevent clickjacking |
| Strict-Transport-Security | Enforce HTTPS |
| Referrer-Policy | Control referrer leakage |
| Permissions-Policy | Restrict browser features |

Example:

```java
.headers(headers -> headers
    .frameOptions(frame -> frame.deny())
    .contentSecurityPolicy(csp -> csp
        .policyDirectives("default-src 'self'; frame-ancestors 'none'"))
    .httpStrictTransportSecurity(hsts -> hsts
        .includeSubDomains(true)
        .maxAgeInSeconds(31536000)))
```

For strict production policies, consider a more restrictive CSP:

```text
default-src 'self'; img-src 'self'; style-src 'self'; script-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'
```

---

## 12. Secrets and Configuration Security

### 12.1 Do not store secrets in code

Never commit:

- Passwords
- API keys
- JWT signing keys
- Database credentials
- Cloud credentials
- Certificates
- Tokens
- Encryption keys

### 12.2 Externalize secrets

Use:

- HashiCorp Vault
- AWS Secrets Manager
- Azure Key Vault
- Google Secret Manager
- Kubernetes Secrets with encryption at rest
- Environment variables injected securely

### 12.3 Separate configuration from secrets

Use configuration for non-sensitive values.

Use secrets for sensitive values.

Example:

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

Ensure environment variables or secret files are not logged.

### 12.4 Avoid logging secrets

Never log:

- Authorization headers
- Cookies
- Tokens
- Passwords
- Connection strings with credentials
- Full request bodies containing sensitive fields

Mask sensitive fields when logging is required.

---

## 13. Database Security

### 13.1 Use parameterized queries

Use Spring Data JPA, JDBC templates, or prepared statements.

Avoid concatenating SQL.

Unsafe:

```java
String sql = "SELECT * FROM users WHERE email = '" + email + "'";
```

Safe:

```java
@Query("SELECT u FROM User u WHERE u.email = :email")
User findByEmail(@Param("email") String email);
```

### 13.2 Apply least-privilege database users

Application database users should only have permissions required.

Avoid using:

- Schema owner accounts
- DBA accounts
- Broad DDL permissions
- Cross-database permissions

### 13.3 Encrypt sensitive data at rest

Use database or storage encryption for:

- Personal data
- Financial data
- Health data
- Credentials
- Tokens
- Audit data

### 13.4 Protect sensitive columns

For highly sensitive fields, consider:

- Field-level encryption
- Tokenization
- Key management service
- Application-layer encryption
- Data masking in non-production environments

---

## 14. Input Handling and Injection Prevention

### 14.1 Prevent SQL injection

Use:

- Parameterized queries
- ORM query methods
- Stored procedures safely
- Input validation as secondary control

Do not build SQL from user input.

### 14.2 Prevent XSS

For web UIs:

- Encode output based on context
- Use templating engines with auto-escaping
- Apply Content-Security-Policy
- Sanitize rich text if allowed

For APIs:

- Do not reflect unvalidated input in HTML responses
- Use safe content types
- Avoid returning raw HTML from user input

### 14.3 Prevent path traversal

When handling files:

- Normalize paths
- Reject `..`
- Restrict directories
- Use storage identifiers instead of user-supplied file names
- Avoid direct file system paths from user input

### 14.4 Prevent SSRF

When calling user-provided URLs:

- Validate schemes
- Allow trusted domains only
- Block internal IP ranges
- Block localhost and metadata endpoints
- Use allowlists where possible

### 14.5 Harden Jackson deserialization

Do not enable unsafe polymorphic deserialization for untrusted input.

Prefer:

- Explicit DTOs
- Bounded types
- Validation
- Controlled polymorphism if required

Avoid default typing with untrusted JSON.

---

## 15. File Upload Security

If file upload is required:

- Validate content type
- Validate file size
- Validate file extension
- Store files outside executable paths
- Rename uploaded files
- Scan for malware where needed
- Set download headers safely
- Limit upload rate
- Use object storage when appropriate

Example constraints:

```java
spring:
  servlet:
    multipart:
      max-file-size: 5MB
      max-request-size: 10MB
```

Do not trust the client-provided file name.

---

## 16. Actuator Security

### 16.1 Expose only required endpoints

Recommended minimal exposure:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
```

Avoid exposing:

```yaml
include: "*"
```

### 16.2 Protect sensitive endpoints

Secure endpoints such as:

- `/actuator/env`
- `/actuator/configprops`
- `/actuator/beans`
- `/actuator/heapdump`
- `/actuator/threaddump`
- `/actuator/loggers`
- `/actuator/mappings`

These should not be public.

### 16.3 Use a separate management port when possible

Example:

```yaml
management:
  server:
    port: 9090
```

Then protect that port using:

- Network policies
- Firewall rules
- Kubernetes security
- Internal-only ingress

### 16.4 Control health details

Use details only for authorized users or internal systems.

```yaml
management:
  endpoint:
    health:
      show-details: when_authorized
```

---

## 17. Logging, Auditing, and Monitoring

### 17.1 Log security-relevant events

Log:

- Authentication success
- Authentication failure
- Authorization failure
- Token validation failure
- Privileged operations
- Configuration changes
- Sensitive data access
- Admin actions
- Password changes
- Account lockouts

### 17.2 Do not log secrets

Avoid logging:

- Passwords
- Tokens
- Cookies
- API keys
- Credit card numbers
- Personal health information
- Full authorization headers

### 17.3 Use correlation IDs

Add request or trace IDs to logs.

Useful fields:

- Request ID
- Trace ID
- User ID or principal
- Client ID
- Source IP where appropriate
- Endpoint
- HTTP method
- Outcome

### 17.4 Alert on abnormal security patterns

Alert for:

- High authentication failure rate
- Repeated authorization denials
- Token replay patterns
- Unusual privilege usage
- Access from unexpected geography or IP
- Excessive data export
- Actuator access attempts
- Suspicious file upload attempts

---

## 18. Secure Communication

### 18.1 Use TLS everywhere

Use TLS for:

- External traffic
- Internal service-to-service traffic where possible
- Database connections
- Message broker connections
- Redis connections
- External APIs

### 18.2 Disable weak protocols

Prefer:

- TLS 1.2 minimum
- TLS 1.3 preferred

Disable:

- SSLv3
- TLS 1.0
- TLS 1.1 where possible
- Weak cipher suites

### 18.3 Validate certificates

Never disable certificate validation in production.

Avoid trust-all managers.

---

## 19. Authorization and Privilege Management

### 19.1 Use least privilege

Grant only permissions required.

Applies to:

- Users
- Service accounts
- Applications
- Containers
- CI/CD pipelines
- Cloud roles
- Database users
- Message broker clients

### 19.2 Separate duties

Separate:

- Development
- Deployment
- Security administration
- Data access
- Production debugging
- Audit review

### 19.3 Avoid super-admin endpoints

If admin operations exist:

- Require strong authentication
- Require elevated privileges
- Audit all usage
- Protect with network restrictions
- Consider manual approval workflows

### 19.4 Protect tenant isolation

For multi-tenant systems:

- Enforce tenant context on every request
- Validate tenant ownership in service layer
- Prevent cross-tenant data access
- Test tenant isolation explicitly

---

## 20. Secure Coding Practices

### 20.1 Keep controllers thin

Controllers should:

- Validate input
- Call services
- Return responses

Security and business rules should live in service/domain layers where possible.

### 20.2 Use DTOs for API contracts

Do not expose persistence entities directly.

Use DTOs to control:

- Output fields
- Input fields
- Versioning
- Sensitive data exposure

### 20.3 Avoid dangerous reflection or expression evaluation

Do not evaluate user input as:

- Code
- Expressions
- Templates
- Class names
- Bean names
- URLs
- File paths
- Shell commands

### 20.4 Avoid command injection

Never build OS commands from user input.

If required:

- Use allowlists
- Use safe APIs
- Avoid shell interpretation
- Validate arguments strictly

---

## 21. Security Testing

### 21.1 Unit test authorization rules

Test that endpoints return:

- 401 when unauthenticated
- 403 when unauthorized
- 200 when allowed
- 400 for invalid input
- 500 without sensitive details

### 21.2 Use Spring Security Test

Examples:

```java
@Test
@WithMockUser(authorities = "SCOPE_orders.read")
void shouldAllowRead() throws Exception {
    mockMvc.perform(get("/api/orders"))
        .andExpect(status().isOk());
}

@Test
@WithMockUser(authorities = "SCOPE_other.read")
void shouldDenyRead() throws Exception {
    mockMvc.perform(get("/api/orders"))
        .andExpect(status().isForbidden());
}

@Test
void shouldRequireAuthentication() throws Exception {
    mockMvc.perform(get("/api/orders"))
        .andExpect(status().isUnauthorized());
}
```

For JWT resource server testing:

```java
mockMvc.perform(get("/api/orders")
        .with(jwt().authorities(new SimpleGrantedAuthority("SCOPE_orders.read"))))
    .andExpect(status().isOk());
```

### 21.3 Test CSRF when enabled

For session-based applications:

```java
mockMvc.perform(post("/api/orders")
        .with(csrf()))
    .andExpect(status().isCreated());
```

### 21.4 Include negative security tests

Test:

- Invalid token
- Expired token
- Wrong audience
- Missing scope
- Invalid CSRF token
- Malformed input
- SQL injection attempts
- XSS payloads
- Path traversal attempts
- Unauthorized actuator access

---

## 22. Production Hardening Checklist

### 22.1 Authentication

- [ ] Strong authentication mechanism defined
- [ ] Passwords encoded with strong encoder if used
- [ ] MFA used where required
- [ ] Brute-force protection enabled
- [ ] Token validation enabled
- [ ] Short-lived access tokens used

### 22.2 Authorization

- [ ] Deny-by-default endpoint policy
- [ ] Method security enabled
- [ ] Roles/scopes mapped explicitly
- [ ] Admin endpoints protected
- [ ] Tenant isolation enforced

### 22.3 API Security

- [ ] HTTPS enforced
- [ ] CORS restricted
- [ ] CSRF policy explicit
- [ ] Input validation enabled
- [ ] Error responses sanitized
- [ ] Rate limiting applied
- [ ] Idempotency considered

### 22.4 Secrets

- [ ] No secrets in code
- [ ] No secrets in logs
- [ ] Secrets externalized
- [ ] Secrets rotated
- [ ] Encryption at rest enabled

### 22.5 Dependencies

- [ ] Dependencies updated
- [ ] Vulnerability scanning enabled
- [ ] Unused dependencies removed
- [ ] SBOM generated where required
- [ ] Critical vulnerabilities blocked

### 22.6 Observability

- [ ] Security events logged
- [ ] Authentication failures monitored
- [ ] Authorization failures monitored
- [ ] Actuator access monitored
- [ ] Alerts configured

---

## 23. Anti-Patterns

| Anti-Pattern | Risk | Better Practice |
|---|---|---|
| Permit all endpoints by default | Unauthorized access | Deny by default |
| Disabling CSRF without reason | Session-based attacks | Evaluate CSRF policy explicitly |
| CORS wildcard with credentials | Cross-origin abuse | Restrict origins |
| Logging tokens or passwords | Secret leakage | Mask sensitive fields |
| Storing secrets in Git | Credential exposure | Use secret manager |
| Exposing all actuator endpoints | Information disclosure | Expose minimal endpoints |
| Returning stack traces | Information disclosure | Use safe error contract |
| String-concatenated SQL | SQL injection | Use parameterized queries |
| Weak password hashing | Credential compromise | Use BCrypt/Argon2/SCrypt |
| Trusting JWT claims blindly | Authorization bypass | Validate issuer, audience, signature, scopes |
| Hardcoded admin users | Backdoor risk | Use managed identity provider |
| Ignoring dependency alerts | Known CVE exploitation | Automate dependency scanning |
| Missing authorization tests | Silent security gaps | Add security integration tests |
| Overly broad service permissions | Lateral movement | Apply least privilege |
| Unlimited file uploads | Abuse and DoS | Validate size, type, and content |

---

## 24. Architect Decision Guidance

| Decision | Default Recommendation | When to Deviate |
|---|---|---|
| Authentication | OAuth2/OIDC with identity provider | Custom only with security review |
| Token format | JWT with signature validation | Opaque tokens if introspection required |
| CSRF | Enabled for browser sessions | Disabled only for stateless bearer APIs |
| Session management | Stateless for APIs | Stateful for traditional web apps |
| Password encoding | DelegatingPasswordEncoder or BCrypt | Argon2 for higher security needs |
| CORS | Explicit allowlist | No wildcard with credentials |
| Actuator | Minimal endpoints | More endpoints only if protected |
| Secrets | External secret manager | Kubernetes Secrets with encryption at rest |
| Error handling | Safe problem details | More detail only for internal debugging |
| Authorization | Deny by default | Public endpoints explicitly reviewed |
| Dependency scanning | Block critical/high exploitable issues | Risk acceptance with documented owner |

---

## 25. Change Log

| Date | Version | Change | Owner |
|---|---:|---|---|
| 2026-08-15 | 1.0 | Initial Spring Boot Security Best Practices document | Software Architect |