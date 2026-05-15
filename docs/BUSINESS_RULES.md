# OmniLedger - Business Rules & Validation Logic

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-BR-001 |
| Version | 1.0 |
| Status | Draft |

---

## 1. Customer Rules

### BR-CUST-001: Unique Identifiers
| Rule | Detail |
|------|--------|
| Description | Email and phone must be globally unique across all customers |
| Validation | Check uniqueness before insert, case-insensitive for email |
| Error | `DUPLICATE_EMAIL` / `DUPLICATE_PHONE` |
| Exception | None |

### BR-CUST-002: Age Requirement
| Rule | Detail |
|------|--------|
| Description | Customer must be at least 18 years old at registration |
| Validation | `date_of_birth <= (today - 18 years)` |
| Error | `UNDERAGE_CUSTOMER` |
| Exception | Minor accounts with guardian (Phase 2) |

### BR-CUST-003: Customer Status Lifecycle
```
                    ┌───────────────┐
                    │ PENDING       │ (Registration complete, not verified)
                    └──────┬────────┘
                           │ OTP verified
                    ┌──────▼────────┐
                    │ VERIFIED      │ (KYC Level 0 - email/phone verified)
                    └──────┬────────┘
                           │ KYC Level 1 approved
                    ┌──────▼────────┐
           ┌───────▶│ ACTIVE        │◀────── Unsuspend
           │        └──────┬────────┘
           │               │ Compliance / fraud
           │        ┌──────▼────────┐
           │        │ SUSPENDED     │ (Frozen - no transactions)
           │        └──────┬────────┘
           │               │ Customer request / regulation
    Reactivation    ┌──────▼────────┐
    (not allowed)   │ CLOSED        │ (Terminal state)
                    └───────────────┘
```

### BR-CUST-004: Data Retention
| Rule | Detail |
|------|--------|
| Description | Customer data retained for 7 years after account closure |
| Implementation | Soft delete with `deleted_at` timestamp, scheduled hard delete |
| Regulation | AML Directive, local banking regulations |

### BR-CUST-005: Profile Update Rate Limit
| Rule | Detail |
|------|--------|
| Description | Maximum 10 profile updates per hour per customer |
| Window | Rolling 1-hour window |
| Error | `RATE_LIMIT_EXCEEDED` |
| Reset | After 1 hour from first update in window |

---

## 2. KYC Rules

### BR-KYC-001: KYC Level Requirements

| Level | Requirements | Capabilities | Daily Limit |
|-------|-------------|--------------|-------------|
| 0 | Email + Phone verified | View only, no transactions | 0 VND |
| 1 | National ID + Selfie + Face match | Open accounts, basic transfers | 50,000,000 VND |
| 2 | Address proof + Income proof | Higher limits, loans, cards | 500,000,000 VND |
| 3 | In-person verification | Unlimited | No limit |

### BR-KYC-002: Document Expiry
| Rule | Detail |
|------|--------|
| Description | Identity documents must not be expired more than 30 days |
| Validation | `document.expiry_date >= (today - 30 days)` |
| Error | `DOCUMENT_EXPIRED` |
| Action | Auto-reject with message to resubmit valid document |

### BR-KYC-003: Face Match Threshold
| Rule | Detail |
|------|--------|
| Description | Selfie-to-ID face match must meet confidence threshold |
| Auto-approve | Confidence >= 85% |
| Manual review | Confidence 60-84% |
| Auto-reject | Confidence < 60% |
| Provider | AWS Rekognition / FaceTec |

### BR-KYC-004: KYC Completion Deadline
| Rule | Detail |
|------|--------|
| Description | KYC Level 1 must be completed within 7 days of registration |
| Violation | Account status → SUSPENDED |
| Notification | Reminder at day 3, day 5, day 6 |
| Reactivation | Complete KYC → auto-unsuspend |

### BR-KYC-005: Re-verification Cycle
| Rule | Detail |
|------|--------|
| Description | KYC re-verification required every 24 months |
| Trigger | 60 days before expiry: notification sent |
| Violation | Account downgraded to previous KYC level |
| Exception | KYC Level 3 (in-person) extends to 36 months |

### BR-KYC-006: Sanctions Screening
| Rule | Detail |
|------|--------|
| Description | All customers screened against sanctions lists on create and daily |
| Lists | OFAC SDN, UN Consolidated, EU Consolidated, local lists |
| Match | Fuzzy matching with 80% similarity threshold |
| Action on hit | Account frozen + compliance alert + SAR filed |
| False positive | Compliance officer can whitelist with documentation |

---

## 3. Account Rules

