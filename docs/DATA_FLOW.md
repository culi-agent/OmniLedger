# OmniLedger - Data Flow & Sequence Diagrams

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-DF-001 |
| Version | 1.0 |
| Status | Draft |

---

## 1. System Context Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EXTERNAL ACTORS                                     │
├─────────────┬──────────────┬──────────────┬──────────────┬─────────────────┤
│  Retail     │  Corporate   │  Bank        │  Third-Party │  Regulators     │
│  Customer   │  Customer    │  Operator    │  Partner     │                 │
└──────┬──────┴──────┬───────┴──────┬───────┴──────┬───────┴────────┬────────┘
       │             │              │              │                │
       ▼             ▼              ▼              ▼                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        OmniLedger Platform                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│  ┌─────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐  │
│  │ Web App │  │Mobile App│  │Admin Web │  │ Open API │  │ Reporting   │  │
│  └────┬────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬──────┘  │
│       └─────────────┴─────────────┴─────────────┴───────────────┘          │
│                              │                                               │
│                    ┌─────────▼──────────┐                                   │
│                    │    API Gateway     │                                    │
│                    └─────────┬──────────┘                                   │
│                              │                                               │
│         ┌────────────────────┼────────────────────┐                         │
│         ▼                    ▼                    ▼                          │
│   ┌───────────┐      ┌───────────┐      ┌───────────┐                     │
│   │  Core     │      │  Support  │      │  Data     │                     │
│   │  Services │      │  Services │      │  Layer    │                     │
│   └───────────┘      └───────────┘      └───────────┘                     │
└─────────────────────────────────────────────────────────────────────────────┘
       │             │              │              │                │
       ▼             ▼              ▼              ▼                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        EXTERNAL SYSTEMS                                       │
├─────────────┬──────────────┬──────────────┬──────────────┬─────────────────┤
│  NAPAS      │  SWIFT       │  Card Network│  KYC         │  Market Data   │
│  Network    │  Network     │  (Visa/MC)   │  Providers   │  (FX Rates)    │
└─────────────┴──────────────┴──────────────┴──────────────┴─────────────────┘
```

---

## 2. Service Interaction Map

```
                    ┌──────────────────┐
                    │   API Gateway    │
                    │   (Kong)         │
                    └────────┬─────────┘
                             │
        ┌────────────────────┼────────────────────────────────┐
        │                    │                                │
        ▼                    ▼                                ▼
┌──────────────┐    ┌──────────────┐                 ┌──────────────┐
│ Auth Service │    │  BFF Layer   │                 │ Admin BFF    │
└──────┬───────┘    └──────┬───────┘                 └──────┬───────┘
       │                   │                                │
       │    ┌──────────────┼──────────────────┐            │
       │    │              │                  │            │
       ▼    ▼              ▼                  ▼            ▼
┌────────────────┐ ┌────────────────┐ ┌────────────────┐ ┌──────────────┐
│ Customer Svc   │ │ Account Svc    │ │ Payment Svc    │ │ Report Svc   │
│                │ │                │ │                │ │              │
│ ─ Profile      │ │ ─ Balance      │ │ ─ Transfer     │ │ ─ Analytics  │
│ ─ Address      │ │ ─ Statement    │ │ ─ Bill Pay     │ │ ─ Compliance │
│ ─ Documents    │ │ ─ Interest     │ │ ─ Schedule     │ │ ─ Statements │
└───────┬────────┘ └───────┬────────┘ └───────┬────────┘ └──────────────┘
        │                  │                   │
        │          ┌───────┼───────┐           │
        │          │       │       │           │
        ▼          ▼       ▼       ▼           ▼
