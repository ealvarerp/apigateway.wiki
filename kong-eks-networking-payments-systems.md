<img width="1407" height="768" alt="kong networking diagram" src="https://github.com/user-attachments/assets/555b3f68-557e-4b7c-b9d1-b8835f1f18e5" />
# Networking Architecture Summary: EKS-Based Openpay Payment Processing

Below is the structured Markdown output summarizing the network topology, security mechanisms, and data pathways for the EKS-based Openpay payment processing architecture on AWS.

---

## 1. Network Boundary & Edge Security Layer
* **AWS Route 53 (Global DNS):** Serves as the primary ingress point for domain resolution, managing geo-routing policies and multi-region health checks.
* **AWS WAF (Web Application Firewall):** Positioned at the HTTP/S perimeter to filter OWASP Top 10 web vulnerabilities, bad bots, and rate spikes prior to hitting internal load balancers.
* **Application Load Balancer (ALB, Dual-Stack):** Receives external public traffic and Openpay webhook callbacks, terminates incoming TLS/SSL, and proxies requests to private Kubernetes worker node endpoints.

---

## 2. Ingress Control Layer (Kong API Gateway)
* **Kong Kubernetes Ingress Controller (KIC):** Deployed within its own dedicated namespace on the **AWS EKS** cluster.
* **High Availability Topology:** Operates in an Active/Standby cross-AZ Pod distribution to ensure fault tolerance and seamless failover.
* **Core Gateway Plugins:**
  * **OIDC Authentication:** Validates client requests and user session identities.
  * **Rate Limiting:** Protects internal microservices from denial-of-service spikes.
  * **Request Transformation:** Normalizes incoming API requests into the required Openpay payload format.
* **Security Isolation:** Inbound access restricted strictly to HTTPS port `443` originating directly from the ALB security group.

---

## 3. Application & Container Runtime Layer (EKS)
* **Namespace Isolation:** Dedicated Kubernetes namespace hosting internal microservices (`Identity Service` at `10.0.1.0/24`, `Order Service` at `10.0.4.0/24`).
* **Service Mesh (Istio / Optional):** Establishes Mutual TLS (mTLS) for zero-trust service-to-service communication within the cluster.
* **Spring Boot Lifecycle Integration:** Workload pods manage initialization via `@PostConstruct` and perform graceful connections drainage via `@PreDestroy` hooks during Kubernetes autoscaling actions.

---

## 4. Persistence & Isolated Data Layer
* **Private DB Subnets (`10.0.5.0/24`):** Strictly segregated multi-AZ subnets with no public Internet access.
* **Amazon Aurora (PostgreSQL Master/Replica):** Primary relational engine for transactional order data and audit trails.
* **Amazon DynamoDB (Global Tables):** Low-latency key-value store handling active user sessions and ephemeral payment states.

---

## 5. Third-Party Integration Flow (Openpay Payment Gateway)
* **Client-Side 3DS Redirection:** Web and mobile users interact with Openpay's 3D Secure verification URLs directly for card authentication.
* **Egress Traffic Pathway:** Outbound API calls from Spring Boot pods toward Openpay endpoints route through private subnets via **AWS NAT Gateways** using specific outbound CIDRs (`0.0.0.0/24` egress block).

---

## 6. Observability & Operational Support Stack
* **AWS CloudWatch & X-Ray:** Captures metric aggregations, cluster logs, and distributed trace segments across the API Gateway, microservices, and databases.
* **Prometheus & ELK/Fluentd:** Gathers container-level metrics and aggregates real-time stdout/stderr pod logging.