# OmniLedger - Business Requirements Document (BRD)

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-BRD-001 |
| Version | 1.0 |
| Status | Draft |
| Author | OmniLedger BA Team |
| Last Updated | 2025-01-15 |

---

## 1. Executive Summary

OmniLedger is a comprehensive digital banking platform that enables financial institutions to offer modern banking services through web and mobile channels. The platform serves retail customers, corporate clients, and internal bank operators with a unified, scalable microservices architecture.

---

## 2. Business Objectives

### 2.1 Primary Objectives

| # | Objective | Success Metric | Target |
|---|-----------|---------------|--------|
| BO-1 | Digitize core banking operations | % transactions via digital channels | > 90% |
| BO-2 | Reduce customer onboarding time | Time from registration to active account | < 5 minutes |
| BO-3 | Enable real-time payments | Payment processing time (internal) | < 2 seconds |
| BO-4 | Ensure regulatory compliance | Compliance audit pass rate | 100% |
| BO-5 | Minimize operational costs | Cost per transaction | Reduce 40% vs legacy |
| BO-6 | Achieve high availability | System uptime | 99.99% |

### 2.2 Secondary Objectives

- Open Banking readiness (PSD2/Open API)
- Multi-currency and cross-border payment support
- AI-powered fraud detection and prevention
- Personalized financial insights for customers
- Partner ecosystem via API marketplace

---

## 3. Stakeholders

| Stakeholder | Role | Interest | Influence |
|------------|------|----------|-----------|
| Bank Management | Sponsor | ROI, market share | High |
| Retail Customers | End User | Easy banking, low fees | High |
| Corporate Customers | End User | Treasury, bulk payments | Medium |
| Compliance Team | Regulator | Legal compliance | High |
| Operations Team | Operator | Efficient workflows | Medium |
| IT Team | Builder/Maintainer | System stability | Medium |
| Third-Party Partners | Integrator | API access | Low |
| Central Bank / Regulators | External | Regulatory adherence | High |

---

## 4. Functional Requirements

### 4.1 Customer Management (CM)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| CM-001 | System shall allow customer self-registration via web/mobile | Critical | Must |
| CM-002 | System shall support individual and corporate customer types | Critical | Must |
| CM-003 | System shall collect and validate customer PII (name, DOB, address, ID) | Critical | Must |
| CM-004 | System shall support multiple identity document types (CCCD, passport, driver license) | High | Must |
| CM-005 | System shall enforce unique email and phone per customer | Critical | Must |
| CM-006 | System shall maintain customer status lifecycle (Pending → Active → Suspended → Closed) | Critical | Must |
| CM-007 | System shall allow customers to update their profile information | Medium | Should |
| CM-008 | System shall support customer search by name, email, phone, ID number (admin) | Medium | Should |
| CM-009 | System shall implement soft delete with data retention per regulations | High | Must |
| CM-010 | System shall support customer merging for duplicate records (admin) | Low | Could |

### 4.2 KYC/AML Verification (KY)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| KY-001 | System shall implement tiered KYC verification (Level 0-3) | Critical | Must |
| KY-002 | System shall verify identity documents via OCR + human review | Critical | Must |
| KY-003 | System shall perform liveness detection for selfie verification | High | Must |
| KY-004 | System shall match selfie with ID document photo (face matching) | High | Must |
| KY-005 | System shall screen customers against sanctions lists (OFAC, UN, EU) | Critical | Must |
| KY-006 | System shall screen for Politically Exposed Persons (PEP) | Critical | Must |
| KY-007 | System shall assign risk scores based on customer profile and behavior | High | Must |
| KY-008 | System shall trigger re-verification every 2 years or on risk change | Medium | Should |
| KY-009 | System shall support manual review workflow for edge cases | High | Must |
| KY-010 | System shall generate SAR (Suspicious Activity Reports) automatically | High | Must |
| KY-011 | System shall block account creation if KYC Level 1 not completed within 7 days | Medium | Should |
| KY-012 | System shall support address verification via utility bill / bank statement | Medium | Should |