┌────────────────┐ ┌────────────────┐ ┌────────────────┐
│ KYC Service    │ │ Card Service   │ │ Loan Service   │
│                │ │                │ │                │
│ ─ Verify       │ │ ─ Issue        │ │ ─ Application  │
│ ─ Sanctions    │ │ ─ Limits       │ │ ─ Scoring      │
│ ─ Risk Score   │ │ ─ Block        │ │ ─ Repayment    │
└────────────────┘ └────────────────┘ └────────────────┘
        │                  │                   │
        └──────────────────┼───────────────────┘
                           ▼
              ┌────────────────────────┐
              │    Event Bus (Kafka)   │
              └────────────┬───────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
    ┌──────────────┐ ┌──────────┐ ┌──────────────┐
    │ Notification │ │  Audit   │ │  FX Rate     │
    │ Service      │ │  Service │ │  Service     │
    └──────────────┘ └──────────┘ └──────────────┘
```

---

## 3. Sequence Diagrams

### 3.1 Customer Registration & KYC Flow

```
Customer        Web/Mobile       Auth Svc        Customer Svc     KYC Svc         Notification
   │                │               │                │               │                │
   │─── Register ──▶│               │                │               │                │
   │                │── Create ────▶│                │               │                │
   │                │  Credentials  │                │               │                │
   │                │◀── Token ─────│                │               │                │
   │                │                │               │                │               │
   │                │── Create ─────────────────────▶│               │                │
   │                │   Customer                     │               │                │
   │                │◀── CustomerId ─────────────────│               │                │
   │                │                                │── Event ──────────────────────▶│
   │                │                                │  CustomerCreated              │
   │                │                                │               │    Welcome    │
   │◀── OTP ───────│                                │               │◀── Email ────│
   │                │                                │               │                │
   │─── Verify ───▶│                                │               │                │
   │    OTP         │── Verify OTP ▶│               │               │                │
   │                │◀── Verified ──│               │               │                │
   │                │── Update Status ──────────────▶│               │                │
   │                │   (VERIFIED)                   │               │                │
   │                │                                │               │                │
   │─── Upload ───▶│                                │               │                │
   │    ID + Selfie │── Initiate KYC ───────────────────────────────▶│               │
   │                │                                │               │── OCR ──────▶ │
   │                │                                │               │── Face Match ▶│
   │                │                                │               │               │
   │                │◀── KYC Result ─────────────────────────────────│               │
   │                │   (APPROVED)                   │               │               │
   │                │── Update KYC Level ────────────▶│              │               │
   │                │                                │── Event ─────────────────────▶│
   │                │                                │  KYCApproved                  │
   │◀── KYC ───────│                                │               │   Congrats   │
   │    Approved    │                                │               │◀─ Push+Email─│
```

### 3.2 Internal Transfer Flow (Saga)

```
Customer        BFF            Payment Svc      Account Svc      Kafka           Notification    Audit
   │             │                 │                │               │                │             │
   │── Transfer ▶│                 │                │               │                │             │
   │   Request   │── Validate ────▶│                │               │                │             │
   │             │   & Process     │                │               │                │             │
   │             │                 │── Check ──────▶│               │                │             │
   │             │                 │   Balance      │               │                │             │
   │             │                 │◀── OK ─────────│               │                │             │
   │             │                 │                │               │                │             │
   │             │                 │── Debit ──────▶│               │                │             │
   │             │                 │   Source       │               │                │             │
   │             │                 │◀── Debited ────│               │                │             │
   │             │                 │                │               │                │             │
   │             │                 │── Credit ─────▶│               │                │             │
   │             │                 │   Destination  │               │                │             │
   │             │                 │◀── Credited ───│               │                │             │
   │             │                 │                │               │                │             │
   │             │                 │── Publish ─────────────────────▶│               │             │
   │             │                 │   PaymentCompleted             │── Notify ─────▶│             │
   │             │                 │                │               │                │             │
   │             │                 │                │               │── Audit ───────────────────▶│
   │             │◀── Success ─────│                │               │                │             │
   │◀── Result ──│                 │                │               │                │             │
   │   Completed │                 │                │               │                │             │
