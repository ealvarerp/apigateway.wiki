# Spring Boot Security Architecture (Large-Scale / Microservices)

This document outlines the security architecture for our Spring Boot backend systems. It follows a **Zero Trust** and **Defense-in-Depth** approach, leveraging OAuth2/OIDC, JWTs, and Spring Security 6.x best practices.

## 🏗️ High-Level Architecture Diagram

```text
                         +-------------------------+
                         |   Identity Provider     |
                         | (Keycloak, Auth0, Okta) |
                         |   OAuth2 / OIDC Server  |
                         +------------+------------+
                                      |
                                      | (2) Issues JWT (Access / Refresh Tokens)
                                      v
 +-------------+             +--------+--------+             +-------------------------+
 |   Clients   | (1) Auth    |                 | (4) API     |     API Gateway /       |
 | (Web, Mob,  |------------>|    Browser /    |------------>|     Edge Security       |
 |  B2B, IoT)  |<------------|     Mobile      |<------------| (WAF, Rate Limit, mTLS) |
 +-------------+ (3) JWT     +--------+--------+ (5) JWT     +------------+------------+
                                      ^                                   |
                                      |                                   | (6) Route, Validate & Forward
                                      |                                   v
+-------------------------------------------------------------------------+----------------------------+
|                                                                                                      |
|                  SPRING BOOT MICROSERVICE (RESOURCE SERVER)                                          |
|                                                                                                      |
|  +------------------------------------------------------------------------------------------------+  |
|  |               Spring Security Filter Chain (SecurityFilterChain Bean)                          |  |
|  |                                                                                                |  |
|  |  [CorsFilter] -> [JwtAuthenticationFilter] -> [ExceptionTranslationFilter] -> [AuthFilter]     |  |
|  |                                                                                                |  |
|  |  * JwtAuthFilter: Validates signature, expiration, and extracts Claims (Roles/Scopes).         |  |
|  |  * AuthFilter: Evaluates URL-level security rules and triggers Method Security.                |  |
|  +-----------------------------------------+------------------------------------------------------+  |
|                                            |                                                         |
|                                            v                                                         |
|  +------------------------------------------------------------------------------------------------+  |
|  |                           Business Logic Layer (@Service)                                      |  |
|  |                                                                                                |  |
|  |  @PreAuthorize("hasRole('ADMIN') or #accountId == authentication.principal.id")                |  |
|  |  public Account getAccountDetails(Long accountId) { ... }                                      |  |
|  |                                                                                                |  |
|  |  * Fine-grained, attribute-based (ABAC) and role-based (RBAC) access control.                  |  |
|  +-----------------------------------------+------------------------------------------------------+  |
|                                            |                                                         |
+--------------------------------------------|---------------------------------------------------------+
                                             |
                                             v
+------------------------------------------------------------------------------------------------------+
|                                  DATA, CACHE & OBSERVABILITY LAYER                                   |
|                                                                                                      |
| +-------------------+       +-------------------+       +----------------------------------------+  |
| |   Redis Cluster   |       |  Relational DB    |       |  Observability & Audit Stack           |  |
| |                   |       |                   |       |                                        |  |
| | - Token Blacklist |       | - PostgreSQL /    |       | - OpenTelemetry (Distributed Tracing)  |  |
| | - Rate Limiting   |       |   MySQL           |       | - ELK / Datadog (Structured Logs)      |  |
| | - Session Cache   |       | - Users, Roles,   |       | - Prometheus / Grafana (Metrics)       |  |
| |                   |       |   Permissions     |       |                                        |  |
| +-------------------+       +-------------------+       +----------------------------------------+  |
|                                                                                                      |
+------------------------------------------------------------------------------------------------------+