### BR-ACC-001: Account Number Generation
| Rule | Detail |
|------|--------|
| Format | 16 digits: `[Bank Code 4][Branch 3][Type 1][Sequence 7][Check 1]` |
| Example | `8686 001 1 0000001 3` |
| Check digit | Luhn algorithm |
| Uniqueness | Globally unique, never reused |

### BR-ACC-002: Maximum Accounts Per Customer
| Rule | Detail |
|------|--------|
| Description | Maximum 10 active accounts per customer |
| Count | Only ACTIVE status accounts count |
| Error | `MAX_ACCOUNTS_EXCEEDED` |
| Override | Admin can override with approval |

### BR-ACC-003: Minimum Balance

| Account Type | Currency | Minimum Balance |
|-------------|----------|-----------------|
| Savings | VND | 50,000 |
| Savings | USD | 5 |
| Checking | VND | 0 (with overdraft) |
| Checking | VND | 100,000 (without overdraft) |
| Fixed Deposit | VND | 1,000,000 |

### BR-ACC-004: Account Closure Prerequisites
| Rule | Detail |
|------|--------|
| Description | Account can only be closed if all conditions met |
| Conditions | 1. Balance = 0, 2. No pending transactions, 3. No linked active cards, 4. No active loans, 5. No holds |
| Error | `ACCOUNT_CLOSURE_BLOCKED` with specific reason |

### BR-ACC-005: Interest Calculation (Savings)
| Rule | Detail |
|------|--------|
| Method | Daily accrual, monthly payout |
| Formula | `Daily Interest = Balance × (Annual Rate / 365)` |
| Payout | 1st of each month, credited to same account |
| Minimum balance for interest | 50,000 VND |
| Rate tiers | 0-100M: 4.5%, 100M-500M: 5.0%, 500M+: 5.5% |

### BR-ACC-006: Overdraft Rules
| Rule | Detail |
|------|--------|
| Eligibility | Checking accounts only, KYC Level 2+, 6+ months active |
| Limit | Maximum 50% of average monthly income |
| Interest | 15% p.a. on overdrawn amount, calculated daily |
| Repayment | Auto-repaid from next credit to account |
| Revocation | Auto-revoked after 30 days continuous overdraft |

### BR-ACC-007: Account Freeze Behavior
| Rule | Detail |
|------|--------|
| Debits | BLOCKED - all outgoing transactions rejected |
| Credits | ALLOWED - incoming transfers still processed |
| Cards | All linked cards auto-blocked |
| Interest | Continues to accrue |
| Unfreeze | Requires MFA (customer) or supervisor approval (admin) |

---

## 4. Payment & Transfer Rules

### BR-PAY-001: Transaction Limits

| KYC Level | Per Transaction | Daily | Monthly |
|-----------|----------------|-------|---------|
| Level 1 | 10,000,000 VND | 50,000,000 VND | 200,000,000 VND |
| Level 2 | 200,000,000 VND | 500,000,000 VND | 2,000,000,000 VND |
| Level 3 | 2,000,000,000 VND | No limit | No limit |
| Corporate | Configurable | Configurable | Configurable |

### BR-PAY-002: Fee Schedule

| Transfer Type | Fee | Cap |
|--------------|-----|-----|
| Internal (same bank) | 0 VND | - |
| NAPAS (< 500K) | 3,300 VND | - |
| NAPAS (500K - 50M) | 5,500 VND | - |
| NAPAS (> 50M) | 11,000 VND | - |
| Citad | 11,000 VND | - |
| SWIFT | 0.05% of amount | Min 200,000 VND, Max 2,000,000 VND |
| Bill Payment (basic) | 0 VND | - |
| Bill Payment (premium) | 3,300 VND | - |

### BR-PAY-003: Idempotency
| Rule | Detail |
|------|--------|
| Description | Each payment request must include unique idempotency key |
| Window | Key valid for 24 hours |
| Behavior | Same key within window → return original result (no re-execution) |
| Format | UUID v4, provided by client |
| Error (missing) | `IDEMPOTENCY_KEY_REQUIRED` |

### BR-PAY-004: Duplicate Detection
| Rule | Detail |
|------|--------|
| Description | Detect potential duplicate payments |
| Criteria | Same (sender, receiver, amount) within 5-minute window |
| Action | Block + prompt user to confirm "Did you intend to send again?" |
| Override | User can confirm to proceed |
| Exception | Recurring/scheduled payments exempt |

### BR-PAY-005: Cut-off Times
| Rule | Detail |
|------|--------|
| NAPAS | 24/7 real-time |
| Citad | Mon-Fri, 08:00-16:00 (queued outside hours) |
| SWIFT | Mon-Fri, 08:00-15:00 (queued outside hours) |
| Internal | 24/7 real-time |
| Bill Payment | 24/7 (provider dependent) |

### BR-PAY-006: Fraud Risk Scoring