```

### 3.3 Internal Transfer - Failure & Compensation

```
Customer        BFF            Payment Svc      Account Svc      Kafka           Notification
   │             │                 │                │               │                │
   │── Transfer ▶│                 │                │               │                │
   │             │── Process ─────▶│                │               │                │
   │             │                 │── Debit ──────▶│               │                │
   │             │                 │◀── Debited ────│               │                │
   │             │                 │                │               │                │
   │             │                 │── Credit ─────▶│               │                │
   │             │                 │   Destination  │               │                │
   │             │                 │◀── FAILED ─────│ (account frozen/closed)        │
   │             │                 │                │               │                │
   │             │                 │ ┌─────────────────────────┐    │                │
   │             │                 │ │ COMPENSATION TRIGGERED  │    │                │
   │             │                 │ └─────────────────────────┘    │                │
   │             │                 │                │               │                │
   │             │                 │── Reverse ────▶│               │                │
   │             │                 │   Debit        │               │                │
   │             │                 │◀── Reversed ───│               │                │
   │             │                 │                │               │                │
   │             │                 │── Publish ─────────────────────▶│               │
   │             │                 │   PaymentFailed                │── Alert ──────▶│
   │             │◀── Failed ──────│                │               │                │
   │◀── Error ───│                 │                │               │                │
   │  "Transfer  │                 │                │               │                │
   │   failed,   │                 │                │               │                │
   │   refunded" │                 │                │               │                │
```

### 3.4 External Transfer (NAPAS) Flow

```
Customer     BFF         Payment Svc    Account Svc    NAPAS Gateway    Fraud Svc      Kafka
   │          │              │               │              │               │            │
   │─ Transfer▶│              │               │              │               │            │
   │          │── Initiate──▶│               │              │               │            │
   │          │              │── Fraud ──────────────────────────────────────▶│           │
   │          │              │   Check        │              │               │            │
   │          │              │◀── Score: 15 ──────────────────────────────────│           │
   │          │              │   (Low risk)   │              │               │            │
   │          │              │               │              │               │            │
   │          │              │── Verify ─────────────────────▶│              │            │
   │          │              │   Beneficiary  │              │               │            │
   │          │              │◀── Name ──────────────────────│              │            │
   │          │              │   Confirmed    │              │               │            │
   │          │              │               │              │               │            │
   │          │              │── Debit ─────▶│              │               │            │
   │          │              │   + Fee        │              │               │            │
   │          │              │◀── OK ────────│              │               │            │
   │          │              │               │              │               │            │
   │          │              │── Submit ─────────────────────▶│              │            │
   │          │              │   Transfer     │              │               │            │
   │          │              │◀── ACK ───────────────────────│              │            │
   │          │              │   (Processing) │              │               │            │
   │          │◀── Status ───│               │              │               │            │
   │◀── Pending│  PROCESSING  │               │              │               │            │
   │          │              │               │              │               │            │
   │          │              │      ... (async callback) ... │               │            │
   │          │              │               │              │               │            │
   │          │              │◀── Callback ──────────────────│              │            │
   │          │              │   SUCCESS      │              │               │            │
   │          │              │── Publish ───────────────────────────────────────────────▶│
   │          │              │   PaymentCompleted            │               │            │
   │◀── Push ─────────────────────────────────────────────────────── Notification ──────│
   │  "Transfer│              │               │              │               │            │
   │  complete"│              │               │              │               │            │
