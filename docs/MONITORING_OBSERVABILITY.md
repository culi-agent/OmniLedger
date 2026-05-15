# OmniLedger - Monitoring & Observability

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-MO-001 |
| Version | 1.0 |
| Status | Draft |

---

## 1. Observability Strategy

### Three Pillars

```
┌─────────────────────────────────────────────────────────────┐
│                    Observability Platform                      │
├───────────────────┬───────────────────┬─────────────────────┤
│     Metrics       │     Logging       │     Tracing          │
│   (Prometheus +   │   (ELK Stack)     │   (Jaeger)          │
│    Grafana)       │                   │                      │
├───────────────────┼───────────────────┼─────────────────────┤
│ - Request rate    │ - Structured logs │ - Request flow       │
│ - Error rate      │ - Error details   │ - Service deps       │
│ - Latency (P50,   │ - Audit trail     │ - Bottleneck ID      │
│   P95, P99)       │ - Business events │ - Error propagation  │
│ - Saturation      │ - Security events │ - Latency breakdown  │
└───────────────────┴───────────────────┴─────────────────────┘
```

### Observability Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     Microservices                                   │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │
│  │ Service │  │ Service │  │ Service │  │ Service │            │
│  │ + OTel  │  │ + OTel  │  │ + OTel  │  │ + OTel  │            │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘            │
└───────┼─────────────┼─────────────┼─────────────┼────────────────┘
        │             │             │             │
        └─────────────┼─────────────┼─────────────┘
                      │             │
                      ▼             ▼
        ┌──────────────────┐  ┌──────────────────┐
        │ OTel Collector   │  │ Fluentd/Fluent   │
        │ (metrics+traces) │  │ Bit (logs)       │
        └────────┬─────────┘  └────────┬─────────┘
                 │                      │
        ┌────────┼──────────────────────┼──────────┐
        │        │                      │          │
        ▼        ▼                      ▼          ▼
┌──────────┐ ┌──────────┐      ┌──────────┐ ┌──────────┐
│Prometheus│ │  Jaeger  │      │Elastic   │ │  Loki    │
│          │ │          │      │search    │ │(optional)│
└─────┬────┘ └─────┬────┘      └─────┬────┘ └──────────┘
      │            │                  │
      └────────────┼──────────────────┘
                   │
                   ▼
         ┌──────────────────┐
         │     Grafana      │
         │  (Dashboards)    │
         └────────┬─────────┘
                  │
                  ▼
         ┌──────────────────┐
         │   Alertmanager   │──▶ PagerDuty / Slack / Email
         └──────────────────┘
```

---

## 2. Service Level Objectives (SLOs)

### Platform SLOs

| SLI | SLO Target | Measurement Window | Error Budget (30d) |
|-----|-----------|-------------------|-------------------|
| Availability | 99.99% | 30-day rolling | 4.32 minutes |
| Latency (P95) | < 200ms | 5-minute window | N/A |
| Latency (P99) | < 500ms | 5-minute window | N/A |
| Error Rate | < 0.01% | 5-minute window | N/A |
| Data Durability | 99.999999999% | Annual | N/A |

### Per-Service SLOs

| Service | Availability | P95 Latency | P99 Latency | Error Rate |
|---------|-------------|-------------|-------------|-----------|
| Auth | 99.99% | 100ms | 300ms | < 0.01% |
| Customer | 99.99% | 150ms | 400ms | < 0.01% |
| Account | 99.99% | 50ms | 150ms | < 0.001% |
| Payment | 99.99% | 200ms | 500ms | < 0.001% |
| Card | 99.99% | 100ms | 300ms | < 0.01% |
| Loan | 99.95% | 500ms | 1,000ms | < 0.05% |
| Notification | 99.9% | 500ms | 2,000ms | < 0.1% |
| KYC | 99.9% | 2,000ms | 5,000ms | < 0.1% |
| FX Rate | 99.99% | 30ms | 100ms | < 0.01% |

### SLO Burn Rate Alerts

| Alert | Condition | Severity | Action |
|-------|-----------|----------|--------|
| 1h burn rate > 14.4x | Consuming monthly budget in 5h | Critical | Page on-call immediately |
| 6h burn rate > 6x | Consuming monthly budget in 5 days | High | Page on-call |
| 3d burn rate > 1x | Consuming entire monthly budget | Medium | Create ticket |

---

## 3. Metrics

### 3.1 RED Metrics (Rate, Errors, Duration)

Every service exposes:

```
# Request Rate
http_requests_total{service, method, endpoint, status}

