```mermaid
graph TD
    %% Node Styling Definitions
    classDef mainNode fill:#0284C7,stroke:#0369A1,stroke-width:2px,color:#FFF;
    classDef gateNode fill:#0D9488,stroke:#0F766E,stroke-width:2px,color:#FFF;
    classDef trackNode fill:#1E293B,stroke:#475569,stroke-width:1px,color:#F8FAFC;
    classDef failNode fill:#DC2626,stroke:#991B1B,stroke-width:1px,color:#FFF;

    %% Workflow Steps
    A((1. Requirements Discovery)) --> B[2. Write OpenAPI Contract<br/>openapi.yaml / json]
    B --> C{3. Automated Linting Gate<br/>Spectral CLI / Checkstyle}

    %% Governance Failure Path
    C -- Fails Quality Rules --> D[4A. Reject PR / Refactor Spec] --> B
    
    %% Governance Success Path (The Contract is Approved)
    C -- Passes Architecture Rules --> E(((5. APPROVED API CONTRACT<br/>Single Source of Truth)))

    %% Parallel Tracks Split
    E --> F[6A. Boot Mock Server<br/>Prism Engine]
    E --> G[6B. Run Code Generation<br/>OpenAPI Generator CLI]

    %% Parallel Development
    F --> H[7A. Frontend UI Integration<br/>& QA E2E Test Scenarios]
    G --> I[7B. Scaffold Server Code<br/>Spring Boot Routers & DTOs]
    I --> J[8. Implement Domain Logic<br/>Services & Database Entity]

    %% Alignment Gate (Contract Testing)
    H --> K{9. Contract Compliance Test<br/>Schemathesis / Pact}
    J --> K

    %% Compliance Failure Path
    K -- Payload Mismatch --> L[10A. Fix Dev Code Implementation] --> K

    %% Production Release
    K -- Code Matches Contract --> M((11. Production Deploy<br/>API Gateway & Dev Portal))

    %% Injecting Styles to Specific Nodes
    class E,M mainNode;
    class C,K gateNode;
    class B,F,G,H,I,J trackNode;
    class D,L failNode;
```
<img width="478" height="543" alt="Contract First" src="https://github.com/user-attachments/assets/f2503e52-3c96-4a6e-a01d-c40e86b3bdb3" />