```

### 3.5 Card Transaction Authorization

```
Merchant     Card Network    Card Svc       Account Svc    Fraud Svc      Kafka        Notification
   │              │              │               │              │            │              │
   │── Purchase ─▶│              │               │              │            │              │
   │              │── Auth ─────▶│               │              │            │              │
   │              │   Request    │               │              │            │              │
   │              │              │── Validate ──▶│              │            │              │
   │              │              │   Card Status │              │            │              │
   │              │              │   + Limits    │              │            │              │
   │              │              │◀── Valid ─────│              │            │              │
   │              │              │               │              │            │              │
   │              │              │── Fraud ─────────────────────▶│           │              │
   │              │              │   Check       │              │            │              │
   │              │              │◀── OK ──────────────────────│            │              │
   │              │              │               │              │            │              │
   │              │              │── Place ─────▶│              │            │              │
   │              │              │   Hold        │              │            │              │
   │              │              │◀── Held ──────│              │            │              │
   │              │              │               │              │            │              │
   │              │◀── Approved ─│               │              │            │              │
   │◀── Approved ─│  Auth Code   │               │              │            │              │
   │              │              │── Publish ─────────────────────────────────▶│            │
   │              │              │   CardTxnProcessed           │            │── Push ─────▶│
   │              │              │               │              │            │  "Purchase   │
   │              │              │               │              │            │   at Shop X" │
   │              │              │               │              │            │              │
   │     ... (settlement, typically 1-2 days) ...│              │            │              │
   │              │              │               │              │            │              │
   │              │── Settle ───▶│               │              │            │              │
   │              │              │── Convert ───▶│              │            │              │
   │              │              │   Hold→Debit  │              │            │              │
   │              │              │◀── Done ──────│              │            │              │
```

### 3.6 Loan Application Flow

```
Customer     BFF         Loan Svc       Customer Svc    Credit Bureau    Account Svc    Notification
   │          │              │               │              │               │              │
   │─ Apply ─▶│              │               │              │               │              │
   │          │── Submit ───▶│               │              │               │              │
   │          │              │── Get ───────▶│              │               │              │
   │          │              │   Profile      │              │               │              │
   │          │              │◀── Data ──────│              │               │              │
   │          │              │               │              │               │              │
   │          │              │── Credit ─────────────────────▶│              │              │
   │          │              │   Check        │              │               │              │
   │          │              │◀── Score: 750 ────────────────│              │              │
   │          │              │               │              │               │              │
   │          │              │ ┌─────────────────────────┐   │               │              │
   │          │              │ │ Decision Engine:        │   │               │              │
   │          │              │ │ Score=750 >= 700        │   │               │              │
   │          │              │ │ Amount=80M < 100M       │   │               │              │
   │          │              │ │ → AUTO APPROVE          │   │               │              │
   │          │              │ └─────────────────────────┘   │               │              │
   │          │              │               │              │               │              │
   │          │◀── Approved ─│               │              │               │              │
   │◀── Result│              │               │              │               │              │
   │          │              │               │              │               │── Notify ───▶│
   │          │              │               │              │               │              │
   │─ Accept ▶│              │               │              │               │              │
   │  Terms   │── Confirm ──▶│               │              │               │              │
   │          │              │── Disburse ──────────────────────────────────▶│             │
   │          │              │               │              │               │── Credit ──▶ │
   │          │              │               │              │               │   Account    │
   │          │◀── Done ─────│               │              │               │              │
   │◀── Loan ─│              │               │              │               │              │
   │  Active  │              │               │              │               │              │
```

### 3.7 Login with MFA Flow

```
Customer     Web/Mobile      Auth Svc        Redis          Notification     Audit
   │              │               │              │               │             │
   │── Login ────▶│               │              │               │             │
   │  (email+pw)  │── Validate ──▶│              │               │             │
   │              │   Credentials │              │               │             │
   │              │              │── Check ─────▶│              │             │
   │              │              │   Rate Limit  │               │             │
   │              │              │◀── OK ────────│              │             │
   │              │              │               │               │             │
   │              │              │ [Password hash check - Argon2id]            │
   │              │              │               │               │             │
   │              │◀── MFA ──────│              │               │             │
   │              │   Challenge  │               │               │             │
   │              │              │── Store ─────▶│              │             │
   │              │              │   OTP (5min)  │               │             │
   │              │              │               │── Send OTP ──▶│             │
   │◀── Enter ────│              │               │               │             │
   │    OTP       │              │               │               │             │
   │              │              │               │               │             │
   │── OTP ──────▶│              │               │               │             │
   │              │── Verify ───▶│               │               │             │
   │              │   OTP        │── Get OTP ───▶│              │             │
   │              │              │◀── OTP ───────│              │             │
   │              │              │               │               │             │
   │              │              │ [OTP Match ✓]  │               │             │
   │              │              │               │               │             │
   │              │              │── Create ────▶│              │             │
   │              │              │   Session     │               │             │
   │              │◀── Tokens ───│              │               │             │
   │              │   (AT + RT)  │               │               │             │
   │◀── Success ──│              │── Log ─────────────────────────────────────▶│
   │   Dashboard  │              │   LoginSuccess│               │             │
   │              │              │               │               │             │
   │              │              │ [If new device detected]      │             │
   │              │              │               │── Alert ─────▶│             │
   │              │              │               │  "New device" │             │
