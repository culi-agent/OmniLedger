# OmniLedger - Architecture Decision Records (ADR)

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-ADR-001 |
| Version | 1.0 |
| Status | Draft |

---

## ADR Template

```
## ADR-XXX: Title
- Status: Proposed | Accepted | Deprecated | Superseded
- Date: YYYY-MM-DD
- Deciders: [team members]
- Context: Why this decision is needed
- Decision: What was decided
- Consequences: Positive and negative effects
```

---

## ADR-001: Microservices Architecture

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-01 |
| **Context** | Banking systems require high availability, independent scaling, and ability to deploy frequently without affecting the entire system. Team size (30+ engineers) needs autonomous team ownership. |

### Decision
Adopt microservices architecture with domain-driven service boundaries (one service per bounded context).

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| Monolith | Simple deployment, easier debugging | Hard to scale, single point of failure, slow deployments |
| Modular Monolith | Simpler than microservices, good for small teams | Still single deployment, limited scaling |
| **Microservices** | Independent scaling, team autonomy, tech flexibility | Complexity, distributed tracing needed, eventual consistency |

### Consequences
- (+) Each team owns a service end-to-end
- (+) Services can scale independently (Payment Service needs more instances than Report Service)
- (+) Technology diversity allowed per service
- (+) Fault isolation (one service failure doesn't crash all)
- (-) Distributed system complexity (network failures, data consistency)
- (-) Operational overhead (monitoring, deployment orchestration)
- (-) Cross-service testing more complex

---

## ADR-002: Go as Primary Backend Language

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-03 |
| **Context** | Core banking services (Account, Payment, Auth, Customer) need high performance, low latency, and strong concurrency for real-time transaction processing. |

### Decision
Use Go for core banking services. Java/Spring Boot for complex domain logic services (Card, Loan). Node.js for I/O-heavy services (Notification, BFF). Python for ML/data services (KYC, Reports).

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| All Java | Mature ecosystem, strong typing | Heavier memory, slower startup, verbose |
| All Node.js | Fast development, JavaScript everywhere | Weak typing (even with TS), single-threaded |
| **Go (core) + polyglot** | Fast, small footprint, excellent concurrency | Smaller ecosystem, learning curve |
| Rust | Maximum performance | Steep learning curve, slower development |

### Consequences
- (+) Go services have < 50ms p95 latency, < 100MB memory
- (+) Fast startup (< 1s) ideal for Kubernetes autoscaling
- (+) Strong concurrency model (goroutines) for parallel transaction processing
- (+) Java richness for complex loan/card business logic
- (-) Multiple language stacks to maintain
- (-) Hiring Go engineers in Vietnam market (growing but smaller pool)
- (-) Cross-language shared libraries need multiple implementations

---

## ADR-003: Event Sourcing for Payment Service

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-05 |
| **Context** | Payment transactions require complete audit trail, ability to reconstruct state at any point in time, and regulatory compliance (every change must be traceable). |

### Decision
Implement Event Sourcing for Payment Service. All state changes stored as immutable events. Current state derived by replaying events.

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| Traditional CRUD + audit table | Simple, familiar | Audit table can diverge, incomplete history |
| **Event Sourcing** | Complete history, time-travel debugging, perfect audit | Complexity, eventual consistency, storage growth |
| CDC (Change Data Capture) | Less intrusive, works with existing CRUD | Less reliable for audit, Debezium complexity |

### Consequences
- (+) Complete, immutable audit trail for every financial operation
- (+) Can reconstruct account state at any point in time
- (+) Natural fit for CQRS (read models optimized separately)
- (+) Event replay for debugging and disaster recovery
- (-) Event store grows continuously (need archival strategy)
- (-) More complex to query current state (need projections)
- (-) Schema evolution of events requires careful versioning
- (-) Not applied to all services (only Payment + Account), others use traditional CRUD

---

## ADR-004: Apache Kafka for Event Bus

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-05 |
| **Context** | Services need to communicate asynchronously. Events need to be durable, ordered (per partition), and replayable. Expected throughput: 10,000+ events/second. |

### Decision
Use Apache Kafka as the central event bus for all inter-service asynchronous communication.

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| RabbitMQ | Simple, flexible routing, low latency | Not designed for event streaming, no replay |
| **Apache Kafka** | Durable, ordered, replay, high throughput | Complexity, Zookeeper (old versions), storage |
| AWS SNS/SQS | Managed, serverless | Vendor lock-in, limited replay, cost at scale |
| NATS JetStream | Lightweight, simple | Less mature ecosystem, fewer tools |
| Pulsar | Multi-tenancy, geo-replication | Less industry adoption, smaller community |

### Consequences
- (+) Message durability (configurable retention, default 7 days)
- (+) Ordering guarantee per partition (by account/customer ID)
- (+) Consumer replay capability (reprocess from any offset)
- (+) High throughput (100K+ messages/s per cluster)
- (+) Strong ecosystem (Connect, Streams, Schema Registry)
- (-) Operational complexity (broker management, partition tuning)
- (-) Not ideal for request/reply patterns (use gRPC instead)
- (-) Consumer group rebalancing can cause brief delays

### Configuration Decisions
- **Partitions per topic**: 12 (allows up to 12 consumers per group)
- **Replication factor**: 3 (tolerate 1 broker failure)
- **Retention**: 7 days (events), 30 days (commands)
- **Serialization**: Avro with Schema Registry
- **Key strategy**: aggregate_id (ensures order within entity)

---

## ADR-005: PostgreSQL for Transactional Data

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-05 |
| **Context** | Financial data requires ACID guarantees, strong consistency, and complex queries (joins, aggregations). Need to support concurrent access with proper isolation. |

### Decision
Use PostgreSQL (Aurora PostgreSQL on AWS) for all services requiring transactional integrity. MongoDB for document-oriented services (Notification, Audit, KYC).

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| **PostgreSQL** | ACID, mature, extensions, performance | Vertical scaling limits |
| MySQL | Wide adoption, replication | Fewer features than Postgres |
| CockroachDB | Distributed SQL, global consistency | Less mature, cost |
| MongoDB (for all) | Flexible schema, horizontal scaling | No ACID across documents, not ideal for financial |
| YugabyteDB | Distributed PostgreSQL compatible | Less mature, operational complexity |

### Consequences
- (+) Full ACID compliance for financial transactions
- (+) Rich feature set (JSONB, CTEs, window functions, triggers)
- (+) Aurora provides managed HA with auto-failover
- (+) Read replicas for read-heavy workloads
- (+) Mature tooling (pgAdmin, Flyway migrations)
- (-) Vertical scaling limitations for single-node writes
- (-) Cross-region replication adds latency
- (-) Need sharding strategy for 100M+ account scenario (future)

---

## ADR-006: CQRS Pattern for Account Service

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-07 |
| **Context** | Account Service has very different read and write patterns. Writes need strong ACID (transfers, debits). Reads are 10x more frequent (balance checks, statements) and can tolerate slight staleness. |

### Decision
Implement CQRS for Account Service: separate write model (PostgreSQL primary) and read model (PostgreSQL read replica + Redis cache).

### Consequences
- (+) Write model optimized for consistency (single primary)
- (+) Read model optimized for performance (replicas + cache)
- (+) Can scale reads independently of writes
- (+) Balance cache (Redis, 5s TTL) eliminates 90% of DB reads
- (-) Eventual consistency between write and read (< 5s lag)
- (-) Cache invalidation complexity on balance changes
- (-) More code to maintain (command handlers + query handlers)

---

## ADR-007: Saga Pattern for Distributed Transactions

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-07 |
| **Context** | Transfers involve multiple services (Payment → Account debit → Account credit). Cannot use distributed transactions (2PC) across microservices due to performance and availability concerns. |

### Decision
Use Orchestration-based Saga pattern for multi-service transactions. Payment Service acts as orchestrator.

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| 2PC (Two-Phase Commit) | Strong consistency | Blocking, single point of failure, poor performance |
| Choreography Saga | Decoupled, no orchestrator | Hard to track, complex error handling |
| **Orchestration Saga** | Central coordination, clear flow, easier debugging | Orchestrator coupling, single point of coordination |

### Consequences
- (+) Clear transaction flow visible in orchestrator code
- (+) Easy to add compensation logic (rollback steps)
- (+) Transaction state tracked in one place
- (+) Simpler debugging and monitoring
- (-) Payment Service becomes critical coordination point
- (-) Tight coupling between orchestrator and participants
- (-) Need idempotent participants (retry-safe)

---

## ADR-008: Kong API Gateway

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-08 |
| **Context** | Need centralized API gateway for rate limiting, authentication check, request transformation, and load balancing across multiple BFF instances. |

### Decision
Use Kong (open-source) as the API Gateway deployed on Kubernetes.

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| **Kong** | Rich plugins, K8s native, open-source, Lua extensible | Learning curve, plugin configuration |
| AWS API Gateway | Managed, serverless | Vendor lock-in, cost at scale, latency |
| Envoy (standalone) | High performance, L7 proxy | Low-level, needs control plane |
| Traefik | Simple, K8s native | Less features than Kong |
| APISIX | High performance, dynamic | Smaller community |

### Consequences
- (+) Rich plugin ecosystem (rate-limiting, auth, logging, CORS)
- (+) Kubernetes Ingress Controller available
- (+) DB-less mode for GitOps configuration
- (+) Prometheus metrics built-in
- (-) Additional infrastructure to manage
- (-) Plugin configuration can be complex
- (-) Need expertise for custom Lua plugins

---

## ADR-009: Keycloak for Identity Management

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-08 |
| **Context** | Need OAuth 2.0 / OpenID Connect identity provider supporting MFA, social login (future), RBAC, and SSO for admin portal. |

### Decision
Self-hosted Keycloak on Kubernetes for identity management.

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| Auth0 | Managed, rich features | Cost at scale ($$$), vendor lock-in |
| Firebase Auth | Simple, managed | Limited customization, Google lock-in |
| **Keycloak** | Full-featured, self-hosted, FOSS | Operational overhead, needs Java expertise |
| Custom-built | Full control | Huge effort, security risks |
| AWS Cognito | Managed, AWS native | Limited customization, AWS lock-in |

### Consequences
- (+) Full control over authentication flows
- (+) Custom MFA plugins possible
- (+) RBAC, groups, fine-grained permissions
- (+) SSO across web/mobile/admin
- (+) No per-user cost
- (-) Must self-host and maintain (upgrades, HA)
- (-) Java application (heavier resource usage)
- (-) Customization requires SPI plugin development

---

## ADR-010: React + Next.js for Web Frontend

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-10 |
| **Context** | Web portal needs SSR for SEO (marketing pages), excellent performance (Core Web Vitals), and rich interactive UI for banking operations. |

### Decision
Use Next.js 14+ (App Router) with TypeScript for the customer web portal.

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| **Next.js (React)** | SSR/SSG, excellent DX, rich ecosystem | React complexity, framework lock-in |
| Nuxt (Vue) | Simpler learning curve, good DX | Smaller ecosystem than React |
| SvelteKit | Excellent performance, less boilerplate | Smaller ecosystem, fewer developers |
| Angular | Enterprise-ready, opinionated | Heavy, slower development, declining popularity |
| Remix | Full-stack React, progressive enhancement | Newer, less adoption |

### Consequences
- (+) Server-side rendering for initial load performance
- (+) App Router for streaming and parallel data fetching
- (+) Massive React ecosystem (components, hooks, libraries)
- (+) TypeScript for type safety across frontend
- (+) Vercel or self-hosted deployment options
- (-) React learning curve for junior developers
- (-) Bundle size management needed
- (-) Server components paradigm shift for the team

---

## ADR-011: React Native for Mobile Application

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-10 |
| **Context** | Need native mobile apps for iOS and Android with biometric auth, push notifications, and offline capabilities. Must share code where possible to reduce development time. |

### Decision
Use React Native with Expo for mobile application development.

### Alternatives Considered

| Option | Pros | Cons |
|--------|------|------|
| **React Native + Expo** | Code sharing with web, single codebase, OTA updates | Performance vs native, bridge overhead |
| Flutter | Excellent performance, beautiful UI | Dart language, less native feel |
| Native (Swift + Kotlin) | Best performance, full platform access | 2x development effort, 2x team |
| Kotlin Multiplatform | Shared business logic, native UI | Immature, complex setup |

### Consequences
- (+) Single codebase for iOS and Android
- (+) Shared skills with web team (React/TypeScript)
- (+) Expo managed workflow reduces native complexity
- (+) OTA updates without store review (for JS changes)
- (-) Performance slightly below native for complex animations
- (-) Need native modules for biometric, HSM access
- (-) Expo limitations require ejecting for some native features

---

## ADR-012: Kubernetes for Container Orchestration

| Field | Detail |
|-------|--------|
| **Status** | Accepted |
| **Date** | 2025-01-12 |
| **Context** | Need container orchestration for 12+ microservices with auto-scaling, self-healing, rolling deployments, and multi-region support. |

### Decision
Use Amazon EKS (Elastic Kubernetes Service) as the primary orchestration platform.

### Consequences
- (+) Industry standard, rich ecosystem
- (+) Auto-scaling (HPA, VPA, Cluster Autoscaler)
- (+) Self-healing (pod restart, node replacement)
- (+) Rolling/canary deployments via Istio
- (+) Strong RBAC and network policies
- (-) Operational complexity (cluster management)
- (-) Learning curve for team
- (-) Cost of control plane + worker nodes
- (-) Need dedicated platform/SRE team

---

## Decision Log Summary

| ADR | Decision | Status | Impact |
|-----|----------|--------|--------|
| 001 | Microservices Architecture | Accepted | High |
| 002 | Go + Polyglot | Accepted | High |
| 003 | Event Sourcing (Payment) | Accepted | High |
| 004 | Apache Kafka | Accepted | High |
| 005 | PostgreSQL + MongoDB | Accepted | High |
| 006 | CQRS (Account) | Accepted | Medium |
| 007 | Orchestration Saga | Accepted | High |
| 008 | Kong API Gateway | Accepted | Medium |
| 009 | Keycloak IdP | Accepted | Medium |
| 010 | Next.js Web | Accepted | Medium |
| 011 | React Native Mobile | Accepted | Medium |
| 012 | Kubernetes (EKS) | Accepted | High |
