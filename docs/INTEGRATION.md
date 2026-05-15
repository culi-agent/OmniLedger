# OmniLedger - Third-Party Integration Guide

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-INT-001 |
| Version | 1.0 |
| Status | Draft |

---

## 1. Integration Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    OmniLedger Platform                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│   │ Payment  │  │ KYC      │  │ Card     │  │ Notif.   │      │
│   │ Service  │  │ Service  │  │ Service  │  │ Service  │      │
│   └─────┬────┘  └─────┬────┘  └─────┬────┘  └─────┬────┘      │
│         │              │              │              │            │
└─────────┼──────────────┼──────────────┼──────────────┼────────────┘
          │              │              │              │
          ▼              ▼              ▼              ▼
   ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
   │   NAPAS    │ │  OCR/Face  │ │ Visa/MC    │ │  Twilio    │
   │   SWIFT    │ │  Sanctions │ │ Network    │ │  SendGrid  │
   │   VietQR   │ │  Liveness  │ │ Tokenizer  │ │  FCM/APNs  │
   └────────────┘ └────────────┘ └────────────┘ └────────────┘
```

---

## 2. Payment Network Integrations

### 2.1 NAPAS (National Payment Corporation of Vietnam)

| Item | Detail |
|------|--------|
| **Purpose** | Domestic interbank transfers and card switching |
| **Protocol** | ISO 8583 over TCP/IP (wrapped in REST adapter) |
| **Environment** | Production: dedicated leased line; Sandbox: VPN |
| **SLA** | 99.9% availability, < 30s processing |
| **Certification** | Annual PCI-DSS audit + NAPAS certification |

#### API Operations

| Operation | Method | Description | Timeout |
|-----------|--------|-------------|---------|
| Name Inquiry | POST /napas/v1/inquiry | Verify account name at destination bank | 10s |
| Fund Transfer | POST /napas/v1/transfer | Initiate interbank transfer | 30s |
| Transfer Status | GET /napas/v1/transfer/{ref} | Check transfer status | 5s |
| Reversal | POST /napas/v1/reversal | Reverse a failed/erroneous transfer | 30s |

#### Request Format (Fund Transfer)
```json
{
  "transaction_id": "TXN20250115100000001",
  "sender": {
    "bank_code": "8686",
    "account_number": "1234567890123456",
    "name": "NGUYEN VAN A"
  },
  "receiver": {
    "bank_code": "0101",
    "account_number": "9876543210",
    "name": "TRAN THI B"
  },
  "amount": 5000000,
  "currency": "VND",
  "description": "Payment for services",
  "timestamp": "2025-01-15T10:00:00+07:00"
}
```

#### Callback (Async Result)
```json
{
  "transaction_id": "TXN20250115100000001",
  "status": "SUCCESS",
  "napas_reference": "NAP250115000123",
  "processing_time_ms": 2340,
  "timestamp": "2025-01-15T10:00:02.340+07:00"
}
```

#### Error Codes

| Code | Meaning | Action |
|------|---------|--------|
| 00 | Success | Complete transaction |
| 12 | Invalid account | Refund + notify customer |
| 51 | Insufficient funds (receiver bank) | Rare, refund |
| 68 | Timeout | Query status, then decide |
| 96 | System error | Retry once, then refund |

#### Resilience Strategy
- **Circuit breaker**: Open after 5 consecutive failures, half-open after 30s
- **Retry**: Max 1 retry for timeout (68), no retry for business errors
- **Fallback**: Queue for manual processing if persistent failure
- **Reconciliation**: Daily file-based reconciliation at 06:00

---

### 2.2 SWIFT (International Transfers)

| Item | Detail |
|------|--------|
| **Purpose** | International wire transfers |
| **Protocol** | SWIFT FIN (MT103/MT202) via Alliance Lite2 |
| **Network** | SWIFTNet over dedicated connection |
| **Processing** | T+1 to T+3 depending on route |
| **Compliance** | SWIFT CSP (Customer Security Programme) |

#### Message Types

| Type | Usage | Direction |
|------|-------|-----------|
| MT103 | Customer credit transfer | Outbound |
| MT202 | Bank-to-bank transfer | Outbound |
| MT199 | Free format (inquiries) | Both |
| MT900 | Debit confirmation | Inbound |
| MT910 | Credit confirmation | Inbound |
| MT940 | Statement (reconciliation) | Inbound |

#### Integration Flow
```
OmniLedger → SWIFT Alliance Lite2 → SWIFT Network → Correspondent Bank → Beneficiary Bank
                                                          ↓
                                            MT900/MT910 confirmation
                                                          ↓
