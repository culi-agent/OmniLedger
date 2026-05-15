# OmniLedger - Event Catalog

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-EC-001 |
| Version | 1.0 |
| Status | Draft |

---

## 1. Event Architecture Overview

### Event Types

| Type | Purpose | Example |
|------|---------|---------|
| **Domain Event** | Fact that happened in a bounded context | `PaymentCompleted` |
| **Integration Event** | Cross-service communication | `CustomerVerified` (consumed by Account) |
| **Command** | Request for action (async) | `SendNotification` |

### Event Envelope (Standard Schema)

```json
{
  "event_id": "evt_01HABCDEF123456",
  "event_type": "omniledger.payment.payment_completed",
  "aggregate_type": "Transaction",
  "aggregate_id": "txn_01HGHI456789012",
  "version": 1,
  "timestamp": "2025-01-15T10:00:00.123Z",
  "correlation_id": "corr_01HXYZ",
  "causation_id": "cmd_01HABC",
  "source": "payment-service",
  "data": { ... },
  "metadata": {
    "user_id": "cust_01HXYZ123456789",
    "session_id": "sess_01HABCDEF",
    "schema_version": "1.0.0"
  }
}
```

### Kafka Topic Naming Convention
```
omniledger.{domain}.{event_category}

Examples:
├── omniledger.customer.events
├── omniledger.account.events
├── omniledger.payment.events
├── omniledger.payment.commands
├── omniledger.card.events
├── omniledger.loan.events
├── omniledger.auth.events
├── omniledger.kyc.events
├── omniledger.notification.commands
└── omniledger.audit.events
```

### Partitioning Strategy

| Topic | Partition Key | Reason |
|-------|--------------|--------|
| customer.events | customer_id | Order per customer |
| account.events | account_id | Order per account |
| payment.events | transaction_id | Order per transaction |
| card.events | card_id | Order per card |
| loan.events | loan_id | Order per loan |
| auth.events | user_id | Order per user |
| notification.commands | customer_id | Prevent duplicate delivery |

---

## 2. Customer Service Events

### Topic: `omniledger.customer.events`

#### CustomerCreated

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Unique customer identifier |
| type | enum | INDIVIDUAL, CORPORATE |
| email | string | Customer email |
| phone | string | Customer phone |
| status | enum | PENDING_VERIFICATION |
| created_at | timestamp | Creation time |

```json
{
  "event_type": "omniledger.customer.customer_created",
  "data": {
    "customer_id": "cust_01HXYZ123456789",
    "type": "INDIVIDUAL",
    "first_name": "Nguyen",
    "last_name": "Van A",
    "email": "nguyen.a@email.com",
    "phone": "+84901234567",
    "status": "PENDING_VERIFICATION"
  }
}
```

**Consumers**: Notification Service (welcome email), Audit Service

---

#### CustomerVerified

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Customer identifier |
| verification_type | enum | EMAIL, PHONE, BOTH |
| new_status | enum | VERIFIED |

**Consumers**: Account Service (allow account opening), Notification Service

---

#### CustomerUpdated

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Customer identifier |
| changed_fields | array | List of changed field names |
| changes | object | Before/after values (masked PII) |

**Consumers**: Audit Service, Notification Service (security alert if sensitive fields)

---

#### CustomerSuspended

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Customer identifier |
| reason | enum | KYC_EXPIRED, COMPLIANCE, FRAUD, COURT_ORDER |
| suspended_by | string | Actor who suspended |

**Consumers**: Account Service (freeze all accounts), Card Service (block cards), Payment Service (reject payments), Notification Service

---

## 3. Account Service Events

### Topic: `omniledger.account.events`

#### AccountOpened

| Field | Type | Description |
|-------|------|-------------|
| account_id | string | Account identifier |
| customer_id | string | Owning customer |
| account_number | string | 16-digit account number |
| type | enum | SAVINGS, CHECKING, FIXED_DEPOSIT |
| currency | string | ISO 4217 code |
| initial_balance | decimal | Opening balance |

```json
{
  "event_type": "omniledger.account.account_opened",
  "data": {
    "account_id": "acc_01HABC987654321",
    "customer_id": "cust_01HXYZ123456789",
    "account_number": "8686001100000013",
    "type": "SAVINGS",
    "currency": "VND",
    "initial_balance": "5000000.00",
    "interest_rate": "4.5000"
  }
}
```

