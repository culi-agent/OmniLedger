# OmniLedger - Error Handling Strategy

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-EH-001 |
| Version | 1.0 |
| Status | Draft |

---

## 1. Error Response Format

### Standard Error Response
```json
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Account balance is insufficient for this transaction",
    "category": "BUSINESS",
    "severity": "WARNING",
    "details": [
      {
        "field": "amount",
        "reason": "Requested amount exceeds available balance",
        "metadata": {
          "available_balance": "1000000.00",
          "requested_amount": "1500000.00",
          "currency": "VND"
        }
      }
    ],
    "request_id": "req_550e8400-e29b-41d4-a716-446655440000",
    "trace_id": "trace_7f4e3c2a-1234-5678-abcd-ef0123456789",
    "timestamp": "2025-01-15T10:30:00.123Z",
    "documentation_url": "https://docs.omniledger.io/errors/INSUFFICIENT_FUNDS"
  }
}
```

### Validation Error Response (Multiple Fields)
```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Request contains invalid fields",
    "category": "VALIDATION",
    "severity": "WARNING",
    "details": [
      {
        "field": "email",
        "reason": "Invalid email format",
        "value": "invalid@"
      },
      {
        "field": "phone",
        "reason": "Phone number must start with +84",
        "value": "0901234567"
      },
      {
        "field": "date_of_birth",
        "reason": "Must be at least 18 years old",
        "value": "2010-01-01"
      }
    ],
    "request_id": "req_abc123",
    "timestamp": "2025-01-15T10:30:00Z"
  }
}
```

---

## 2. Error Categories

| Category | HTTP Range | Description | User Action |
|----------|-----------|-------------|-------------|
| VALIDATION | 400 | Input validation failure | Fix input and retry |
| AUTHENTICATION | 401 | Identity not verified | Re-authenticate |
| AUTHORIZATION | 403 | Insufficient permissions | Contact support |
| BUSINESS | 400/409/422 | Business rule violation | Follow guidance |
| NOT_FOUND | 404 | Resource doesn't exist | Check identifier |
| RATE_LIMIT | 429 | Too many requests | Wait and retry |
| SYSTEM | 500 | Internal system error | Retry later |
| EXTERNAL | 502/503 | External service failure | Retry later |
| TIMEOUT | 504 | Operation timed out | Check status, retry |

---

## 3. Error Code Catalog

### 3.1 Authentication Errors (AUTH_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| AUTH_INVALID_CREDENTIALS | 401 | Invalid email/phone or password | Check credentials |
| AUTH_TOKEN_EXPIRED | 401 | Access token has expired | Refresh token |
| AUTH_TOKEN_INVALID | 401 | Token is malformed or tampered | Re-login |
| AUTH_REFRESH_EXPIRED | 401 | Refresh token has expired | Re-login |
| AUTH_MFA_REQUIRED | 403 | MFA verification required | Complete MFA |
| AUTH_MFA_INVALID | 401 | Invalid MFA code | Enter correct code |
| AUTH_MFA_EXPIRED | 401 | MFA code has expired | Request new code |
| AUTH_ACCOUNT_LOCKED | 403 | Account locked due to failed attempts | Wait 30 min or contact support |
| AUTH_SESSION_EXPIRED | 401 | Session expired due to inactivity | Re-login |
| AUTH_DEVICE_UNKNOWN | 403 | Unrecognized device, verification required | Verify new device |
| AUTH_BIOMETRIC_FAILED | 401 | Biometric verification failed | Use PIN/password |
| AUTH_PASSWORD_EXPIRED | 403 | Password must be changed | Change password |

### 3.2 Customer Errors (CUST_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| CUST_NOT_FOUND | 404 | Customer not found | Check customer ID |
| CUST_DUPLICATE_EMAIL | 409 | Email already registered | Use different email or login |
| CUST_DUPLICATE_PHONE | 409 | Phone number already registered | Use different phone or login |
| CUST_UNDERAGE | 400 | Customer must be at least 18 years old | Cannot proceed |
| CUST_SUSPENDED | 403 | Customer account is suspended | Contact support |
| CUST_CLOSED | 403 | Customer account is closed | Cannot reactivate |
| CUST_KYC_REQUIRED | 403 | KYC verification required for this operation | Complete KYC |
| CUST_KYC_LEVEL_INSUFFICIENT | 403 | Higher KYC level required | Upgrade KYC |
| CUST_PROFILE_RATE_LIMITED | 429 | Too many profile updates | Wait 1 hour |

