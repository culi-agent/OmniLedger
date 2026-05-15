# Card Service

## Overview

The Card Service manages the complete card lifecycle including issuance, activation, blocking, spending limits, and card transaction processing.

## Bounded Context

- **Aggregate Root**: Card
- **Entities**: CardTransaction, SpendingLimit
- **Value Objects**: CardId, CardNumber (tokenized), CVV (encrypted), ExpiryDate
- **Domain Events**: CardIssued, CardActivated, CardBlocked, CardTransactionProcessed

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /v1/cards | Issue new card |
| GET | /v1/cards/{id} | Get card details |
| POST | /v1/cards/{id}/activate | Activate card |
| POST | /v1/cards/{id}/block | Block card |
| POST | /v1/cards/{id}/unblock | Unblock card |
| PUT | /v1/cards/{id}/limits | Update spending limits |
| PUT | /v1/cards/{id}/pin | Change PIN |
| GET | /v1/cards/{id}/transactions | Get card transactions |
| POST | /v1/cards/{id}/replace | Request card replacement |
| PUT | /v1/cards/{id}/settings | Update card settings |

## Card Types

| Type | Brand | Features |
|------|-------|----------|
| Debit Virtual | Visa/Mastercard | Online transactions, instant issue |
| Debit Physical | Visa/Mastercard | ATM, POS, contactless |
| Credit Classic | Visa | Credit limit up to 100M VND |
| Credit Gold | Visa/Mastercard | Higher limits, rewards |
| Prepaid | Visa | Fixed balance, gift cards |

## Card Security

### Tokenization
- Raw card numbers NEVER stored in service database
- Card numbers tokenized via payment processor (Visa Token Service)
- Only last 4 digits + hash stored for identification

### PCI-DSS Scope Reduction
```
Card data flow:
Customer → (TLS) → API Gateway → (TLS) → Card Service → (HSM) → Token Vault
                                                 ↓
                                         Payment Processor (Visa/MC)
```

### 3D Secure Authentication
- 3DS2 for all online transactions
- Device fingerprinting integration
- Risk-based authentication (frictionless for low-risk)

## Business Rules

1. Maximum 5 active cards per customer
2. Virtual cards issued instantly, physical cards 3-5 business days
3. Card auto-blocked after 3 consecutive wrong PIN attempts
4. Spending limits enforced per-transaction, daily, and monthly
5. International transactions disabled by default (opt-in)
6. Contactless limit: 1,000,000 VND per transaction
7. Card expiry: 3 years from issuance date
8. Auto-renewal 30 days before expiry

## Domain Events Published

| Event | Trigger | Consumers |
|-------|---------|-----------|
| CardIssued | New card created | Notification, Audit |
| CardActivated | Customer activates | Notification |
| CardBlocked | Block action | Notification, Payment |
| CardTransactionProcessed | Authorization | Account, Notification, Fraud |
| CardLimitExceeded | Limit breach attempt | Notification, Fraud |

## Dependencies

- **Downstream**: Account Service (linked account), Payment Processor (Visa/MC network)
- **Upstream**: Payment Service (settlement), Fraud Service (risk scoring)
