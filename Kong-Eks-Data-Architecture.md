# Data Architecture & Governance Summary: EKS-Based Openpay Payment Processing

<img width="1407" height="768" alt="kong_eks_data_payments_architecture" src="https://github.com/user-attachments/assets/f6db90b6-79d5-4cd4-8c4b-af3b847613ee" />

Below is the structured Markdown output summarizing the logical data planes, data ingress/egress validation, compliance operations, and telemetry layers as illustrated in the architecture model.

---

## 1. Data Ingress & Egress Governance (Kong KIC)
* **Request Schema Validation:** Enforces structural and type validation on incoming payloads prior to forwarding to downstream payment services.
* **Payload Transformation:** Normalizes API requests and converts them into Openpay-compatible execution formats.
* **Token & Identity Flow:** Validates tokenized session state and client identities via OpenID Connect (OIDC) at entry.

---

## 2. Microservice Processing & Bounded Contexts
* **Domain Data Isolation:** Workloads inside the Spring Boot namespace (e.g., `Identity Service`, `Order Service`) manage distinct domain contexts with strict pod security admissions and namespace quotas.
* **In-Transit Protection:** Service-to-service data transfers utilize mTLS via the optional Service Mesh to prevent intra-cluster payload inspection.
* **Lifecycle Hooks:** Pods leverage graceful shutdown routines (`@PreDestroy`) to drain active database connections and state updates securely.

---

## 3. Data Persistence Layer (Private Subnets)
* **Transactional Data (Amazon Aurora):** Multi-AZ PostgreSQL deployment managing relational order processing, transactional state, and compliance records.
* **Session & Ephemeral Storage (Amazon DynamoDB):** Global Tables managing low-latency active session state and temporary payment verification tokens.
* **Network Isolation:** Positioned within private database subnets (`10.0.5.0/24`), accessible strictly through internal database endpoints and VPC Endpoint Gateways.

---

## 4. Data Management & Compliance Operations
* **Access Control (AWS IAM & IRSA):** Applies IAM Roles for Service Accounts to restrict pod-level data access to specific AWS resources under least-privilege principles.
* **Threat & Traversal Detection (Amazon GuardDuty):** Monitors database access patterns for unexpected queries, malicious API activity, or unauthorized data traversal.
* **Resource History & Auditing (AWS Config):** Tracks compliance history, database encryption configurations, and policy enforcement across data stores.
* **Sensitive Data Discovery (Amazon Macie):** Continuously scans DynamoDB and persistence layers to identify and alert on exposed PII or cardholder data.
* **Secrets Governance (AWS Secrets Manager):** Automates rotation and secure injection of DB credentials and Openpay API keys.

---

## 5. Data Observability & Analytics Layer
* **AWS CloudWatch:** Collects real-time data pipeline metrics, database performance stats, and anomaly logs.
* **AWS X-Ray Dashboard:** Traces end-to-end distributed data paths and pinpoints latency bottlenecks across service calls.
* **ELK Stack:** Aggregates container pod logs and builds audit trails for transaction lineage.
* **Prometheus & Grafana:** Monitors database engine health, connection pool utilization, and query execution performance metrics.