### 3.3 Account Errors (ACC_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| ACC_NOT_FOUND | 404 | Account not found | Check account ID |
| ACC_INACTIVE | 403 | Account is not active | Contact support |
| ACC_FROZEN | 403 | Account is frozen, debit operations blocked | Contact support |
| ACC_CLOSED | 403 | Account is closed | Cannot use |
| ACC_MAX_REACHED | 400 | Maximum number of accounts reached (10) | Close an account first |
| ACC_MIN_BALANCE | 400 | Operation would breach minimum balance | Adjust amount |
| ACC_CLOSURE_BLOCKED | 400 | Cannot close: pending transactions/balance | Resolve blockers first |
| ACC_INSUFFICIENT_FUNDS | 400 | Insufficient available balance | Top up or reduce amount |
| ACC_CURRENCY_MISMATCH | 400 | Currency mismatch between accounts | Use same currency or FX |

### 3.4 Payment Errors (PAY_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| PAY_INSUFFICIENT_FUNDS | 400 | Insufficient funds for transfer + fee | Top up account |
| PAY_DAILY_LIMIT_EXCEEDED | 400 | Daily transaction limit exceeded | Wait until tomorrow |
| PAY_MONTHLY_LIMIT_EXCEEDED | 400 | Monthly transaction limit exceeded | Wait until next month |
| PAY_PER_TXN_LIMIT | 400 | Amount exceeds per-transaction limit | Split into smaller amounts |
| PAY_INVALID_BENEFICIARY | 400 | Beneficiary account not found or invalid | Check details |
| PAY_BENEFICIARY_FROZEN | 400 | Beneficiary account cannot receive funds | Contact beneficiary |
| PAY_DUPLICATE_DETECTED | 409 | Similar transaction detected within 5 min | Confirm if intentional |
| PAY_SANCTIONS_HIT | 403 | Transfer blocked: sanctions screening match | Contact compliance |
| PAY_FRAUD_BLOCKED | 403 | Transaction blocked: high fraud risk | Contact support |
| PAY_FX_RATE_EXPIRED | 400 | FX rate has expired, refresh required | Get new quote |
| PAY_CUTOFF_TIME | 400 | Past cut-off time for this transfer type | Try tomorrow or use alternative |
| PAY_IDEMPOTENCY_CONFLICT | 409 | Different request with same idempotency key | Use new key |
| PAY_PROCESSING | 202 | Transfer is being processed | Check status later |
| PAY_NAPAS_UNAVAILABLE | 503 | NAPAS network temporarily unavailable | Retry in 5 min |
| PAY_SWIFT_UNAVAILABLE | 503 | SWIFT network temporarily unavailable | Retry later |
| PAY_REVERSAL_FAILED | 500 | Automatic reversal failed, manual intervention required | Contact support |

### 3.5 Card Errors (CARD_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| CARD_NOT_FOUND | 404 | Card not found | Check card ID |
| CARD_MAX_REACHED | 400 | Maximum active cards reached (5) | Close a card |
| CARD_BLOCKED | 403 | Card is blocked | Unblock via app |
| CARD_EXPIRED | 403 | Card has expired | Request replacement |
| CARD_INACTIVE | 403 | Card not yet activated | Activate first |
| CARD_PIN_LOCKED | 403 | Card blocked: too many wrong PIN attempts | Reset PIN via app |
| CARD_LIMIT_EXCEEDED | 400 | Spending limit exceeded | Wait or increase limit |
| CARD_INTL_DISABLED | 403 | International transactions disabled | Enable in settings |
| CARD_ONLINE_DISABLED | 403 | Online transactions disabled | Enable in settings |
| CARD_LINKED_ACC_FROZEN | 403 | Linked account is frozen | Unfreeze account first |