OmniLedger ← Status Update ← SWIFT Alliance Lite2 ← SWIFT Network
```

#### Compliance Checks (Pre-SWIFT)
1. OFAC sanctions screening
2. EU sanctions screening
3. UN consolidated list
4. Country-based restrictions
5. PEP screening for amounts > $10,000
6. Purpose of payment validation

---

### 2.3 VietQR Integration

| Item | Detail |
|------|--------|
| **Purpose** | QR code-based payments (merchant and P2P) |
| **Standard** | VietQR (NAPAS QR specification) |
| **Format** | EMVCo QR Code Specification |
| **Protocol** | REST API |

#### QR Code Structure
```
Format Indicator: 01 (version)
Method: 11 (static) or 12 (dynamic)
Merchant Account: Bank BIN + Account Number
Amount: Transaction amount (optional for static)
Currency: 704 (VND)
Country: VN
CRC: Checksum
```

---

## 3. KYC & Identity Verification

### 3.1 Document OCR (AWS Textract)

| Item | Detail |
|------|--------|
| **Purpose** | Extract text data from identity documents |
| **Provider** | AWS Textract |
| **Region** | ap-southeast-1 (Singapore) |
| **Supported Docs** | CCCD, Passport, Driver License |
| **Accuracy** | > 95% for Vietnamese documents |

#### Integration
```json
// Request
{
  "DocumentLocation": {
    "S3Object": {
      "Bucket": "omniledger-kyc-docs",
      "Name": "customers/cust_01H.../id_front.jpg"
    }
  },
  "FeatureTypes": ["FORMS", "TABLES"]
}

// Extracted Fields
{
  "full_name": "NGUYEN VAN A",
  "id_number": "079090012345",
  "date_of_birth": "1990-05-15",
  "gender": "Nam",
  "nationality": "Viet Nam",
  "place_of_origin": "TP. Ho Chi Minh",
  "expiry_date": "2030-05-15",
  "confidence": 0.97
}
```

#### Fallback Strategy
- Primary: AWS Textract
- Secondary: Google Cloud Vision
- Tertiary: Manual extraction (queue for operator)

---

### 3.2 Face Matching (AWS Rekognition)

| Item | Detail |
|------|--------|
| **Purpose** | Compare selfie against document photo |
| **Provider** | AWS Rekognition (CompareFaces) |
| **Threshold** | 85% similarity for auto-approve |
| **Response Time** | < 2 seconds |

#### Integration
```json
// Request
{
  "SourceImage": { "S3Object": { "Name": "selfie.jpg" } },
  "TargetImage": { "S3Object": { "Name": "id_photo_cropped.jpg" } },
  "SimilarityThreshold": 60
}

// Response
{
  "FaceMatches": [{
    "Similarity": 92.5,
    "Face": {
      "Confidence": 99.8,
      "Quality": { "Brightness": 80, "Sharpness": 85 }
    }
  }]
}
```

---

### 3.3 Liveness Detection (iProov / FaceTec)

| Item | Detail |
|------|--------|
| **Purpose** | Verify real person present (anti-spoofing) |
| **Provider** | iProov (primary), FaceTec (fallback) |
| **Method** | Active liveness (illumination challenge) |
| **Accuracy** | FAR < 0.01%, FRR < 3% |

#### Flow
```
Mobile App → Liveness SDK → Capture frames → iProov Server → Result
                                                    ↓
                                          Pass/Fail + Confidence
```

---

### 3.4 Sanctions Screening (Dow Jones / Refinitiv)

| Item | Detail |
|------|--------|
| **Purpose** | Screen against global sanctions and PEP lists |
| **Provider** | Dow Jones Risk & Compliance (primary) |
| **Frequency** | On-boarding + daily batch + real-time for transfers |
| **Lists** | OFAC SDN, UN, EU, UK, local lists |
| **Matching** | Fuzzy matching (name, DOB, nationality) |

#### API Call
```json
// Request
POST /v2/screening/persons
{
  "name": "NGUYEN VAN A",
  "date_of_birth": "1990-05-15",
  "nationality": "VN",
  "id_number": "079090012345"
}