| Risk Score | Action |
|-----------|--------|
| 0-30 | Approve automatically |
| 31-60 | Approve + flag for post-transaction review |
| 61-80 | Block + require step-up authentication |
| 81-100 | Block + freeze account + alert compliance |

**Risk factors:**
- Velocity: >5 transactions in 10 minutes (+20)
- Amount anomaly: >3x average transaction (+15)
- New beneficiary + large amount (+20)
- Geolocation mismatch: different country (+25)
- Time anomaly: unusual hours for customer (+10)
- Device anomaly: new/unrecognized device (+15)

### BR-PAY-007: Compensation (Saga Rollback)
| Rule | Detail |
|------|--------|
| Trigger | Credit leg fails after successful debit |
| Action | Auto-reverse debit within 30 seconds |
| Notification | Customer notified of failed transfer + refund |
| Retry | No auto-retry for external transfers (manual resolution) |
| Audit | Full event trail for compliance |

### BR-PAY-008: FX Rate Lock
| Rule | Detail |
|------|--------|
| Lock duration | 30 seconds from quote |
| Expiry behavior | Rate expires → new quote required |
| Spread | Retail: 0.5%, Premium: 0.1%, Corporate: negotiated |
| Source | Reuters/Bloomberg feed, updated every 30 seconds |
| Fallback | Central Bank published rate + additional 1% spread |

---

## 5. Card Rules

### BR-CARD-001: Card Issuance Limits
| Rule | Detail |
|------|--------|
| Maximum active cards | 5 per customer |
| Virtual card creation | Instant (< 5 seconds) |
| Physical card delivery | 3-5 business days |
| Card expiry | 3 years from issuance |
| Auto-renewal | 30 days before expiry |

### BR-CARD-002: PIN Management
| Rule | Detail |
|------|--------|
| Length | 6 digits |
| Blocked characters | No sequential (123456) or repeated (111111) |
| Wrong attempts | 3 consecutive → card auto-blocked |
| Reset | Via app with MFA verification |
| Encryption | PIN block encrypted with DUKPT/HSM |

### BR-CARD-003: Spending Limits (Default)

| Card Type | Per Transaction | Daily | Monthly |
|-----------|----------------|-------|---------|
| Debit (Standard) | 10,000,000 VND | 50,000,000 VND | 200,000,000 VND |
| Debit (Premium) | 50,000,000 VND | 200,000,000 VND | 1,000,000,000 VND |
| Credit (Classic) | 20,000,000 VND | 50,000,000 VND | Credit limit |
| Credit (Gold) | 50,000,000 VND | 100,000,000 VND | Credit limit |
| Contactless | 1,000,000 VND | N/A | N/A |

### BR-CARD-004: International Transaction Rules
| Rule | Detail |
|------|--------|
| Default state | DISABLED (opt-in required) |
| Activation | Customer enables via app with OTP |
| FX markup | 2.5% on international transactions |
| High-risk countries | Additional verification required |
| Disable after | Auto-disable if unused for 30 days (configurable) |

---

## 6. Loan Rules

### BR-LOAN-001: Eligibility Criteria

| Criteria | Requirement |
|----------|-------------|
| KYC Level | >= 2 |
| Account tenure | >= 6 months active |
| Age | 21-60 years |
| Employment | >= 6 months current |
| Existing loans | < 3 active |
| Debt-to-income | < 60% |
| Credit score | >= 400 (minimum) |

### BR-LOAN-002: Credit Score Decision Matrix

| Score Range | Decision | Max Amount | Interest Rate |
|-------------|----------|-----------|---------------|
| 800-900 | Auto-approve | 500M VND | 12% p.a. |
| 700-799 | Auto-approve | 300M VND | 15% p.a. |
| 600-699 | Manual review | 200M VND | 18% p.a. |
| 400-599 | Manual review | 100M VND | 22% p.a. |
| < 400 | Auto-reject | 0 | N/A |

### BR-LOAN-003: EMI Calculation
| Rule | Detail |
|------|--------|
| Method | Reducing balance (diminishing) |
| Formula | `EMI = P × r × (1+r)^n / ((1+r)^n - 1)` |
| P | Principal amount |
| r | Monthly rate = Annual rate / 12 |
| n | Number of months |
| Rounding | Round to nearest VND |

### BR-LOAN-004: Late Payment
| Rule | Detail |
|------|--------|
| Grace period | 5 calendar days after due date |
| Late fee | 1.5% of overdue amount per month (pro-rated daily) |
| Notification | Day 1 (reminder), Day 3 (warning), Day 5 (fee notice) |
| Impact | Late payment recorded, affects credit score |
| Escalation | 30 days overdue → collections team notified |
| NPL classification | 90 days overdue → Non-Performing Loan |