### 3.6 Loan Errors (LOAN_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| LOAN_INELIGIBLE | 400 | Customer does not meet loan eligibility | Check requirements |
| LOAN_MAX_ACTIVE | 400 | Maximum active loans reached (3) | Repay existing loan |
| LOAN_DTI_EXCEEDED | 400 | Debt-to-income ratio exceeds 60% | Reduce existing debt |
| LOAN_AMOUNT_EXCEEDED | 400 | Requested amount exceeds maximum eligible | Reduce amount |
| LOAN_CREDIT_REJECTED | 400 | Credit score below minimum threshold | Improve credit history |
| LOAN_TERM_INVALID | 400 | Loan term outside allowed range | Select valid term |
| LOAN_ALREADY_PAID | 409 | Installment already paid | No action needed |
| LOAN_PREPAY_MIN | 400 | Prepayment below minimum (1 EMI) | Increase amount |

### 3.7 KYC Errors (KYC_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| KYC_DOCUMENT_EXPIRED | 400 | Document expired more than 30 days | Upload valid document |
| KYC_DOCUMENT_UNREADABLE | 400 | Cannot read document, poor quality | Upload clearer image |
| KYC_FACE_MISMATCH | 400 | Face does not match document photo | Try again or contact support |
| KYC_LIVENESS_FAILED | 400 | Liveness check failed | Ensure good lighting, try again |
| KYC_SANCTIONS_HIT | 403 | Sanctions list match detected | Account blocked, contact compliance |
| KYC_ALREADY_VERIFIED | 409 | KYC level already at requested level | No action needed |
| KYC_MAX_ATTEMPTS | 429 | Maximum verification attempts reached | Contact support |
| KYC_DEADLINE_EXPIRED | 403 | KYC completion deadline passed, account suspended | Complete KYC to reactivate |

### 3.8 System Errors (SYS_xxx)

| Code | HTTP | Message | Resolution |
|------|------|---------|-----------|
| SYS_INTERNAL_ERROR | 500 | An internal error occurred | Retry later |
| SYS_SERVICE_UNAVAILABLE | 503 | Service temporarily unavailable | Retry in 30s |
| SYS_TIMEOUT | 504 | Operation timed out | Check status, retry |
| SYS_DATABASE_ERROR | 500 | Database operation failed | Retry later |
| SYS_KAFKA_ERROR | 500 | Event publishing failed | Retry later |
| SYS_RATE_LIMITED | 429 | Too many requests | Wait per Retry-After header |
| SYS_MAINTENANCE | 503 | System under maintenance | Try later |
| SYS_VERSION_CONFLICT | 409 | Resource was modified by another request | Refresh and retry |
| SYS_CIRCUIT_OPEN | 503 | External service circuit breaker open | Wait 30s, retry |

---

## 4. Error Handling Strategy by Layer

### 4.1 API Gateway (Kong)
```
├── Rate limit exceeded → 429 + Retry-After header
├── Invalid API key → 401
├── Request too large → 413
├── Malformed request → 400
└── Backend timeout → 504
```

### 4.2 BFF Layer
```
├── Request validation → 400 (VALIDATION_FAILED)
├── Auth token invalid → 401 (redirect to login)
├── Service call fails:
│   ├── Timeout → 504 with retry guidance
│   ├── 4xx from service → pass through to client
│   └── 5xx from service → 500 with generic message
└── Aggregate response partial failure → 200 with degraded data + warnings
```

### 4.3 Service Layer
```
├── Domain validation → throw BusinessException
├── Entity not found → throw NotFoundException
├── Concurrency conflict → throw ConflictException
├── External service failure:
│   ├── Circuit breaker OPEN → throw ServiceUnavailableException
│   ├── Timeout → retry once, then throw TimeoutException
│   └── Error response → throw ExternalServiceException
└── Unexpected error → throw InternalException + alert
```

### 4.4 Data Layer
```
├── Connection failure → retry with backoff (3 attempts)
├── Deadlock → retry once
├── Constraint violation → throw BusinessException (meaningful message)
├── Query timeout → throw TimeoutException
└── Connection pool exhausted → circuit breaker + alert
```

