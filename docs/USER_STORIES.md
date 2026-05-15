# OmniLedger - User Stories

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-US-001 |
| Version | 1.0 |
| Status | Draft |
| Traceability | Maps to BA_REQUIREMENTS.md |

---

## Story Format

```
As a [role],
I want to [action],
So that [benefit].

Acceptance Criteria:
- Given [context], When [action], Then [expected result]
```

---

## Epic 1: Customer Onboarding & Management

### US-1.1: Customer Registration
**As a** new retail customer,
**I want to** register an account using my email/phone and password,
**So that** I can access digital banking services.

**Priority**: Critical | **Sprint**: 1 | **Points**: 8

**Acceptance Criteria:**
- Given I am on the registration page, When I enter valid email, phone, and password, Then my account is created with status "PENDING_VERIFICATION"
- Given I enter an email already in use, When I submit, Then I see error "Email already registered"
- Given I enter a phone already in use, When I submit, Then I see error "Phone number already registered"
- Given I enter a password less than 8 characters, When I submit, Then I see password policy error
- Given I register successfully, Then I receive a verification OTP via SMS/email
- Given I complete registration, Then a welcome email/SMS is sent automatically

---

### US-1.2: Email/Phone Verification
**As a** newly registered customer,
**I want to** verify my email and phone number via OTP,
**So that** I can prove ownership of my contact information.

**Priority**: Critical | **Sprint**: 1 | **Points**: 5

**Acceptance Criteria:**
- Given I registered, When I enter the correct OTP within 5 minutes, Then my email/phone is verified
- Given I enter wrong OTP 3 times, Then I must request a new OTP
- Given OTP expires after 5 minutes, When I enter it, Then I see "OTP expired, please request a new one"
- Given I verified both email and phone, Then my account status changes to "VERIFIED" (KYC Level 0)

---

### US-1.3: KYC Level 1 Verification
**As a** verified customer,
**I want to** complete KYC Level 1 by uploading my ID document and selfie,
**So that** I can open a bank account and make transactions.

**Priority**: Critical | **Sprint**: 1 | **Points**: 13

**Acceptance Criteria:**
- Given I am at KYC step, When I upload a valid national ID (front & back), Then OCR extracts my details
- Given OCR extracts data, When I confirm the extracted information, Then it is saved to my profile
- Given I take a selfie, When the liveness check passes, Then face matching begins
- Given face match confidence >= 85%, Then KYC Level 1 is auto-approved
- Given face match confidence < 85%, Then my case is queued for manual review
- Given my ID document is expired > 30 days, Then it is rejected automatically
- Given KYC Level 1 is approved, Then I can open accounts with daily limit of 50M VND
- Given I don't complete KYC within 7 days of registration, Then my account is suspended

---

### US-1.4: KYC Level 2 Verification
**As an** active customer,
**I want to** upgrade to KYC Level 2 by providing income proof and address verification,
**So that** I can access higher transaction limits and loan services.

**Priority**: High | **Sprint**: 3 | **Points**: 8

**Acceptance Criteria:**
- Given I have KYC Level 1, When I upload address proof (utility bill < 3 months), Then it is verified
- Given I upload income proof (salary slip / tax declaration), Then it is stored for credit assessment
- Given all Level 2 documents are verified, Then my daily limit increases to 500M VND
- Given I have KYC Level 2, Then I become eligible for loan applications

---

### US-1.5: Profile Management
**As an** active customer,
**I want to** update my profile information (address, phone, email),
**So that** my banking information stays current.

**Priority**: Medium | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I am logged in, When I update my address, Then it is saved and audit-logged
- Given I change my email, When I verify via OTP to new email, Then it is updated
- Given I change my phone, When I verify via OTP to new phone, Then it is updated
- Given I attempt > 10 profile updates in 1 hour, Then I am rate-limited
- Given I update sensitive fields (email, phone), Then a security notification is sent

---

## Epic 2: Account Management

### US-2.1: Open Savings Account
**As a** verified customer (KYC Level 1+),
**I want to** open a savings account,
**So that** I can start saving money and earn interest.

**Priority**: Critical | **Sprint**: 1 | **Points**: 8

