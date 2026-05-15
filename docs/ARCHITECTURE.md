# OmniLedger - System Architecture

## Overview

OmniLedger follows a microservices architecture pattern with event-driven communication, implementing CQRS and Event Sourcing for critical financial operations.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                     │
├──────────────────┬──────────────────┬───────────────────────────────────┤
│   Web Portal     │   Mobile App     │   Admin Dashboard                  │
│   (React/TS)     │   (React Native) │   (React/TS)                      │
└────────┬─────────┴────────┬─────────┴──────────┬────────────────────────┘
         │                  │                     │
         ▼                  ▼                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        API GATEWAY (Kong)                                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│  │Rate Limit│ │Auth Check│ │Load Bal. │ │Logging   │ │Transform │     │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘     │
└────────────────────────────────┬────────────────────────────────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         ▼                       ▼                       ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  BFF - Web      │  │  BFF - Mobile   │  │  BFF - Admin    │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                     │
         └────────────────────┼─────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      SERVICE MESH (Istio)                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐           │
│  │ Customer   │ │ Account    │ │ Payment    │ │ Card       │           │
│  │ Service    │ │ Service    │ │ Service    │ │ Service    │           │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘           │
│                                                                           │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐           │
│  │ Loan       │ │ Notification│ │ Auth       │ │ Audit      │           │
│  │ Service    │ │ Service    │ │ Service    │ │ Service    │           │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘           │
│                                                                           │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐           │
│  │ Investment │ │ Report     │ │ KYC/AML    │ │ FX Rate    │           │
│  │ Service    │ │ Service    │ │ Service    │ │ Service    │           │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘           │
│                                                                           │
└─────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      EVENT BUS (Apache Kafka)                             │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │ Topics: account.events | payment.events | customer.events | ...  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        DATA LAYER                                         │
├────────────┬────────────┬────────────┬────────────┬─────────────────────┤
│ PostgreSQL │  MongoDB   │   Redis    │ Elastic    │  S3/MinIO           │
│ (OLTP)     │ (Documents)│  (Cache)   │ (Search)   │  (Files)            │
└────────────┴────────────┴────────────┴────────────┴─────────────────────┘
```

## Architecture Principles

### 1. Domain-Driven Design (DDD)
- Each microservice owns its bounded context
- Aggregate roots ensure data consistency within boundaries
- Domain events communicate state changes across services

### 2. CQRS (Command Query Responsibility Segregation)
- Separate write (command) and read (query) models
- Write model uses event sourcing for audit trail
- Read model optimized with materialized views

### 3. Event Sourcing
- All state changes stored as immutable events
- Complete audit trail for regulatory compliance
- Ability to replay events for debugging and recovery

### 4. Saga Pattern
- Distributed transactions managed through choreography/orchestration
- Compensating transactions for rollback scenarios
- Ensures eventual consistency across services

## Service Communication

### Synchronous (gRPC/REST)
- Service-to-service calls for real-time queries
- gRPC for internal communication (performance)
- REST for external-facing APIs (compatibility)

### Asynchronous (Kafka)
- Event publishing for state changes
- Command distribution for background processing
- Dead letter queues for failed message handling

## Data Strategy

### Database per Service
Each microservice owns its data store, choosing the best fit:

| Service | Primary DB | Cache | Rationale |
|---------|-----------|-------|-----------|
| Customer | PostgreSQL | Redis | Relational data, strong consistency |
| Account | PostgreSQL | Redis | ACID transactions required |
| Payment | PostgreSQL | Redis | Financial accuracy, event sourcing |
| Card | PostgreSQL | Redis | Transactional data |
| Notification | MongoDB | Redis | Flexible document structure |
| Audit | MongoDB | - | High-volume write, flexible schema |
| Report | PostgreSQL (read replica) | Redis | Complex queries, aggregations |
| KYC/AML | MongoDB | Redis | Document storage, flexible rules |

### Data Consistency
- **Strong consistency** within a single service (ACID)
- **Eventual consistency** across services (via events)
- **Idempotency** for all write operations
- **Optimistic locking** for concurrent updates

## Security Architecture

```
┌─────────────────────────────────────────────┐
│              Security Layers                  │
├─────────────────────────────────────────────┤
│ WAF (Web Application Firewall)              │
├─────────────────────────────────────────────┤
│ API Gateway (Rate limiting, IP filtering)   │
├─────────────────────────────────────────────┤
│ OAuth 2.0 / OpenID Connect (Keycloak)       │
├─────────────────────────────────────────────┤
│ mTLS (Service-to-service encryption)        │
├─────────────────────────────────────────────┤
│ RBAC (Role-based access control)            │
├─────────────────────────────────────────────┤
│ Data Encryption (AES-256 at rest)           │
├─────────────────────────────────────────────┤
│ HSM (Hardware Security Module for keys)     │
└─────────────────────────────────────────────┘
```

## Infrastructure Architecture

### Kubernetes Cluster Layout
```
┌─────────────────────────────────────────────────┐
│              Production Cluster                   │
├─────────────────────────────────────────────────┤
│  Namespace: omniledger-prod                      │
│  ├── core-services (account, payment, customer) │
│  ├── support-services (notification, audit)     │
│  ├── data-layer (databases, cache, broker)      │
│  ├── observability (prometheus, grafana, elk)   │
│  └── ingress (kong, cert-manager)               │
├─────────────────────────────────────────────────┤
│  Namespace: omniledger-staging                   │
│  └── (mirror of prod for testing)               │
└─────────────────────────────────────────────────┘
```

### Multi-Region Deployment
- **Active-Active** setup across 2+ regions
- **Database replication** with read replicas in secondary regions
- **Global load balancing** with DNS-based routing
- **Data residency** compliance for regional regulations

## Observability

### Three Pillars
1. **Metrics** - Prometheus + Grafana dashboards
2. **Logging** - ELK Stack (Elasticsearch, Logstash, Kibana)
3. **Tracing** - Jaeger/Zipkin for distributed tracing

### Key SLIs/SLOs
| Metric | SLO Target |
|--------|-----------|
| Availability | 99.99% |
| Latency (P95) | < 200ms |
| Latency (P99) | < 500ms |
| Error Rate | < 0.01% |
| Data Durability | 99.999999999% |

## Disaster Recovery

- **RPO** (Recovery Point Objective): < 1 minute
- **RTO** (Recovery Time Objective): < 5 minutes
- Automated failover with health checks
- Regular disaster recovery drills
- Cross-region backup replication