# Error Rate
http_requests_total{status=~"5.."} / http_requests_total

# Duration (histogram)
http_request_duration_seconds{service, method, endpoint}
  → P50, P90, P95, P99
```

### 3.2 Business Metrics

| Metric | Labels | Description |
|--------|--------|-------------|
| `transactions_total` | type, status, channel | Total transactions processed |
| `transaction_amount_total` | type, currency | Total amount transferred |
| `accounts_opened_total` | type, currency | New accounts opened |
| `cards_issued_total` | type, variant, brand | Cards issued |
| `loans_approved_total` | type, decision_type | Loans approved |
| `loans_rejected_total` | type, reason | Loans rejected |
| `kyc_verifications_total` | level, result | KYC completions |
| `notifications_sent_total` | channel, template, status | Notifications delivered |
| `active_sessions_gauge` | channel | Current active sessions |
| `fraud_alerts_total` | risk_level, action | Fraud detections |

### 3.3 Infrastructure Metrics

| Category | Metrics |
|----------|---------|
| **Kubernetes** | Pod CPU/memory, restart count, replica count, HPA scaling |
| **Database** | Connection pool, query duration, replication lag, disk usage |
| **Kafka** | Consumer lag, partition count, broker disk, message rate |
| **Redis** | Hit rate, memory usage, connection count, evictions |
| **Network** | Request rate, bandwidth, error rate per service pair |

### 3.4 Custom Application Metrics

```go
// Payment Service custom metrics
var (
    transferDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "payment_transfer_duration_seconds",
            Help:    "Time taken to process a transfer",
            Buckets: []float64{0.01, 0.05, 0.1, 0.25, 0.5, 1, 2, 5},
        },
        []string{"type", "status"},
    )

    sagaStepDuration = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "payment_saga_step_duration_seconds",
            Help:    "Duration of each saga step",
            Buckets: []float64{0.005, 0.01, 0.025, 0.05, 0.1, 0.25},
        },
        []string{"step", "result"},
    )

    compensationTotal = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: "payment_compensations_total",
            Help: "Number of saga compensations triggered",
        },
        []string{"reason"},
    )
)
```

---

## 4. Logging

### 4.1 Structured Log Format

```json
{
  "timestamp": "2025-01-15T10:00:00.123Z",
  "level": "INFO",
  "service": "payment-service",
  "version": "1.2.3",
  "trace_id": "abc123def456",
  "span_id": "span789",
  "correlation_id": "corr_01HXYZ",
  "message": "Transfer completed successfully",
  "context": {
    "transaction_id": "txn_01HGHI456789012",
    "from_account": "acc_01HABC***321",
    "to_account": "acc_01HDEF***789",
    "amount": "1000000.00",
    "currency": "VND",
    "duration_ms": 145
  },
  "kubernetes": {
    "pod": "payment-service-7b9d6f4-x2k9p",
    "namespace": "omniledger-core",
    "node": "ip-10-0-1-42"
  }
}
```

### 4.2 Log Levels

| Level | Usage | Example |
|-------|-------|---------|
| ERROR | Unexpected failures, system errors | Database connection failed, unhandled exception |
| WARN | Expected failures, degradation | Circuit breaker opened, retry attempted |
| INFO | Significant business operations | Transfer completed, customer created, loan approved |
| DEBUG | Detailed operational data | Request/response bodies, cache hit/miss |
| TRACE | Very verbose (dev only) | SQL queries, full event payloads |

### 4.3 Mandatory Log Context

Every log entry MUST include:
- `trace_id` (from distributed tracing)
- `correlation_id` (business correlation)
- `service` (originating service)
- `timestamp` (ISO 8601 with timezone)

### 4.4 Sensitive Data Rules

| Data | Handling | Example |
|------|----------|---------|
| Account numbers | Mask middle digits | `8686***0013` |
| Card numbers | Show last 4 only | `****1234` |
| Phone numbers | Mask middle | `+849***4567` |
| Email | Mask domain user | `n***a@email.com` |
| Passwords | NEVER log | `[REDACTED]` |
| OTP codes | NEVER log | `[REDACTED]` |
| Balances | Log as-is (internal only) | `5000000.00` |

### 4.5 Log Retention

| Environment | Retention | Storage |
|-------------|-----------|---------|
| Production | 90 days (hot) + 1 year (warm) + 7 years (cold/audit) | ELK → S3 Glacier |
| Staging | 30 days | ELK |
| Development | 7 days | ELK |

---

## 5. Distributed Tracing

### 5.1 Trace Propagation

```
Client Request
    │
    ▼ (trace_id generated at API Gateway)
