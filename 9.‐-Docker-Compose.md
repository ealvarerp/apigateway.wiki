# Local Development Environment (Docker Compose)

This configuration spins up a local **PostgreSQL** database instances along with a **pgAdmin** web interface to simplify local database management and structural debugging.

## Configuration File (`docker-compose.yml`)

Create a file named `docker-compose.yml` in the root directory of your Spring Boot project and paste the following content:

```yaml
version: '3.8'

services:
  # 1. PostgreSQL Database Service
  postgres-db:
    image: postgres:16-alpine
    container_name: user-management-db
    environment:
      POSTGRES_DB: user_management
      POSTGRES_USER: api_developer
      POSTGRES_PASSWORD: dev_secret_password_2026
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - api-network
    restart: always

  # 2. pgAdmin Web Administration GUI Service
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: user-management-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: admin_secret_pass
    ports:
      - "8080:80"
    depends_on:
      - postgres-db
    networks:
      - api-network
    restart: always

volumes:
  postgres_data:
    driver: local

networks:
  api-network:
    driver: bridge
```

---

## How to Run and Connect

### 🚀 Quick Start Commands

* **Start the environment (detached mode):**
  ```bash
  docker compose up -d
  ```
* **Check service status:**
  ```bash
  docker compose ps
  ```
* **Stop and remove containers (preserving data):**
  ```bash
  docker compose down
  ```
* **Stop and wipe data volume cleanly:**
  ```bash
  docker compose down -v
  ```

---

### 🔌 Updated Spring Boot Environment Parameters

Update your `src/main/resources/application.yml` file to seamlessly bind with this exact Docker container credentials:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/user_management
    username: api_developer
    password: dev_secret_password_2026
    driver-class-name: org.postgresql.Driver
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
```

---

### 🖥️ Accessing the Database Web Management Console (pgAdmin)

1. Open your browser and navigate to: `http://localhost:8080`
2. Log in using the default administrative profile credentials:
   * **Email:** `admin@example.com`
   * **Password:** `admin_secret_pass`
3. Register your local PostgreSQL instance inside the panel:
   * **Host name/address:** `postgres-db` (use the Docker service name if inside the network) or `localhost` (if connecting from outside).
   * **Port:** `5432`
   * **Username:** `api_developer`
   * **Password:** `dev_secret_password_2026`