// Response
{
  "matches": [],
  "screening_id": "scr_01HABCDEF",
  "risk_level": "LOW",
  "lists_checked": ["OFAC", "UN", "EU", "VN_LOCAL"],
  "timestamp": "2025-01-15T10:00:00Z"
}
```

#### Match Response (Hit)
```json
{
  "matches": [
    {
      "match_score": 87,
      "list": "OFAC_SDN",
      "entity_name": "NGUYEN VAN A",
      "entity_type": "Individual",
      "reason": "Narcotics trafficking",
      "listed_since": "2020-03-15"
    }
  ],
  "risk_level": "CRITICAL",
  "action_required": "BLOCK_AND_REPORT"
}
```

---

## 4. Card Network Integration

### 4.1 Visa / Mastercard (Card Processing)

| Item | Detail |
|------|--------|
| **Purpose** | Card authorization, clearing, settlement |
| **Protocol** | ISO 8583 |
| **Connection** | VPN over dedicated line to processor |
| **Processor** | Via acquiring bank partner |
| **Certification** | PCI-DSS Level 1, EMV certification |

#### Authorization Flow
```
Merchant → Acquirer → Card Network (Visa/MC) → OmniLedger (Issuer)
                                                      ↓
                                              Validate + Decide
                                                      ↓