### 4.3 Account Management (AC)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| AC-001 | System shall support account types: Savings, Checking, Fixed Deposit | Critical | Must |
| AC-002 | System shall generate unique account numbers (16 digits) | Critical | Must |
| AC-003 | System shall support multi-currency accounts (VND, USD, EUR, etc.) | High | Must |
| AC-004 | System shall maintain three balance types: Current, Available, Pending | Critical | Must |
| AC-005 | System shall enforce minimum balance per account type | High | Must |
| AC-006 | System shall support account freezing/unfreezing by authorized personnel | Critical | Must |
| AC-007 | System shall calculate daily interest for savings accounts | High | Must |
| AC-008 | System shall pay interest monthly (credit to account) | High | Must |
| AC-009 | System shall support overdraft facility with configurable limits | Medium | Should |
| AC-010 | System shall enforce maximum 10 accounts per customer | Medium | Should |
| AC-011 | System shall prevent account closure with pending transactions | Critical | Must |
| AC-012 | System shall generate daily balance snapshots for reporting | Medium | Should |
| AC-013 | System shall support account nicknames for customer convenience | Low | Could |
| AC-014 | System shall support joint accounts (multiple owners) | Low | Won't (Phase 2) |
| AC-015 | System shall generate monthly account statements (PDF) | High | Must |

### 4.4 Payment & Transfer (PM)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| PM-001 | System shall support internal transfers (same bank, instant) | Critical | Must |
| PM-002 | System shall support external transfers via NAPAS (interbank, near-instant) | Critical | Must |
| PM-003 | System shall support external transfers via Citad (interbank, batch) | High | Must |
| PM-004 | System shall support international transfers via SWIFT | High | Must |
| PM-005 | System shall enforce daily/monthly transaction limits per KYC level | Critical | Must |
| PM-006 | System shall perform real-time fraud check before execution | Critical | Must |
| PM-007 | System shall support idempotent payment requests | Critical | Must |
| PM-008 | System shall implement two-phase commit for transfers (debit then credit) | Critical | Must |
| PM-009 | System shall support automatic compensation (rollback) on failure | Critical | Must |
| PM-010 | System shall support scheduled/recurring payments | Medium | Should |
| PM-011 | System shall support saved beneficiaries | Medium | Should |
| PM-012 | System shall apply fees per transfer type and amount | High | Must |
| PM-013 | System shall support FX conversion for cross-currency transfers | High | Must |
| PM-014 | System shall lock FX rate for 30 seconds during international transfer | High | Must |
| PM-015 | System shall enforce cut-off times for external transfers (16:00 local) | Medium | Should |
| PM-016 | System shall detect duplicate payments (same amount+recipient within 5 min) | High | Must |
| PM-017 | System shall generate unique reference numbers per transaction | Critical | Must |
| PM-018 | System shall support bill payments (electricity, water, telecom, etc.) | Medium | Should |
| PM-019 | System shall support QR code payments (VietQR standard) | Medium | Should |
| PM-020 | System shall support transaction reversal with proper authorization | High | Must |

### 4.5 Card Management (CD)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| CD-001 | System shall support virtual card issuance (instant) | High | Must |
| CD-002 | System shall support physical card issuance (3-5 business days) | High | Must |
| CD-003 | System shall support card types: Debit, Credit, Prepaid | High | Must |
| CD-004 | System shall support card brands: Visa, Mastercard | High | Must |
| CD-005 | System shall link cards to specific accounts | Critical | Must |
| CD-006 | System shall enforce spending limits (per-txn, daily, monthly) | Critical | Must |
| CD-007 | System shall support card blocking/unblocking by customer and admin | Critical | Must |
| CD-008 | System shall auto-block after 3 consecutive wrong PIN attempts | Critical | Must |
| CD-009 | System shall support contactless payment toggle | Medium | Should |
| CD-010 | System shall support international transaction toggle (default: off) | High | Must |
| CD-011 | System shall support online transaction toggle | Medium | Should |
| CD-012 | System shall tokenize card numbers (PCI-DSS compliance) | Critical | Must |
| CD-013 | System shall implement 3D Secure for online transactions | Critical | Must |
| CD-014 | System shall support card replacement on damage/loss | Medium | Should |
| CD-015 | System shall auto-renew cards 30 days before expiry | Medium | Should |
| CD-016 | System shall enforce maximum 5 active cards per customer | Medium | Should |

