# API Gateway Architecture & Request Lifecycle

This technical specification details how APIs are structurally implemented at the infrastructure edge using an **API Gateway**. It covers request routing, path transformation, and global cross-cutting policies.

---

## 🎨 1. Structural Block Diagram

The API Gateway acts as an intelligent perimeter shield. It abstracts the underlying backend complexity and provides clients with a unified, single domain interface.

```mermaid
graph TD
    %% Component Styles
    classDef client fill:#1E293B,stroke:#475569,stroke-width:1px,color:#F8FAFC;
    classDef edge fill:#0369A1,stroke:#0EA5E9,stroke-width:2px,color:#FFF;
    classDef process fill:#0F172A,stroke:#38BDF8,stroke-width:1px,color:#94A3B8;
    classDef backend fill:#111827,stroke:#374151,stroke-width:1px,color:#E5E7EB;

    %% Client Layer
    subgraph CLIENT_LAYER [Block 1: Consumer Layer]
        A[Mobile Application]
        B[Web Dashboard]
    end

    %% Perimeter Edge Gateway
    subgraph GATEWAY_EDGE [Block 2: Perimeter Edge Gateway]
        C{API Gateway<br/>Port: 8080}
    end

    %% Internal Processing Pipeline
    subgraph GATEWAY_PIPELINE [Block 3: Pipeline Interceptors]
        C --> D[1. Predicates Match<br/>Path & HTTP Method]
        D --> E[2. Pre-Filters<br/>Auth & Correlation ID]
        E --> F[3. Dynamic Routing Proxy<br/>Load Balancing]
    end

    %% Downstream Backends
    subgraph BACKEND_LAYER [Block 4: Downstream Microservices]
        F -->|Forward /v1/users| G[(User Service<br/>Port: 8081)]
        F -->|Rewrite & Forward| H[(Inventory Service<br/>Port: 8082)]
    end

    %% Assigning Style Classes
    class A,B client;
    class C edge;
    class D,E,F process;
    class G,H backend;
```

---

## 🔄 2. API Request-Response Lifecycle Flow

This sequence chart captures the exact path translation, security verification, telemetry injection, and fault isolation mechanisms that occur during a single API call execution.

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client App (Port: 8080)
    participant GW as API Gateway Engine
    participant Security as OAuth2 Security Gate
    participant Filter as Core Filter Pipeline
    participant Service as Target Backend Service

    Client->>GW: HTTP GET /api/v1/catalog/products
    Note over GW: 1. Predicates Verification<br/>Matches path pattern
    
    GW->>Security: Validate Authorization Header
    alt Token is missing or invalid
        Security-->>Client: 401 Unauthorized / 403 Forbidden
    else Token is Verified (Passes Gate)
        Security->>Filter: Proceed to Pipeline execution
    end

    Note over Filter: 2. Pre-Filter Operations<br/>- Generates Distributed Trace ID<br/>- Injects 'X-Correlation-ID'<br/>- Extracts Rate-Limit tokens
    
    Note over Filter: 3. Path Transformation<br/>Rewrites public /api/v1/catalog/*<br/>to internal routing /products/*
    
    Filter->>Service: Forwarded HTTP GET /products
    
    alt Target Service is Healthy
        Service-->>Filter: 200 OK (JSON Payload)
    else Target Service Crashes / Times out
        Note over Filter: Circuit Breaker Opens!
        Filter-->>GW: Divert to local Fallback Router
        GW-->>Client: 503 Service Temporarily Unavailable
    end

    Note over Filter: 4. Post-Filter Operations<br/>- Computes transaction latency metrics<br/>- Appends monitoring headers
    
    Filter-->>Client: HTTP GET 200 OK (With Data + Metadata Headers)
```

---

## 📋 3. Critical Gateway Architectural Policies

To ensure operational stability when exposing backend APIs through the gateway, three non-functional layers must be declared directly within the routing configurations:

* **Path Translation (`RewritePath`):** Decouples external API design from internal infrastructure structures. It maps clean, public facing client endpoints to internal server routing pathways seamlessly.
* **Perimeter Security Offloading:** Validates digital token signatures (JWT) and checks security scopes at the edge. Downstream microservices can assume incoming packets are authenticated, removing code duplication.
* **Resilience & Rate Limiting:** Utilizes Distributed Token Buckets (via Redis) to throttle heavy consumers and Circuit Breakers (via Resilience4j) to prevent a single downstream service crash from bringing down the entire platform ecosystem.