```

---

## 4. Data Ownership Map

| Service | Owns (Write) | Reads From | Publishes Events |
|---------|-------------|-----------|-----------------|
| Customer | customers, addresses, documents | - | CustomerCreated, CustomerUpdated |
| Account | accounts, holds, snapshots | Customer (ID validation) | AccountOpened, BalanceUpdated |
| Payment | transactions, events, beneficiaries, schedules | Account (balance), FX Rate | PaymentCompleted, PaymentFailed |
| Card | cards, card_transactions, limits | Account (linked), Customer | CardIssued, CardBlocked |
| Loan | applications, loans, schedules | Customer (profile), Account | LoanApproved, LoanDisbursed |
| Auth | credentials, sessions, mfa_devices | Customer (ID) | UserLoggedIn, PasswordChanged |
| Notification | notifications, preferences, templates | Customer (contact info) | NotificationSent |
| Audit | audit_logs | ALL (event consumer) | - |
| KYC | verifications, screenings, risk_scores | Customer (documents) | KYCApproved, SanctionHit |
| FX Rate | rates, rate_locks, rate_history | External (market feed) | RateUpdated |

---

## 5. Event Flow Topology

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Customer   │────▶│    Kafka    │────▶│ Notification│
│  Service    │     │             │     │  Service    │
└─────────────┘     │             │     └─────────────┘
                    │             │
┌─────────────┐     │  Topics:    │     ┌─────────────┐
│  Account    │────▶│             │────▶│   Audit     │
│  Service    │     │  customer.* │     │  Service    │
└─────────────┘     │  account.*  │     └─────────────┘
                    │  payment.*  │
┌─────────────┐     │  card.*     │     ┌─────────────┐
│  Payment    │────▶│  loan.*     │────▶│   Report    │
│  Service    │     │  auth.*     │     │  Service    │
└─────────────┘     │  kyc.*      │     └─────────────┘
                    │             │
┌─────────────┐     │             │     ┌─────────────┐
│  Card       │────▶│             │────▶│   Fraud     │
│  Service    │     │             │     │  Detection  │
└─────────────┘     │             │     └─────────────┘
                    │             │
┌─────────────┐     │             │
│  Loan       │────▶│             │
│  Service    │     └─────────────┘
└─────────────┘
```

---

## 6. API Call Dependencies (Synchronous)

### Critical Path Analysis

```
Transfer Request:
├── Auth Middleware (token validation) ────── 5ms
├── Payment Service
│   ├── Fraud Check (gRPC) ──────────────── 50ms
│   ├── Account Service: Check Balance ──── 10ms
│   ├── Account Service: Debit ──────────── 20ms
│   ├── Account Service: Credit ─────────── 20ms
│   └── Event Publishing ────────────────── 5ms
├── Total (internal transfer) ───────────── ~110ms
└── Budget remaining (200ms SLO) ────────── 90ms buffer
```

### Dependency Matrix (Sync Calls)

| Caller → | Customer | Account | Payment | Card | Loan | Auth | KYC | FX Rate |
|----------|----------|---------|---------|------|------|------|-----|---------|
| **BFF** | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | - | ✓ |
| **Payment** | - | ✓ | - | - | - | - | ✓ | ✓ |
| **Card** | - | ✓ | - | - | - | - | - | - |
| **Loan** | ✓ | ✓ | - | - | - | - | - | - |
| **Account** | ✓ | - | - | - | - | - | - | - |
| **KYC** | ✓ | - | - | - | - | - | - | - |
