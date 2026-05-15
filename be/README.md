# OmniLedger - Backend Microservices

## Overview

The backend is composed of independent microservices, each responsible for a specific business domain. Services communicate via gRPC (synchronous) and Apache Kafka (asynchronous).

## Service Catalog

| Service | Language | Port | Database | Description |
|---------|----------|------|----------|-------------|
| customer-service | Go | 8081 | PostgreSQL | Customer management, profiles |
| account-service | Go | 8082 | PostgreSQL | Account lifecycle, balances |
| payment-service | Go | 8083 | PostgreSQL | Transactions, transfers |
| card-service | Java | 8084 | PostgreSQL | Card issuance, management |
| loan-service | Java | 8085 | PostgreSQL | Loan origination, management |
| notification-service | Node.js | 8086 | MongoDB | Multi-channel notifications |
| auth-service | Go | 8087 | PostgreSQL + Redis | Authentication, authorization |
| audit-service | Go | 8088 | MongoDB | Audit logging, compliance |
| kyc-service | Python | 8089 | MongoDB | Identity verification, AML |
| report-service | Python | 8090 | PostgreSQL (read) | Reporting, analytics |
| fx-rate-service | Go | 8091 | Redis | Foreign exchange rates |
| gateway-bff | Node.js | 8080 | Redis | Backend-for-Frontend |

## Project Structure (per service)

```
service-name/
├── cmd/
│   └── main.go                 # Application entry point
├── internal/
│   ├── domain/                 # Domain models & business logic
│   │   ├── entity.go
│   │   ├── value_object.go
│   │   ├── repository.go      # Repository interface
│   │   └── service.go         # Domain service
│   ├── application/            # Application layer (use cases)
│   │   ├── commands/
│   │   ├── queries/
│   │   └── handlers/
│   ├── infrastructure/         # External dependencies
│   │   ├── persistence/       # Database implementations
│   │   ├── messaging/         # Kafka producer/consumer
│   │   └── external/          # Third-party integrations
│   └── interfaces/            # API layer
│       ├── http/              # REST handlers
│       ├── grpc/              # gRPC handlers
│       └── events/            # Event handlers
├── api/
│   ├── proto/                 # Protobuf definitions
│   └── openapi/               # OpenAPI specs
├── migrations/                # Database migrations
├── config/                    # Configuration files
├── deployments/               # K8s manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   └── hpa.yaml
├── Dockerfile
├── Makefile
├── go.mod / pom.xml / package.json
└── README.md
```

## Technology Choices

### Go Services (Core Banking)
- **Framework**: Standard library + Chi router
- **ORM**: sqlx (lightweight SQL)
- **gRPC**: google.golang.org/grpc
- **Kafka**: confluent-kafka-go
- **Testing**: testify + mockery
- **Rationale**: High performance, low latency, strong concurrency

### Java Services (Card & Loan)
- **Framework**: Spring Boot 3.x
- **ORM**: Spring Data JPA / Hibernate
- **gRPC**: grpc-java
- **Kafka**: Spring Kafka
- **Testing**: JUnit 5 + Mockito
- **Rationale**: Rich ecosystem for complex business logic, strong typing

### Node.js Services (Notification & BFF)
- **Framework**: NestJS
- **ORM**: Prisma / Mongoose
- **Kafka**: kafkajs
- **Testing**: Jest
- **Rationale**: Fast I/O for notification delivery, flexible BFF

### Python Services (KYC & Reports)
- **Framework**: FastAPI
- **ORM**: SQLAlchemy
- **ML**: scikit-learn, TensorFlow (fraud detection)
- **Testing**: pytest
- **Rationale**: ML capabilities, data processing strengths

## Shared Libraries

```
packages/
├── omniledger-common/          # Shared types, errors, utils
├── omniledger-kafka/           # Kafka client wrappers
├── omniledger-auth/            # Auth middleware, token validation
├── omniledger-observability/   # Metrics, logging, tracing
└── omniledger-testing/         # Test utilities, fixtures
```

## Event Contracts

### Kafka Topics
```
omniledger.customer.events      # Customer lifecycle events
omniledger.account.events       # Account state changes
omniledger.payment.events       # Transaction events
omniledger.payment.commands     # Payment processing commands
omniledger.card.events          # Card events
omniledger.loan.events          # Loan lifecycle events
omniledger.notification.commands # Notification requests
omniledger.audit.events         # Audit log events
omniledger.kyc.events           # KYC verification events
```

### Event Schema Example
```json
{
  "event_id": "evt_01HABCDEF123456",
  "event_type": "payment.completed",
  "aggregate_id": "txn_01HGHI456789012",
  "aggregate_type": "Transaction",
  "version": 1,
  "timestamp": "2025-01-15T10:00:00Z",
  "data": {
    "transaction_id": "txn_01HGHI456789012",
    "from_account": "acc_01HABC987654321",
    "to_account": "acc_01HDEF123456789",
    "amount": "1000000",
    "currency": "VND",
    "status": "COMPLETED"
  },
  "metadata": {
    "correlation_id": "req_01HXYZ",
    "causation_id": "cmd_01HABC",
    "user_id": "cust_01HXYZ123456789"
  }
}
```

## Development Setup

```bash
# Prerequisites
- Go 1.22+
- Java 21+ (GraalVM recommended)
- Node.js 20+
- Python 3.12+
- Docker & Docker Compose
- kubectl & helm

# Start infrastructure
docker-compose -f docker-compose.infra.yml up -d

# Run a specific service
cd services/payment-service
make run

# Run all services
make run-all

# Run tests
make test

# Generate protobuf
make proto-gen
```

## Health Check Endpoints

Every service exposes:
```
GET /health/live    → 200 OK (process is alive)
GET /health/ready   → 200 OK (ready to serve traffic)
GET /metrics        → Prometheus metrics
```