**Acceptance Criteria:**
- Given I have KYC Level 1+, When I request a new savings account, Then it is created with unique 16-digit number
- Given I choose currency (VND/USD/EUR), Then the account is created in that currency
- Given account is created, Then initial balance is 0 (or initial deposit if provided)
- Given I have 10 existing accounts, When I try to open another, Then I see "Maximum accounts reached"
- Given account is opened, Then I receive a confirmation notification
- Given it is a VND savings account, Then interest rate of 4.5% p.a. is applied

---

### US-2.2: View Account Balance
**As a** customer,
**I want to** view my account balances in real-time,
**So that** I know how much money I have available.

**Priority**: Critical | **Sprint**: 1 | **Points**: 3

**Acceptance Criteria:**
- Given I am logged in, When I view dashboard, Then I see all my account balances
- Given I tap an account, Then I see Available Balance, Current Balance, and Pending amounts
- Given a transaction just completed, When I refresh, Then balance updates within 2 seconds
- Given I have multiple currency accounts, Then amounts display in respective currencies
- Given I prefer privacy, When I tap "hide balance", Then amounts are masked with ***

---

### US-2.3: View Transaction History
**As a** customer,
**I want to** view my transaction history with filtering options,
**So that** I can track my spending and income.

**Priority**: High | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I select an account, When I view transactions, Then I see the last 30 days by default
- Given I set date range filter, Then only transactions in that range are shown
- Given I filter by type (credit/debit), Then only matching transactions appear
- Given I search by amount or description, Then matching transactions are highlighted
- Given I tap a transaction, Then I see full details (time, reference, counterparty, status)
- Given I scroll down, Then older transactions load via infinite scroll (20 per page)

---

### US-2.4: Download Account Statement
**As a** customer,
**I want to** download my account statement for a specific period,
**So that** I can use it for tax filing or other official purposes.

**Priority**: Medium | **Sprint**: 3 | **Points**: 5

**Acceptance Criteria:**
- Given I select date range (max 12 months), When I request statement, Then PDF is generated
- Given I choose format (PDF/CSV), Then statement downloads in chosen format
- Given the statement includes: opening balance, all transactions, closing balance, interest earned
- Given statement is generated, Then it is stored in my documents for 12 months

---

### US-2.5: Freeze/Unfreeze Account
**As a** customer,
**I want to** temporarily freeze my account if I suspect unauthorized activity,
**So that** no further debits can occur while I investigate.

**Priority**: High | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I am logged in, When I freeze an account, Then all debit transactions are blocked
- Given account is frozen, Then credits (incoming transfers) are still allowed
- Given account is frozen, Then cards linked to this account are also blocked
- Given I unfreeze the account (with MFA), Then normal operations resume
- Given I freeze/unfreeze, Then I receive immediate notification
- Given an admin freezes my account, Then I see reason and support contact

---

## Epic 3: Payments & Transfers

### US-3.1: Internal Transfer
**As a** customer,
**I want to** transfer money between my own accounts or to another customer within the same bank,
**So that** I can manage my funds quickly and for free.

**Priority**: Critical | **Sprint**: 1 | **Points**: 8

**Acceptance Criteria:**
- Given I select source and destination account, When I enter amount and confirm, Then transfer executes instantly
- Given source has insufficient funds, Then I see "Insufficient balance" error
- Given I transfer to another customer (same bank), Then I enter their account number
- Given I enter account number, Then beneficiary name is shown for verification
- Given transfer is successful, Then both parties receive notification immediately
- Given I confirm with OTP/biometric, Then transaction is processed
- Given internal transfer, Then fee is 0 VND
- Given amount exceeds daily limit, Then I see "Daily limit exceeded" error

---

### US-3.2: External Transfer (NAPAS)
**As a** customer,
**I want to** transfer money to an account at another bank via NAPAS,
**So that** I can pay people at different banks quickly.

**Priority**: Critical | **Sprint**: 2 | **Points**: 13

**Acceptance Criteria:**
- Given I select external transfer, When I enter bank + account number, Then beneficiary name is verified via NAPAS
- Given I enter amount, Then fee is calculated and shown (5,500 VND for NAPAS)
- Given total (amount + fee) > available balance, Then transfer is blocked
- Given I confirm with OTP, Then transfer is submitted to NAPAS
- Given NAPAS processes successfully (< 30s), Then status shows "Completed"
- Given NAPAS rejects (invalid account, etc.), Then amount is refunded and error shown
- Given time is after 16:00, Then I see warning about cut-off time
- Given I transfer to a sanctioned entity, Then transfer is blocked and compliance alerted

