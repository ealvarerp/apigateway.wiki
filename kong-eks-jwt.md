
<img width="1407" height="768" alt="kong_eks_jwt_security openpay" src="https://github.com/user-attachments/assets/ff0370b1-004e-4014-ad36-ff72c55c6848" />

# Spring Boot Security (JWT) & AWS Security Architecture Summary

Below is the structured Markdown summary outlining the end-to-end authentication, authorization, cryptographic management, and AWS security operations as illustrated in the architecture model.

---

## 1. Edge & Ingress Security Layer
* **Perimeter Traffic Management:** Public endpoints and Openpay 3DS callbacks are routed via **AWS Route 53** and **AWS WAF** to block OWASP Top 10 exploits, rate abuse, and malicious IP ranges before hitting the **Application Load Balancer (ALB)**.
* **Kong API Gateway (Ingress Security):**
  * Serves as the perimeter entry point for JWT lifecycle management (generation, extraction, and initial claims validation).
  * Executes OIDC/JWT authentication, rate limiting, and sensitive token transformation/redaction prior to internal proxying.

---

## 2. Spring Boot Security & JWT Application Layer
* **Spring Security Engine:** Workloads inside the EKS cluster leverage custom `OncePerRequestFilter` chains for JWT parsing, signature verification, and security exception handling.
* **Identity Service Deployment:** Handles user/client authentication, verifying incoming credentials against secure stores and invoking **AWS KMS** for asymmetric JWT token signing/verification.
* **Order Service Deployment:** Performs fine-grained RBAC and JWT-scoped authorization policies (`@PreAuthorize("hasAuthority('SCOPE_payment:write')")`) for incoming transactional requests.
* **Zero-Trust Intra-Cluster Communication:** Integrates optional **Istio Service Mesh** to enforce mutual TLS (mTLS) with embedded JWT context propagation across pod-to-pod communications.

---

## 3. AWS Data Security & Key Management Layer
* **AWS KMS (Key Management Service):** Centralized cryptographic key lifecycle management for JWT asymmetric key signing (RS256/ES256) and transparent column-level DB encryption.
* **AWS IAM Roles for Service Accounts (IRSA):** Grants pods fine-grained, least-privilege access to AWS services without hardcoding static credentials inside container images.
* **Data Inspection (Amazon Macie):** Continuously scans persistent stores (**Amazon DynamoDB** session caches and **Amazon Aurora**) for sensitive cardholder data (PAN) or PII leakage.

---

## 4. Security Operations (SecOps) & Compliance Monitoring
* **Real-time Threat Detection:** **AWS Security Hub** aggregates security findings, while **AWS Config** continually audits resource configurations and IAM/Security Group drift.
* **Audit Trails & Log Collection:** **AWS CloudTrail** captures API activity and database access annotations, while **Fluentd/ELK** and **AWS CloudWatch** ingest pod-level audit logs.

---

## 5. Security Governance & Reporting Layer
* **Automated Attestation Artifacts:** Produces automated compliance evidence supporting:
  * **PCI-DSS AOC** (Attestation of Compliance)
  * **ISO 27001** Certification Reports
  * **SOC 2 Type II** Audit Reports
* **Governance Dashboards:** Visualizes automated compliance status, vulnerability and patch management history, and periodic Security Configuration Reviews (SCR).