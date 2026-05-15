# OmniLedger - Security Architecture

## Security Principles

1. **Defense in Depth** - Multiple security layers
2. **Zero Trust** - Never trust, always verify
3. **Least Privilege** - Minimal access required
4. **Secure by Default** - Security built-in, not bolted-on
5. **Audit Everything** - Complete traceability

## Authentication & Authorization

### Authentication Flow (OAuth 2.0 + OpenID Connect)

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Client  │────▶│   Kong   │────▶│ Keycloak │────▶│  Service │
│  (App)   │◀────│ Gateway  │◀────│  (IdP)   │◀────│          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
     │                                   │
     │  1. Login (credentials/biometric) │
     │──────────────────────────────────▶│
     │                                   │
     │  2. MFA Challenge                 │
     │◀──────────────────────────────────│
     │                                   │
     │  3. MFA Response                  │
     │──────────────────────────────────▶│
     │                                   │
     │  4. Access Token + Refresh Token  │
     │◀──────────────────────────────────│
```

### Token Structure (JWT)
```json
{
  "sub": "cust_01HXYZ123456789",
  "iss": "https://auth.omniledger.io",
  "aud": "omniledger-api",
  "exp": 1705312800,
  "iat": 1705309200,
  "scope": "accounts:read payments:write cards:read",
  "roles": ["CUSTOMER"],
  "customer_id": "cust_01HXYZ123456789",
  "session_id": "sess_01HABCDEF",
  "device_id": "dev_01HMNOP",
  "mfa_verified": true
}
```

### Multi-Factor Authentication (MFA)
- **SMS OTP** - 6-digit code via SMS
- **TOTP** - Google Authenticator / Authy
- **Biometric** - Fingerprint / Face ID (mobile)
- **Hardware Key** - FIDO2/WebAuthn support
- **Push Notification** - Approve/deny on mobile app

### Role-Based Access Control (RBAC)

| Role | Permissions |
|------|------------|
| CUSTOMER | View own accounts, make transfers, manage cards |
| PREMIUM_CUSTOMER | All customer + higher limits, priority support |
| OPERATOR | View customer data, handle support tickets |
| SUPERVISOR | Approve high-value transactions, override limits |
| COMPLIANCE_OFFICER | Access audit logs, KYC review, report generation |
| SYSTEM_ADMIN | Full system access, configuration management |

## Data Security

### Encryption Standards

| Data State | Method | Standard |
|-----------|--------|----------|
| In Transit | TLS 1.3 | NIST SP 800-52 |
| At Rest | AES-256 | NIST SP 800-111 |
| In Use | Application-level | PCI-DSS |
| Key Storage | HSM | FIPS 140-2 Level 3 |

### Sensitive Data Handling

```
┌─────────────────────────────────────────────┐
│           Data Classification                │
├────────────┬────────────────────────────────┤
│ Level 4    │ Card numbers, PINs, CVVs       │
│ (Critical) │ → Tokenized, HSM-encrypted     │
├────────────┼────────────────────────────────┤
│ Level 3    │ Account numbers, balances       │
│ (Secret)   │ → AES-256 encrypted            │
├────────────┼────────────────────────────────┤
│ Level 2    │ Customer PII (name, email)      │
│ (Confid.)  │ → Encrypted at rest            │
├────────────┼────────────────────────────────┤
│ Level 1    │ Public info, marketing content  │
│ (Public)   │ → Standard protection          │
└────────────┴────────────────────────────────┘
```

### PCI-DSS Compliance
- **Tokenization** for card data (no raw card numbers stored)
- **Point-to-Point Encryption (P2PE)** for card transactions
- **Network segmentation** isolating cardholder data environment
- **Regular PCI scans** (ASV quarterly, pentest annually)
- **Key rotation** every 90 days

## Network Security

### Network Architecture
```
Internet
    │
    ▼
┌──────────────────┐
│   CloudFlare     │  DDoS protection, WAF
│   (CDN/WAF)      │
└────────┬─────────┘
         │