**Consumers**: Notification Service, Audit Service, Report Service

---

#### BalanceUpdated

| Field | Type | Description |
|-------|------|-------------|
| account_id | string | Account identifier |
| previous_balance | decimal | Balance before |
| new_balance | decimal | Balance after |
| change_amount | decimal | Difference |
| change_type | enum | DEBIT, CREDIT |
| reference_id | string | Causing transaction ID |

**Consumers**: Notification Service (threshold alerts), Cache Invalidation

---

#### AccountFrozen

| Field | Type | Description |
|-------|------|-------------|
| account_id | string | Account identifier |
| customer_id | string | Account owner |
| reason | enum | FRAUD, COMPLIANCE, CUSTOMER_REQUEST, COURT_ORDER |
| frozen_by | string | Actor (operator ID or system) |

**Consumers**: Card Service (block linked cards), Payment Service (reject debits), Notification Service

---

#### AccountClosed

| Field | Type | Description |
|-------|------|-------------|
| account_id | string | Account identifier |
| customer_id | string | Account owner |
| closed_by | enum | CUSTOMER, ADMIN, SYSTEM |
| final_balance | decimal | Balance at closure (should be 0) |

**Consumers**: Card Service (deactivate linked cards), Report Service, Notification Service, Audit Service

---

## 4. Payment Service Events

### Topic: `omniledger.payment.events`

#### PaymentInitiated

| Field | Type | Description |
|-------|------|-------------|
| transaction_id | string | Transaction identifier |
| type | enum | INTERNAL, EXTERNAL_NAPAS, EXTERNAL_CITAD, INTERNATIONAL, BILL_PAYMENT |
| from_account_id | string | Source account |
| to_account_id | string | Destination (internal) or null |
| beneficiary | object | External beneficiary details |
| amount | decimal | Transfer amount |
| currency | string | Transaction currency |
| fee | decimal | Calculated fee |

```json
{
  "event_type": "omniledger.payment.payment_initiated",
  "data": {
    "transaction_id": "txn_01HGHI456789012",
    "type": "INTERNAL",
    "from_account_id": "acc_01HABC987654321",
    "to_account_id": "acc_01HDEF123456789",
    "amount": "1000000.00",
    "currency": "VND",
    "fee": "0.00",
    "reference_number": "TXN20250115100000001",
    "channel": "MOBILE_APP"
  }
}
```

**Consumers**: Fraud Service (risk scoring), Audit Service

---

#### PaymentCompleted

| Field | Type | Description |
|-------|------|-------------|
| transaction_id | string | Transaction identifier |
| reference_number | string | Public reference |
| amount | decimal | Amount transferred |
| fee | decimal | Fee charged |
| from_balance_after | decimal | Source account balance after |
| completed_at | timestamp | Completion time |

**Consumers**: Notification Service (both parties), Audit Service, Report Service

---

#### PaymentFailed

| Field | Type | Description |
|-------|------|-------------|
| transaction_id | string | Transaction identifier |
| failure_code | string | Error code |
| failure_reason | string | Human-readable reason |
| refunded | boolean | Whether source was refunded |
| failed_at | timestamp | Failure time |

**Consumers**: Notification Service (sender), Audit Service

---

#### PaymentReversed

| Field | Type | Description |
|-------|------|-------------|
| original_transaction_id | string | Original transaction |
| reversal_transaction_id | string | Reversal transaction |
| reason | enum | FRAUD, ERROR, CUSTOMER_REQUEST, COMPLIANCE |
| reversed_by | string | Actor initiating reversal |
| amount | decimal | Reversed amount |

**Consumers**: Account Service, Notification Service, Audit Service

---

## 5. Card Service Events

### Topic: `omniledger.card.events`

#### CardIssued

| Field | Type | Description |
|-------|------|-------------|
| card_id | string | Card identifier |
| customer_id | string | Card owner |
| linked_account_id | string | Linked account |
| type | enum | DEBIT, CREDIT, PREPAID |
| variant | enum | PHYSICAL, VIRTUAL |
| brand | enum | VISA, MASTERCARD |
| last_four | string | Last 4 digits |
| expiry_month | int | Expiry month |
| expiry_year | int | Expiry year |

**Consumers**: Notification Service, Audit Service

---

#### CardBlocked