### 4.6 Loan Management (LN)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| LN-001 | System shall support loan products: Personal, Home, Auto, Business | High | Must |
| LN-002 | System shall provide loan eligibility calculator | High | Must |
| LN-003 | System shall collect loan application with income & employment data | High | Must |
| LN-004 | System shall perform automated credit scoring | High | Must |
| LN-005 | System shall auto-approve/reject based on configurable thresholds | High | Must |
| LN-006 | System shall support manual review for edge cases | High | Must |
| LN-007 | System shall generate amortization schedule (reducing balance) | High | Must |
| LN-008 | System shall disburse approved loans to customer account | High | Must |
| LN-009 | System shall process monthly installment payments (auto-debit) | High | Must |
| LN-010 | System shall apply late payment fees after grace period (5 days) | High | Must |
| LN-011 | System shall support early repayment with penalty calculation | Medium | Should |
| LN-012 | System shall enforce debt-to-income ratio < 60% | Critical | Must |
| LN-013 | System shall enforce maximum 3 active loans per customer | Medium | Should |
| LN-014 | System shall support loan restructuring after 6+ months good standing | Low | Could |
| LN-015 | System shall track and report non-performing loans (NPL) | High | Must |

### 4.7 Authentication & Security (AU)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| AU-001 | System shall support email/phone + password authentication | Critical | Must |
| AU-002 | System shall enforce mandatory MFA for all customers | Critical | Must |
| AU-003 | System shall support MFA methods: SMS OTP, TOTP, Biometric, Push | Critical | Must |
| AU-004 | System shall support biometric login (Face ID, Fingerprint) on mobile | High | Must |
| AU-005 | System shall issue JWT access tokens (15 min expiry) | Critical | Must |
| AU-006 | System shall issue refresh tokens (7 day expiry) | Critical | Must |
| AU-007 | System shall enforce password policy (8+ chars, complexity rules) | Critical | Must |
| AU-008 | System shall lock account after 5 failed login attempts (30 min) | Critical | Must |
| AU-009 | System shall support maximum 5 concurrent sessions | High | Must |
| AU-010 | System shall auto-logout after 30 min inactivity | High | Must |
| AU-011 | System shall require step-up auth for sensitive operations | Critical | Must |
| AU-012 | System shall support device registration and management | High | Must |
| AU-013 | System shall alert on login from new device/location | High | Must |
| AU-014 | System shall support forced password change every 90 days (configurable) | Medium | Should |
| AU-015 | System shall prevent reuse of last 10 passwords | Medium | Should |

### 4.8 Notifications (NT)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| NT-001 | System shall send real-time push notifications for transactions | High | Must |
| NT-002 | System shall send email notifications for important events | High | Must |
| NT-003 | System shall send SMS for OTP and critical security alerts | Critical | Must |
| NT-004 | System shall maintain in-app notification center | Medium | Should |
| NT-005 | System shall allow customers to configure notification preferences | Medium | Should |
| NT-006 | System shall respect quiet hours (non-critical notifications) | Low | Could |
| NT-007 | System shall support notification templates with personalization | High | Must |
| NT-008 | System shall retry failed notifications (3 attempts, exponential backoff) | High | Must |
| NT-009 | System shall track notification delivery status | Medium | Should |
| NT-010 | Security notifications shall NOT be disable-able by customers | Critical | Must |

### 4.9 Reporting & Analytics (RP)

| ID | Requirement | Priority | MoSCoW |
|----|-------------|----------|--------|
| RP-001 | System shall generate daily transaction summary reports | High | Must |
| RP-002 | System shall generate monthly account statements | High | Must |
| RP-003 | System shall provide real-time dashboard for operations team | High | Must |
| RP-004 | System shall generate regulatory reports (AML, CTR, SAR) | Critical | Must |
| RP-005 | System shall provide customer spending analytics | Medium | Should |
| RP-006 | System shall support custom report builder for admin | Low | Could |
| RP-007 | System shall export reports in PDF, CSV, Excel formats | Medium | Should |
| RP-008 | System shall retain transaction data for 10 years | Critical | Must |

---

## 5. Non-Functional Requirements

### 5.1 Performance

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-P01 | API response time (P95) | < 200ms |
| NFR-P02 | API response time (P99) | < 500ms |
| NFR-P03 | Transaction throughput | 10,000 TPS |
| NFR-P04 | Concurrent users | 100,000 |
| NFR-P05 | Database query time (P95) | < 50ms |
| NFR-P06 | Event processing latency | < 100ms |