---

### US-3.3: International Transfer (SWIFT)
**As a** customer (KYC Level 2+),
**I want to** send money internationally via SWIFT,
**So that** I can pay for international services or send money abroad.

**Priority**: High | **Sprint**: 4 | **Points**: 13

**Acceptance Criteria:**
- Given I have KYC Level 2, When I select international transfer, Then SWIFT form is shown
- Given I enter beneficiary SWIFT/BIC code + account, Then bank name is verified
- Given I enter amount in foreign currency, Then FX rate is displayed with 30s countdown
- Given FX rate expires, Then I must re-confirm at new rate
- Given I confirm, Then fee is calculated (0.05%, min 200,000 VND)
- Given I confirm with OTP, Then transfer is submitted with status "Processing" (1-3 days)
- Given beneficiary is on sanctions list, Then transfer is blocked immediately
- Given I receive SWIFT confirmation, Then status updates and I am notified

---

### US-3.4: Scheduled/Recurring Transfer
**As a** customer,
**I want to** set up scheduled or recurring transfers,
**So that** I can automate regular payments (rent, subscriptions).

**Priority**: Medium | **Sprint**: 3 | **Points**: 8

**Acceptance Criteria:**
- Given I create a transfer, When I select "Schedule", Then I can pick date/time
- Given I select "Recurring", Then I can choose frequency (daily, weekly, monthly)
- Given scheduled time arrives, Then transfer executes automatically
- Given insufficient funds at scheduled time, Then retry 3 times over 24 hours, then mark as failed
- Given I view scheduled payments, Then I see list with next execution date
- Given I want to cancel, When I delete scheduled payment, Then no future executions occur
- Given recurring transfer executes, Then I receive notification each time

---

### US-3.5: Bill Payment
**As a** customer,
**I want to** pay utility bills (electricity, water, internet, phone) through the app,
**So that** I don't have to visit physical payment points.

**Priority**: Medium | **Sprint**: 3 | **Points**: 8

**Acceptance Criteria:**
- Given I select bill payment, Then I see categories (Electricity, Water, Internet, Phone, etc.)
- Given I select provider and enter customer code, Then outstanding bill amount is fetched
- Given I confirm payment, Then bill is paid and confirmation reference returned
- Given payment is successful, Then I receive receipt and notification
- Given I pay a bill, Then it appears as saved biller for quick future payments
- Given I want auto-pay, Then I can enable recurring bill payment

---

### US-3.6: QR Code Payment
**As a** customer,
**I want to** pay merchants by scanning QR codes,
**So that** I can make quick in-store payments without cash or card.

**Priority**: Medium | **Sprint**: 4 | **Points**: 8

**Acceptance Criteria:**
- Given I scan a merchant VietQR, Then amount and merchant name are pre-filled
- Given I confirm with biometric/PIN, Then payment is processed instantly
- Given payment succeeds, Then merchant and I both receive confirmation
- Given I want to receive money, When I generate my QR, Then others can scan to send me money
- Given QR contains invalid data, Then I see "Invalid QR code" error

---

## Epic 4: Card Management

### US-4.1: Issue Virtual Card
**As a** customer,
**I want to** instantly issue a virtual debit card,
**So that** I can make online purchases immediately.

**Priority**: High | **Sprint**: 2 | **Points**: 8

**Acceptance Criteria:**
- Given I have an active account, When I request virtual card, Then it is issued within 5 seconds
- Given I select card brand (Visa/Mastercard), Then card is created with that network
- Given card is issued, Then I see masked card number (show last 4), expiry, and CVV
- Given I have 5 active cards, Then new card request is rejected
- Given virtual card is created, Then it is immediately linked to selected account
- Given I set spending limits, Then they are enforced from the first transaction

---

### US-4.2: Card Spending Controls
**As a** customer,
**I want to** manage my card spending limits and toggles,
**So that** I can control and secure my card usage.

**Priority**: High | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I view card settings, Then I see per-txn, daily, and monthly limits
- Given I change a limit, When I confirm with OTP, Then new limit takes effect immediately
- Given I toggle "International" off, Then all international transactions are declined
- Given I toggle "Online purchases" off, Then all e-commerce transactions are declined
- Given I toggle "Contactless" off, Then NFC/tap transactions are declined
- Given a transaction exceeds my set limit, Then it is declined and I receive alert

