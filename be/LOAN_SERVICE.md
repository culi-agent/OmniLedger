# Loan Service

## Overview

The Loan Service manages the complete loan lifecycle from application through disbursement, repayment, and closure. It includes credit scoring, loan origination, and collection management.

## Bounded Context

- **Aggregate Root**: Loan, LoanApplication
- **Entities**: RepaymentSchedule, Collateral, LoanPayment
- **Value Objects**: LoanId, InterestRate, Term, EMI
- **Domain Events**: LoanApplied, LoanApproved, LoanDisbursed, PaymentReceived, LoanClosed

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /v1/loans/applications | Submit loan application |
| GET | /v1/loans/applications/{id} | Get application status |
| GET | /v1/loans/{id} | Get loan details |
| GET | /v1/loans/{id}/schedule | Get repayment schedule |
| POST | /v1/loans/{id}/payments | Make loan payment |
| POST | /v1/loans/{id}/prepay | Prepayment/early closure |
| GET | /v1/loans/calculator | Calculate EMI/eligibility |
| GET | /v1/customers/{id}/loans | List customer loans |

## Loan Products

| Product | Term | Rate | Max Amount | Collateral |
|---------|------|------|-----------|-----------|
| Personal Loan | 6-60 months | 12-24% p.a. | 500M VND | No |
| Home Loan | 60-360 months | 8-12% p.a. | 10B VND | Yes |
| Auto Loan | 12-84 months | 9-15% p.a. | 2B VND | Yes |
| Business Loan | 12-120 months | 10-18% p.a. | 5B VND | Yes/No |
| Overdraft | Revolving | 15-20% p.a. | 200M VND | No |

## Loan Origination Workflow

```
Application → Eligibility Check → Credit Scoring → Document Verification
      ↓                                                       ↓
   Rejected ←── Decision Engine ──→ Approved → Disbursement → Active Loan
                     ↓
              Manual Review (edge cases)
```

### Credit Scoring Model
- **Input**: Income, employment, credit history, existing debt, age
- **Output**: Score (300-900) + risk category
- **Auto-approve threshold**: Score >= 700, amount < 100M VND
- **Auto-reject threshold**: Score < 400

## Repayment Calculation

### EMI Formula (Reducing Balance)
```
EMI = P × r × (1 + r)^n / ((1 + r)^n - 1)

Where:
  P = Principal loan amount
  r = Monthly interest rate (annual rate / 12)
  n = Number of monthly installments
```

## Business Rules

1. Customer must be verified (KYC Level 2) for loans
2. Maximum debt-to-income ratio: 60%
3. Minimum employment duration: 6 months
4. Late payment fee: 1.5% of overdue amount per month
5. Prepayment penalty: 2% of remaining principal (first 12 months)
6. Maximum 3 active loans per customer
7. Grace period: 5 days after due date before late fee
8. Loan restructuring available after 6+ months of good standing

## Domain Events Published

| Event | Trigger | Consumers |
|-------|---------|-----------|
| LoanApplicationSubmitted | New application | Notification, Audit |
| LoanApproved | Credit decision | Notification, Account |
| LoanRejected | Credit decision | Notification, Audit |
| LoanDisbursed | Funds released | Account, Notification |
| LoanPaymentReceived | Installment paid | Account, Notification |
| LoanOverdue | Payment missed | Notification, Collection |
| LoanClosed | Fully repaid | Notification, Audit |

## Dependencies

- **Downstream**: Customer Service (profile), Account Service (disbursement/collection), Credit Bureau (external)
- **Upstream**: Payment Service (repayment processing)