---

## 5. Error Handling Patterns

### 5.1 Retry Strategy
```
Retryable errors:
├── Network timeout
├── 503 Service Unavailable
├── 429 Rate Limited (respect Retry-After)
├── Database connection lost
└── Kafka publish failure

Non-retryable errors:
├── 400 Bad Request
├── 401 Unauthorized
├── 403 Forbidden
├── 404 Not Found
├── 409 Conflict (business)
└── 422 Unprocessable Entity
```

### 5.2 Circuit Breaker States
```
CLOSED (normal operation)
  │ failure_count >= threshold (5)
  ▼
OPEN (all requests fail-fast)
  │ after timeout (30s)
  ▼
HALF-OPEN (allow 1 test request)
  │ success → CLOSED
  │ failure → OPEN (reset timeout)
```

### 5.3 Graceful Degradation

| Scenario | Degraded Behavior |
|----------|-------------------|
| Notification service down | Queue notifications, transactions still proceed |
| FX rate feed down | Use last known rate + extended spread |
| Audit service down | Buffer events locally, flush when restored |
| KYC provider down | Queue verifications, notify "under review" |
| Sanctions service down | BLOCK all international transfers (fail-secure) |
| Report service down | Core banking operations unaffected |

### 5.4 Dead Letter Queue (DLQ) Handling
```
Event processing fails → retry 3 times → move to DLQ
                                              │
DLQ monitoring:                               ▼
├── Alert if DLQ depth > 100              ┌────────┐
├── Manual review for business events     │  DLQ   │
├── Auto-retry for transient errors       └────┬───┘
└── Escalate unresolvable to engineering       │
                                               ▼
                                         Manual Resolution
                                         or Replay after fix
```

---

## 6. Client-Side Error Handling

### 6.1 Error Display Strategy

| Category | Display | Action Offered |
|----------|---------|---------------|
| Validation | Inline field errors (red) | Highlight field, show fix |
| Business | Toast/modal with clear message | Guide to resolution |
| Auth | Redirect to login | Auto-redirect after 3s |
| Rate Limit | Toast with wait time | Disable button for duration |
| System (5xx) | Generic "Something went wrong" | Retry button |
| Network | "No connection" banner | Auto-retry when online |

### 6.2 Error Messages (User-Facing)

| Internal Code | User Message (Vietnamese) | User Message (English) |
|--------------|--------------------------|----------------------|
| ACC_INSUFFICIENT_FUNDS | Số dư không đủ để thực hiện giao dịch | Insufficient balance for this transaction |
| PAY_DAILY_LIMIT_EXCEEDED | Bạn đã vượt hạn mức giao dịch trong ngày | Daily transaction limit exceeded |
| AUTH_ACCOUNT_LOCKED | Tài khoản đã bị khóa. Vui lòng thử lại sau 30 phút | Account locked. Please try again in 30 minutes |
| CARD_BLOCKED | Thẻ đã bị khóa. Vui lòng mở khóa trong cài đặt thẻ | Card is blocked. Please unblock in card settings |
| SYS_INTERNAL_ERROR | Đã xảy ra lỗi. Vui lòng thử lại sau | Something went wrong. Please try again later |
| PAY_FRAUD_BLOCKED | Giao dịch bị từ chối vì lý do bảo mật | Transaction declined for security reasons |

---

## 7. Monitoring & Alerting for Errors

### 7.1 Error Rate Thresholds

| Metric | Warning | Critical | Action |
|--------|---------|----------|--------|
| 5xx rate (per service) | > 0.1% | > 1% | Page on-call |
| 4xx rate (per endpoint) | > 10% | > 25% | Investigate |
| DLQ depth | > 50 | > 200 | Page on-call |
| Circuit breakers open | 1 service | 3+ services | Incident |
| Error spike (sudden) | 5x baseline | 10x baseline | Auto-scale + alert |

### 7.2 Error Tracking
- **Tool**: Sentry (application errors)
- **Grouping**: By error code + stack trace
- **Alerting**: Slack + PagerDuty for P1/P2
- **Dashboard**: Real-time error rate by service/endpoint