---

### US-4.3: Block/Unblock Card
**As a** customer,
**I want to** instantly block my card if lost or stolen,
**So that** no unauthorized transactions can occur.

**Priority**: Critical | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I tap "Block card", Then all card transactions are declined immediately (< 2s)
- Given I select block reason (Lost, Stolen, Suspicious, Temporary), Then it is recorded
- Given card is blocked, When I tap "Unblock", Then I must verify with MFA
- Given card was blocked for "Stolen", Then replacement card option is offered
- Given card is blocked, Then I receive confirmation notification
- Given 3 wrong PIN attempts, Then card is auto-blocked and I am notified

---

### US-4.4: View Card Transactions
**As a** customer,
**I want to** view detailed card transaction history,
**So that** I can monitor my spending by card.

**Priority**: Medium | **Sprint**: 3 | **Points**: 5

**Acceptance Criteria:**
- Given I select a card, When I view transactions, Then I see merchant name, amount, date, status
- Given a transaction shows as "Pending", Then it means authorized but not yet settled
- Given I filter by date/category, Then matching transactions are shown
- Given I see a suspicious transaction, Then I can report it with one tap
- Given I view monthly summary, Then I see total spend categorized by merchant type

---

## Epic 5: Loan Management

### US-5.1: Loan Eligibility Check
**As a** customer,
**I want to** check my loan eligibility and calculate EMI,
**So that** I know how much I can borrow before applying.

**Priority**: High | **Sprint**: 4 | **Points**: 5

**Acceptance Criteria:**
- Given I open loan calculator, When I enter amount and term, Then EMI is calculated
- Given I click "Check Eligibility", Then system shows max eligible amount
- Given my debt-to-income ratio > 60%, Then I am shown reduced eligible amount
- Given I have existing active loans, Then they are factored into eligibility
- Given I am not KYC Level 2, Then I am prompted to upgrade before applying

---

### US-5.2: Loan Application
**As a** customer (KYC Level 2+),
**I want to** apply for a personal loan with a multi-step form,
**So that** I can get funding for my needs.

**Priority**: High | **Sprint**: 4 | **Points**: 13

**Acceptance Criteria:**
- Given I start application, Then I see steps: Amount → Purpose → Income → Review → Submit
- Given I enter amount > max eligible, Then I see "Exceeds maximum eligible amount"
- Given I already have 3 active loans, Then application is rejected
- Given I submit application, Then credit scoring runs automatically
- Given credit score >= 700 AND amount < 100M VND, Then loan is auto-approved (< 1 min)
- Given credit score < 400, Then loan is auto-rejected with reason
- Given score is 400-700, Then application is queued for manual review
- Given loan is approved, Then I receive notification with terms to accept
- Given I accept terms, Then loan amount is disbursed to my designated account

---

### US-5.3: Loan Repayment
**As a** customer with an active loan,
**I want to** view my repayment schedule and make payments,
**So that** I can stay on track with my loan obligations.

**Priority**: High | **Sprint**: 5 | **Points**: 8

**Acceptance Criteria:**
- Given I view my loan, Then I see remaining balance, next payment date, and EMI amount
- Given I view schedule, Then I see all installments with status (Paid/Pending/Overdue)
- Given payment due date arrives, Then auto-debit from designated account is attempted
- Given auto-debit succeeds, Then installment status → "Paid" and I am notified
- Given auto-debit fails (insufficient funds), Then I receive urgent notification
- Given payment is 5+ days late, Then late fee (1.5% of overdue) is applied
- Given I want to prepay, Then I can pay extra principal with penalty calculation shown

---

## Epic 6: Authentication & Security

### US-6.1: Login with MFA
**As a** registered customer,
**I want to** login with my credentials and MFA,
**So that** my account is secure.

**Priority**: Critical | **Sprint**: 1 | **Points**: 8

**Acceptance Criteria:**
- Given I enter correct email/phone + password, Then MFA challenge is presented
- Given I enter correct OTP/TOTP, Then I am logged in and redirected to dashboard
- Given I enter wrong password, Then I see "Invalid credentials" (no hint which field)
- Given 5 failed attempts, Then account is locked for 30 minutes
- Given I login from new device, Then security alert is sent to registered channels
- Given I am on mobile with biometric set up, Then I can login with fingerprint/face