### 5.2 Availability & Reliability

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-A01 | System availability | 99.99% (52.6 min downtime/year) |
| NFR-A02 | Recovery Point Objective (RPO) | < 1 minute |
| NFR-A03 | Recovery Time Objective (RTO) | < 5 minutes |
| NFR-A04 | Data durability | 99.999999999% (11 nines) |
| NFR-A05 | Zero-downtime deployments | Required |

### 5.3 Security

| ID | Requirement | Standard |
|----|-------------|----------|
| NFR-S01 | Data encryption at rest | AES-256 |
| NFR-S02 | Data encryption in transit | TLS 1.3 |
| NFR-S03 | PCI-DSS compliance | Level 1 |
| NFR-S04 | Penetration testing | Quarterly |
| NFR-S05 | Vulnerability scanning | Weekly |
| NFR-S06 | Secret rotation | Per policy (30-365 days) |

### 5.4 Scalability

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-SC01 | Horizontal scaling | Auto-scale 2x-10x |
| NFR-SC02 | Database scaling | Read replicas, sharding-ready |
| NFR-SC03 | Multi-region deployment | Active-Active |
| NFR-SC04 | Customer growth support | 10M+ customers |

### 5.5 Compliance

| ID | Requirement | Regulation |
|----|-------------|-----------|
| NFR-C01 | Customer data protection | GDPR / PDPA |
| NFR-C02 | Payment card security | PCI-DSS |
| NFR-C03 | Anti-money laundering | AML Directive |
| NFR-C04 | Open Banking | PSD2 |
| NFR-C05 | Financial reporting | SOX |
| NFR-C06 | Data retention | 7-10 years per regulation |
| NFR-C07 | Audit trail | Complete, immutable |
| NFR-C08 | Right to erasure (GDPR) | Supported with legal exceptions |

---

## 6. Constraints

### 6.1 Technical Constraints
- Must run on Kubernetes (EKS/GKE)
- Must use PostgreSQL for transactional data
- Must use Apache Kafka for event streaming
- Must support API versioning (backward compatibility)
- Must implement circuit breaker pattern for resilience

### 6.2 Business Constraints
- Must comply with Central Bank regulations
- Must support Vietnamese banking standards (NAPAS, Citad)
- Must launch Phase 1 within 3 months
- Budget: Limited to cloud infrastructure costs optimization

### 6.3 Regulatory Constraints
- Customer data must reside in-country (data sovereignty)
- PCI-scoped services must be in isolated network segment
- All financial transactions must have complete audit trail
- KYC records retained for minimum 5 years after account closure

---

## 7. Assumptions

| # | Assumption | Impact if Wrong |
|---|-----------|-----------------|
| A1 | Customers have smartphones with internet access | Reduce mobile-first features |
| A2 | Partner banks support NAPAS real-time | Fallback to batch (Citad) |
| A3 | Cloud provider (AWS) available in Vietnam region | Consider alternative region |
| A4 | 80% of KYC can be automated | Need more manual reviewers |
| A5 | Average customer has 2-3 accounts | Affects capacity planning |
| A6 | Peak traffic at salary dates (25th-5th) | Scaling strategy adjustment |

---

## 8. Dependencies

| # | Dependency | Type | Risk |
|---|-----------|------|------|
| D1 | NAPAS gateway connectivity | External | Medium |
| D2 | SWIFT network access | External | Low |
| D3 | KYC provider APIs (OCR, face match) | External | Medium |
| D4 | SMS provider (Twilio/local) | External | Low |
| D5 | Card network (Visa/Mastercard) | External | Medium |
| D6 | Central Bank reporting gateway | External | High |
| D7 | Cloud infrastructure (AWS) | External | Low |
| D8 | Market data feed (FX rates) | External | Low |

---

## 9. Acceptance Criteria (High-Level)

| Module | Criteria |
|--------|----------|
| Customer | Customer can register, verify KYC, and access account within 5 min |
| Account | Account operations (open, close, freeze) execute correctly |
| Payment | Internal transfer completes < 2s with correct balance update |
| Payment | External transfer initiates correctly with proper fee calculation |
| Card | Virtual card issued instantly and usable for online purchases |
| Loan | Loan application processed (auto-decision) within 1 minute |
| Auth | Login with MFA completes within 10 seconds |
| Notification | Transaction notification delivered within 5 seconds |
| Audit | All operations traceable with complete audit trail |
| Admin | Operator can search, view, and act on customer accounts |
