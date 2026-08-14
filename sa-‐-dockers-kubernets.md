## Table of Contents

- [1. Purpose](#1-purpose)
- [2. Scope](#2-scope)
- [3. Architecture Principles](#3-architecture-principles)
  - [3.1 Containers are immutable](#31-containers-are-immutable)
  - [3.2 One process per container](#32-one-process-per-container)
  - [3.3 Design for failure](#33-design-for-failure)
  - [3.4 Optimize for operability](#34-optimize-for-operability)

- [4. Docker Best Practices for Java](#4-docker-best-practices-for-java)
  - [4.1 Use trusted minimal base images](#41-use-trusted-minimal-base-images)
  - [4.2 Use multi-stage builds](#42-use-multi-stage-builds)
  - [4.3 Optimize image layer caching](#43-optimize-image-layer-caching)
  - [4.4 Avoid using latest tags](#44-avoid-using-latest-tags)
  - [4.5 Run as a non-root user](#45-run-as-a-non-root-user)
  - [4.6 Reduce image attack surface](#46-reduce-image-attack-surface)
  - [4.7 Use a .dockerignore file](#47-use-a-dockerignore-file)
  - [4.8 Add image metadata labels](#48-add-image-metadata-labels)
  - [4.9 Scan images and generate SBOMs](#49-scan-images-and-generate-sboms)

- [5. Java Runtime Best Practices](#5-java-runtime-best-practices)
  - [5.1 Use a container-aware JVM](#51-use-a-container-aware-jvm)
  - [5.2 Configure memory using percentages](#52-configure-memory-using-percentages)
  - [5.3 Configure CPU carefully](#53-configure-cpu-carefully)
  - [5.4 Enable graceful shutdown](#54-enable-graceful-shutdown)
  - [5.5 Use structured logging](#55-use-structured-logging)
  - [5.6 Expose health and metrics endpoints](#56-expose-health-and-metrics-endpoints)
  - [5.7 Use observability standards](#57-use-observability-standards)
  - [5.8 Consider CDS or GraalVM Native Image when appropriate](#58-consider-cds-or-graalvm-native-image-when-appropriate)

- [6. Dockerfile Example](#6-dockerfile-example)

- [7. Kubernetes Best Practices](#7-kubernetes-best-practices)
  - [7.1 Use Deployment for stateless Java services](#71-use-deployment-for-stateless-java-services)
  - [7.2 Use meaningful labels](#72-use-meaningful-labels)
  - [7.3 Define resource requests and limits](#73-define-resource-requests-and-limits)
  - [7.4 Configure probes correctly](#74-configure-probes-correctly)
  - [7.5 Configure graceful shutdown](#75-configure-graceful-shutdown)
  - [7.6 Externalize configuration](#76-externalize-configuration)
  - [7.7 Protect secrets](#77-protect-secrets)
  - [7.8 Apply security context](#78-apply-security-context)
  - [7.9 Use least-privilege ServiceAccounts](#79-use-least-privilege-serviceaccounts)
  - [7.10 Use NetworkPolicies](#710-use-networkpolicies)
  - [7.11 Use rolling updates and Pod Disruption Budgets](#711-use-rolling-updates-and-pod-disruption-budgets)
  - [7.12 Use autoscaling carefully](#712-use-autoscaling-carefully)
  - [7.13 Use topology spread and high availability](#713-use-topology-spread-and-high-availability)
  - [7.14 Make workloads observable](#714-make-workloads-observable)
  - [7.15 Plan for debugging and operations](#715-plan-for-debugging-and-operations)

- [8. Kubernetes Manifest Examples](#8-kubernetes-manifest-examples)
  - [8.1 Deployment](#81-deployment)
  - [8.2 Service](#82-service)
  - [8.3 HorizontalPodAutoscaler](#83-horizontalpodautoscaler)
  - [8.4 PodDisruptionBudget](#84-poddisruptionbudget)
  - [8.5 NetworkPolicy](#85-networkpolicy)

- [9. CI/CD Quality Gates](#9-cicd-quality-gates)
  - [9.1 Build Gates](#91-build-gates)
  - [9.2 Image Gates](#92-image-gates)
  - [9.3 Deployment Gates](#93-deployment-gates)
  - [9.4 Release Gates](#94-release-gates)

- [10. Production Readiness Checklist](#10-production-readiness-checklist)
  - [10.1 Application](#101-application)
  - [10.2 JVM](#102-jvm)
  - [10.3 Container](#103-container)
  - [10.4 Kubernetes](#104-kubernetes)
  - [10.5 Observability](#105-observability)

- [11. Anti-Patterns](#11-anti-patterns)

- [12. Architect Decision Guidance](#12-architect-decision-guidance)

- [13. Recommended Ownership Model](#13-recommended-ownership-model)

- [14. Change Log](#14-change-log)

---

## Quick Reference Index

| Topic | Reference |
|---|---|
| Immutable containers | [3.1 Containers are immutable](#31-containers-are-immutable) |
| One process per container | [3.2 One process per container](#32-one-process-per-container) |
| Failure-aware design | [3.3 Design for failure](#33-design-for-failure) |
| Operability expectations | [3.4 Optimize for operability](#34-optimize-for-operability) |
| Java base images | [4.1 Use trusted minimal base images](#41-use-trusted-minimal-base-images) |
| Multi-stage builds | [4.2 Use multi-stage builds](#42-use-multi-stage-builds) |
| Docker layer caching | [4.3 Optimize image layer caching](#43-optimize-image-layer-caching) |
| Image tagging strategy | [4.4 Avoid using latest tags](#44-avoid-using-latest-tags) |
| Non-root container user | [4.5 Run as a non-root user](#45-run-as-a-non-root-user) |
| Image security hardening | [4.6 Reduce image attack surface](#46-reduce-image-attack-surface) |
| Docker ignore rules | [4.7 Use a .dockerignore file](#47-use-a-dockerignore-file) |
| OCI image labels | [4.8 Add image metadata labels](#48-add-image-metadata-labels) |
| Image scanning and SBOM | [4.9 Scan images and generate SBOMs](#49-scan-images-and-generate-sboms) |
| Container-aware JVM | [5.1 Use a container-aware JVM](#51-use-a-container-aware-jvm) |
| JVM memory sizing | [5.2 Configure memory using percentages](#52-configure-memory-using-percentages) |
| CPU limits and throttling | [5.3 Configure CPU carefully](#53-configure-cpu-carefully) |
| Graceful shutdown for Java | [5.4 Enable graceful shutdown](#54-enable-graceful-shutdown) |
| Structured logging | [5.5 Use structured logging](#55-use-structured-logging) |
| Health endpoints | [5.6 Expose health and metrics endpoints](#56-expose-health-and-metrics-endpoints) |
| Metrics and tracing | [5.7 Use observability standards](#57-use-observability-standards) |
| CDS and native image | [5.8 Consider CDS or GraalVM Native Image when appropriate](#58-consider-cds-or-graalvm-native-image-when-appropriate) |
| Dockerfile template | [6. Dockerfile Example](#6-dockerfile-example) |
| Kubernetes workload choice | [7.1 Use Deployment for stateless Java services](#71-use-deployment-for-stateless-java-services) |
| Kubernetes labels | [7.2 Use meaningful labels](#72-use-meaningful-labels) |
| Resource requests and limits | [7.3 Define resource requests and limits](#73-define-resource-requests-and-limits) |
| Liveness, readiness, startup probes | [7.4 Configure probes correctly](#74-configure-probes-correctly) |
| Kubernetes graceful shutdown | [7.5 Configure graceful shutdown](#75-configure-graceful-shutdown) |
| Externalized configuration | [7.6 Externalize configuration](#76-externalize-configuration) |
| Secret protection | [7.7 Protect secrets](#77-protect-secrets) |
| Security context | [7.8 Apply security context](#78-apply-security-context) |
| ServiceAccount least privilege | [7.9 Use least-privilege ServiceAccounts](#79-use-least-privilege-serviceaccounts) |
| Network segmentation | [7.10 Use NetworkPolicies](#710-use-networkpolicies) |
| Rolling updates and PDBs | [7.11 Use rolling updates and Pod Disruption Budgets](#711-use-rolling-updates-and-pod-disruption-budgets) |
| Autoscaling guidance | [7.12 Use autoscaling carefully](#712-use-autoscaling-carefully) |
| High availability placement | [7.13 Use topology spread and high availability](#713-use-topology-spread-and-high-availability) |
| Kubernetes observability | [7.14 Make workloads observable](#714-make-workloads-observable) |
| Production debugging | [7.15 Plan for debugging and operations](#715-plan-for-debugging-and-operations) |
| Deployment manifest | [8.1 Deployment](#81-deployment) |
| Service manifest | [8.2 Service](#82-service) |
| HPA manifest | [8.3 HorizontalPodAutoscaler](#83-horizontalpodautoscaler) |
| PDB manifest | [8.4 PodDisruptionBudget](#84-poddisruptionbudget) |
| NetworkPolicy manifest | [8.5 NetworkPolicy](#85-networkpolicy) |
| Build quality gates | [9.1 Build Gates](#91-build-gates) |
| Image quality gates | [9.2 Image Gates](#92-image-gates) |
| Deployment quality gates | [9.3 Deployment Gates](#93-deployment-gates) |
| Release quality gates | [9.4 Release Gates](#94-release-gates) |
| Application readiness | [10.1 Application](#101-application) |
| JVM readiness | [10.2 JVM](#102-jvm) |
| Container readiness | [10.3 Container](#103-container) |
| Kubernetes readiness | [10.4 Kubernetes](#104-kubernetes) |
| Observability readiness | [10.5 Observability](#105-observability) |
| Common mistakes | [11. Anti-Patterns](#11-anti-patterns) |
| Architecture decisions | [12. Architect Decision Guidance](#12-architect-decision-guidance) |
| Ownership model | [13. Recommended Ownership Model](#13-recommended-ownership-model) |
| Document history | [14. Change Log](#14-change-log) |

---

## Reference Notes

- Anchor links are designed for GitHub-compatible Markdown rendering.
- Section numbers match the main document structure.
- Use the Table of Contents for hierarchical navigation.
- Use the Quick Reference Index for topic-based navigation.
---
id: java-docker-kubernetes-best-practices
title: Java Docker and Kubernetes Best Practices
owner: Software Architect
status: Draft
created: 2026-08-15
updated: 2026-08-15
version: 1.0
audience:
  - Software Architects
  - Java Developers
  - DevOps Engineers
  - Platform Engineers
  - SREs
tags:
  - java
  - docker
  - kubernetes
  - cloud-native
  - best-practices
---

# Java Docker and Kubernetes Best Practices

## 1. Purpose

This document defines architectural best practices for packaging, running, and operating Java applications with Docker and Kubernetes.

It provides guidance for:

- Building secure and efficient Java container images
- Configuring the JVM for containerized environments
- Deploying Java workloads to Kubernetes
- Managing configuration, secrets, observability, and security
- Defining production-readiness expectations

---

## 2. Scope

This guide applies to:

- Java services
- Spring Boot applications
- REST APIs and event-driven services
- Batch jobs running as containers
- Background workers
- Kubernetes deployments for Java workloads
- Docker images used in CI/CD and production

---

## 3. Architecture Principles

### 3.1 Containers are immutable

Do not modify application files inside running containers.

Prefer:

- Immutable image artifacts
- Externalized configuration
- Environment-specific configuration injected at runtime
- New image builds for code changes

### 3.2 One process per container

Run a single main Java process per container.

Avoid running:

- Multiple Java applications in one container
- Sidecar-like tools inside the application container unless necessary
- SSH daemons
- Log shippers inside the application container when platform options exist

### 3.3 Design for failure

Assume that pods, containers, nodes, and dependencies can fail.

Java services should support:

- Graceful shutdown
- Health checks
- Retries
- Timeouts
- Circuit breakers
- Idempotent processing
- Observable failure modes

### 3.4 Optimize for operability

A Java service is not production-ready unless it can be:

- Deployed safely
- Rolled back safely
- Monitored
- Debugged
- Scaled
- Restarted without data corruption
- Operated by the team that owns it

---

## 4. Docker Best Practices for Java

### 4.1 Use trusted minimal base images

Use official or vendor-supported base images.

Recommended examples:

- `eclipse-temurin`
- Distroless Java runtime images
- Amazon Corretto
- Azul Platform Base
- Red Hat Universal Base Image with OpenJDK

Prefer JRE images over JDK images for production runtime images unless debugging tools are explicitly required.

### 4.2 Use multi-stage builds

Use multi-stage builds to separate:

- Build tools
- Test execution
- Artifact generation
- Runtime image creation

Benefits:

- Smaller production images
- No source code in runtime image
- No build tools in production image
- Cleaner separation between build and runtime

### 4.3 Optimize image layer caching

Place frequently changing files later in the Dockerfile.

Recommended order:

1. Copy dependency manifest, such as `pom.xml` or `build.gradle`
2. Download dependencies
3. Copy source code
4. Build artifact
5. Copy artifact into runtime image

This improves build speed and CI cache reuse.

### 4.4 Avoid using `latest` tags

Use explicit, traceable image tags.

Recommended tagging strategy:

- Semantic version: `1.4.2`
- Git SHA: `git-9f1c2a3`
- Date-based build: `2026.08.15-1.4.2`
- Immutable digest for production deployment

Avoid:

- `latest`
- Mutable tags shared across environments
- Manual image tags without traceability

### 4.5 Run as a non-root user

Java containers should not run as root.

Best practices:

- Create a dedicated user
- Use a fixed UID
- Avoid privileged users
- Ensure application directories are writable by the application user

### 4.6 Reduce image attack surface

Remove or avoid:

- Shell scripts not required at runtime
- Package managers in final image when possible
- Debug tools in production image
- Unused libraries
- Source code
- Credentials
- Local environment files

### 4.7 Use a `.dockerignore` file

Exclude files that should not be sent to the Docker build context.

Example entries:

- `.git`
- `.idea`
- `.vscode`
- `target`
- `build`
- `node_modules`
- `*.log`
- `.env`
- `docker-compose.yml`
- Kubernetes manifests
- Documentation

### 4.8 Add image metadata labels

Use OCI labels for traceability.

Recommended labels:

- `org.opencontainers.image.title`
- `org.opencontainers.image.description`
- `org.opencontainers.image.version`
- `org.opencontainers.image.revision`
- `org.opencontainers.image.created`
- `org.opencontainers.image.source`
- `org.opencontainers.image.licenses`

### 4.9 Scan images and generate SBOMs

Every production image should have:

- Vulnerability scan
- Dependency scan
- Software Bill of Materials
- Build provenance
- Signature or attestation where supported

Scan for:

- Operating system packages
- Java dependencies
- Known CVEs
- License issues
- Secrets accidentally embedded in images

---

## 5. Java Runtime Best Practices

### 5.1 Use a container-aware JVM

Modern JVMs can detect container CPU and memory limits.

Ensure the JVM is aware of:

- CPU limits
- Memory limits
- Available processors
- Container cgroups

For modern Java versions, container support is usually enabled by default, but it can be explicitly stated when needed.

Example:

- `-XX:+UseContainerSupport`

### 5.2 Configure memory using percentages

Avoid hardcoded heap sizes such as `-Xmx2g` unless there is a strong reason.

Prefer percentage-based JVM memory settings:

- `-XX:MaxRAMPercentage=75.0`
- `-XX:InitialRAMPercentage=50.0`

Leave headroom for:

- Metaspace
- Thread stacks
- Direct buffers
- Native memory
- JVM internals
- Sidecars or agents if present

Example:

If the container memory limit is `1Gi`, setting `MaxRAMPercentage=75` gives the heap roughly `768Mi`, leaving room for non-heap memory.

### 5.3 Configure CPU carefully

CPU limits can cause throttling, especially for Java applications with thread pools, JIT compilation, and garbage collection.

Recommendations:

- Define CPU requests based on realistic load
- Use CPU limits cautiously
- Avoid very low CPU limits
- Monitor CPU throttling
- Align thread pools with available CPU
- Test performance under load

### 5.4 Enable graceful shutdown

Java applications should stop receiving traffic and finish in-flight work before terminating.

For Spring Boot:

- `server.shutdown=graceful`
- Configure shutdown timeout
- Close database pools
- Stop message consumers
- Complete current HTTP requests
- Release resources safely

For Kubernetes:

- Use `terminationGracePeriodSeconds`
- Use `preStop` hook if needed
- Ensure the application handles `SIGTERM`

### 5.5 Use structured logging

Log to stdout and stderr.

Prefer:

- JSON logs
- Correlation IDs
- Request IDs
- Trace IDs
- Log levels appropriate for production
- No sensitive data
- No stack traces leaking secrets

Avoid:

- Writing application logs only to local files
- Logging full request bodies containing sensitive data
- Excessive debug logging in production
- Synchronous logging that blocks request threads

### 5.6 Expose health and metrics endpoints

Java services should expose:

- Liveness endpoint
- Readiness endpoint
- Startup check if startup is slow
- Prometheus metrics endpoint
- Application info endpoint if useful

For Spring Boot Actuator:

- `/actuator/health/liveness`
- `/actuator/health/readiness`
- `/actuator/prometheus`
- `/actuator/info`

For non-Spring services:

- `/live`
- `/ready`
- `/metrics`

### 5.7 Use observability standards

Recommended observability stack for Java:

- Micrometer for metrics
- Prometheus for metrics collection
- OpenTelemetry for tracing
- Structured logging for log aggregation
- Correlation and trace propagation

Important metrics:

- Request rate
- Error rate
- p50, p95, p99 latency
- JVM heap usage
- Garbage collection duration
- Thread pool usage
- Database pool usage
- Kafka consumer lag
- Queue depth
- Retry count
- Circuit breaker state

### 5.8 Consider CDS or GraalVM Native Image when appropriate

Class Data Sharing and native images can improve startup time and memory footprint.

Use CDS when:

- Startup time matters
- Memory efficiency matters
- Standard JVM compatibility is required

Use GraalVM Native Image when:

- Fast startup is critical
- Memory footprint must be minimized
- Serverless or scale-to-zero workloads are required
- The application is compatible with native compilation constraints

Evaluate trade-offs:

- Build complexity
- Reflection configuration
- Serialization constraints
- Dynamic proxies
- Longer build time
- Runtime observability differences

---

## 6. Dockerfile Example

The following example is generic for a Maven-based Java application.

```dockerfile
# Build stage
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /workspace

# Copy dependency manifest first for better caching
COPY pom.xml .

# Optional: include Maven wrapper configuration if used
# COPY .mvn .mvn
# COPY mvnw .

# Download dependencies
RUN mvn -B dependency:go-offline

# Copy source code
COPY src ./src

# Build artifact
RUN mvn -B package

# Runtime stage
FROM eclipse-temurin:21-jre-jammy AS runtime

WORKDIR /app

ENV JAVA_TOOL_OPTIONS="-XX:+UseContainerSupport -XX:MaxRAMPercentage=75.0 -XX:InitialRAMPercentage=50.0 -XX:+ExitOnOutOfMemoryError -Djava.security.egd=file:/dev/./urandom -Dfile.encoding=UTF-8 -Duser.timezone=UTC"

# Create non-root user
RUN groupadd --system --gid 1001 appgroup && \
    useradd --system --uid 1001 --gid appgroup --home-dir /app --shell /sbin/nologin appuser && \
    mkdir -p /app /tmp && \
    chown -R appuser:appgroup /app /tmp

# Copy application artifact
COPY --from=build --chown=appuser:appgroup /workspace/target/*.jar app.jar

USER 1001

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

---

## 7. Kubernetes Best Practices

### 7.1 Use Deployment for stateless Java services

Use `Deployment` for stateless applications.

Use other workload types when appropriate:

- `StatefulSet` for stateful workloads
- `Job` for one-time tasks
- `CronJob` for scheduled batch jobs
- `DaemonSet` for node-level agents

### 7.2 Use meaningful labels

Use standard Kubernetes labels.

Recommended labels:

- `app.kubernetes.io/name`
- `app.kubernetes.io/instance`
- `app.kubernetes.io/version`
- `app.kubernetes.io/component`
- `app.kubernetes.io/part-of`
- `app.kubernetes.io/managed-by`

Example:

```yaml
labels:
  app.kubernetes.io/name: order-service
  app.kubernetes.io/component: backend
  app.kubernetes.io/part-of: commerce-platform
  app.kubernetes.io/managed-by: gitops
```

### 7.3 Define resource requests and limits

Every Java container must define resource requests.

Recommendations:

| Resource | Recommendation |
|---|---|
| Memory request | Set close to typical working set |
| Memory limit | Set to protect node and application |
| CPU request | Set based on observed load |
| CPU limit | Use cautiously and monitor throttling |

Important rule:

Configure JVM memory settings based on the Kubernetes memory limit, not the node memory.

### 7.4 Configure probes correctly

Use three probe types appropriately.

#### Liveness Probe

Use liveness to detect unrecoverable application failure.

Do not make liveness depend on:

- Downstream databases
- Third-party APIs
- Message brokers
- Cache systems

Liveness should answer:

"Is this process stuck or unable to recover by restart?"

#### Readiness Probe

Use readiness to determine whether the pod can receive traffic.

Readiness may check:

- Application startup completion
- Required warmup
- Critical local resources
- Optional downstream dependencies if failure should remove traffic

#### Startup Probe

Use startup probe for Java applications with slow startup.

Benefits:

- Prevents premature liveness failure
- Allows long JVM startup
- Allows framework initialization
- Allows database migrations if unavoidable

### 7.5 Configure graceful shutdown

Kubernetes sends `SIGTERM` before stopping a pod.

Java applications must handle this signal correctly.

Recommended settings:

- `terminationGracePeriodSeconds: 60`
- `preStop` sleep to allow endpoint removal propagation
- Graceful HTTP shutdown in application
- Consumer shutdown for Kafka, RabbitMQ, SQS, or other queues
- Database pool shutdown
- Background job cancellation where safe

Example:

```yaml
terminationGracePeriodSeconds: 60
lifecycle:
  preStop:
    exec:
      command:
        - sh
        - -c
        - sleep 10
```

### 7.6 Externalize configuration

Do not bake environment-specific configuration into images.

Use:

- ConfigMaps for non-sensitive configuration
- Secrets for sensitive configuration
- External configuration services where appropriate
- Feature flags for runtime behavior
- Environment variables for simple values
- Mounted files for certificates or complex configuration

### 7.7 Protect secrets

Do not store secrets in:

- Docker images
- Git repositories
- ConfigMaps
- Application properties committed to source control
- CI logs
- Runtime logs

Kubernetes Secrets should be protected with:

- Encryption at rest
- RBAC restrictions
- Namespace isolation
- External secret manager where possible
- Short-lived credentials where possible

### 7.8 Apply security context

Use a restrictive pod and container security context.

Recommended settings:

- `runAsNonRoot: true`
- `readOnlyRootFilesystem: true` where possible
- `allowPrivilegeEscalation: false`
- Drop all Linux capabilities
- Use `RuntimeDefault` seccomp profile
- Avoid privileged containers
- Avoid host namespaces
- Avoid hostPath mounts unless absolutely required

### 7.9 Use least-privilege ServiceAccounts

Each Java service should use a dedicated ServiceAccount.

If the service does not need Kubernetes API access:

```yaml
automountServiceAccountToken: false
```

If Kubernetes API access is required:

- Grant minimal RBAC permissions
- Scope permissions to the namespace
- Audit usage
- Review regularly

### 7.10 Use NetworkPolicies

Default network behavior should be deny-all or restricted.

Allow only required traffic:

- Ingress from API gateway or frontend
- Ingress from internal consumers
- Egress to databases
- Egress to external APIs
- DNS egress
- Metrics scraping where required

### 7.11 Use rolling updates and Pod Disruption Budgets

Configure deployments for zero-downtime updates.

Recommended deployment strategy:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Use PodDisruptionBudgets to protect availability during voluntary disruptions.

Example:

```yaml
maxUnavailable: 1
```

or:

```yaml
minAvailable: 2
```

### 7.12 Use autoscaling carefully

HorizontalPodAutoscaler can scale based on CPU or memory, but Java applications often need better signals.

Preferred scaling signals:

- Request latency
- Queue depth
- Kafka consumer lag
- Thread pool saturation
- Database pool saturation
- Custom business metrics

Use CPU-based autoscaling only when it reflects real load.

### 7.13 Use topology spread and high availability

For production services, distribute pods across failure domains.

Use:

- Topology spread constraints
- Pod anti-affinity where needed
- Multiple availability zones where supported
- Replica count greater than one
- PodDisruptionBudgets

### 7.14 Make workloads observable

Kubernetes Java workloads should expose:

- Logs
- Metrics
- Traces
- Health endpoints
- Application version label
- JVM diagnostics when safe

Recommended annotations:

```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "8080"
  prometheus.io/path: /actuator/prometheus
```

### 7.15 Plan for debugging and operations

Production debugging should not require privileged containers.

Preferred approaches:

- Ephemeral debug containers
- JDK tools in separate debug image
- Heap dump export to mounted volume when needed
- Thread dump endpoint if secure
- Structured logs
- Distributed traces
- Metrics dashboards

Avoid:

- SSH into containers
- Mutable production containers
- Debug tools permanently installed in production images
- Exposing JMX publicly

---

## 8. Kubernetes Manifest Examples

### 8.1 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-service
  namespace: production
  labels:
    app.kubernetes.io/name: java-service
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: platform
    app.kubernetes.io/managed-by: gitops
spec:
  replicas: 3
  revisionHistoryLimit: 5
  selector:
    matchLabels:
      app.kubernetes.io/name: java-service
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app.kubernetes.io/name: java-service
        app.kubernetes.io/component: backend
        app.kubernetes.io/part-of: platform
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: /actuator/prometheus
    spec:
      serviceAccountName: java-service
      automountServiceAccountToken: false
      terminationGracePeriodSeconds: 60
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        runAsGroup: 1001
        fsGroup: 1001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: app
          image: registry.example.com/platform/java-service:1.0.0
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          env:
            - name: JAVA_TOOL_OPTIONS
              value: >-
                -XX:+UseContainerSupport
                -XX:MaxRAMPercentage=75.0
                -XX:InitialRAMPercentage=50.0
                -XX:+ExitOnOutOfMemoryError
                -Djava.security.egd=file:/dev/./urandom
                -Dfile.encoding=UTF-8
                -Duser.timezone=UTC
            - name: SPRING_PROFILES_ACTIVE
              value: production
          resources:
            requests:
              cpu: 500m
              memory: 768Mi
            limits:
              cpu: "1"
              memory: 1Gi
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: http
            initialDelaySeconds: 10
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
            initialDelaySeconds: 30
            periodSeconds: 20
            timeoutSeconds: 3
            failureThreshold: 3
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: http
            periodSeconds: 10
            failureThreshold: 30
          lifecycle:
            preStop:
              exec:
                command:
                  - sh
                  - -c
                  - sleep 10
          securityContext:
            allowPrivilegeEscalation: false
            privileged: false
            readOnlyRootFilesystem: true
            runAsNonRoot: true
            capabilities:
              drop:
                - ALL
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

### 8.2 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: java-service
  namespace: production
  labels:
    app.kubernetes.io/name: java-service
spec:
  selector:
    app.kubernetes.io/name: java-service
  ports:
    - name: http
      port: 80
      targetPort: http
      protocol: TCP
```

### 8.3 HorizontalPodAutoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: java-service
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: java-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
```

### 8.4 PodDisruptionBudget

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: java-service
  namespace: production
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: java-service
```

### 8.5 NetworkPolicy

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: java-service
  namespace: production
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: java-service
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: api-gateway
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - namespaceSelector: {}
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

---

## 9. CI/CD Quality Gates

Every Java containerized service should pass the following gates before production deployment.

### 9.1 Build Gates

- [ ] Code compiles
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Static analysis passes
- [ ] Linting passes
- [ ] Dependency check passes
- [ ] License check passes
- [ ] Secret scan passes

### 9.2 Image Gates

- [ ] Image builds successfully
- [ ] Image is scanned for vulnerabilities
- [ ] Critical vulnerabilities are blocked or approved
- [ ] SBOM is generated
- [ ] Image is tagged with version and Git SHA
- [ ] Image is pushed to approved registry
- [ ] Image signature or attestation is generated where supported

### 9.3 Deployment Gates

- [ ] Deployment manifests are reviewed
- [ ] Resource requests and limits are defined
- [ ] Probes are defined
- [ ] Security context is restrictive
- [ ] Secrets are not stored in Git in plaintext
- [ ] Rollback plan exists
- [ ] Observability checks are in place
- [ ] Smoke tests pass in staging

### 9.4 Release Gates

- [ ] Canary or blue/green deployment used for critical services
- [ ] Error rate remains within threshold
- [ ] Latency remains within threshold
- [ ] JVM metrics are stable
- [ ] No crash loops observed
- [ ] Logs show no abnormal errors
- [ ] Rollback tested or documented

---

## 10. Production Readiness Checklist

A Java service is production-ready when:

### 10.1 Application

- [ ] Health endpoints exist
- [ ] Graceful shutdown is implemented
- [ ] Timeouts are configured
- [ ] Retries are safe and idempotent
- [ ] Circuit breakers are used where appropriate
- [ ] Sensitive data is protected
- [ ] Input validation is implemented
- [ ] Error responses are safe and useful

### 10.2 JVM

- [ ] Container-aware memory configuration is used
- [ ] Heap size is aligned with container limit
- [ ] Garbage collection behavior is monitored
- [ ] OutOfMemoryError behavior is defined
- [ ] Timezone and encoding are explicit
- [ ] Thread pools are sized correctly

### 10.3 Container

- [ ] Image is minimal
- [ ] Image runs as non-root
- [ ] Image contains no secrets
- [ ] Image is scanned
- [ ] Image tag is immutable
- [ ] SBOM exists
- [ ] Base image is maintained

### 10.4 Kubernetes

- [ ] Deployment is defined
- [ ] Replicas support availability requirements
- [ ] Probes are configured
- [ ] Resources are configured
- [ ] Security context is restrictive
- [ ] NetworkPolicy exists
- [ ] PodDisruptionBudget exists
- [ ] ServiceAccount is least privilege
- [ ] Configuration is externalized
- [ ] Secrets are protected

### 10.5 Observability

- [ ] Logs are structured
- [ ] Metrics are exposed
- [ ] Traces are propagated
- [ ] Alerts are actionable
- [ ] Dashboards exist
- [ ] JVM metrics are visible
- [ ] Business KPIs are visible where relevant

---

## 11. Anti-Patterns

| Anti-Pattern | Risk | Better Practice |
|---|---|---|
| Running as root | Container escape and privilege risk | Run as non-root user |
| Using `latest` tag | No traceability, unsafe rollback | Use immutable versioned tags |
| Hardcoded `-Xmx` | JVM may exceed or underuse container memory | Use `MaxRAMPercentage` or tune explicitly |
| No readiness probe | Traffic sent to unready pods | Configure readiness checks |
| Liveness checks downstream dependencies | Unnecessary restarts | Keep liveness local to process health |
| Logging to local file only | Logs lost when pod restarts | Log to stdout/stderr |
| Secrets in image | Credential exposure | Use secret manager or Kubernetes secrets |
| No resource requests | No scheduling guarantees | Define requests |
| Very low CPU limit | Throttling and latency spikes | Monitor and tune CPU limits |
| No graceful shutdown | Dropped requests and inconsistent work | Handle SIGTERM and use preStop |
| One pod only in production | Availability risk | Use multiple replicas and PDB |
| Debug tools in production image | Larger attack surface | Use ephemeral debug containers |
| Manual deployments | Human error and inconsistency | Use CI/CD and GitOps |
| No rollback plan | Increased incident impact | Define and test rollback |

---

## 12. Architect Decision Guidance

| Decision | Default Recommendation | When to Deviate |
|---|---|---|
| Base image | JRE-based trusted image | Need JDK tools or OS requirements |
| JVM memory | Percentage-based heap | Workload has known stable heap requirements |
| CPU limits | Cautious use | Strong load test and throttling monitoring |
| Probes | HTTP health endpoints | TCP checks for non-HTTP services |
| Configuration | ConfigMap + Secrets | External config service or GitOps config |
| Autoscaling | Custom metrics if possible | CPU scaling only when correlated to load |
| Root filesystem | Read-only | Application requires writable paths |
| Native image | Evaluate case by case | Startup and memory constraints justify it |
| Debug tooling | Separate debug image | Temporary troubleshooting only |
| Service account token | Disabled if unused | Required by Kubernetes API or platform tooling |

---

## 13. Recommended Ownership Model

| Area | Owner |
|---|---|
| Application code | Application team |
| Dockerfile | Application team |
| Kubernetes manifests | Application team or platform team |
| CI/CD pipeline | Application team with platform support |
| Cluster policies | Platform team |
| Security scanning | Security and platform teams |
| Observability standards | Platform and SRE teams |
| Production incident response | Application team and SRE |

---

## 14. Change Log

| Date | Version | Change | Owner |
|---|---:|---|---|
| 2026-08-15 | 1.0 | Initial Java Docker and Kubernetes best practices document | Software Architect |