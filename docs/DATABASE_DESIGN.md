# OmniLedger - Database Design

## Overview

OmniLedger follows the **Database per Service** pattern. Each microservice owns and manages its own database, ensuring loose coupling and independent scalability.

## Customer Service Database (PostgreSQL)

### Schema: `customer_service`

```sql
-- Customers table
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type            VARCHAR(20) NOT NULL CHECK (type IN ('INDIVIDUAL', 'CORPORATE')),
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING_VERIFICATION',
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    email           VARCHAR(255) UNIQUE NOT NULL,
    phone           VARCHAR(20) UNIQUE NOT NULL,
    date_of_birth   DATE,
    nationality     VARCHAR(3),
    tax_id          VARCHAR(50),
    kyc_status      VARCHAR(20) DEFAULT 'NOT_STARTED',
    kyc_level       INTEGER DEFAULT 0,
    risk_score      DECIMAL(5,2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

-- Customer addresses
CREATE TABLE customer_addresses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    type            VARCHAR(20) NOT NULL CHECK (type IN ('HOME', 'WORK', 'MAILING')),
    line1           VARCHAR(255) NOT NULL,
    line2           VARCHAR(255),
    city            VARCHAR(100) NOT NULL,
    state           VARCHAR(100),
    postal_code     VARCHAR(20),
    country         VARCHAR(3) NOT NULL,
    is_primary      BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Identity documents
CREATE TABLE identity_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    type            VARCHAR(30) NOT NULL,
    number          VARCHAR(100) NOT NULL,
    issued_date     DATE,
    expiry_date     DATE,
    issued_by       VARCHAR(200),
    document_url    VARCHAR(500),
    verified        BOOLEAN DEFAULT FALSE,
    verified_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_customers_email ON customers(email);
CREATE INDEX idx_customers_phone ON customers(phone);
CREATE INDEX idx_customers_status ON customers(status);
CREATE INDEX idx_customers_kyc_status ON customers(kyc_status);
CREATE INDEX idx_customer_addresses_customer_id ON customer_addresses(customer_id);
CREATE INDEX idx_identity_documents_customer_id ON identity_documents(customer_id);
```

## Account Service Database (PostgreSQL)

### Schema: `account_service`

```sql
-- Accounts table
CREATE TABLE accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL,
    account_number  VARCHAR(20) UNIQUE NOT NULL,
    type            VARCHAR(20) NOT NULL CHECK (type IN ('SAVINGS', 'CHECKING', 'FIXED_DEPOSIT', 'LOAN')),
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    currency        VARCHAR(3) NOT NULL DEFAULT 'VND',
    available_balance DECIMAL(18,2) NOT NULL DEFAULT 0,
    current_balance   DECIMAL(18,2) NOT NULL DEFAULT 0,
    pending_balance   DECIMAL(18,2) NOT NULL DEFAULT 0,
    interest_rate     DECIMAL(6,4),
    overdraft_limit   DECIMAL(18,2) DEFAULT 0,
    nickname          VARCHAR(100),
    opened_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    closed_at         TIMESTAMPTZ,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version           INTEGER NOT NULL DEFAULT 1
);

-- Account holds (frozen amounts)
CREATE TABLE account_holds (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id      UUID NOT NULL REFERENCES accounts(id),
    amount          DECIMAL(18,2) NOT NULL,
    reason          VARCHAR(200),
    hold_type       VARCHAR(20) NOT NULL,
    expires_at      TIMESTAMPTZ,
    released_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Balance snapshots (daily)
CREATE TABLE balance_snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    account_id      UUID NOT NULL REFERENCES accounts(id),
    snapshot_date   DATE NOT NULL,
    opening_balance DECIMAL(18,2) NOT NULL,
    closing_balance DECIMAL(18,2) NOT NULL,
    total_credits   DECIMAL(18,2) NOT NULL DEFAULT 0,
    total_debits    DECIMAL(18,2) NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(account_id, snapshot_date)
);

-- Indexes
CREATE INDEX idx_accounts_customer_id ON accounts(customer_id);
CREATE INDEX idx_accounts_account_number ON accounts(account_number);
CREATE INDEX idx_accounts_status ON accounts(status);
CREATE INDEX idx_account_holds_account_id ON account_holds(account_id);
CREATE INDEX idx_balance_snapshots_account_date ON balance_snapshots(account_id, snapshot_date);
```

## Payment Service Database (PostgreSQL)

### Schema: `payment_service`