| Field | Type | Description |
|-------|------|-------------|
| card_id | string | Card identifier |
| customer_id | string | Card owner |
| reason | enum | LOST, STOLEN, SUSPICIOUS, PIN_LOCKED, ACCOUNT_FROZEN, CUSTOMER_REQUEST |
| blocked_by | enum | CUSTOMER, SYSTEM, OPERATOR |

**Consumers**: Notification Service, Audit Service, Fraud Service

---

#### CardTransactionProcessed

| Field | Type | Description |
|-------|------|-------------|
| card_transaction_id | string | Card transaction ID |
| card_id | string | Card used |
| amount | decimal | Transaction amount |
| currency | string | Transaction currency |
| merchant_name | string | Merchant name |
| merchant_category | string | MCC code |
| type | enum | PURCHASE, ATM_WITHDRAWAL, REFUND |
| status | enum | AUTHORIZED, DECLINED, SETTLED |
| auth_code | string | Authorization code |

**Consumers**: Notification Service (real-time alert), Fraud Service, Audit Service

---

## 6. Loan Service Events

### Topic: `omniledger.loan.events`

#### LoanApplicationSubmitted

| Field | Type | Description |
|-------|------|-------------|
| application_id | string | Application identifier |
| customer_id | string | Applicant |
| type | enum | PERSONAL, HOME, AUTO, BUSINESS |
| amount | decimal | Requested amount |
| term_months | int | Requested term |

**Consumers**: Notification Service, Audit Service

---

#### LoanApproved

| Field | Type | Description |
|-------|------|-------------|
| loan_id | string | Loan identifier |
| application_id | string | Source application |
| customer_id | string | Borrower |
| approved_amount | decimal | Approved amount |
| interest_rate | decimal | Approved rate |
| term_months | int | Approved term |
| monthly_payment | decimal | EMI amount |
| decision_type | enum | AUTO, MANUAL |

**Consumers**: Notification Service, Account Service (for disbursement), Audit Service

---

#### LoanDisbursed

| Field | Type | Description |
|-------|------|-------------|
| loan_id | string | Loan identifier |
| customer_id | string | Borrower |
| disbursement_account_id | string | Account credited |
| amount | decimal | Disbursed amount |
| first_payment_date | date | First installment due |

**Consumers**: Account Service (credit), Notification Service, Audit Service

---

#### LoanPaymentReceived

| Field | Type | Description |
|-------|------|-------------|
| loan_id | string | Loan identifier |
| installment_number | int | Which installment |
| amount_paid | decimal | Amount received |
| principal_portion | decimal | Principal component |
| interest_portion | decimal | Interest component |
| outstanding_after | decimal | Remaining balance |
| status | enum | ON_TIME, LATE |

**Consumers**: Notification Service, Audit Service, Report Service

---

#### LoanOverdue

| Field | Type | Description |
|-------|------|-------------|
| loan_id | string | Loan identifier |
| customer_id | string | Borrower |
| installment_number | int | Overdue installment |
| days_overdue | int | Days past due |
| amount_overdue | decimal | Overdue amount |
| late_fee | decimal | Applied late fee |

**Consumers**: Notification Service (urgent), Collections, Audit Service

---

## 7. Auth Service Events

### Topic: `omniledger.auth.events`

#### UserLoggedIn

| Field | Type | Description |
|-------|------|-------------|
| user_id | string | User identifier |
| session_id | string | New session ID |
| device_id | string | Device identifier |
| ip_address | string | Login IP |
| channel | enum | WEB, MOBILE_IOS, MOBILE_ANDROID |
| mfa_method | enum | SMS_OTP, TOTP, BIOMETRIC |
| is_new_device | boolean | First time from this device |

**Consumers**: Audit Service, Notification Service (if new device), Fraud Service

---

#### LoginFailed

| Field | Type | Description |
|-------|------|-------------|
| email_or_phone | string | Attempted login identifier (masked) |
| ip_address | string | Source IP |
| failure_reason | enum | INVALID_PASSWORD, ACCOUNT_LOCKED, MFA_FAILED |
| attempt_count | int | Consecutive failures |

**Consumers**: Audit Service, Fraud Service (velocity tracking)

---

#### AccountLocked

