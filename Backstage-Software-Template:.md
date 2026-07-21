# Backstage Software Template: Microservice Bootstrapping

This specification defines the interactive **Software Template** used by developers to scaffold new microservices in a single click, ensuring 100% compliance with corporate design and architectural governance rules from Day 1.

---

## 🎨 1. Scaffolding Automation Flow

The template engine takes user parameters, injects them into a pre-configured template skeleton, creates a new GitHub repository, and automatically registers the new microservice into the live Service Catalog.

```mermaid
graph TD
    %% Component Styles
    classDef input fill:#1E293B,stroke:#475569,stroke-width:1px,color:#F8FAFC;
    classDef engine fill:#0369A1,stroke:#0EA5E9,stroke-width:2px,color:#FFF;
    classDef output fill:#065F46,stroke:#10B981,stroke-width:1px,color:#FFF;

    %% Automation Nodes
    A[1. Developer Fills UI Form] -->|Parameters Payload| B{Backstage Scaffolder Engine}
    
    %% Engine Processing Steps
    B -->|Step 1| C[Fetch Skeleton Template<br/>spring-boot-skeleton-repo]
    B -->|Step 2| D[Replace placeholders<br/>\${{parameters.component_id}}]
    B -->|Step 3| E[Publish New Repository<br/>GitHub / GitLab API]
    B -->|Step 4| F[Auto-Register Entity<br/>Backstage Service Catalog]

    %% Target Outputs
    E --> G((Live Production Ready Repo))
    F --> H((Live Catalog Inventory))

    class A input;
    class B,C,D,E,F engine;
    class G,H output;
```

---

## ⚙️ 2. Template Definition Schema (`template.yaml`)

This YAML file drives the UI form generation inside your corporate developer portal and configures the automated pipeline actions. Place this file in your central governance repository.

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: spring-boot-governed-template
  title: Governed Spring Boot Microservice
  description: Scaffolds a production-ready Spring Boot 3.x microservice embedded with corporate API-First linting, JPA persistence, Docker Dev environment, and automated Security Scopes.
  tags:
    - java
    - spring-boot
    - jpa
    - api-first
    - governed

spec:
  owner: architecture-core-team
  type: service

  # ---- STEP 1: UI FORM INPUT FIELDS ----
  parameters:
    - title: Provide Basic Metadata
      required:
        - component_id
        - owner_team
      properties:
        component_id:
          title: Microservice Name
          type: string
          description: Unique identifier in kebab-case format (e.g., identity-service).
          pattern: '^[a-z0-9-]+\$'
        owner_team:
          title: Owner Engineering Team
          type: string
          description: Core group responsible for this code (e.g., checkout-backend-team).
          enum:
            - checkout-backend-team
            - identity-access-team
            - analytics-platform-team

    - title: Choose Database Configuration
      required:
        - database_name
      properties:
        database_name:
          title: Database Schema Name
          type: string
          default: app_database
          description: PostgreSQL database target schema identifier.

  # ---- STEP 2: AUTOMATED EXECUTION PIPELINE ----
  steps:
    # 1. Fetch the master compliant code boilerplate skeleton
    - id: fetch-base
      name: Fetching Compliant Spring Boot Skeleton
      action: fetch:template
      input:
        url: https://github.com
        values:
          componentId: \${{ parameters.component_id }}
          ownerTeam: \${{ parameters.owner_team }}
          databaseName: \${{ parameters.database_name }}

    # 2. Publish the resulting fully-rendered files as a brand new repository
    - id: publish
      name: Publishing New Repository to GitHub Organization
      action: publish:github
      input:
        allowedOwners: ['internal-org']
        description: This is \${{ parameters.component_id }} built via automated governance framework.
        repoUrl: '://github.com\${{ parameters.component_id }}&owner=internal-org'

    # 3. Inject the newly generated service into the live organization developer catalog
    - id: register
      name: Registering Component Into Service Catalog
      action: catalog:register
      input:
        repoContentsUrl: \${{ steps.publish.output.repoContentsUrl }}
        catalogInfoPath: '/catalog-info.yaml'

  # ---- STEP 3: FINAL DEVELOPER OUTPUT TARGET LINK ----
  output:
    links:
      - title: Open Microservice Code Repository
        url: \${{ steps.publish.output.remoteUrl }}
      - title: View Live Catalog Component Dashboard
        icon: catalog
        entityRef: \${{ steps.register.output.entityRef }}
```

---

## 📂 3. Dynamic Skeleton Parameterization (How it works inside)

The base master template skeleton (`spring-boot-governed-skeleton`) uses Handlebars token syntax (`${{ values.propertyName }}`) inside files to become completely dynamic.

### Example A: Dynamic Catalog File (`skeleton/catalog-info.yaml`)
When the template runs, it automatically overwrites the placeholders with the developer's form choices:
```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: \${{ values.componentId }}
  description: Automated microservice scaffolded with full corporate compliance rules.
spec:
  type: service
  lifecycle: experimental
  owner: \${{ values.ownerTeam }}
```

### Example B: Dynamic Docker Compose Environment (`skeleton/docker-compose.yml`)
The local database credentials align dynamically with the database schema parameter:
```yaml
version: '3.8'
services:
  postgres-db:
    image: postgres:16-alpine
    container_name: \${{ values.componentId }}-db
    environment:
      POSTGRES_DB: \${{ values.databaseName }}
      POSTGRES_USER: api_developer
      POSTGRES_PASSWORD: dev_secret_password_2026
    ports:
      - "5432:5432"
```
