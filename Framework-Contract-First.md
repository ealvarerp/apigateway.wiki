 ###
 ┌────────────────────────┐
 │   1. API Design &      │◄─── Single Source of Truth (YAML/JSON)
 │   OpenAPI Spec (OAS)   │
 └───────────┬────────────┘
             │
             ▼
 ┌────────────────────────┐
 │   2. Stakeholder       │─── Product, Frontend, Backend & QA Align
 │   Review & Linting     │
 └───────────┬────────────┘
             │
             ├──────────────────────────────┐
             ▼                              ▼
 ┌────────────────────────┐    ┌────────────────────────┐
 │ 3. Automated Code Gen  │    │ 4. Instant Mocking     │
 │  (Server Boilerplate)  │    │ (Parallel UI/QA Dev)   │
 └───────────┬────────────┘    └────────────┬───────────┘
             │                              │
             ▼                              ▼
 ┌────────────────────────┐    ┌────────────────────────┐
 │ 5. Core Backend Dev    │    │ 6. Frontend & E2E Test │
 │ (Business Logic Only)  │    │      Execution         │
 └───────────┬────────────┘    └────────────┬───────────┘
             │                              │
             └──────────────┬───────────────┘
                            ▼
               ┌────────────────────────┐
               │  7. Contract Testing   │─── Validates implementation
               │      & Deployment      │    against the design
               └────────────────────────┘