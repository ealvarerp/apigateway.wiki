# Integration Architecture Summary: Enterprise Openpay Payment Gateway

Below is a structured executive summary of the integration architecture governing the payment processing engine on AWS EKS and Kong API Gateway.

---

## Executive Summary Matrix

| Architectural Layer | Core Technology | Primary Responsibility | Key Security & Resilience Controls |
| :--- | :--- | :--- | :--- |
| **Ingress & Edge** | AWS Route 53, AWS WAF, ALB | Domain DNS resolution, layer 7 DDoS protection, SSL/TLS termination | WAF Managed Rulesets, IP rate-limiting, GEO restriction |
| **API Gateway** | Kong Kubernetes Ingress Controller (KIC) | Request routing, schema validation, API key/OIDC auth, payload transformation | JWT validation, Openpay payload mapping, rate-limiting plugins |
| **Service Mesh / East-West** | Istio / Linkerd | Pod-to-pod microservice traffic encryption and policy enforcement | Strict mTLS, ServiceAccount IAM bindings (IRSA), Namespace isolation |
| **Microservice Layer** | Spring Boot (Java) | Business logic execution, payment orchestration, 3DS redirect handling | Circuit Breaker (Resilience4j), retry mechanisms, audit logging |
| **Egress / External** | AWS NAT Gateway (Static EIPs) | Secure outbound integration to Openpay API endpoints | EIP IP whitelisting, egress network policies, TLS 1.3 |
| **Asynchronous Integration** | Webhook Controllers / Event Consumers | Inbound payment updates (SPEI, Cash, Card 3DS callbacks) | HMAC signature validation, IP range restrictions, idempotent handlers |
| **Persistence Layer** | Amazon Aurora & Amazon DynamoDB | Transaction history, relational payment states, temporary token caches | Multi-AZ replication, VPC Endpoint Gateways, encryption at rest (KMS) |

---

## Core Integration Flows

### 1. Inbound Ingress Flow (Client Application to Microservices)
1. **Edge Protection:** User traffic passes through **AWS WAF** for initial payload inspection and DDoS protection before reaching the **Application Load Balancer (ALB)**.
2. **Gateway Ingestion:** Traffic enters the **Kong API Gateway**, where OIDC/JWT tokens are parsed, payload schemas are validated against the defined OpenAPI contract, and rate limits are enforced.
3. **Internal Routing:** Kong proxies valid requests over **mTLS** to the target Spring Boot microservice (`Order Service` or `Identity Service`) within the restricted EKS namespace.

### 2. Synchronous Outbound Payment Flow (EKS to Openpay)
1. **PCI Minimization:** Sensitive card details are tokenized directly on the client side using Openpay JS SDK prior to reaching the gateway.
2. **Payload Dispatch:** The Spring Boot backend prepares the payment charge payload and routes it through an outbound egress gateway.
3. **Egress Isolation:** Traffic exits through dedicated **AWS NAT Gateways** bound to static public IP addresses to satisfy Openpay's IP whitelisting rules.
4. **Fault Tolerance:** Outbound HTTP client interactions are wrapped with **Resilience4j Circuit Breakers** to handle potential Openpay gateway degradation gracefully without cascading failures inside EKS.

### 3. Asynchronous Webhook Integration Flow (Openpay to EKS)
1. **Event Delivery:** Payment status changes (e.g., SPEI bank transfers, card charge authorizations, or cash payment confirmations) trigger an asynchronous HTTP POST from Openpay to the public webhook endpoint.
2. **Authentication & Validation:**
   * **Network Level:** AWS Security Groups restrict incoming connections to validated Openpay CIDR ranges.
   * **Application Level:** Spring Boot interceptors verify the `X-Openpay-Signature` HMAC hash using secrets stored in **AWS Secrets Manager**.
3. **Processing:** Webhooks return an immediate HTTP `200 OK` acknowledgement and queue the payload for idempotent processing to update internal transaction statuses in **Amazon Aurora**.