---

### US-6.2: Biometric Setup (Mobile)
**As a** mobile app customer,
**I want to** set up biometric login (fingerprint/Face ID),
**So that** I can access my account quickly and securely.

**Priority**: High | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I login successfully, When app offers biometric setup, Then I can enroll
- Given I enable biometric, Then next launch shows biometric prompt instead of password
- Given biometric fails 3 times, Then PIN fallback is shown
- Given PIN fails 5 times, Then I must login with full credentials
- Given I get new phone, Then biometric must be re-registered

---

### US-6.3: Password Change
**As a** customer,
**I want to** change my password,
**So that** I can maintain account security.

**Priority**: High | **Sprint**: 1 | **Points**: 3

**Acceptance Criteria:**
- Given I enter current password correctly, When I set new password meeting policy, Then password is changed
- Given new password is in breached database, Then I see "This password has been compromised"
- Given new password matches one of last 10, Then I see "Cannot reuse recent passwords"
- Given password is changed, Then all other sessions are terminated
- Given password is changed, Then notification is sent to registered channels

---

### US-6.4: Step-Up Authentication
**As a** customer performing a sensitive operation,
**I want to** be challenged with additional verification,
**So that** high-risk actions require extra security.

**Priority**: Critical | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I initiate a transfer > 10M VND, Then OTP/biometric verification is required
- Given I try to change password, Then current password + OTP is required
- Given I try to block/unblock card, Then biometric/OTP is required
- Given I try to add new beneficiary, Then OTP verification is required
- Given step-up verification fails, Then operation is cancelled and logged

---

## Epic 7: Notifications

### US-7.1: Transaction Notification
**As a** customer,
**I want to** receive instant notifications for every transaction on my accounts,
**So that** I am aware of all financial activity in real-time.

**Priority**: High | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given a debit occurs on my account, Then I receive push notification within 5 seconds
- Given a credit occurs on my account, Then I receive push notification within 5 seconds
- Given notification content includes: amount, balance after, merchant/sender, time
- Given I tap the notification, Then I am taken to transaction detail screen
- Given I have SMS enabled, Then I also receive SMS for transactions > threshold

---

### US-7.2: Notification Preferences
**As a** customer,
**I want to** customize which notifications I receive and how,
**So that** I am not overwhelmed with unwanted messages.

**Priority**: Medium | **Sprint**: 3 | **Points**: 5

**Acceptance Criteria:**
- Given I open notification settings, Then I see categories with channel toggles
- Given I disable push for "Promotions", Then I no longer receive promotional push notifications
- Given I try to disable "Security" category, Then I see "Security notifications cannot be disabled"
- Given I enable quiet hours (22:00-07:00), Then non-critical notifications are queued until 07:00
- Given I update preferences, Then changes take effect immediately

---

## Epic 8: Admin Operations

### US-8.1: Customer Search & View (Operator)
**As a** bank operator,
**I want to** search and view customer details,
**So that** I can assist customers with their inquiries.

**Priority**: High | **Sprint**: 2 | **Points**: 5

**Acceptance Criteria:**
- Given I search by name/email/phone/ID, Then matching customers are shown
- Given I select a customer, Then I see 360-degree view (profile, accounts, transactions, loans, cards)
- Given I view customer data, Then my access is audit-logged
- Given I am L1 support, Then I can only view (not modify) customer data
- Given customer has security flag, Then I see prominent warning banner

---

### US-8.2: KYC Review (Compliance Officer)
**As a** compliance officer,
**I want to** review and approve/reject KYC applications,
**So that** we maintain regulatory compliance.

**Priority**: High | **Sprint**: 2 | **Points**: 8

**Acceptance Criteria:**
- Given I open KYC queue, Then I see pending applications sorted by submission date
- Given I review a case, Then I see uploaded documents, OCR results, face match score
- Given I approve a case, Then customer KYC level is upgraded and they are notified
- Given I reject a case, Then I must provide a reason which is sent to the customer
- Given face match < 85% flagged, Then case is automatically escalated to me
- Given I take action, Then it is logged with my operator ID and timestamp

---

### US-8.3: Transaction Investigation (Supervisor)
**As a** supervisor,
**I want to** investigate flagged transactions and take action,
**So that** I can prevent fraud and resolve disputes.