### BR-LOAN-005: Prepayment
| Rule | Detail |
|------|--------|
| Allowed after | First installment paid |
| Penalty (< 12 months) | 2% of remaining principal |
| Penalty (12-24 months) | 1% of remaining principal |
| Penalty (> 24 months) | No penalty |
| Partial prepay | Minimum 1 EMI amount |
| Full prepay | Closes loan, releases collateral |

---

## 7. Authentication Rules

### BR-AUTH-001: Password Policy
| Rule | Detail |
|------|--------|
| Minimum length | 8 characters |
| Required | Uppercase + lowercase + digit + special character |
| Prohibited | Sequential chars (abc, 123), repeated chars (aaa) |
| History | Cannot reuse last 10 passwords |
| Breach check | Checked against HaveIBeenPwned API |
| Expiry | 90 days (configurable, can be disabled) |

### BR-AUTH-002: Account Lockout
| Rule | Detail |
|------|--------|
| Threshold | 5 consecutive failed attempts |
| Lock duration | 30 minutes |
| Progressive delay | 1s, 2s, 4s, 8s, 16s between attempts |
| CAPTCHA | After 3 failed attempts |
| Notification | Alert sent on lockout |
| Admin unlock | Operator can manually unlock |

### BR-AUTH-003: Session Management
| Rule | Detail |
|------|--------|
| Max concurrent sessions | 5 per customer |
| Inactivity timeout | 30 minutes (web), 5 minutes (background mobile) |
| Token lifetime | Access: 15 min, Refresh: 7 days |
| Session binding | Tied to device fingerprint + IP range |
| Force logout | On password change, all sessions terminated |

### BR-AUTH-004: OTP Rules
| Rule | Detail |
|------|--------|
| Length | 6 digits |
| Validity | 5 minutes |
| Max attempts | 3 per OTP |
| Cooldown | 60 seconds between resend requests |
| Daily limit | 10 OTPs per day per customer |
| Channel | SMS (primary), Email (fallback) |

---

## 8. Notification Rules

### BR-NOTIF-001: Delivery Priority

| Category | Priority | Channels | Delay Allowed |
|----------|----------|----------|---------------|
| Security (login, fraud) | Critical | Push + SMS + Email | 0 (instant) |
| Transactions | High | Push + SMS | 0 (instant) |
| Account changes | Medium | Push + Email | Up to 5 min |
| Loan updates | Medium | Push + Email | Up to 5 min |
| Promotions | Low | Push + Email | Quiet hours respected |
| System maintenance | Low | In-app | Batch allowed |

### BR-NOTIF-002: Quiet Hours
| Rule | Detail |
|------|--------|
| Default hours | 22:00 - 07:00 (customer timezone) |
| Affected | Low + Medium priority only |
| Exempt | Critical + High priority (Security, Transactions) |
| Override | Customer can disable quiet hours |
| Queue behavior | Queued notifications delivered at 07:00 |

### BR-NOTIF-003: Retry Policy
| Rule | Detail |
|------|--------|
| Max retries | 3 |
| Backoff | Exponential: 30s, 5min, 30min |
| Channel fallback | If push fails → try SMS → try email |
| Final failure | Log as undelivered, no further retry |
| Email bounce | 3 hard bounces → disable email channel + alert |

---

## 9. Audit Rules

### BR-AUDIT-001: Mandatory Audit Events

| Category | Events |
|----------|--------|
| Authentication | Login, logout, MFA, password change, lockout |
| Customer | Create, update, delete, KYC status change |
| Account | Open, close, freeze, unfreeze, balance change |
| Payment | Initiate, complete, fail, reverse |
| Card | Issue, activate, block, unblock, limit change |
| Loan | Apply, approve, reject, disburse, pay, close |
| Admin | Any admin action, config change, data export |

### BR-AUDIT-002: Retention Policy

| Data Type | Retention | Storage |
|-----------|-----------|---------|
| Financial transactions | 10 years | Hot (90d) → Warm (1y) → Cold |
| Customer PII changes | 7 years | Hot (90d) → Warm (1y) → Cold |
| Security events | 7 years | Hot (90d) → Warm (1y) → Cold |
| System/operational | 3 years | Hot (30d) → Warm (6m) → Cold |
| Admin actions | 10 years | Hot (90d) → Warm (1y) → Cold |

### BR-AUDIT-003: Immutability
| Rule | Detail |
|------|--------|
| Description | Audit logs cannot be modified or deleted |
| Technical | Append-only storage, no UPDATE/DELETE operations |
| Verification | Hash chain (each entry references previous hash) |
| Tampering detection | Daily integrity verification job |
| Access | Read-only for compliance, no write access to anyone |
