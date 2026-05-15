# Account Service

## Overview

The Account Service manages bank accounts including creation, balance management, holds, and account lifecycle operations.

## Bounded Context

- **Aggregate Root**: Account
- **Entities**: AccountHold, BalanceSnapshot
- **Value Objects**: AccountId, AccountNumber, Balance, Currency
- **Domain Events**: AccountOpened, AccountClosed, BalanceUpdated, AccountFrozen

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /v1/accounts | Open new account |
| GET | /v1/accounts/{id} | Get account details |
| GET | /v1/accounts/{id}/balance | Get current balance |
| GET | /v1/accounts/{id}/statements | Get account statements |
| POST | /v1/accounts/{id}/freeze | Freeze account |
| POST | /v1/accounts/{id}/unfreeze | Unfreeze account |
| POST | /v1/accounts/{id}/close | Close account |
| GET | /v1/customers/{id}/accounts | List customer accounts |

## gRPC Interface

```protobuf
syntax = "proto3";
package omniledger.account.v1;

service AccountService {
  rpc CreateAccount(CreateAccountRequest) returns (Account);
  rpc GetAccount(GetAccountRequest) returns (Account);
  rpc GetBalance(GetBalanceRequest) returns (Balance);
  rpc DebitAccount(DebitRequest) returns (DebitResponse);
  rpc CreditAccount(CreditRequest) returns (CreditResponse);
  rpc PlaceHold(PlaceHoldRequest) returns (HoldResponse);
  rpc ReleaseHold(ReleaseHoldRequest) returns (HoldResponse);
}

message Balance {
  string available = 1;
  string current = 2;
  string pending = 3;
  string currency = 4;
}

message DebitRequest {
  string account_id = 1;
  string amount = 2;
  string currency = 3;
  string reference_id = 4;
  string idempotency_key = 5;
}
```

## Balance Management

### Balance Types
- **Current Balance**: Actual balance including pending transactions
- **Available Balance**: Current - holds - pending debits
- **Pending Balance**: Authorized but not yet settled

### Concurrency Control
- Optimistic locking with version field
- Distributed lock (Redis) for cross-instance consistency
- Double-entry bookkeeping for every balance change

### Balance Update Flow
```
1. Acquire distributed lock (Redis)
2. Read current balance + version
3. Validate sufficient funds (available >= amount)
4. Update balance with version check
5. Publish BalanceUpdated event
6. Release lock
```

## Business Rules

1. Customer must be verified (KYC Level 1+) to open account
2. Maximum 10 accounts per customer
3. Minimum balance varies by account type (SAVINGS: 50,000 VND)
4. Account closure requires zero balance and no pending transactions
5. Frozen accounts cannot process debits (credits still allowed)
6. Daily transaction limits based on KYC level
7. Interest calculated daily, paid monthly for SAVINGS accounts

## Domain Events Published

| Event | Trigger | Consumers |
|-------|---------|-----------|
| AccountOpened | New account created | Notification, Audit |
| AccountClosed | Account closure | Card, Payment, Audit |
| AccountFrozen | Compliance/fraud | Card, Payment, Notification |
| BalanceUpdated | Any balance change | Notification (threshold alerts) |
| InterestAccrued | Daily interest calc | Report Service |

## Dependencies

- **Downstream**: Customer Service (verify customer exists)
- **Upstream**: Payment Service (debit/credit), Card Service (linked account)