```sql
-- Transactions table
CREATE TABLE transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reference_number VARCHAR(30) UNIQUE NOT NULL,
    type            VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    from_account_id UUID,
    to_account_id   UUID,
    amount          DECIMAL(18,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL,
    fee             DECIMAL(18,2) DEFAULT 0,
    exchange_rate   DECIMAL(12,6),
    description     VARCHAR(500),
    category        VARCHAR(50),
    channel         VARCHAR(20) NOT NULL,
    idempotency_key VARCHAR(100) UNIQUE,
    initiated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ,
    failed_at       TIMESTAMPTZ,
    failure_reason  VARCHAR(500),
    metadata        JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Transaction events (Event Sourcing)
CREATE TABLE transaction_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id  UUID NOT NULL REFERENCES transactions(id),
    event_type      VARCHAR(50) NOT NULL,
    event_data      JSONB NOT NULL,
    sequence_number INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(transaction_id, sequence_number)
);

-- Beneficiaries (saved recipients)
CREATE TABLE beneficiaries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL,
    name            VARCHAR(200) NOT NULL,
    account_number  VARCHAR(30) NOT NULL,
    bank_code       VARCHAR(20),
    bank_name       VARCHAR(200),
    type            VARCHAR(20) NOT NULL,
    nickname        VARCHAR(100),
    is_verified     BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Scheduled payments
CREATE TABLE scheduled_payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL,
    from_account_id UUID NOT NULL,
    beneficiary_id  UUID REFERENCES beneficiaries(id),
    amount          DECIMAL(18,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL,
    frequency       VARCHAR(20) NOT NULL,
    next_execution  TIMESTAMPTZ NOT NULL,
    last_executed   TIMESTAMPTZ,
    description     VARCHAR(500),
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_transactions_from_account ON transactions(from_account_id);
CREATE INDEX idx_transactions_to_account ON transactions(to_account_id);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_created_at ON transactions(created_at);
CREATE INDEX idx_transactions_reference ON transactions(reference_number);
CREATE INDEX idx_transaction_events_txn_id ON transaction_events(transaction_id);
CREATE INDEX idx_beneficiaries_customer_id ON beneficiaries(customer_id);
CREATE INDEX idx_scheduled_payments_next ON scheduled_payments(next_execution) WHERE status = 'ACTIVE';
```

## Card Service Database (PostgreSQL)

### Schema: `card_service`

```sql
-- Cards table
CREATE TABLE cards (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL,
    linked_account_id UUID NOT NULL,
    card_number_hash VARCHAR(64) NOT NULL,
    card_number_last4 VARCHAR(4) NOT NULL,
    type            VARCHAR(20) NOT NULL CHECK (type IN ('DEBIT', 'CREDIT', 'PREPAID')),
    variant         VARCHAR(20) NOT NULL CHECK (variant IN ('PHYSICAL', 'VIRTUAL')),
    brand           VARCHAR(20) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'INACTIVE',
    expiry_month    INTEGER NOT NULL,
    expiry_year     INTEGER NOT NULL,
    daily_limit     DECIMAL(18,2),
    monthly_limit   DECIMAL(18,2),
    per_txn_limit   DECIMAL(18,2),
    pin_set         BOOLEAN DEFAULT FALSE,
    contactless_enabled BOOLEAN DEFAULT TRUE,
    online_enabled  BOOLEAN DEFAULT TRUE,
    international_enabled BOOLEAN DEFAULT FALSE,
    issued_at       TIMESTAMPTZ,
    activated_at    TIMESTAMPTZ,
    blocked_at      TIMESTAMPTZ,
    block_reason    VARCHAR(200),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Card transactions
CREATE TABLE card_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    card_id         UUID NOT NULL REFERENCES cards(id),
    transaction_id  UUID,
    amount          DECIMAL(18,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL,
    merchant_name   VARCHAR(200),
    merchant_category VARCHAR(10),
    merchant_city   VARCHAR(100),
    merchant_country VARCHAR(3),
    type            VARCHAR(20) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    auth_code       VARCHAR(10),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_cards_customer_id ON cards(customer_id);
CREATE INDEX idx_cards_status ON cards(status);
CREATE INDEX idx_card_transactions_card_id ON card_transactions(card_id);
CREATE INDEX idx_card_transactions_created_at ON card_transactions(created_at);
```

## Loan Service Database (PostgreSQL)

### Schema: `loan_service`

