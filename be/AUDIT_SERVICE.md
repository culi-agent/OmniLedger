# Audit Service

## Overview

The Audit Service provides immutable audit logging for all system activities, supporting regulatory compliance, forensic analysis, and operational monitoring.

## Bounded Context

- **Aggregate Root**: AuditLog
- **Entities**: AuditEvent, AuditQuery
- **Value Objects**: EventId, Actor, Resource, Action
- **Domain Events**: (Consumer only - does not publish events)

## API Endpoints (Admin Only)

| Method | Path | Description |
|--------|------|-------------|
| GET | /v1/audit/logs | Search audit logs |
| GET | /v1/audit/logs/{id} | Get specific log entry |
| GET | /v1/audit/logs/export | Export logs (CSV/PDF) |
| GET | /v1/audit/reports/activity | Activity report |
| GET | /v1/audit/reports/compliance | Compliance report |

## Audit Event Schema

```json
{
  "event_id": "aud_01HABCDEF123456",
  "event_type": "ACCOUNT_DEBIT",
  "severity": "INFO",
  "timestamp": "2025-01-15T10:00:00.123Z",
  "actor": {
    "type": "CUSTOMER",
    "id": "cust_01HXYZ123456789",
    "ip_address": "203.113.xxx.xxx",
    "user_agent": "OmniLedger-iOS/2.1.0",
    "device_id": "dev_01HMNOP",
    "session_id": "sess_01HABCDEF"
  },
  "resource": {
    "type": "ACCOUNT",
    "id": "acc_01HABC987654321",
    "service": "payment-service"
  },
  "action": "DEBIT",
  "result": "SUCCESS",
  "changes": {
    "before": { "balance": "5000000.00" },
    "after": { "balance": "4000000.00" }
  },
  "metadata": {
    "transaction_id": "txn_01HGHI456789012",
    "correlation_id": "req_01HXYZ",
    "amount": "1000000",
    "description": "Transfer to savings"
  }
}
```

## Event Categories

| Category | Events | Retention |
|----------|--------|-----------|
| Security | Login, MFA, password changes | 7 years |
| Financial | Transactions, balance changes | 10 years |
| Customer | Profile updates, KYC changes | 7 years |
| System | Config changes, deployments | 3 years |
| Admin | Operator actions, overrides | 10 years |

## Business Rules

1. Audit logs are IMMUTABLE - no update or delete
2. All events must include actor, action, resource, timestamp
3. Sensitive data (PII) masked in logs
4. Logs encrypted at rest (AES-256)
5. Access to audit logs requires COMPLIANCE_OFFICER or SYSTEM_ADMIN role
6. Export requires two-person approval
7. Retention policies enforced automatically (TTL)

## Data Storage

- **Hot storage** (< 90 days): MongoDB with full-text search
- **Warm storage** (90 days - 1 year): Elasticsearch
- **Cold storage** (1+ years): S3 Glacier with encryption

## Compliance Reports

| Report | Frequency | Audience |
|--------|-----------|----------|
| Transaction Activity | Daily | Operations |
| Suspicious Activity (SAR) | Real-time | Compliance |
| Access Audit | Weekly | Security |
| Data Access Log | Monthly | DPO |
| Regulatory Filing | Quarterly | Legal |

## Event Consumption

Subscribes to ALL service events via Kafka topics:
- `omniledger.*.events` (wildcard subscription)
- Filters and enriches before storage
- De-duplication via event_id

## Dependencies

- **Downstream**: MongoDB, Elasticsearch, S3
- **Upstream**: All services (event consumption)
