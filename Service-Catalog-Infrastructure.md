# Service Catalog Infrastructure (Backstage Model)

This specification defines the schema configuration and architecture required to register, track, and govern microservices under a centralized **Software Component Catalog** using **Backstage**.

---

## 🎨 1. Software Ecosystem Topology

The service catalog organizes infrastructure by grouping entities into high-level Domains, logical Systems, independent Components (Microservices), and raw API Contracts.

```mermaid
graph TD
    %% Component Styles
    classDef domain fill:#0F172A,stroke:#1E293B,stroke-width:2px,color:#94A3B8;
    classDef system fill:#1E293B,stroke:#38BDF8,stroke-width:1px,color:#F8FAFC;
    classDef component fill:#0369A1,stroke:#0EA5E9,stroke-width:1px,color:#FFF;
    classDef api fill:#065F46,stroke:#10B981,stroke-width:1px,color:#FFF;

    Domain1[Domain: E-Commerce Platform]
    
    System1[System: Core Checkout Engine]
    System2[System: Customer Analytics]
    
    Component1[Component: Order-Service]
    Component2[Component: Payment-Service]
    
    API1[API Spec: user-management-api]

    %% Hierarchy Relations
    Domain1 --> System1
    Domain1 --> System2
    
    System1 --> Component1
    System1 --> Component2
    
    Component1 -->|Provides API| API1
    Component2 -->|Consumes API| API1

    class Domain1 domain;
    class System1,System2 system;
    class Component1,Component2 component;
    class API1 api;
```

---

## 📄 2. Core Service Registration Schema (`catalog-info.yaml`)

Every microservice repository **must** include a `catalog-info.yaml` file in its root directory. Backstage automatically parses this metadata file to build the live internal corporate developer portal.

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: order-service
  description: Core microservice responsible for checking out shopping carts, managing lifecycle states, and publishing order events.
  annotations:
    # Integrations with DevOps and monitoring platforms
    ://github.com: internal-org/order-service-repo
    backstage.io/techdocs-ref: dir:.
    prometheus.io/scrape: "true"
    prometheus.io/path: "/actuator/prometheus"
  tags:
    - java
    - spring-boot
    - microservice
    - transaction-critical
spec:
  type: service
  lifecycle: production                  # experimental | development | production | deprecated
  owner: checkout-backend-team           # References the exact engineering group responsible
  system: core-checkout-engine           # Links multiple services inside a single architectural system
  subcomponentOf: ecommerce-platform
  providesApis:
    - order-management-api
  consumesApis:
    - user-management-api
    - payment-gateway-api
```

---

## 🛠️ 3. API Contract Linkage Metadata (`api-info.yaml`)

To tie the **API-First** methodology with your service catalog, you must register the specific OpenAPI contract schema alongside your service component:

```yaml
apiVersion: backstage.io/v1alpha1
kind: API
metadata:
  name: order-management-api
  description: The production contract specification for the Order REST API.
spec:
  type: openapi
  lifecycle: production
  owner: checkout-backend-team
  definition:
    \$text: https://github.com
```

---

## 📊 4. Service Catalog Quality Gates (Governance Matrix)

A microservice cannot be deployed to production if its registry profile fails any of the following audit metrics:

| Metadata Field | Compliance Requirement | Operational Value |
| :--- | :--- | :--- |
| **`owner`** | Must map to an active Slack channel/team alias. | Prevents "orphan" microservices with no maintainer during on-call incidents. |
| **`lifecycle`** | Must update to `deprecated` if sunset flows begin. | Allows platform engineers to safely track legacy hardware resource consumption. |
| **`providesApis`** | Mandatory for any service listening on an HTTP port. | Automatically builds the live dependency mesh map of your enterprise network. |
| **`techdocs-ref`** | Must point to valid local markdown technical files. | Ensures documentation sits directly alongside the source code. |