| Field | Type | Description |
|-------|------|-------------|
| user_id | string | Locked user |
| reason | enum | BRUTE_FORCE, ADMIN_ACTION, SUSPICIOUS |
| lock_duration_minutes | int | Lock period |
| unlock_at | timestamp | When auto-unlock |

**Consumers**: Notification Service (alert customer), Audit Service

---

#### PasswordChanged

| Field | Type | Description |
|-------|------|-------------|
| user_id | string | User identifier |
| change_type | enum | SELF_CHANGE, ADMIN_RESET, EXPIRED |
| sessions_terminated | int | Number of sessions killed |

**Consumers**: Notification Service (security alert), Audit Service

---

## 8. KYC Service Events

### Topic: `omniledger.kyc.events`

#### KYCInitiated

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Customer |
| target_level | int | Requested KYC level |
| documents_submitted | array | Document types uploaded |

**Consumers**: Audit Service

---

#### KYCApproved

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Customer |
| new_level | int | New KYC level |
| approved_by | enum | SYSTEM_AUTO, MANUAL_REVIEW |
| reviewer_id | string | Reviewer (if manual) |

**Consumers**: Customer Service (update level), Account Service (update limits), Notification Service, Audit Service

---

#### KYCRejected

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Customer |
| target_level | int | Requested level |
| rejection_reason | string | Why rejected |
| can_retry | boolean | Whether customer can retry |

**Consumers**: Customer Service, Notification Service, Audit Service

---

#### SanctionHitDetected

| Field | Type | Description |
|-------|------|-------------|
| customer_id | string | Customer |
| list_name | string | Which sanctions list |
| match_score | decimal | Match confidence |
| matched_entity | string | Entity on list |

**Consumers**: Customer Service (suspend), Account Service (freeze), Notification Service, Compliance Alert, Audit Service

---

## 9. Notification Commands

### Topic: `omniledger.notification.commands`

#### SendNotification (Command)

```json
{
  "command_type": "omniledger.notification.send_notification",
  "data": {
    "customer_id": "cust_01HXYZ123456789",
    "template_id": "PAYMENT_COMPLETED",
    "channels": ["PUSH", "SMS"],
    "priority": "HIGH",
    "variables": {
      "amount": "1,000,000",
      "currency": "VND",
      "recipient": "TRAN THI B",
      "reference": "TXN20250115100000001",
      "balance_after": "4,000,000"
    },
    "metadata": {
      "transaction_id": "txn_01HGHI456789012",
      "deep_link": "omniledger://transactions/txn_01HGHI456789012"
    }
  }
}
```

---

## 10. Event Consumer Mapping

| Event | Notification | Audit | Account | Card | Payment | Report | Fraud |
|-------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| CustomerCreated | ✓ | ✓ | | | | | |
| CustomerVerified | ✓ | ✓ | ✓ | | | | |
| CustomerSuspended | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| AccountOpened | ✓ | ✓ | | | | ✓ | |
| AccountFrozen | ✓ | ✓ | | ✓ | ✓ | | |
| BalanceUpdated | ✓* | ✓ | | | | ✓ | |
| PaymentInitiated | | ✓ | | | | | ✓ |
| PaymentCompleted | ✓ | ✓ | | | | ✓ | |
| PaymentFailed | ✓ | ✓ | | | | | |
| CardIssued | ✓ | ✓ | | | | | |
| CardBlocked | ✓ | ✓ | | | | | ✓ |
| CardTransactionProcessed | ✓ | ✓ | | | | | ✓ |
| LoanApproved | ✓ | ✓ | ✓ | | | ✓ | |
| LoanOverdue | ✓ | ✓ | | | | ✓ | |
| UserLoggedIn | ✓* | ✓ | | | | | ✓ |
| LoginFailed | | ✓ | | | | | ✓ |
| KYCApproved | ✓ | ✓ | ✓ | | | | |
| SanctionHitDetected | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ |

*✓\* = conditional (only for threshold/new device)*

---

## 11. Event Schema Evolution

### Rules
1. New fields: Add with default value (backward compatible)
2. Removed fields: Deprecate first, remove after all consumers migrated
3. Type changes: NEVER change field types (create new event version)
4. Schema Registry: All schemas registered in Confluent Schema Registry
5. Compatibility: BACKWARD compatible (new schema can read old data)

### Versioning
```
Schema naming: omniledger.payment.payment_completed-value
Versions: v1, v2, v3...
Compatibility level: BACKWARD
```