┌────────▼─────────┐
│   AWS Shield     │  Layer 3/4 DDoS protection
│   + NLB          │
└────────┬─────────┘
         │
┌────────▼─────────┐
│   Kong Gateway   │  Rate limiting, auth check
│   (DMZ)          │
└────────┬─────────┘
         │
┌────────▼─────────┐
│   Service Mesh   │  mTLS, traffic policies
│   (Istio)        │
└────────┬─────────┘
         │
┌────────▼─────────┐
│   Microservices  │  Application logic
│   (Private VPC)  │
└────────┬─────────┘
         │
┌────────▼─────────┐
│   Data Layer     │  Encrypted, isolated subnet
│   (Private)      │
└──────────────────┘
```

### Security Policies
- **mTLS** between all services (Istio managed)
- **Network policies** restricting pod-to-pod communication
- **Private subnets** for all backend services
- **VPN/PrivateLink** for database access
- **IP whitelisting** for admin endpoints

## Fraud Detection

### Real-time Rules Engine
```
Transaction Risk Scoring:
├── Velocity checks (frequency/amount)
├── Geolocation anomaly
├── Device fingerprinting
├── Behavioral analysis
├── Merchant category risk
└── Time-of-day patterns

Risk Score → Action:
├── 0-30:   Approve automatically
├── 31-60:  Approve + flag for review
├── 61-80:  Step-up authentication required
└── 81-100: Block + alert customer
```

### Anti-Money Laundering (AML)
- **Transaction monitoring** - Pattern detection
- **Sanctions screening** - Real-time list checking
- **Suspicious Activity Reports (SAR)** - Automated filing
- **Customer Due Diligence (CDD)** - Risk-based approach

## Security Operations

### Incident Response Plan
1. **Detection** - Automated alerting via SIEM
2. **Triage** - Severity classification (P1-P4)
3. **Containment** - Isolate affected systems
4. **Eradication** - Remove threat
5. **Recovery** - Restore services
6. **Post-mortem** - Root cause analysis

### Security Monitoring
- **SIEM** - Splunk/ELK for log correlation
- **IDS/IPS** - Network intrusion detection
- **DAST** - Dynamic application security testing
- **SAST** - Static code analysis in CI/CD
- **Dependency scanning** - Snyk/Dependabot
- **Container scanning** - Trivy in pipeline

### Penetration Testing
- **Frequency**: Quarterly external, monthly internal
- **Scope**: All external-facing services + internal services
- **Standard**: OWASP Top 10, SANS Top 25
- **Bug Bounty**: Program via HackerOne

## Compliance Matrix

| Regulation | Requirement | Implementation |
|-----------|-------------|----------------|
| PCI-DSS | Protect cardholder data | Tokenization, P2PE, HSM |
| GDPR | Data privacy rights | Consent management, data deletion |
| PSD2 | Strong Customer Auth | MFA, dynamic linking |
| SOX | Financial controls | Audit trail, segregation of duties |
| AML/KYC | Customer verification | Identity verification, sanctions screening |

## Secret Management

### HashiCorp Vault Integration
```
vault/
├── secret/omniledger/
│   ├── database/
│   │   ├── customer-service  (DB credentials)
│   │   ├── account-service   (DB credentials)
│   │   └── payment-service   (DB credentials)
│   ├── api-keys/
│   │   ├── payment-gateway   (Stripe/Adyen keys)
│   │   ├── sms-provider      (Twilio keys)
│   │   └── email-provider    (SendGrid keys)
│   └── encryption/
│       ├── data-encryption-key
│       └── token-signing-key
```

### Key Rotation Policy
| Key Type | Rotation Frequency | Method |
|----------|-------------------|--------|
| Database passwords | 30 days | Automated via Vault |
| API keys | 90 days | Automated rotation |
| Encryption keys | 365 days | HSM-managed |
| TLS certificates | 90 days | cert-manager auto-renewal |
| JWT signing keys | 7 days | Rolling key rotation |
