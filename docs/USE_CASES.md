# OmniLedger - Use Cases

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-UC-001 |
| Version | 1.0 |
| Status | Draft |

---

## Actors

| Actor | Type | Description |
|-------|------|-------------|
| Retail Customer | Primary | Individual banking customer using web/mobile |
| Corporate Customer | Primary | Business account holder, treasury manager |
| Bank Operator (L1) | Primary | Front-line customer support staff |
| Bank Supervisor (L2) | Primary | Senior support with approval authority |
| Compliance Officer | Primary | AML/KYC review and regulatory reporting |
| System Administrator | Primary | IT team managing platform configuration |
| External System (NAPAS) | Secondary | Interbank payment network |
| External System (SWIFT) | Secondary | International transfer network |
| External System (Card Network) | Secondary | Visa/Mastercard authorization |
| Scheduled Job (System) | Secondary | Automated processes (interest, reminders) |

---

## Use Case Diagram (High-Level)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           OmniLedger System                                   │
│                                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │ Registration │  │  Account     │  │  Payment     │  │  Card        │   │
│  │ & KYC        │  │  Management  │  │  & Transfer  │  │  Management  │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │
│  │  Loan        │  │ Notification │  │  Admin       │  │  Reporting   │   │
│  │  Management  │  │ & Alerts     │  │  Operations  │  │  & Analytics │   │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘   │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
       │          │           │           │          │           │
       ▼          ▼           ▼           ▼          ▼           ▼
  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
  │Retail  │ │Corp.   │ │Operator│ │Superv. │ │Compli. │ │Sys     │
  │Customer│ │Customer│ │ (L1)   │ │ (L2)   │ │Officer │ │Admin   │
  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ └────────┘
