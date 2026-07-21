# REST API Resource Design & Naming Convention Methodology

This framework establishes the mandatory design rules, path structures, query conventions, and noun-based naming standards required to build uniform, intuitive, and highly maintainable Web APIs across the enterprise.

---

## 🎨 1. Resource Topographic Mapping

REST resources represent business entities. The URL path dictates hierarchy, while the standard HTTP Verbs manage state execution, completely avoiding actions or verbs inside the URL string.

```mermaid
graph LR
    %% Styles
    classDef pathStyle fill:#1E293B,stroke:#38BDF8,stroke-width:1px,color:#F8FAFC;
    classDef verbStyle fill:#0369A1,stroke:#0EA5E9,stroke-width:2px,color:#FFF;
    classDef paramStyle fill:#065F46,stroke:#10B981,stroke-width:1px,color:#FFF;

    %% Elements
    A[Public Root] -->|Domain Base| B[/api/v1/users]
    B -->|Path Parameter / ID| C[/:id]
    C -->|Sub-resource / Hierarchy| D[/orders]
    
    %% HTTP Bindings
    Verb1[GET] -->|Fetches List| B
    Verb2[POST] -->|Creates Entity| B
    Verb3[GET] -->|Fetches Detail| C
    Verb4[DELETE] -->|Destructive Action| C
    Verb5[POST] -->|Creates Sub-resource| D

    class B,D pathStyle;
    class Verb1,Verb2,Verb3,Verb4,Verb5 verbStyle;
    class C paramStyle;
```

---

## 🏛️ 2. Core Naming Conventions (The Golden Rules)

### 1. Resources are Nouns (Always Plural)
URLs must target structural components or resources, never actions. Do not use verbs in the URL path.
* <span style="color:#10B981">**✔ Correct:**</span> `GET /api/v1/users`
* <span style="color:#DC2626">**❌ Incorrect:**</span> `GET /api/v1/getAllUsers`
* <span style="color:#DC2626">**❌ Incorrect:**</span> `POST /api/v1/createUser`

### 2. Case and Character Constraints
* **Kebab-Case Only:** Multi-word resources inside paths must be separated exclusively by hyphens. Do not use camelCase or snake_case in URLs.
  * <span style="color:#10B981">**✔ Correct:**</span> `/api/v1/credit-cards`
  * <span style="color:#DC2626">**❌ Incorrect:**</span> `/api/v1/creditCards` o `/api/v1/credit_cards`
* **Lowercase Only:** All path characters must be completely lowercase.
* **No Trailing Slashes:** Never leave an empty trailing slash at the end of an API pathway.
  * <span style="color:#10B981">**✔ Correct:**</span> `/api/v1/orders`
  * <span style="color:#DC2626">**❌ Incorrect:**</span> `/api/v1/orders/`

### 3. File Extensions are Forbidden
Do not include file extensions like `.json`, `.xml`, or `.html` inside paths. Rely on the HTTP `Accept` and `Content-Type` headers to negotiate payloads.

---

## 🗺️ 3. Resource Hierarchy and Relationship Mapping

Represent relationships and containment through logical path chaining. Limit the depth of nested pathways to a maximum of **2 levels** to prevent overly long URLs.

| Target Intent | URL Resource Path Pattern | Applied Example |
| :--- | :--- | :--- |
| **Root Resource List** | `GET /<resource>` | `GET /api/v1/users` |
| **Specific Resource Detail** | `GET /<resource>/{id}` | `GET /api/v1/users/42` |
| **Nested Sub-resource List** | `GET /<resource>/{id}/<sub-resource>` | `GET /api/v1/users/42/orders` |
| **Targeted Nested Detail** | `GET /<resource>/{id}/<sub-resource>/{sub_id}` | `GET /api/v1/users/42/orders/101` |

---

## ⚙️ 4. Query Parameter Standard Matrix

While URL paths represent hard entity lookups, query parameters (`?`) are reserved strictly for **Filtering**, **Searching**, **Sorting**, and **Pagination**. Use **camelCase** for query string parameter keys.

### 1. Pagination Filtering
Mandate explicit page metrics across all collection endpoints:
* `page`: The 1-based index target block (e.g., `?page=2`).
* `limit`: The max capacity payload volume per network trip (e.g., `?limit=50`).

### 2. Search Actions
Use a generic `search` property to invoke partial index database lookups:
* `?search=Jane` (Searches against mapped index properties like name or email).

### 3. Sorting Execution
Pass a standardized `sortBy` key along with an execution directional `order` marker:
* `?sortBy=createdAt&order=desc` (Predictable sort criteria evaluation).

---

## 🔄 5. Handling Non-Resource Operations (Controllers / Actions)

Sometimes an operation does not cleanly map to a standard CRUD database entity (e.g., a massive batch calculation, a workflow execution, or a security login transaction). In these exceptional scenarios, follow the **Controller Pattern**:

* Append a trailing verb to the end of your resource archetype using a clean, functional name:
  * **Triggering a payment process:** `POST /api/v1/orders/42/checkout`
  * **Executing a heavy analytical calculation:** `POST /api/v1/reports/compile`
  * **Activating a target system profile:** `POST /api/v1/users/42/activate`

---

## 📊 6. Automated Linting Rules Configuration (`.spectral.yaml`)

To enforce this methodology automatically during the **CI/CD Governance Phase** of your API-First pipeline, add the following target checking expressions into your corporate `.spectral.yaml` file:

```yaml
extends: ["spectral:oas3"]
rules:
  # Enforce plural noun paths via a regex that checks lowercase-kebab-case pattern
  paths-kebab-case-and-lowercase:
    description: All API endpoints paths must be entirely lowercase and use kebab-case formatting.
    given: \$.paths[*]~
    then:
      function: pattern
      functionOptions:
        match: "^/([a-z0-9-]+|\\{[a-zA-Z0-9_]+\\})(/[a-z0-9-]+|/\\{[a-zA-Z0-9_]+\\})*\$"
        message: "Path {{property}} must be lowercase-kebab-case and cannot end with a trailing slash."

  # Block raw verb stems from entering URL endpoints
  no-crud-verbs-in-paths:
    description: Paths must represent structural resources; do not inject CRUD verbs like get, delete, update or create.
    given: \$.paths[*]~
    then:
      function: pattern
      functionOptions:
        notMatch: "(get|create|delete|update|insert|remove|fetch|add)(?=[/-]|\$)"
        message: "Avoid using actions or CRUD verbs in path names. Rely on HTTP methods instead."
```
