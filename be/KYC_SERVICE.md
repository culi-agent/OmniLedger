# KYC/AML Service

## Overview

The KYC (Know Your Customer) / AML (Anti-Money Laundering) Service handles identity verification, document verification, sanctions screening, and risk assessment for regulatory compliance.

## Bounded Context

- **Aggregate Root**: VerificationCase
- **Entities**: DocumentCheck, IdentityMatch, SanctionScreening
- **Value Objects**: RiskScore, VerificationLevel, ComplianceStatus
- **Domain Events**: KYCInitiated, DocumentVerified, KYCApproved, KYCRejected, SanctionHit

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /v1/kyc/verify | Initiate verification |
| GET | /v1/kyc/{customer_id}/status | Get KYC status |
| POST | /v1/kyc/documents/verify | Verify document |
| POST | /v1/kyc/sanctions/screen | Screen against sanctions |
| GET | /v1/kyc/risk/{customer_id} | Get risk assessment |
| POST | /v1/kyc/review (admin) | Manual review decision |

## KYC Levels

| Level | Requirements | Limits |
|-------|-------------|--------|
| Level 0 | Email + Phone verified | View only |
| Level 1 | National ID + Selfie | Daily: 50M VND |
| Level 2 | Address proof + Income proof | Daily: 500M VND |
| Level 3 | In-person verification | Unlimited |

## Verification Pipeline

```
Document Upload → OCR Extraction → Data Validation → Liveness Check
       ↓                                                    ↓
  Face Match ← Selfie Capture                    Sanctions Screening
       ↓                                                    ↓
  Risk Scoring → Auto Decision (or Manual Review) → KYC Status Update
```

### Technology Partners
- **Document OCR**: AWS Textract / Google Vision
- **Face Matching**: AWS Rekognition
- **Liveness Detection**: iProov / FaceTec
- **Sanctions Lists**: Dow Jones, Refinitiv World-Check
- **PEP Screening**: ComplyAdvantage

## Business Rules

1. All customers must complete Level 1 within 7 days
2. Level 2 required for transactions > 50M VND or loans
3. Re-verification required every 2 years
4. Sanctions screening on every international transfer
5. PEP (Politically Exposed Person) requires enhanced due diligence
6. Automatic rejection if document expired > 30 days
7. Manual review required if face match confidence < 85%

## Dependencies

- **Downstream**: External verification providers, Sanctions databases
- **Upstream**: Customer Service, Payment Service, Loan Service
