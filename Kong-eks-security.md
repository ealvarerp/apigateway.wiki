<img width="1407" height="768" alt="kong eks security openpay" src="https://github.com/user-attachments/assets/4ce48cd7-d227-4c28-9430-0adc03e368a0" />
# Security Architecture Summary: EKS-Based Openpay Payment Processing

Below is the structured Markdown output summarizing the defense-in-depth security controls, compliance integrations, and cryptographic enforcement mechanisms for the AWS EKS and Openpay payment architecture.

---

## 1. Perimeter & Edge Security Controls
* **DNS-Level Filtering (Route 53):** Provides global DNS routing paired with DNS Firewall rules, active health checks, and regional geo-blocking policies.
* **WAF Layer 7 Protection:** Employs AWS WAF with OWASP Top 10 managed rule groups, real-time rate limiting, and bot control mechanisms at the ALB entry point.
* **Transport Layer Security:** Enforces strict TLS 1.3 encryption for all external inbound connections with dual-stack public ingress.

---

## 2. Ingress & Identity Governance Layer
* **API Ingress Isolation (Kong KIC):** Confines API Gateway proxy instances inside a dedicated Kubernetes namespace with active/standby high availability.
* **Zero-Trust Identity Authentication:** Offloads user and client authentication via OpenID Connect (OIDC) at the gateway boundary.
* **Security Group Isolation:** Strict firewall rules restrict inbound traffic to TCP port `443` specifically sourced from the Application Load Balancer Security Group.

---

## 3. Kubernetes Runtime & Microservices Security
* **Pod Security Standards:** Imforces `Restricted` Pod Security Admission policies along with namespace resource quotas to prevent privilege escalation.
* **In-Cluster Transit Security:** Utilizes an optional Istio Service Mesh to enforce mutual TLS (mTLS) for all service-to-service pod communications within the cluster.
* **Least-Privilege Networking:** Microservices are logically partitioned into specific CIDR blocks (`Identity Service` at `10.0.1.0/24`, `Order Service` at `10.0.4.0/24`).

---

## 4. Data Protection & Egress Security
* **Isolated Persistence Layer (`10.0.5.0/24`):** Relational (Aurora PostgreSQL) and non-relational (DynamoDB) databases reside in private, multi-AZ subnets blocked from direct internet access.
* **Secure Payment Gateway Egress:** Outbound API calls to Openpay route strictly via AWS NAT Gateways using designated egress CIDR blocks (`0.0.0.0/24`) and secure VPC Gateway Endpoints for AWS services.
* **PCI-DSS Compliance Alignment:** Limits local processing scope by leveraging client-side tokenization and 3D Secure (3DS) web redirects.

---

## 5. Security Operations, Governance & Compliance
* **AWS IAM & RBAC:** Fine-grained access control separating Kubernetes RBAC and AWS IAM Roles for Service Accounts (IRSA).
* **Threat Detection & Monitoring:** Continuous runtime security analysis via **Amazon GuardDuty** and configuration history audits through **AWS Config**.
* **Data Privacy Guardrails:** **Amazon Macie** automatically scans DynamoDB and persistence stores for exposed sensitive PII or payment data.
* **Secrets Management:** Centralized lifecycle management for API keys, certificates, and database credentials using **AWS Secrets Manager**.