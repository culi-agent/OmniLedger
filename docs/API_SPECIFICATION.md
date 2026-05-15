# OmniLedger - API Specification

## API Design Principles

- RESTful design following OpenAPI 3.0 specification
- Versioned APIs (v1, v2, etc.)
- Consistent error response format
- Pagination for list endpoints
- HATEOAS links for discoverability
- Rate limiting per client/tier

## Base URL

```
Production: https://api.omniledger.io/v1
Staging:    https://api.staging.omniledger.io/v1
```

## Authentication

All API calls require authentication via OAuth 2.0 Bearer token:

```http
Authorization: Bearer <access_token>
```

### Token Endpoints

```
POST /auth/token          - Get access token
POST /auth/refresh        - Refresh access token
POST /auth/revoke         - Revoke token
```

## Common Headers

| Header | Required | Description |
|--------|----------|-------------|
| Authorization | Yes | Bearer token |
| X-Request-ID | Yes | Unique request identifier (UUID) |
| X-Idempotency-Key | Conditional | Required for POST/PUT operations |
| Content-Type | Yes | application/json |
| Accept | No | application/json (default) |

## Error Response Format

```json
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Account balance is insufficient for this transaction",
    "details": [
      {
        "field": "amount",
        "reason": "Requested amount exceeds available balance",
        "metadata": {
          "available_balance": "1000.00",
          "requested_amount": "1500.00"
        }
      }
    ],
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2025-01-15T10:30:00Z"
  }
}
```

## Standard HTTP Status Codes

| Code | Usage |
|------|-------|
| 200 | Successful GET/PUT |
| 201 | Successful POST (resource created) |
| 202 | Accepted (async processing) |
| 204 | Successful DELETE |
| 400 | Bad Request (validation error) |
| 401 | Unauthorized (invalid/missing token) |
| 403 | Forbidden (insufficient permissions) |
| 404 | Not Found |
| 409 | Conflict (duplicate/state conflict) |
| 422 | Unprocessable Entity |
| 429 | Too Many Requests (rate limited) |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

---

## Customer Service APIs

### Create Customer
```http
POST /customers
```

**Request Body:**
```json
{
  "type": "INDIVIDUAL",
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@email.com",
  "phone": "+84901234567",
  "date_of_birth": "1990-05-15",
  "address": {
    "line1": "123 Main Street",
    "line2": "Apt 4B",
    "city": "Ho Chi Minh",
    "state": "HCM",
    "postal_code": "700000",
    "country": "VN"
  },
  "identity_documents": [
    {
      "type": "NATIONAL_ID",
      "number": "0123456789",
      "issued_date": "2015-01-01",
      "expiry_date": "2030-01-01",
      "issued_by": "Ministry of Public Security"
    }
  ]
}
```

**Response (201):**
```json
{
  "id": "cust_01HXYZ123456789",
  "type": "INDIVIDUAL",
  "status": "PENDING_VERIFICATION",
  "first_name": "John",
  "last_name": "Doe",
  "email": "john.doe@email.com",
  "phone": "+84901234567",
  "kyc_status": "NOT_STARTED",
  "created_at": "2025-01-15T10:00:00Z",
  "updated_at": "2025-01-15T10:00:00Z"
}
```

### Get Customer
```http
GET /customers/{customer_id}
```

### Update Customer
```http
PUT /customers/{customer_id}
```

### List Customers (Admin)
```http
GET /customers?page=1&limit=20&status=ACTIVE&search=john
```

---

## Account Service APIs

### Create Account
```http
POST /accounts
```

**Request Body:**
```json
{
  "customer_id": "cust_01HXYZ123456789",
  "type": "SAVINGS",
  "currency": "VND",
  "nickname": "My Savings",
  "initial_deposit": {
    "amount": "5000000",
    "source": "CASH"
  }
}
```

**Response (201):**
```json
{
  "id": "acc_01HABC987654321",
  "customer_id": "cust_01HXYZ123456789",
  "account_number": "1234567890123456",
  "type": "SAVINGS",
  "status": "ACTIVE",
  "currency": "VND",
  "balance": {
    "available": "5000000.00",
    "current": "5000000.00",
    "pending": "0.00"
  },
  "nickname": "My Savings",
  "interest_rate": "4.5",
  "opened_at": "2025-01-15T10:00:00Z",
  "created_at": "2025-01-15T10:00:00Z"
}
```

### Get Account Balance
```http
GET /accounts/{account_id}/balance
```

### Get Account Statement
```http
GET /accounts/{account_id}/statements?from=2025-01-01&to=2025-01-31&format=PDF
```

### List Customer Accounts
```http
GET /customers/{customer_id}/accounts
```

### Freeze/Unfreeze Account
```http
POST /accounts/{account_id}/freeze
POST /accounts/{account_id}/unfreeze
```

---

## Payment Service APIs

### Internal Transfer
```http
POST /payments/transfers/internal
```

**Request Body:**
```json
{
  "from_account_id": "acc_01HABC987654321",
  "to_account_id": "acc_01HDEF123456789",
  "amount": "1000000",
  "currency": "VND",
  "description": "Rent payment",
  "scheduled_at": null,
  "metadata": {
    "category": "RENT"
  }
}
```