```sql
-- Loan applications
CREATE TABLE loan_applications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL,
    type            VARCHAR(30) NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'SUBMITTED',
    amount          DECIMAL(18,2) NOT NULL,
    currency        VARCHAR(3) NOT NULL DEFAULT 'VND',
    term_months     INTEGER NOT NULL,
    interest_rate   DECIMAL(6,4),
    purpose         VARCHAR(50),
    monthly_income  DECIMAL(18,2),
    credit_score    INTEGER,
    decision        VARCHAR(20),
    decision_at     TIMESTAMPTZ,
    decision_reason VARCHAR(500),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Active loans
CREATE TABLE loans (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    application_id  UUID REFERENCES loan_applications(id),
    customer_id     UUID NOT NULL,
    disbursement_account_id UUID NOT NULL,
    type            VARCHAR(30) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    principal       DECIMAL(18,2) NOT NULL,
    outstanding_balance DECIMAL(18,2) NOT NULL,
    interest_rate   DECIMAL(6,4) NOT NULL,
    term_months     INTEGER NOT NULL,
    monthly_payment DECIMAL(18,2) NOT NULL,
    disbursed_at    TIMESTAMPTZ,
    maturity_date   DATE NOT NULL,
    next_payment_date DATE,
    payments_made   INTEGER DEFAULT 0,
    late_payments   INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Loan repayment schedule
CREATE TABLE loan_schedule (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    loan_id         UUID NOT NULL REFERENCES loans(id),
    installment_number INTEGER NOT NULL,
    due_date        DATE NOT NULL,
    principal_amount DECIMAL(18,2) NOT NULL,
    interest_amount DECIMAL(18,2) NOT NULL,
    total_amount    DECIMAL(18,2) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    paid_at         TIMESTAMPTZ,
    paid_amount     DECIMAL(18,2),
    late_fee        DECIMAL(18,2) DEFAULT 0,
    UNIQUE(loan_id, installment_number)
);

-- Indexes
CREATE INDEX idx_loan_applications_customer_id ON loan_applications(customer_id);
CREATE INDEX idx_loan_applications_status ON loan_applications(status);
CREATE INDEX idx_loans_customer_id ON loans(customer_id);
CREATE INDEX idx_loans_status ON loans(status);
CREATE INDEX idx_loan_schedule_loan_id ON loan_schedule(loan_id);
CREATE INDEX idx_loan_schedule_due_date ON loan_schedule(due_date) WHERE status = 'PENDING';
```

## Notification Service Database (MongoDB)

```javascript
// notifications collection
{
  _id: ObjectId,
  customer_id: String,
  type: String, // "TRANSACTION", "SECURITY", "PROMOTION", "SYSTEM"
  channel: String, // "PUSH", "EMAIL", "SMS"
  title: String,
  body: String,
  data: Object, // flexible payload
  status: String, // "PENDING", "SENT", "DELIVERED", "FAILED", "READ"
  read_at: Date,
  sent_at: Date,
  delivered_at: Date,
  created_at: Date,
  expires_at: Date
}

// notification_preferences collection
{
  _id: ObjectId,
  customer_id: String,
  channels: {
    push: Boolean,
    email: Boolean,
    sms: Boolean
  },
  categories: {
    transactions: { push: Boolean, email: Boolean, sms: Boolean },
    security: { push: Boolean, email: Boolean, sms: Boolean },
    promotions: { push: Boolean, email: Boolean, sms: Boolean },
    account_updates: { push: Boolean, email: Boolean, sms: Boolean }
  },
  quiet_hours: {
    enabled: Boolean,
    start: String, // "22:00"
    end: String    // "07:00"
  },
  updated_at: Date
}
```

## Audit Service Database (MongoDB)

```javascript
// audit_logs collection
{
  _id: ObjectId,
  event_id: String, // UUID
  event_type: String,
  actor: {
    type: String, // "CUSTOMER", "OPERATOR", "SYSTEM"
    id: String,
    ip_address: String,
    user_agent: String
  },
  resource: {
    type: String, // "ACCOUNT", "TRANSACTION", "CUSTOMER"
    id: String
  },
  action: String, // "CREATE", "UPDATE", "DELETE", "VIEW"
  changes: {
    before: Object,
    after: Object
  },
  metadata: Object,
  timestamp: Date,
  retention_until: Date
}

// Indexes
db.audit_logs.createIndex({ "actor.id": 1, "timestamp": -1 })
db.audit_logs.createIndex({ "resource.type": 1, "resource.id": 1 })
db.audit_logs.createIndex({ "event_type": 1, "timestamp": -1 })
db.audit_logs.createIndex({ "retention_until": 1 }, { expireAfterSeconds: 0 })
```

## Redis Cache Strategy

```
# Session storage
session:{session_id} -> JSON (TTL: 30min)

# Account balance cache
balance:{account_id} -> JSON (TTL: 5s, invalidate on transaction)

# Rate limiting
ratelimit:{client_id}:{endpoint} -> counter (TTL: 60s)

# OTP storage
otp:{customer_id}:{purpose} -> hash (TTL: 5min)

# Customer profile cache
customer:{customer_id} -> JSON (TTL: 5min)

# Idempotency keys
idempotency:{key} -> JSON (TTL: 24h)

# Distributed locks
lock:{resource}:{id} -> owner (TTL: 30s)
```

## Data Migration Strategy

- Use **Flyway** for PostgreSQL schema migrations
- Versioned migration files: `V001__create_customers_table.sql`
- Separate migration per service
- Zero-downtime migrations using expand-contract pattern
- Backward-compatible schema changes only
