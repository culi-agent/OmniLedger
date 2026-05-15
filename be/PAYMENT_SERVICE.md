# Payment Service

## Overview

The Payment Service handles all transaction processing including internal transfers, external (interbank) transfers, international transfers, and bill payments. It implements Event Sourcing and the Saga pattern for distributed transactions.

## Bounded Context

- **Aggregate Root**: Transaction
- **Entities**: TransactionEvent, ScheduledPayment, Beneficiary
- **Value Objects**: TransactionId, ReferenceNumber, Amount, Fee
- **Domain Events**: PaymentInitiated, PaymentCompleted, PaymentFailed, PaymentReversed

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /v1/payments/transfers/internal | Internal transfer |
| POST | /v1/payments/transfers/external | Interbank transfer |
| POST | /v1/payments/transfers/international | International wire |
| POST | /v1/payments/bills | Bill payment |
| GET | /v1/payments/transactions/{id} | Get transaction details |
| GET | /v1/payments/transactions | List transactions |
| POST | /v1/payments/transactions/{id}/reverse | Reverse transaction |
| GET | /v1/payments/beneficiaries | List saved beneficiaries |
| POST | /v1/payments/beneficiaries | Add beneficiary |

## Transaction Processing Flow (Saga)

### Internal Transfer Saga
```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Validate   │────▶│  Debit      │────▶│  Credit     │────▶│  Complete   │
│  Request    │     │  Source     │     │  Destination│     │  Transaction│
└─────────────┘     └──────┬──────┘     └──────┬──────┘     └─────────────┘
                           │                    │
                    (on failure)          (on failure)
                           │                    │
                    ┌──────▼──────┐     ┌──────▼──────┐
                    │  Mark       │     │  Reverse    │
                    │  Failed     │     │  Debit      │
                    └─────────────┘     └─────────────┘
```

### Event Sourcing
```
Transaction Aggregate Events:
├── PaymentInitiated     (amount, from, to, description)
├── FraudCheckPassed     (risk_score)
├── SourceAccountDebited (balance_after)
├── DestAccountCredited  (balance_after)
├── PaymentCompleted     (reference_number, completed_at)
└── ReceiptGenerated     (receipt_url)

On failure:
├── FraudCheckFailed     (reason)
├── InsufficientFunds    (available, requested)
├── DebitReversed        (reversal_reference)
└── PaymentFailed        (failure_code, reason)
```

## Business Rules

1. **Idempotency**: All payment requests must include idempotency key
2. **Daily Limits**: Based on customer KYC level and account type
3. **Fraud Check**: Real-time risk scoring before execution
4. **Cut-off Times**: External transfers have cut-off (16:00 local)
5. **Fee Calculation**: Variable by transfer type, amount, and destination
6. **FX Conversion**: Real-time rate lock for 30 seconds for international
7. **Sanctions Check**: All beneficiaries screened against sanctions lists
8. **Duplicate Detection**: Same amount+recipient within 5 minutes triggers confirmation

## Fee Structure

| Transfer Type | Fee | Processing Time |
|--------------|-----|-----------------|
| Internal (same bank) | Free | Instant |
| External (NAPAS) | 5,500 VND | < 30 seconds |
| External (Citad) | 11,000 VND | 1-2 hours |
| International (SWIFT) | 0.05% (min 200,000 VND) | 1-3 days |
| Bill Payment | Free - 3,300 VND | Instant |

## Domain Events Published

| Event | Trigger | Consumers |
|-------|---------|-----------|
| PaymentInitiated | Transfer request received | Fraud, Audit |
| PaymentCompleted | Successful settlement | Account, Notification, Audit |
| PaymentFailed | Processing error | Notification, Audit |
| PaymentReversed | Reversal processed | Account, Notification |

## Dependencies

- **Downstream**: Account Service (debit/credit), FX Rate Service (conversion), KYC Service (sanctions)
- **Upstream**: Card Service (card transactions), Loan Service (loan payments)