**Priority**: High | **Sprint**: 3 | **Points**: 8

**Acceptance Criteria:**
- Given fraud system flags a transaction, Then it appears in my investigation queue
- Given I review a flagged transaction, Then I see full context (customer history, risk score, pattern)
- Given I determine it is legitimate, Then I clear the flag and whitelist the pattern
- Given I determine it is fraudulent, Then I can freeze the account and reverse the transaction
- Given reversal requires supervisor approval, Then another supervisor must co-approve (4-eyes)
- Given I take action, Then complete audit trail is recorded

---

### US-8.4: System Configuration (Admin)
**As a** system administrator,
**I want to** manage system configuration without code deployment,
**So that** I can adjust limits, fees, and parameters in real-time.

**Priority**: Medium | **Sprint**: 4 | **Points**: 8

**Acceptance Criteria:**
- Given I access config panel, Then I see categorized settings (Limits, Fees, Rules, Toggles)
- Given I change a transaction limit, When I confirm with 4-eyes approval, Then new limit takes effect
- Given I toggle a feature flag, Then the feature is enabled/disabled system-wide
- Given I change fee configuration, Then new fees apply to future transactions only
- Given any config change, Then it is audit-logged with before/after values
- Given a critical config change, Then notification is sent to all admins

---

## Epic 9: Reporting

### US-9.1: Customer Spending Analytics
**As a** customer,
**I want to** view my spending analytics and trends,
**So that** I can manage my finances better.

**Priority**: Medium | **Sprint**: 4 | **Points**: 8

**Acceptance Criteria:**
- Given I view analytics, Then I see monthly spending breakdown by category (pie chart)
- Given I view trend, Then I see month-over-month spending comparison (bar chart)
- Given I set budget per category, Then I am alerted when approaching limit (80%)
- Given I view income vs expenses, Then net savings is highlighted
- Given I change time period (weekly/monthly/yearly), Then charts update accordingly

---

### US-9.2: Regulatory Reporting (Compliance)
**As a** compliance officer,
**I want to** generate and submit regulatory reports,
**So that** the bank meets its reporting obligations.

**Priority**: Critical | **Sprint**: 3 | **Points**: 13

**Acceptance Criteria:**
- Given I select CTR (Currency Transaction Report), Then all transactions > threshold are compiled
- Given I select SAR report, Then all suspicious activities from the period are listed
- Given I generate AML report, Then all alerts and actions taken are documented
- Given report is generated, Then it can be exported in regulator's required format
- Given I submit report, Then submission is recorded with timestamp and officer ID
- Given report deadline approaches, Then automated reminder is sent 7 days before

---

## Story Map Summary

| Epic | # Stories | Must | Should | Could |
|------|-----------|------|--------|-------|
| 1. Customer Onboarding | 5 | 3 | 2 | 0 |
| 2. Account Management | 5 | 3 | 2 | 0 |
| 3. Payments & Transfers | 6 | 3 | 2 | 1 |
| 4. Card Management | 4 | 2 | 2 | 0 |
| 5. Loan Management | 3 | 0 | 3 | 0 |
| 6. Auth & Security | 4 | 3 | 1 | 0 |
| 7. Notifications | 2 | 1 | 1 | 0 |
| 8. Admin Operations | 4 | 2 | 2 | 0 |
| 9. Reporting | 2 | 1 | 1 | 0 |
| **Total** | **35** | **18** | **16** | **1** |

---

## Sprint Planning (Suggested)

| Sprint | Focus | Key Stories |
|--------|-------|-------------|
| Sprint 1 | Core Foundation | US-1.1, US-1.2, US-1.3, US-2.1, US-2.2, US-3.1, US-6.1, US-6.3 |
| Sprint 2 | Security & Cards | US-2.3, US-2.5, US-3.2, US-4.1, US-4.2, US-4.3, US-6.2, US-6.4, US-7.1, US-8.1, US-8.2 |
| Sprint 3 | Payments & Compliance | US-1.5, US-2.4, US-3.4, US-3.5, US-4.4, US-7.2, US-8.3, US-9.2 |
| Sprint 4 | Loans & International | US-1.4, US-3.3, US-3.6, US-5.1, US-5.2, US-8.4, US-9.1 |
| Sprint 5 | Loan Lifecycle & Polish | US-5.3, bug fixes, performance optimization |