┌─────────────┐
│ API Gateway │ span: gateway.request
└──────┬──────┘
       │
       ▼
┌─────────────┐
│    BFF      │ span: bff.transfer
└──────┬──────┘
       │
       ├──────────────────────────────┐
       ▼                              ▼
┌─────────────┐              ┌─────────────┐
│ Payment Svc │              │ Fraud Check │
│             │              │ (parallel)  │
└──────┬──────┘              └─────────────┘
       │
       ├──────────────────────────────┐
       ▼                              ▼
┌─────────────┐              ┌─────────────┐
│ Account Svc │              │ Account Svc │
│ (debit)     │              │ (credit)    │
└──────┬──────┘              └──────┬──────┘
       │                             │
       ▼                             ▼
┌─────────────┐              ┌─────────────┐
│ PostgreSQL  │              │ PostgreSQL  │
│ (query)     │              │ (query)     │
└─────────────┘              └─────────────┘
```

### 5.2 Trace Sampling Strategy

| Environment | Rate | Reason |
|-------------|------|--------|
| Development | 100% | Full visibility for debugging |
| Staging | 100% | Catch all issues |
| Production (normal) | 10% | Cost control |
| Production (errors) | 100% | Always trace failures |
| Production (slow) | 100% | Always trace > P95 latency |

### 5.3 Span Naming Convention

```
{service}.{operation_type}.{operation}

Examples:
├── payment-service.http.POST_transfer
├── payment-service.grpc.DebitAccount
├── payment-service.kafka.publish_event
├── payment-service.db.query_transaction
├── account-service.http.GET_balance
├── account-service.db.update_balance
└── notification-service.external.send_sms
```

---

## 6. Alerting

### 6.1 Alert Severity Levels

| Severity | Response Time | Notification | Example |
|----------|--------------|--------------|---------|
| P1 - Critical | < 5 min | PagerDuty (page) + Slack + Phone | System down, data loss risk |
| P2 - High | < 15 min | PagerDuty (page) + Slack | Degraded service, high error rate |
| P3 - Medium | < 1 hour | Slack channel | Performance degradation, approaching limits |
| P4 - Low | Next business day | Slack + Ticket | Non-urgent operational issues |

### 6.2 Alert Rules

#### Infrastructure Alerts

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| PodCrashLooping | restart_count > 5 in 10min | P2 | Check logs, recent deployment |
| HighMemoryUsage | memory > 90% for 5min | P3 | Check for leaks, scale up |
| HighCPUUsage | CPU > 85% for 10min | P3 | Scale up, check hot paths |
| DiskSpaceLow | disk > 85% | P3 | Clean up, expand volume |
| NodeNotReady | node status != Ready for 5min | P2 | Check node, drain workloads |

#### Application Alerts

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| HighErrorRate | 5xx > 1% for 2min | P1 | Check recent deploy, rollback |
| HighLatency | P95 > 500ms for 5min | P2 | Check DB, external deps |
| PaymentFailureSpike | payment failures > 5% for 2min | P1 | Check Account Service, NAPAS |
| AuthServiceDown | auth health check fails 3x | P1 | All logins affected, immediate fix |
| KafkaConsumerLag | lag > 10,000 messages for 5min | P2 | Scale consumers, check processing |
| CircuitBreakerOpen | any circuit breaker opened | P2 | Check downstream service |
| DatabaseReplicationLag | lag > 5s for 3min | P2 | Check network, replica health |

#### Business Alerts

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| FraudSpike | fraud alerts > 10x baseline in 1h | P2 | Compliance review, possible attack |
| UnusualTransferVolume | transfer volume > 3x baseline | P3 | Verify legitimate (salary day?) |
| KYCQueueBacklog | pending KYC > 500 for 1h | P3 | Add reviewers, check automation |
| LoanDefaultSpike | new defaults > 2x baseline | P3 | Review portfolio, credit model |

### 6.3 Alert Routing

```yaml
# Alertmanager configuration
route:
  receiver: 'default-slack'
  group_by: ['alertname', 'service']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
      repeat_interval: 5m
    - match:
        severity: high
      receiver: 'pagerduty-high'
      repeat_interval: 15m
    - match:
        severity: medium
      receiver: 'slack-engineering'
      repeat_interval: 1h
    - match:
        team: compliance
      receiver: 'slack-compliance'
