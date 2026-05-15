# OmniLedger - Business & Technical Glossary

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-GL-001 |
| Version | 1.0 |
| Status | Draft |

---

## A

| Term | Definition | Context |
|------|-----------|---------|
| **AML** | Anti-Money Laundering - regulations and procedures to prevent criminals from disguising illegally obtained funds as legitimate income | Compliance |
| **APNs** | Apple Push Notification service - Apple's platform for sending push notifications to iOS devices | Mobile |
| **Argon2id** | Password hashing algorithm resistant to GPU and side-channel attacks, recommended by OWASP | Security |
| **Audit Trail** | Chronological record of all system activities that provides documentary evidence of operations | Compliance |
| **Available Balance** | Amount a customer can actually use = Current Balance - Holds - Pending Debits | Account |

## B

| Term | Definition | Context |
|------|-----------|---------|
| **BFF** | Backend-for-Frontend - API layer tailored to specific client needs (web, mobile, admin) | Architecture |
| **BIC** | Bank Identifier Code - international code identifying a specific bank (also known as SWIFT code) | Payment |
| **Bounded Context** | DDD concept - defines the boundary within which a particular domain model applies | Architecture |
| **Bulk Payment** | Processing multiple payments in a single batch operation | Payment |

## C

| Term | Definition | Context |
|------|-----------|---------|
| **CAPTCHA** | Challenge-Response test to distinguish humans from bots | Security |
| **CDD** | Customer Due Diligence - process of verifying customer identity and assessing risk | KYC |
| **Citad** | Centralized Interbank Clearing and Disbursement system - Vietnam's RTGS for large-value payments | Payment |
| **Compensating Transaction** | Transaction that reverses the effect of a previously committed transaction in a saga | Architecture |
| **CQRS** | Command Query Responsibility Segregation - separating read and write operations | Architecture |
| **Credit Score** | Numerical expression of creditworthiness (300-900 in our system) | Loan |
| **CTR** | Currency Transaction Report - report filed for large currency transactions exceeding threshold | Compliance |
| **Current Balance** | Total balance including all posted and pending transactions | Account |
| **CVV** | Card Verification Value - 3/4 digit security code on payment cards | Card |

## D

| Term | Definition | Context |
|------|-----------|---------|
| **DDD** | Domain-Driven Design - software design approach focused on modeling business domains | Architecture |
| **Dead Letter Queue (DLQ)** | Queue for messages that cannot be processed after multiple retries | Architecture |
| **Debit** | Money going OUT of an account (reduction in balance) | Account |
| **Double-Entry Bookkeeping** | Every financial transaction records equal debits and credits | Account |
| **DUKPT** | Derived Unique Key Per Transaction - key management for PIN encryption | Card |

## E

| Term | Definition | Context |
|------|-----------|---------|
| **EDD** | Enhanced Due Diligence - additional verification required for high-risk customers | KYC |
| **EMI** | Equated Monthly Installment - fixed monthly payment for loan repayment | Loan |
| **Event Sourcing** | Storing all changes as immutable events rather than current state | Architecture |
| **Eventual Consistency** | State that guarantees data will become consistent across services over time | Architecture |

## F

| Term | Definition | Context |
|------|-----------|---------|
| **Face Match** | Biometric verification comparing selfie against ID document photo | KYC |
| **FIDO2** | Fast Identity Online - standard for passwordless authentication using hardware keys | Security |
| **Fixed Deposit** | Account where money is deposited for a fixed term at higher interest rate | Account |
| **Float** | Money in transit between accounts that has been debited but not yet credited | Payment |
| **FX** | Foreign Exchange - conversion of one currency to another | Payment |

## G

| Term | Definition | Context |
|------|-----------|---------|
| **Grace Period** | Time after loan due date before late fees are applied (5 days) | Loan |
| **gRPC** | Google Remote Procedure Call - high-performance inter-service communication protocol | Architecture |

## H

| Term | Definition | Context |
|------|-----------|---------|
| **HATEOAS** | Hypermedia As The Engine Of Application State - REST constraint for discoverability | API |
| **Hold** | Temporary reservation on account balance (e.g., card authorization) | Account |
| **HSM** | Hardware Security Module - physical device for managing cryptographic keys | Security |

## I

| Term | Definition | Context |
|------|-----------|---------|
| **IBAN** | International Bank Account Number - international standard for identifying bank accounts | Payment |
| **Idempotency** | Property where multiple identical requests produce the same result as a single request | API |
| **Interchange Fee** | Fee paid between banks for card transactions | Card |
| **Issuer** | Bank that issues cards to customers (OmniLedger in our case) | Card |

## J

| Term | Definition | Context |
|------|-----------|---------|
| **JWT** | JSON Web Token - compact token format for securely transmitting information | Security |

## K

| Term | Definition | Context |
|------|-----------|---------|
| **KYC** | Know Your Customer - process of verifying customer identity per regulations | Compliance |
| **KYC Level** | Tiered verification system (0-3) determining customer capabilities | KYC |

## L

| Term | Definition | Context |
|------|-----------|---------|
| **Liveness Detection** | Technology to ensure a real person is present (not a photo/video) | KYC |
| **Luhn Algorithm** | Checksum formula used to validate identification numbers (card, account) | Validation |

## M

| Term | Definition | Context |
|------|-----------|---------|
| **MFA** | Multi-Factor Authentication - requiring two or more verification factors | Security |
| **mTLS** | Mutual TLS - both client and server authenticate each other | Security |
| **Merchant Category Code (MCC)** | 4-digit code classifying businesses by type of goods/services | Card |

## N