Merchant ← Acquirer ← Card Network (Visa/MC) ← Response (Approve/Decline)
```

#### Decision Logic
```
1. Card active? → No → Decline (Code: 14)
2. Card not blocked? → Blocked → Decline (Code: 04)
3. Spending limit check → Exceeded → Decline (Code: 61)
4. International enabled? → No + foreign → Decline (Code: 57)
5. Fraud risk check → High → Decline (Code: 59)
6. Balance sufficient? → No → Decline (Code: 51)
7. All pass → Approve (Code: 00)
```

### 4.2 Card Tokenization (Visa Token Service / MDES)

| Item | Detail |
|------|--------|
| **Purpose** | Tokenize card numbers for secure storage |
| **Visa** | Visa Token Service (VTS) |
| **Mastercard** | Mastercard Digital Enablement Service (MDES) |
| **Standard** | EMVCo Payment Tokenization Specification |

---

## 5. Notification Providers

### 5.1 SMS (Twilio)

| Item | Detail |
|------|--------|
| **Purpose** | OTP delivery, critical alerts, transaction notifications |
| **Provider** | Twilio (international) + local provider (Vietnam) |
| **Sender ID** | "OmniLedger" (registered alpha sender) |
| **Throughput** | 100 messages/second |
| **SLA** | 99.95% delivery within 5 seconds |

#### Integration
```json
POST /v1/Messages
{
  "To": "+84901234567",
  "From": "OmniLedger",
  "Body": "OmniLedger: Ma OTP cua ban la 123456. Het han sau 5 phut. Khong chia se ma nay."
}
```

#### Fallback Strategy
- Primary: Twilio (international coverage)
- Secondary: Local provider (FPT SMS, VNPT) for Vietnamese numbers
- Tertiary: Voice call for critical OTPs if SMS fails

#### Rate Limits
- Per customer: 10 SMS/day, 3 OTPs/hour
- Per phone number: 5 SMS/hour (anti-spam)
- System-wide: 100 messages/second

---

### 5.2 Email (SendGrid)

| Item | Detail |
|------|--------|
| **Purpose** | Transaction receipts, statements, marketing, OTP fallback |
| **Provider** | SendGrid (Twilio) |
| **Domain** | notifications@omniledger.io |
| **Authentication** | SPF + DKIM + DMARC |
| **Templates** | Dynamic templates with Handlebars |

#### Template Categories

| Template | Trigger | Priority |
|----------|---------|----------|
| Welcome Email | Registration complete | Medium |
| OTP Email | Auth/verification fallback | High |
| Transaction Receipt | Payment completed | High |
| Statement Ready | Monthly statement generated | Medium |
| Security Alert | New device login | Critical |
| Loan Decision | Application approved/rejected | High |
| Card Issued | New card created | Medium |

#### Bounce Handling
- Soft bounce: Retry 3 times over 72 hours
- Hard bounce (3 consecutive): Disable email channel for customer
- Complaint (spam report): Immediately unsubscribe from marketing

---

### 5.3 Push Notifications (Firebase Cloud Messaging)

| Item | Detail |
|------|--------|
| **Purpose** | Real-time mobile notifications |
| **Provider** | Firebase Cloud Messaging (FCM) for Android, APNs for iOS |
| **Delivery** | Best-effort, typically < 1 second |
| **Payload** | Max 4KB (FCM), max 4KB (APNs) |

#### Payload Structure
```json
{
  "message": {
    "token": "device_fcm_token_here",
    "notification": {
      "title": "Transfer Successful",
      "body": "You sent 1,000,000 VND to TRAN THI B"
    },
    "data": {
      "type": "TRANSACTION",
      "transaction_id": "txn_01HGHI456789012",
      "action": "VIEW_DETAIL",
      "deep_link": "omniledger://transactions/txn_01HGHI456789012"
    },
    "android": {
      "priority": "high",
      "notification": { "channel_id": "transactions" }
    },
    "apns": {
      "payload": { "aps": { "sound": "transaction.wav", "badge": 1 } }
    }
  }
}
```

---

## 6. Market Data Integration

### 6.1 FX Rates (Reuters / Bloomberg)

| Item | Detail |
|------|--------|
| **Purpose** | Real-time foreign exchange rates |
| **Primary** | Reuters Elektron (Refinitiv) |
| **Secondary** | Bloomberg B-PIPE |
| **Fallback** | Central Bank published rates |
| **Update Frequency** | Every 30 seconds (streaming) |
| **Pairs Supported** | 15 currency pairs against VND |

#### Data Feed Format
```json
{
  "pair": "USD/VND",
  "bid": 24350.00,
  "ask": 24400.00,
  "mid": 24375.00,
  "timestamp": "2025-01-15T10:00:00.123Z",
  "source": "REUTERS"
}
```

---

## 7. Infrastructure Integrations

### 7.1 Identity Provider (Keycloak)

| Item | Detail |
|------|--------|
| **Purpose** | OAuth 2.0 / OpenID Connect identity management |
| **Deployment** | Self-hosted on Kubernetes |
| **Protocol** | OIDC, SAML 2.0 (admin SSO) |
| **Realms** | customer, operator, admin |

### 7.2 Secrets Management (HashiCorp Vault)

| Item | Detail |
|------|--------|
| **Purpose** | Secure storage of credentials, API keys, encryption keys |
| **Deployment** | HA cluster on dedicated nodes |
| **Auth** | Kubernetes service account auth |
| **Rotation** | Automated via Vault dynamic secrets |

### 7.3 Object Storage (AWS S3)

| Item | Detail |
|------|--------|
| **Purpose** | Document storage (KYC docs, statements, receipts) |
| **Bucket Strategy** | Per-service buckets with lifecycle policies |
| **Encryption** | SSE-S3 (AES-256) |
| **Access** | Pre-signed URLs (15 min expiry) for customer access |

---

## 8. Integration Patterns

### 8.1 Circuit Breaker Configuration

| Integration | Failure Threshold | Timeout | Half-Open After |
|------------|-------------------|---------|-----------------|
| NAPAS | 5 failures in 30s | 30s | 30s |
| SWIFT | 3 failures in 60s | 60s | 120s |
| Twilio SMS | 10 failures in 60s | 5s | 15s |
| SendGrid | 5 failures in 30s | 10s | 30s |
| FCM | 10 failures in 60s | 5s | 10s |
| AWS Textract | 3 failures in 30s | 30s | 30s |
| Rekognition | 3 failures in 30s | 10s | 15s |
| Sanctions API | 3 failures in 30s | 10s | 30s |

### 8.2 Retry Strategy

| Integration | Max Retries | Backoff | Idempotent |
|------------|-------------|---------|-----------|
| NAPAS Transfer | 1 | Fixed 5s | Yes (by txn_id) |
| SMS OTP | 2 | 5s, 15s | Yes (by request_id) |
| Email | 3 | 30s, 5m, 30m | Yes |
| Push | 2 | 5s, 30s | Yes |
| Sanctions | 3 | 1s, 5s, 15s | Yes |
| FX Rate | 2 | 1s, 3s | Yes |

### 8.3 Timeout Strategy

| Operation Type | Connect Timeout | Read Timeout | Total Budget |
|---------------|----------------|--------------|-------------|
| Real-time payment | 3s | 30s | 35s |
| KYC verification | 5s | 30s | 60s |
| Notification delivery | 2s | 5s | 10s |
| Market data | 2s | 3s | 5s |
| Sanctions screening | 3s | 10s | 15s |

---

## 9. Security for Integrations

### 9.1 Authentication Methods

| Integration | Auth Method | Key Rotation |
|------------|-----------|-------------|
| NAPAS | mTLS + API Key | Certificate: yearly, Key: 90 days |
| SWIFT | PKI certificates | Yearly |
| Visa/MC | mTLS + shared secret | Certificate: yearly |
| Twilio | Account SID + Auth Token | 90 days |
| SendGrid | API Key | 90 days |
| FCM | Service Account (JSON) | 365 days |
| AWS Services | IAM Role (no key) | Automatic |
| Sanctions API | OAuth 2.0 client credentials | 90 days |

### 9.2 Data in Transit
- All external API calls over TLS 1.2+ (prefer 1.3)
- Certificate pinning for mobile SDK integrations
- IP whitelisting for critical integrations (NAPAS, SWIFT)
- Dedicated VPN/leased line for payment networks

### 9.3 PCI Scope Isolation
- Card data NEVER passes through OmniLedger servers
- Direct tokenization at payment processor
- Only tokens stored in Card Service
- Separate network segment for PCI-scoped components