```

---

## UC-01: Customer Self-Registration

| Field | Detail |
|-------|--------|
| **ID** | UC-01 |
| **Name** | Customer Self-Registration |
| **Actor** | Retail Customer |
| **Preconditions** | Customer has valid email, phone number, and internet access |
| **Postconditions** | Account created with PENDING_VERIFICATION status |
| **Trigger** | Customer clicks "Register" on web/mobile |

### Main Flow
1. Customer navigates to registration page
2. Customer selects account type (Individual / Corporate)
3. Customer enters: first name, last name, email, phone, password
4. System validates all fields against business rules (BR-CUST-001, BR-CUST-002, BR-AUTH-001)
5. System checks email and phone uniqueness
6. System creates customer record with status PENDING_VERIFICATION
7. System generates OTP and sends via SMS to provided phone
8. System sends welcome email with verification link
9. Customer enters OTP within 5 minutes
10. System verifies OTP, updates status to VERIFIED (KYC Level 0)
11. System publishes CustomerCreated event
12. System displays success and redirects to KYC flow

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-01a | Email already exists | Show "Email already registered" + login link |
| AF-01b | Phone already exists | Show "Phone already registered" + login link |
| AF-01c | Password too weak | Show specific policy violation message |
| AF-01d | OTP expired | Allow "Resend OTP" (max 3 times per hour) |
| AF-01e | OTP wrong 3 times | Generate new OTP, notify customer |
| AF-01f | Customer underage | Show "Must be 18+" error, block registration |

### Exception Flows

| ID | Condition | Flow |
|----|-----------|------|
| EF-01a | SMS delivery failure | Offer email OTP as fallback |
| EF-01b | System error during creation | Show generic error, log details, retry guidance |
| EF-01c | Rate limit exceeded (IP) | Show CAPTCHA + slow down |

---

## UC-02: KYC Level 1 Verification

| Field | Detail |
|-------|--------|
| **ID** | UC-02 |
| **Name** | KYC Level 1 - Identity Verification |
| **Actor** | Retail Customer |
| **Preconditions** | Customer status = VERIFIED (Level 0), email/phone confirmed |
| **Postconditions** | KYC Level 1 granted, customer can open accounts |
| **Trigger** | Customer initiates KYC or system prompts after registration |

### Main Flow
1. System presents KYC requirements (ID document + selfie)
2. Customer selects document type (CCCD, Passport, Driver License)
3. Customer uploads front image of document
4. Customer uploads back image of document (if applicable)
5. System performs OCR extraction (name, DOB, ID number, expiry)
6. System displays extracted data for customer confirmation
7. Customer confirms/corrects extracted information
8. Customer takes live selfie with liveness check
9. System performs face matching (selfie vs document photo)
10. System calculates match confidence score
11. If confidence >= 85%: Auto-approve → KYC Level 1 granted
12. System screens against sanctions lists (OFAC, UN, EU)
13. If no sanctions hit: Final approval
14. System assigns initial risk score
15. System publishes KYCApproved event
16. Customer receives confirmation notification

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-02a | Document expired > 30 days | Reject with "Document expired, upload valid document" |
| AF-02b | Face match 60-84% | Queue for manual review, notify customer "Under review" |
| AF-02c | Face match < 60% | Reject, allow retry (max 3 attempts) |
| AF-02d | Liveness check fails | Prompt to try again with better lighting |
| AF-02e | Sanctions list match | Block account, alert compliance team |
| AF-02f | OCR cannot read document | Prompt for clearer photo or manual entry |

---

## UC-03: Open Bank Account

| Field | Detail |
|-------|--------|
| **ID** | UC-03 |
| **Name** | Open Bank Account |
| **Actor** | Retail Customer |
| **Preconditions** | KYC Level 1+ approved, active customer, < 10 accounts |
| **Postconditions** | New account created with unique number, ready for transactions |
| **Trigger** | Customer selects "Open New Account" |

### Main Flow
1. Customer selects "Open New Account"
2. System displays account type options (Savings, Checking, Fixed Deposit)
3. Customer selects account type
4. Customer selects currency (VND, USD, EUR, etc.)
5. Customer optionally sets nickname
6. Customer optionally provides initial deposit details
7. System validates customer eligibility (KYC level, account count)
8. System generates unique 16-digit account number (Luhn check)
9. System creates account with status ACTIVE, balance = initial deposit or 0
10. System publishes AccountOpened event
11. Customer receives confirmation with account details

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-03a | Customer has 10 accounts | Show "Maximum accounts reached" error |
| AF-03b | KYC Level insufficient | Prompt to upgrade KYC level |
| AF-03c | Customer status suspended | Block action, show "Account suspended" |
| AF-03d | Fixed Deposit < minimum | Show "Minimum deposit of 1,000,000 VND required" |

---

## UC-04: Internal Transfer

| Field | Detail |
|-------|--------|
| **ID** | UC-04 |
| **Name** | Internal Fund Transfer (Same Bank) |
| **Actor** | Retail Customer, Corporate Customer |
| **Preconditions** | Logged in, has active account with sufficient balance |
| **Postconditions** | Funds moved, both accounts updated, notifications sent |
| **Trigger** | Customer initiates transfer from Transfer page |

### Main Flow
1. Customer selects "Transfer" → "Internal"
2. Customer selects source account from dropdown
3. System displays available balance
4. Customer enters destination (own account / other customer account number)
5. If other customer: System validates account number, shows beneficiary name
6. Customer enters amount
7. System validates: amount > 0, amount <= available balance, amount <= daily limit
8. Customer enters description (optional)
9. System displays confirmation: source, destination, amount, fee (0 VND), total
10. Customer confirms with OTP/biometric (step-up auth)
11. System acquires distributed lock on both accounts
12. System debits source account
13. System credits destination account
14. System releases lock
15. System publishes PaymentCompleted event
16. Both parties receive real-time notification
17. System displays success with transaction reference

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-04a | Insufficient balance | Show "Insufficient funds" with available amount |
| AF-04b | Daily limit exceeded | Show "Daily limit of X VND reached" |
| AF-04c | Destination account frozen | Show "Cannot transfer to this account" |
| AF-04d | Duplicate detected (same beneficiary+amount in 5min) | Prompt "Similar transfer detected. Continue?" |
| AF-04e | Source account frozen | Block transfer, show freeze notification |
| AF-04f | OTP verification fails | Cancel transfer, log failed attempt |

### Exception Flows

| ID | Condition | Flow |
|----|-----------|------|
| EF-04a | Credit fails after debit | Execute compensation: reverse debit, notify customer |
| EF-04b | System timeout during transfer | Check transaction status, complete or rollback |
| EF-04c | Concurrent balance modification | Retry with optimistic lock, fail after 3 retries |

---

## UC-05: External Transfer (NAPAS)

| Field | Detail |
|-------|--------|
| **ID** | UC-05 |
| **Name** | External Interbank Transfer via NAPAS |
| **Actor** | Retail Customer, Corporate Customer |
| **Preconditions** | Logged in, active account, sufficient balance (amount + fee) |
| **Postconditions** | Transfer submitted to NAPAS, source debited |
| **Trigger** | Customer selects External Transfer |

### Main Flow
1. Customer selects "Transfer" → "External" → "Domestic"
2. Customer selects source account
3. Customer selects destination bank from list
4. Customer enters beneficiary account number
5. System verifies beneficiary via NAPAS name inquiry
6. System displays verified beneficiary name
7. Customer confirms beneficiary is correct
8. Customer enters amount
9. System calculates fee based on amount tier (BR-PAY-002)
10. System validates: amount + fee <= available balance
11. System performs fraud risk scoring
12. If risk score < 61: proceed; if 61-80: step-up auth; if > 80: block
13. Customer confirms with OTP
14. System debits source account (amount + fee)
15. System submits transfer to NAPAS gateway
16. NAPAS processes transfer (typically < 30s)
17. System receives callback: success/failure
18. On success: update transaction status → COMPLETED
19. Customer receives push notification with confirmation
20. System publishes PaymentCompleted event

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-05a | NAPAS name inquiry fails | Show "Unable to verify account, please check details" |
| AF-05b | After cut-off time (Citad) | Show warning, offer NAPAS if available |
| AF-05c | Beneficiary on sanctions list | Block transfer, alert compliance |
| AF-05d | NAPAS rejects transfer | Refund debited amount, show rejection reason |
| AF-05e | High fraud risk score (>80) | Block transfer, freeze account, alert security |
| AF-05f | Customer saves beneficiary | Store for future quick transfers |

---

## UC-06: Issue Virtual Card

| Field | Detail |
|-------|--------|
| **ID** | UC-06 |
| **Name** | Issue Virtual Debit Card |
| **Actor** | Retail Customer |
| **Preconditions** | Active account, KYC Level 1+, < 5 active cards |
| **Postconditions** | Virtual card created, linked to account, ready for online use |
| **Trigger** | Customer requests new virtual card |

### Main Flow
1. Customer navigates to Cards → "New Card"
2. Customer selects "Virtual Card"
3. Customer selects card brand (Visa / Mastercard)
4. Customer selects account to link
5. Customer sets spending limits (or accepts defaults)
6. System validates: card count < 5, account is active
7. System generates tokenized card number via payment processor
8. System creates card record with status ACTIVE
9. System stores only last 4 digits + token (PCI compliance)
10. System displays card details (masked number, expiry, CVV - show once)
11. Customer receives confirmation notification
12. Card is immediately usable for online transactions

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-06a | 5 cards already active | Show "Maximum cards reached. Close a card to issue new one." |
| AF-06b | Linked account is frozen | Block card issuance |
| AF-06c | Payment processor unavailable | Show "Try again later" with retry button |

---

## UC-07: Loan Application

| Field | Detail |
|-------|--------|
| **ID** | UC-07 |
| **Name** | Personal Loan Application |
| **Actor** | Retail Customer |
| **Preconditions** | KYC Level 2+, active > 6 months, < 3 active loans, DTI < 60% |
| **Postconditions** | Application submitted, decision made (auto or manual) |
| **Trigger** | Customer clicks "Apply for Loan" |

### Main Flow
1. Customer selects "Loans" → "Apply"
2. Customer selects loan product (Personal, Auto, Home)
3. Customer enters desired amount
4. Customer selects term (months)
5. System calculates and displays EMI estimate
6. Customer enters purpose
7. Customer provides income details (monthly income, employer, duration)
8. System validates eligibility (BR-LOAN-001)
9. Customer reviews and submits application
10. System requests credit score from bureau
11. System applies decision engine (BR-LOAN-002):
    - Score >= 700 AND amount < 100M → AUTO APPROVE
    - Score < 400 → AUTO REJECT
    - Otherwise → MANUAL REVIEW
12. If auto-approved: Generate repayment schedule, notify customer
13. Customer accepts terms and conditions
14. System disburses loan to designated account
15. System publishes LoanDisbursed event
16. Loan status → ACTIVE

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-07a | DTI > 60% | Show "Debt-to-income ratio too high" |
| AF-07b | 3 active loans | Show "Maximum active loans reached" |
| AF-07c | Account tenure < 6 months | Show "Minimum 6 months account history required" |
| AF-07d | Manual review required | Show "Under review, typically 1-2 business days" |
| AF-07e | Customer rejects terms | Application cancelled, no impact on credit |
| AF-07f | Amount > max eligible | Show reduced eligible amount |

---

## UC-08: KYC Manual Review (Compliance Officer)

| Field | Detail |
|-------|--------|
| **ID** | UC-08 |
| **Name** | KYC Manual Review and Decision |
| **Actor** | Compliance Officer |
| **Preconditions** | Logged in to Admin Dashboard, has COMPLIANCE_OFFICER role |
| **Postconditions** | KYC application approved or rejected |
| **Trigger** | Case appears in review queue (face match < 85% or sanctions concern) |

### Main Flow
1. Compliance officer opens KYC review queue
2. System displays pending cases sorted by date (oldest first)
3. Officer selects a case
4. System displays: customer details, uploaded documents, OCR results, face match score, liveness result
5. Officer reviews document authenticity (hologram, clarity, consistency)
6. Officer reviews face match images side-by-side
7. Officer checks additional context (address, previous applications)
8. Officer makes decision:
   - **Approve**: KYC Level upgraded, customer notified
   - **Reject**: Reason required, customer notified with rejection reason
   - **Request More Info**: Specific document requested from customer
9. System records decision with officer ID and timestamp
10. System publishes KYCApproved/KYCRejected event
11. Audit trail created with full decision context

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-08a | Suspected fraudulent document | Reject + flag customer as high-risk |
| AF-08b | Sanctions list match confirmed | Reject + freeze account + file SAR |
| AF-08c | Unable to determine (edge case) | Escalate to supervisor |

---

## UC-09: Freeze Customer Account (Operator/Supervisor)

| Field | Detail |
|-------|--------|
| **ID** | UC-09 |
| **Name** | Freeze Customer Account |
| **Actor** | Bank Operator (L2), Compliance Officer |
| **Preconditions** | Operator logged in, has L2+ role, valid reason |
| **Postconditions** | Account frozen, linked cards blocked, customer notified |
| **Trigger** | Fraud detection, compliance concern, or customer request |

### Main Flow
1. Operator searches for customer account
2. Operator selects the account to freeze
3. Operator selects freeze reason (Fraud, Compliance, Court Order, Customer Request)
4. Operator enters detailed notes
5. If reason = Fraud or Compliance: Supervisor approval required (4-eyes)
6. Supervisor reviews and approves freeze request
7. System updates account status to FROZEN
8. System blocks all linked cards
9. System blocks all pending scheduled payments
10. System publishes AccountFrozen event
11. Customer receives notification with reason and support contact
12. Audit trail records: who, when, why, approver

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-09a | Customer-initiated freeze | No 4-eyes needed, immediate freeze |
| AF-09b | Supervisor rejects freeze | Log rejection, return to operator with reason |
| AF-09c | Account already frozen | Show "Account already frozen since [date]" |

---

## UC-10: Transaction Investigation (Supervisor)

| Field | Detail |
|-------|--------|
| **ID** | UC-10 |
| **Name** | Investigate Flagged Transaction |
| **Actor** | Bank Supervisor |
| **Preconditions** | Transaction flagged by fraud system or compliance alert |
| **Postconditions** | Investigation resolved (cleared, reversed, or escalated) |
| **Trigger** | Transaction appears in investigation queue |

### Main Flow
1. Supervisor opens investigation queue
2. System displays flagged transactions with risk score and flag reason
3. Supervisor selects transaction to investigate
4. System displays full context:
   - Transaction details (amount, parties, time, channel)
   - Customer history (last 30 days transactions)
   - Risk score breakdown (which factors triggered)
   - Device/location information
   - Similar pattern transactions
5. Supervisor investigates and makes decision:
   - **Clear**: Mark as legitimate, whitelist pattern if appropriate
   - **Reverse**: Initiate transaction reversal (requires 4-eyes for > 50M VND)
   - **Block**: Freeze sender account + alert compliance
   - **Escalate**: Send to compliance officer with notes
6. System executes decision
7. System notifies affected customer(s)
8. Audit trail records complete investigation history

---

## UC-11: Generate Regulatory Report (Compliance)

| Field | Detail |
|-------|--------|
| **ID** | UC-11 |
| **Name** | Generate and Submit Regulatory Report |
| **Actor** | Compliance Officer |
| **Preconditions** | Sufficient data in system, reporting period complete |
| **Postconditions** | Report generated, reviewed, and submitted to regulator |
| **Trigger** | Scheduled reporting deadline or ad-hoc request |

### Main Flow
1. Compliance officer selects report type (CTR, SAR, AML Monthly, Transaction Volume)
2. Officer selects reporting period (date range)
3. System queries relevant data across services
4. System compiles report in regulator's required format
5. System displays report preview with summary statistics
6. Officer reviews report for accuracy and completeness
7. Officer approves report for submission
8. System generates final document (PDF + structured data)
9. System submits to regulator gateway (if electronic)
10. System records submission with timestamp and reference
11. Report stored in compliance archive (10-year retention)

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-11a | Data incomplete for period | Show warning, allow partial report with note |
| AF-11b | Regulator gateway unavailable | Save report, queue for retry |
| AF-11c | Report contains anomalies | Flag for supervisor review before submission |

---

## UC-12: System Configuration Change (Admin)

| Field | Detail |
|-------|--------|
| **ID** | UC-12 |
| **Name** | Update System Configuration |
| **Actor** | System Administrator |
| **Preconditions** | Admin logged in with SYSTEM_ADMIN role, VPN connected |
| **Postconditions** | Configuration updated, effective immediately or scheduled |
| **Trigger** | Business requirement change, regulatory update, operational need |

### Main Flow
1. Admin opens System Configuration panel
2. Admin selects configuration category (Limits, Fees, Features, Rules)
3. Admin locates specific parameter to change
4. System displays current value and change history
5. Admin enters new value with change justification
6. System validates new value against allowed ranges
7. System requires 4-eyes approval (another admin must approve)
8. Second admin reviews and approves change
9. System applies configuration change
10. System publishes ConfigurationChanged event
11. All affected services pick up new configuration
12. Audit trail records: old value, new value, who, why, approver

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-12a | Value outside allowed range | Show "Value must be between X and Y" |
| AF-12b | Second admin rejects | Log rejection, notify original admin |
| AF-12c | Schedule for future date | Store change, execute at scheduled time |

---

## UC-13: Automated Interest Calculation (System)

| Field | Detail |
|-------|--------|
| **ID** | UC-13 |
| **Name** | Daily Interest Accrual and Monthly Payout |
| **Actor** | Scheduled Job (System) |
| **Preconditions** | End of business day, accounts active |
| **Postconditions** | Interest accrued daily, paid monthly |
| **Trigger** | Daily cron job at 23:59 local time |

### Main Flow
1. System triggers daily interest calculation job
2. For each active savings account:
   a. Get current balance (must be >= minimum for interest)
   b. Determine applicable interest rate tier
   c. Calculate daily interest: `balance × (rate / 365)`
   d. Accumulate to monthly interest accrual
3. On 1st of month: Monthly payout job triggers
4. For each account with accrued interest:
   a. Credit interest amount to account
   b. Record interest transaction
   c. Update balance snapshot
5. System publishes InterestAccrued events (batch)
6. Generate interest summary for reporting

### Exception Flows

| ID | Condition | Flow |
|----|-----------|------|
| EF-13a | Job fails mid-execution | Resume from last checkpoint, no double-credit |
| EF-13b | Account closed mid-month | Calculate pro-rata interest up to closure date |

---

## UC-14: Automated Loan Payment Collection (System)

| Field | Detail |
|-------|--------|
| **ID** | UC-14 |
| **Name** | Automated Loan Installment Collection |
| **Actor** | Scheduled Job (System) |
| **Preconditions** | Active loan, payment due date reached |
| **Postconditions** | Installment collected or marked overdue |
| **Trigger** | Daily job checks for due payments |

### Main Flow
1. System queries loan_schedule for installments due today
2. For each due installment:
   a. Get customer's designated repayment account
   b. Check available balance >= installment amount
   c. Debit installment amount from account
   d. Update installment status → PAID
   e. Update loan outstanding balance
   f. Notify customer of successful payment
3. System publishes LoanPaymentReceived events

### Alternate Flows

| ID | Condition | Flow |
|----|-----------|------|
| AF-14a | Insufficient balance | Mark as PAYMENT_DUE, retry in 8 hours (max 3 retries over 24h) |
| AF-14b | All retries failed | Mark installment OVERDUE, notify customer urgently |
| AF-14c | 5 days past due | Apply late fee (BR-LOAN-004), notify with fee amount |
| AF-14d | 90 days overdue | Classify as NPL, escalate to collections |

---

## Use Case - Actor Mapping

| Use Case | Retail | Corporate | Operator | Supervisor | Compliance | Admin | System |
|----------|--------|-----------|----------|-----------|-----------|-------|--------|
| UC-01 Registration | ✓ | ✓ | | | | | |
| UC-02 KYC Verification | ✓ | ✓ | | | | | |
| UC-03 Open Account | ✓ | ✓ | | | | | |
| UC-04 Internal Transfer | ✓ | ✓ | | | | | |
| UC-05 External Transfer | ✓ | ✓ | | | | | |
| UC-06 Issue Card | ✓ | ✓ | | | | | |
| UC-07 Loan Application | ✓ | | | | | | |
| UC-08 KYC Review | | | | | ✓ | | |
| UC-09 Freeze Account | | | ✓ | ✓ | ✓ | | |
| UC-10 Investigate Txn | | | | ✓ | | | |
| UC-11 Regulatory Report | | | | | ✓ | | |
| UC-12 System Config | | | | | | ✓ | |
| UC-13 Interest Calc | | | | | | | ✓ |
| UC-14 Loan Collection | | | | | | | ✓ |