**Response (201):**
```json
{
  "id": "txn_01HGHI456789012",
  "type": "INTERNAL_TRANSFER",
  "status": "COMPLETED",
  "from_account": "acc_01HABC987654321",
  "to_account": "acc_01HDEF123456789",
  "amount": "1000000",
  "currency": "VND",
  "fee": "0",
  "description": "Rent payment",
  "reference_number": "TXN20250115100000001",
  "completed_at": "2025-01-15T10:00:01Z",
  "created_at": "2025-01-15T10:00:00Z"
}
```

### External Transfer (Interbank)
```http
POST /payments/transfers/external
```

**Request Body:**
```json
{
  "from_account_id": "acc_01HABC987654321",
  "beneficiary": {
    "name": "Jane Smith",
    "account_number": "9876543210",
    "bank_code": "VCB",
    "bank_name": "Vietcombank"
  },
  "amount": "2000000",
  "currency": "VND",
  "description": "Payment for services",
  "transfer_type": "NAPAS"
}
```

### International Transfer
```http
POST /payments/transfers/international
```

### Bill Payment
```http
POST /payments/bills
```

### Get Transaction
```http
GET /payments/transactions/{transaction_id}
```

### List Transactions
```http
GET /payments/transactions?account_id=acc_01H...&from=2025-01-01&to=2025-01-31&page=1&limit=50
```

---

## Card Service APIs

### Issue Virtual Card
```http
POST /cards
```

**Request Body:**
```json
{
  "customer_id": "cust_01HXYZ123456789",
  "linked_account_id": "acc_01HABC987654321",
  "type": "DEBIT",
  "variant": "VIRTUAL",
  "card_brand": "VISA",
  "spending_limits": {
    "daily": "50000000",
    "monthly": "500000000",
    "per_transaction": "20000000"
  }
}
```

### Activate Card
```http
POST /cards/{card_id}/activate
```

### Block/Unblock Card
```http
POST /cards/{card_id}/block
POST /cards/{card_id}/unblock
```

### Update Spending Limits
```http
PUT /cards/{card_id}/limits
```

### Get Card Transactions
```http
GET /cards/{card_id}/transactions?from=2025-01-01&to=2025-01-31
```

---

## Loan Service APIs

### Loan Application
```http
POST /loans/applications
```

**Request Body:**
```json
{
  "customer_id": "cust_01HXYZ123456789",
  "type": "PERSONAL",
  "amount": "100000000",
  "currency": "VND",
  "term_months": 12,
  "purpose": "HOME_IMPROVEMENT",
  "collateral": null,
  "income_declaration": {
    "monthly_income": "30000000",
    "employer": "Tech Corp",
    "employment_duration_months": 24
  }
}
```

### Get Loan Status
```http
GET /loans/{loan_id}
```

### Get Repayment Schedule
```http
GET /loans/{loan_id}/schedule
```

### Make Loan Payment
```http
POST /loans/{loan_id}/payments
```

---

## Notification Service APIs

### Get Notifications
```http
GET /notifications?page=1&limit=20&read=false
```

### Mark as Read
```http
PUT /notifications/{notification_id}/read
```

### Update Preferences
```http
PUT /notifications/preferences
```

**Request Body:**
```json
{
  "channels": {
    "push": true,
    "email": true,
    "sms": true
  },
  "categories": {
    "transactions": { "push": true, "email": true, "sms": true },
    "promotions": { "push": true, "email": true, "sms": false },
    "security": { "push": true, "email": true, "sms": true },
    "account_updates": { "push": true, "email": true, "sms": false }
  }
}
```

---

## Pagination Response Format

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total_items": 150,
    "total_pages": 8,
    "has_next": true,
    "has_previous": false
  },
  "links": {
    "self": "/v1/transactions?page=1&limit=20",
    "next": "/v1/transactions?page=2&limit=20",
    "last": "/v1/transactions?page=8&limit=20"
  }
}
```

## Rate Limiting

| Tier | Requests/min | Burst |
|------|-------------|-------|
| Free | 60 | 10 |
| Standard | 600 | 100 |
| Premium | 6000 | 1000 |
| Enterprise | Custom | Custom |

Rate limit headers returned:
```http
X-RateLimit-Limit: 600
X-RateLimit-Remaining: 598
X-RateLimit-Reset: 1705312800
```

## Webhooks

### Supported Events
- `payment.completed`
- `payment.failed`
- `account.created`
- `account.frozen`
- `card.transaction`
- `loan.approved`
- `loan.rejected`
- `kyc.completed`

### Webhook Payload
```json
{
  "id": "evt_01HJKL789012345",
  "type": "payment.completed",
  "created_at": "2025-01-15T10:00:00Z",
  "data": {
    "transaction_id": "txn_01HGHI456789012",
    "amount": "1000000",
    "currency": "VND",
    "status": "COMPLETED"
  },
  "metadata": {
    "attempt": 1,
    "webhook_url": "https://partner.com/webhooks/omniledger"
  }
}
```
