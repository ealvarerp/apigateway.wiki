<img width="1407" height="768" alt="kong_eks_governance_compliance_openpay" src="https://github.com/user-attachments/assets/2634266a-866d-4961-9fac-0804a80d31cb" />
# Compliance & GRC Architecture Summary: EKS-Based Openpay Payment Processing

Below is the structured Markdown summary outlining the Governance, Risk, and Compliance (GRC) controls, auditing points, and data protection mechanisms as depicted in the architectural model.

---

## 1. Edge & Network Governance Controls
* **Ingress Audit Points:** Security Group compliance checks and real-time AWS WAF rule match auditing capture perimeter traffic telemetry at the Application Load Balancer (ALB) and Route 53 layers.
* **Perimeter Traffic Logging:** Tracks external incoming webhooks, client application traffic, and Openpay 3D Secure (3DS) callback redirects to ensure compliance with boundary protection standards.

---

## 2. API Gateway & Ingress Governance (Kong KIC)
* **Identity & Policy Governance:** Enforces JWT/OIDC token validation and rate-limiting policy compliance at the gateway entry point.
* **Data Sanitization Audit:** Applies schema validation and automated data redaction checks to prevent unencrypted PCI/PII data leakage before forwarding requests downstream.

---

## 3. Workload Partitioning & PCI-DSS Scope (CDE)
* **Cardholder Data Environment (CDE) Isolation:** `Identity Service` and `Order Service` deployments are strictly partitioned within a dedicated PCI-DSS scope boundary.
* **Microservices GRC Audit Controls:** Enforces least-privilege access management, strict sensitive data handling policies, and container lifecycle governance (`@PreDestroy` hooks).
* **In-Transit Cryptography Enforcement:** Uses Istio Service Mesh to enforce mutual TLS (mTLS) for zero-trust pod-to-pod communications.

---

## 4. Data Protection, Key Management & Auditing
* **KMS Encryption:** **AWS Key Management Service (KMS)** manages cryptographic keys for encrypting relational payment records in **Amazon Aurora** and session stores in **Amazon DynamoDB**.
* **Database Access Auditing:** Integrated **AWS CloudTrail** logs continuously record database access, administrative API activity, and configuration annotations for audit trails.

---

## 5. Compliance Auditing & Monitoring Stack
* **Centralized Governance Tools:** **AWS Security Hub** tracks central security scorecards and PCI-DSS compliance posture, while **AWS Config** monitors configuration drift across IAM, network, and storage components.
* **Operational Telemetry:** **AWS CloudWatch**, **Kubernetes Dashboard**, and **Fluentd/ELK Stack** aggregate pod logs, metrics, and system audit trails.

---

## 6. GRC Reporting & Attestation Layer
* **Automated Governance Reporting:** Provides direct operational visibility via:
  * **Automated GRC Dashboard:** Real-time compliance scoring and drift status.
  * **Attestation Frameworks:** Formatted compliance inputs supporting **PCI-DSS Attestation of Compliance (AoC)**, **ISO 27001 Certification Reports**, and **SOC 2 Type II Audits**.
  * **KRI & Log Viewer Panels:** Key Risk Indicators (KRI) and internal audit log viewers for governance teams.