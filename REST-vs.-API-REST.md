# Comparative Study: REST vs. API REST

This specification clarifies the technical and conceptual differences between the representational state transfer (REST) architectural style and an actual RESTful API implementation.

---

## 🎨 1. Structural Layering Diagram

This block diagram illustrates how REST provides the absolute architectural constraints, while an API REST is the technical envelope that maps those constraints into real HTTP network code.

```mermaid
graph TD
    %% Styles
    classDef theory fill:#1E293B,stroke:#475569,stroke-width:1px,color:#F8FAFC;
    classDef concrete fill:#0369A1,stroke:#0EA5E9,stroke-width:2px,color:#FFF;
    classDef rule fill:#0F766E,stroke:#0D9488,stroke-width:1px,color:#FFF;

    subgraph ARCHITECTURAL_STYLE [REST: The Theoretical Model]
        A[Client-Server Separation]
        B[Statelessness]
        C[Cacheability]
        D[Uniform Interface]
    end

    subgraph REAL_IMPLEMENTATION [API REST: The Code Execution]
        E{HTTP Endpoints / Protocol}
        F[GET /users/42]
        G[JSON / XML Payloads]
        H[HTTP Status: 200 OK, 404]
    end

    %% Mapping
    A -->|Enforced By| E
    B -->|Implemented Via| F
    D -->|Exposed As| G
    D -->|Exposed As| H

    class A,B,C,D theory;
    class E concrete;
    class F,G,H rule;
```

---

## 📊 2. Core Differences Matrix

| Feature / Criteria | REST (Representational State Transfer) | API REST (RESTful API) |
| :--- | :--- | :--- |
| **What is it?** | A set of architectural constraints and design principles. | A practical interface created by a developer using code. |
| **Nature** | **Abstract & Theoretical**: It is a concept/philosophy. | **Concrete & Executable**: It is software running on a server. |
| **Protocol Dependency** | **Protocol Agnostic**: Theoretically, it could use any transfer protocol (though it aligns perfectly with HTTP). | **HTTP Dependent**: Inherits and strictly uses standard HTTP verbs, headers, and status codes. |
| **Components** | Constraints: Statelessness, Client-Server, Layered System, Uniform Interface, Cache. | URLs (`/api/v1/users`), JSON/XML body payloads, HTTP Status Codes (`201 Created`). |
| ** Analogy** | The blueprint or rules for building a house. | The actual physical house you can live in. |

---

## 🛠️ 3. Deep Dive into the REST Constraints

To understand why they are different, look at how the abstract rules of **REST** turn into the software mechanics of an **API REST**:

### 1. Statelessness (Sin Estado)
* **REST Principle:** The server must not store any session context about the client. Every request from any client must contain all the information necessary to understand and complete the request.
* **API REST Implementation:** When you make an API call, you must pass your authentication token (e.g., `Authorization: Bearer <token>`) in **every single request**. The server verifies it instantly without remembering your previous login screen action.

### 2. Uniform Interface (Interfaz Uniforme)
* **REST Principle:** Resources must be uniquely identified, and manipulation must happen through representations of those resources. It mandates predictable interaction.
* **API REST Implementation:** Developers map this by naming nouns in the plural for paths and mapping operations directly to **HTTP Verbs**:
  * `GET /users` ➡️ Lists resources.
  * `POST /users` ➡️ Creates a resource.
  * `DELETE /users/42` ➡️ Destroys a target resource.

### 3. Cacheability (Capacidad de Cacheo)
* **REST Principle:** Responses must explicitly declare themselves as cacheable or not to improve network efficiency.
* **API REST Implementation:** The API controller appends network infrastructure metadata inside headers like `Cache-Control: max-age=3600`, telling browsers or CDN nodes they can serve a copy of the JSON payload without hitting the backend database again.