```

---

## 7. Dashboards

### 7.1 Executive Dashboard
- Total transaction volume (real-time)
- Revenue (daily/monthly)
- Active customers
- System availability (current month)
- Error budget remaining

### 7.2 Operations Dashboard
- Request rate by service (chart)
- Error rate by service (chart)
- Latency P50/P95/P99 by service
- Kafka consumer lag
- Database connections
- Pod count and scaling events

### 7.3 Payment Operations Dashboard
- Transactions per second (real-time)
- Transfer success/failure rate
- Average transfer completion time
- NAPAS/SWIFT gateway status
- Payment by channel (web/mobile/api)
- Top failure reasons

### 7.4 Security Dashboard
- Login attempts (success/failure)
- MFA verification rate
- Account lockouts
- Fraud detection alerts
- Suspicious activity map
- Active sessions count

### 7.5 SLO Dashboard
- SLO compliance (per service, current month)
- Error budget consumption
- Burn rate chart
- SLO violations history
- Time to recover from SLO breach

---

## 8. Incident Management

### 8.1 Incident Severity

| Level | Impact | Example | Response |
|-------|--------|---------|----------|
| SEV-1 | System-wide outage, data at risk | Payment system completely down | All hands, war room |
| SEV-2 | Major feature degraded | Transfers delayed > 5 min | On-call + backup |
| SEV-3 | Minor feature impacted | Notifications delayed | On-call investigates |
| SEV-4 | Cosmetic/minor issue | Dashboard chart not loading | Next business day |

### 8.2 Incident Response Process

```
Detection (automated alert or customer report)
    │
    ▼
Triage (on-call engineer, < 5 min)
    │ Classify severity (SEV-1 to SEV-4)
    ▼
Mitigation (stop the bleeding)
    │ Rollback? Scale? Circuit break? Feature flag?
    ▼
Communication (status page update)
    │ Internal Slack + external status page
    ▼
Resolution (fix the root cause)
    │ Deploy fix or permanent workaround
    ▼
Post-mortem (within 48 hours for SEV-1/2)
    │ Timeline, root cause, action items
    ▼
Follow-up (track action items to completion)
```

### 8.3 On-Call Rotation

| Team | Coverage | Escalation |
|------|----------|-----------|
| Platform/SRE | 24/7 | → Engineering Manager → VP Eng |
| Payment Squad | 24/7 | → Squad Lead → Engineering Manager |
| Security | 24/7 | → CISO |
| Other squads | Business hours + on-call | → Platform SRE for off-hours |

### 8.4 Runbooks (Summary)

| Scenario | Key Steps |
|----------|-----------|
| Service high error rate | 1. Check recent deploys, 2. Check dependencies, 3. Rollback if needed |
| Database connection exhausted | 1. Kill idle connections, 2. Scale connection pool, 3. Check for leaks |
| Kafka consumer lag | 1. Check consumer health, 2. Scale consumer group, 3. Check message size |
| Payment gateway timeout | 1. Check NAPAS status, 2. Enable circuit breaker, 3. Queue transfers |
| Memory leak detected | 1. Capture heap dump, 2. Rolling restart, 3. Investigate dump |
| DDoS detected | 1. Enable WAF rules, 2. Increase rate limits, 3. Block IPs at CDN |

---

## 9. Health Checks

### Standard Health Endpoints (all services)

```
GET /health/live    → Liveness probe (is the process alive?)
GET /health/ready   → Readiness probe (can it serve traffic?)
GET /metrics        → Prometheus metrics endpoint
```

### Readiness Check Components

| Service | Checks |
|---------|--------|
| All | Database connection, Kafka connection |
| Payment | + NAPAS connectivity, Redis |
| Auth | + Keycloak connectivity, Redis |
| Notification | + FCM/Twilio/SendGrid connectivity |
| Card | + Card processor connectivity |
| KYC | + OCR/Face match provider connectivity |

### Health Response

```json
{
  "status": "UP",
  "checks": {
    "database": { "status": "UP", "latency_ms": 3 },
    "kafka": { "status": "UP", "consumer_lag": 12 },
    "redis": { "status": "UP", "latency_ms": 1 },
    "napas": { "status": "UP", "latency_ms": 45 }
  },
  "version": "1.2.3",
  "uptime_seconds": 86400
}
```