| Term | Definition | Context |
|------|-----------|---------|
| **NAPAS** | National Payment Corporation of Vietnam - operates interbank payment switch | Payment |
| **NPL** | Non-Performing Loan - loan where borrower has not made payments for 90+ days | Loan |
| **NFC** | Near Field Communication - contactless payment technology | Card |

## O

| Term | Definition | Context |
|------|-----------|---------|
| **OFAC** | Office of Foreign Assets Control - US sanctions list | Compliance |
| **Open Banking** | Allowing third-party access to banking data/services via APIs (PSD2) | API |
| **OTP** | One-Time Password - temporary code for authentication (6 digits, 5 min validity) | Security |
| **Overdraft** | Facility allowing account balance to go negative up to a limit | Account |

## P

| Term | Definition | Context |
|------|-----------|---------|
| **P2PE** | Point-to-Point Encryption - encrypting card data from entry to processing | Card |
| **PCI-DSS** | Payment Card Industry Data Security Standard - security standard for card data | Compliance |
| **PEP** | Politically Exposed Person - individual with prominent public function (higher risk) | KYC |
| **Pending Balance** | Amount authorized but not yet settled/posted | Account |
| **PSD2** | Payment Services Directive 2 - EU regulation for payment services | Compliance |

## Q

| Term | Definition | Context |
|------|-----------|---------|
| **QR Pay** | Payment initiated by scanning QR code (VietQR standard in Vietnam) | Payment |

## R

| Term | Definition | Context |
|------|-----------|---------|
| **RBAC** | Role-Based Access Control - restricting system access based on user roles | Security |
| **Reducing Balance** | Loan interest calculation method based on outstanding principal | Loan |
| **Reference Number** | Unique identifier for each transaction (format: TXN + timestamp + sequence) | Payment |
| **Refresh Token** | Long-lived token used to obtain new access tokens (7-day validity) | Security |
| **RPO** | Recovery Point Objective - maximum acceptable data loss in time | Operations |
| **RTO** | Recovery Time Objective - maximum acceptable downtime | Operations |
| **RTGS** | Real-Time Gross Settlement - payment system settling transactions individually in real-time | Payment |

## S

| Term | Definition | Context |
|------|-----------|---------|
| **Saga** | Pattern for managing distributed transactions across microservices | Architecture |
| **Sanctions Screening** | Checking customers/beneficiaries against international sanctions lists | Compliance |
| **SAR** | Suspicious Activity Report - filed when suspicious financial activity detected | Compliance |
| **SCA** | Strong Customer Authentication - PSD2 requirement for two-factor auth on payments | Security |
| **Settlement** | Final transfer of funds between financial institutions | Payment |
| **SLA** | Service Level Agreement - commitment to performance/availability targets | Operations |
| **SLI** | Service Level Indicator - metric measuring service performance | Operations |
| **SLO** | Service Level Objective - target value for an SLI | Operations |
| **Step-Up Auth** | Additional authentication required for high-risk operations | Security |
| **SWIFT** | Society for Worldwide Interbank Financial Telecommunication - international transfer network | Payment |

## T

| Term | Definition | Context |
|------|-----------|---------|
| **3D Secure (3DS)** | Protocol for authenticating online card transactions (Verified by Visa / Mastercard SecureCode) | Card |
| **Tokenization** | Replacing sensitive data (card number) with non-sensitive token | Security |
| **TOTP** | Time-based One-Time Password - algorithm generating codes every 30 seconds (Google Authenticator) | Security |
| **TPS** | Transactions Per Second - throughput metric | Performance |

## V

| Term | Definition | Context |
|------|-----------|---------|
| **VietQR** | Vietnam's national QR code payment standard | Payment |
| **Virtual Card** | Digital-only payment card with no physical form factor | Card |

## W

| Term | Definition | Context |
|------|-----------|---------|
| **WAF** | Web Application Firewall - protects web applications from common attacks | Security |
| **WebAuthn** | Web Authentication API - browser standard for passwordless authentication | Security |
| **Webhook** | HTTP callback triggered by system events to notify external parties | API |

---

## Abbreviation Quick Reference

| Abbreviation | Full Form |
|-------------|-----------|
| AC | Account |
| AML | Anti-Money Laundering |
| AT | Access Token |
| BFF | Backend-for-Frontend |
| BRD | Business Requirements Document |
| CCCD | Căn cước công dân (Vietnamese National ID) |
| CQRS | Command Query Responsibility Segregation |
| DDD | Domain-Driven Design |
| DLQ | Dead Letter Queue |
| EMI | Equated Monthly Installment |
| FCM | Firebase Cloud Messaging |
| FX | Foreign Exchange |
| gRPC | Google Remote Procedure Call |
| HPA | Horizontal Pod Autoscaler |
| HSM | Hardware Security Module |
| JWT | JSON Web Token |
| KYC | Know Your Customer |
| MFA | Multi-Factor Authentication |
| mTLS | Mutual Transport Layer Security |
| NAPAS | National Payment Corporation of Vietnam |
| NPL | Non-Performing Loan |
| OFAC | Office of Foreign Assets Control |
| OTP | One-Time Password |
| PCI-DSS | Payment Card Industry Data Security Standard |
| PEP | Politically Exposed Person |
| PII | Personally Identifiable Information |
| RPO | Recovery Point Objective |
| RT | Refresh Token |
| RTO | Recovery Time Objective |
| RTGS | Real-Time Gross Settlement |
| SAR | Suspicious Activity Report |
| SLA | Service Level Agreement |
| SWIFT | Society for Worldwide Interbank Financial Telecommunication |
| TPS | Transactions Per Second |
| VND | Vietnamese Dong |
