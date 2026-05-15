# OmniLedger - Testing Strategy

## Document Control

| Item | Detail |
|------|--------|
| Document ID | OL-TS-001 |
| Version | 1.0 |
| Status | Draft |

---

## 1. Testing Philosophy

### Principles
- **Shift Left**: Catch defects early in development cycle
- **Test Pyramid**: More unit tests, fewer E2E tests
- **Automate Everything**: Manual testing only for exploratory/usability
- **Fail Fast**: Tests run in CI pipeline, block merges on failure
- **Production Parity**: Test environments mirror production closely
- **Contract-First**: API contracts tested independently

### Test Pyramid

```
         ╱╲
        ╱  ╲         E2E / UI Tests (5%)
       ╱    ╲        ─ Slow, expensive, catch integration issues
      ╱──────╲
     ╱        ╲      Integration Tests (20%)
    ╱          ╲     ─ Service boundaries, DB, Kafka, external APIs
   ╱────────────╲
  ╱              ╲   Contract Tests (10%)
 ╱                ╲  ─ API contracts between services
╱──────────────────╲
╱                    ╲  Unit Tests (65%)
╱                      ╲ ─ Fast, isolated, business logic
╱────────────────────────╲
```

---

## 2. Test Types & Coverage Targets

| Test Type | Coverage Target | Execution Time | Run Frequency |
|-----------|----------------|----------------|---------------|
| Unit Tests | > 80% line coverage | < 2 min (per service) | Every commit |
| Integration Tests | Critical paths 100% | < 10 min | Every PR |
| Contract Tests | All service APIs | < 5 min | Every PR |
| E2E Tests | Core user journeys | < 30 min | Daily + pre-release |
| Performance Tests | Key SLOs validated | < 60 min | Weekly + pre-release |
| Security Tests | OWASP Top 10 | < 30 min | Every PR (SAST), weekly (DAST) |
| Chaos Tests | Recovery scenarios | Variable | Monthly |

---

## 3. Unit Testing

### Scope
- Domain logic (entities, value objects, domain services)
- Application layer (use case handlers, command/query handlers)
- Utility functions and formatters
- Validation rules

### Framework by Language

| Language | Framework | Mocking | Assertion |
|----------|-----------|---------|-----------|
| Go | `testing` + `testify` | `mockery` | `testify/assert` |
| Java | JUnit 5 | Mockito | AssertJ |
| Node.js | Jest | Built-in mocks | Built-in matchers |
| Python | pytest | `unittest.mock` | pytest assertions |

### Unit Test Standards

```go
// Go example - Payment Service domain logic
func TestTransfer_InsufficientFunds(t *testing.T) {
    // Arrange
    account := NewAccount("acc_01", "VND", decimal.NewFromFloat(1000000))
    transfer := NewTransferCommand{
        FromAccountID: "acc_01",
        Amount:        decimal.NewFromFloat(1500000),
    }

    // Act
    err := account.Debit(transfer.Amount, "txn_01")

    // Assert
    assert.Error(t, err)
    assert.IsType(t, &InsufficientFundsError{}, err)
    assert.Equal(t, decimal.NewFromFloat(1000000), account.AvailableBalance())
}
```

```java
// Java example - Loan Service credit scoring
@Test
void shouldAutoApproveLoan_WhenCreditScoreAbove700AndAmountBelow100M() {
    // Arrange
    LoanApplication application = LoanApplication.builder()
        .customerId("cust_01")
        .amount(new BigDecimal("80000000"))
        .termMonths(12)
        .build();
    when(creditBureau.getScore("cust_01")).thenReturn(new CreditScore(750));

    // Act
    LoanDecision decision = decisionEngine.evaluate(application);

    // Assert
    assertThat(decision.getResult()).isEqualTo(DecisionResult.AUTO_APPROVED);
    assertThat(decision.getInterestRate()).isEqualTo(new BigDecimal("0.15"));
}
```

### What NOT to Unit Test
- Database queries (test in integration)
- Kafka message publishing (test in integration)
- Third-party API calls (test in integration/contract)
- Framework behavior (routing, middleware)
- Trivial getters/setters

---

## 4. Integration Testing

### Scope
- Database operations (CRUD, transactions, migrations)
- Kafka producer/consumer (event publishing, consumption)
- Redis operations (caching, locking)
- Service-to-service gRPC calls
- External API integration (with mocks/stubs)

### Infrastructure (Testcontainers)

```yaml
# Test infrastructure via Testcontainers
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: test_db
  redis:
    image: redis:7-alpine
  kafka:
    image: confluentinc/cp-kafka:7.5
  mongodb:
    image: mongo:7
```

### Integration Test Examples

```go
// Database integration test
func TestAccountRepository_CreateAndFind(t *testing.T) {
    ctx := context.Background()
    db := testcontainers.NewPostgres(t)
    repo := NewAccountRepository(db)

    // Create account
    account := domain.NewAccount("cust_01", "SAVINGS", "VND")
    err := repo.Create(ctx, account)
    require.NoError(t, err)

    // Find account
    found, err := repo.FindByID(ctx, account.ID)
    require.NoError(t, err)
    assert.Equal(t, account.CustomerID, found.CustomerID)
    assert.Equal(t, account.Type, found.Type)
    assert.Equal(t, decimal.Zero, found.AvailableBalance)
}
```

```go
// Kafka integration test
func TestPaymentEventPublisher_PublishesCompletedEvent(t *testing.T) {
    kafka := testcontainers.NewKafka(t)
    publisher := NewPaymentEventPublisher(kafka)
    consumer := NewTestConsumer(kafka, "payment.events")

    // Publish event
    event := domain.PaymentCompletedEvent{
        TransactionID: "txn_01",
        Amount:        decimal.NewFromFloat(1000000),
        Status:        "COMPLETED",
    }
    err := publisher.Publish(ctx, event)
    require.NoError(t, err)

    // Verify consumed
    msg := consumer.WaitForMessage(t, 5*time.Second)
    assert.Equal(t, "payment.completed", msg.Type)
    assert.Equal(t, "txn_01", msg.Data.TransactionID)
}
```

### Test Data Strategy
- **Fixtures**: Predefined test data sets (seed scripts)
- **Factories**: Generate test objects with sensible defaults
- **Cleanup**: Each test creates and cleans its own data (transaction rollback)
- **Isolation**: Tests run in parallel with independent database schemas

---

## 5. Contract Testing

### Approach: Consumer-Driven Contracts (Pact)

```
┌─────────────────┐                      ┌─────────────────┐
│  Payment Svc    │   ── Contract ──▶    │  Account Svc    │
│  (Consumer)     │                      │  (Provider)     │
└────────┬────────┘                      └────────┬────────┘
         │                                        │
         │ 1. Consumer defines                    │ 2. Provider verifies
         │    expected interactions               │    against contract
         │                                        │
         ▼                                        ▼
┌─────────────────┐                      ┌─────────────────┐
│  Pact File      │  ◀── Shared via ──▶  │  Pact Broker    │
│  (contract.json)│      Pact Broker     │  (CI/CD)        │
└─────────────────┘                      └─────────────────┘
```

### Contract Test Example

```javascript
// Consumer side (Payment Service expects from Account Service)
describe('Account Service Contract', () => {
  it('returns account balance when account exists', async () => {
    await provider.addInteraction({
      state: 'account acc_01 exists with balance 5000000',
      uponReceiving: 'a request for account balance',
      withRequest: {
        method: 'GET',
        path: '/v1/accounts/acc_01/balance',
        headers: { 'Authorization': 'Bearer valid-token' }
      },
      willRespondWith: {
        status: 200,
        body: {
          available: Matchers.decimal(5000000),
          current: Matchers.decimal(5000000),
          pending: Matchers.decimal(0),
          currency: Matchers.string('VND')
        }
      }
    });

    const balance = await accountClient.getBalance('acc_01');
    expect(balance.available).toBe(5000000);
  });
});
```

### Contracts to Define

| Consumer | Provider | Interactions |
|----------|----------|-------------|
| Payment → Account | Account Service | GetBalance, Debit, Credit |
| Payment → FX Rate | FX Rate Service | GetRate, LockRate |
| Card → Account | Account Service | PlaceHold, ReleaseHold |
| Loan → Customer | Customer Service | GetProfile, GetIncome |
| Loan → Account | Account Service | Credit (disbursement) |
| BFF → All Services | Each service | All REST/gRPC endpoints |

---

## 6. End-to-End (E2E) Testing

### Scope: Critical User Journeys

| Journey | Steps | Priority |
|---------|-------|----------|
| Customer Onboarding | Register → Verify OTP → KYC → Open Account | P1 |
| Internal Transfer | Login → Select Account → Transfer → Confirm → Success | P1 |
| External Transfer | Login → NAPAS Transfer → OTP → Processing → Completed | P1 |
| Card Issuance | Login → Cards → New Virtual Card → Set Limits → Active | P2 |
| Loan Application | Login → Loan Calculator → Apply → Auto-Approve → Disburse | P2 |
| Card Block | Login → Cards → Block → Confirm → Blocked | P2 |
| Login with MFA | Open App → Credentials → OTP → Dashboard | P1 |
| Password Change | Login → Settings → Change Password → Force Logout | P2 |

### E2E Framework

| Platform | Framework | Runner |
|----------|-----------|--------|
| Web | Playwright | GitHub Actions |
| Mobile (Android) | Detox | AWS Device Farm |
| Mobile (iOS) | Detox | AWS Device Farm |
| API | Postman/Newman | GitHub Actions |

### Playwright E2E Example

```typescript
// tests/e2e/transfer.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Internal Transfer', () => {
  test.beforeEach(async ({ page }) => {
    await loginAsCustomer(page, 'test_customer_01');
  });

  test('should complete internal transfer successfully', async ({ page }) => {
    // Navigate to transfer
    await page.click('[data-testid="menu-transfers"]');
    await page.click('[data-testid="transfer-internal"]');

    // Fill transfer form
    await page.selectOption('[data-testid="from-account"]', 'acc_savings_01');
    await page.fill('[data-testid="to-account-number"]', '8686001100000023');
    await page.fill('[data-testid="amount"]', '1000000');
    await page.fill('[data-testid="description"]', 'Test transfer');

    // Confirm
    await page.click('[data-testid="btn-continue"]');
    await expect(page.locator('[data-testid="confirm-amount"]')).toHaveText('1,000,000 VND');
    await expect(page.locator('[data-testid="confirm-fee"]')).toHaveText('0 VND');

    // OTP verification
    await page.click('[data-testid="btn-confirm"]');
    await page.fill('[data-testid="otp-input"]', '123456'); // test OTP
    await page.click('[data-testid="btn-verify"]');

    // Success
    await expect(page.locator('[data-testid="transfer-success"]')).toBeVisible();
    await expect(page.locator('[data-testid="reference-number"]')).toContainText('TXN');
  });

  test('should show error for insufficient balance', async ({ page }) => {
    await page.click('[data-testid="menu-transfers"]');
    await page.click('[data-testid="transfer-internal"]');

    await page.selectOption('[data-testid="from-account"]', 'acc_empty_01');
    await page.fill('[data-testid="to-account-number"]', '8686001100000023');
    await page.fill('[data-testid="amount"]', '99999999999');
    await page.click('[data-testid="btn-continue"]');

    await expect(page.locator('[data-testid="error-message"]')).toContainText('Insufficient');
  });
});
```

### Test Environment

```
┌─────────────────────────────────────────────────┐
│              E2E Test Environment                 │
├─────────────────────────────────────────────────┤
│  Services: All microservices (Docker Compose)   │
│  Database: Seeded with test fixtures            │
│  Kafka: Real broker with test topics            │
│  External APIs: WireMock stubs                  │
│  Auth: Test Keycloak with known credentials     │
│  Reset: Before each test suite run              │
└─────────────────────────────────────────────────┘
```

---

## 7. Performance Testing

### Tools
- **Load testing**: k6 (Grafana)
- **Stress testing**: k6 + custom scripts
- **Soak testing**: k6 (extended duration)
- **Spike testing**: k6 (sudden traffic bursts)

### Performance Test Scenarios

| Scenario | Type | Virtual Users | Duration | Success Criteria |
|----------|------|---------------|----------|-----------------|
| Normal load | Load | 1,000 concurrent | 30 min | P95 < 200ms, error < 0.1% |
| Peak load | Load | 5,000 concurrent | 15 min | P95 < 500ms, error < 0.5% |
| Stress test | Stress | Ramp 100→10,000 | 20 min | Graceful degradation, no crash |
| Spike test | Spike | 0→5,000→0 (sudden) | 10 min | Recovery < 30s |
| Soak test | Endurance | 2,000 concurrent | 4 hours | No memory leak, stable P95 |
| Salary day simulation | Load | 8,000 concurrent | 2 hours | Mirrors real peak patterns |

### k6 Load Test Example

```javascript
// tests/performance/transfer_load.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate } from 'k6/metrics';

const errorRate = new Rate('errors');

export const options = {
  stages: [
    { duration: '2m', target: 500 },   // Ramp up
    { duration: '10m', target: 1000 },  // Sustained load
    { duration: '5m', target: 5000 },   // Peak
    { duration: '5m', target: 1000 },   // Scale down
    { duration: '2m', target: 0 },      // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<200', 'p(99)<500'],
    errors: ['rate<0.01'],
    http_req_failed: ['rate<0.001'],
  },
};

export default function () {
  const token = getAuthToken();

  const payload = JSON.stringify({
    from_account_id: randomAccount('source'),
    to_account_id: randomAccount('destination'),
    amount: randomAmount(10000, 10000000),
    currency: 'VND',
    description: 'Load test transfer',
    idempotency_key: `k6_${__VU}_${__ITER}_${Date.now()}`,
  });

  const res = http.post(`${BASE_URL}/v1/payments/transfers/internal`, payload, {
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`,
      'X-Request-ID': uuid(),
      'X-Idempotency-Key': `k6_${__VU}_${__ITER}`,
    },
  });

  check(res, {
    'status is 201': (r) => r.status === 201,
    'response has reference': (r) => r.json('reference_number') !== undefined,
    'response time < 200ms': (r) => r.timings.duration < 200,
  });

  errorRate.add(res.status >= 400);
  sleep(1);
}
```

### Performance Baselines

| Endpoint | P50 | P95 | P99 | Max TPS |
|----------|-----|-----|-----|---------|
| GET /accounts/{id}/balance | 10ms | 30ms | 80ms | 15,000 |
| POST /payments/transfers/internal | 50ms | 150ms | 300ms | 5,000 |
| POST /payments/transfers/external | 100ms | 500ms | 1,500ms | 2,000 |
| GET /payments/transactions (list) | 30ms | 100ms | 250ms | 8,000 |
| POST /auth/login | 80ms | 200ms | 400ms | 3,000 |
| POST /customers (registration) | 100ms | 300ms | 500ms | 1,000 |

---

## 8. Security Testing

### 8.1 Static Analysis (SAST)

| Tool | Scope | Integration |
|------|-------|-------------|
| SonarQube | All languages, code quality + security | Every PR |
| Snyk | Dependency vulnerabilities | Every PR + daily |
| Gosec | Go-specific security issues | Every PR |
| SpotBugs + FindSecBugs | Java security | Every PR |
| ESLint Security Plugin | Node.js/TS | Every PR |
| Bandit | Python security | Every PR |
| Trivy | Container image scanning | Every build |

### 8.2 Dynamic Analysis (DAST)

| Tool | Scope | Frequency |
|------|-------|-----------|
| OWASP ZAP | API security scanning | Weekly automated |
| Burp Suite | Manual penetration testing | Quarterly |
| SQLMap | SQL injection testing | Monthly |
| Nuclei | Known vulnerability scanning | Weekly |

### 8.3 Security Test Scenarios

| Category | Test | Expected Result |
|----------|------|----------------|
| Authentication | Brute force login (100 attempts) | Account locked after 5 |
| Authentication | Expired token access | 401 Unauthorized |
| Authorization | Access other customer's data | 403 Forbidden |
| Authorization | Operator access admin endpoints | 403 Forbidden |
| Injection | SQL injection in search | Parameterized query, no injection |
| Injection | XSS in description field | Input sanitized, no execution |
| Encryption | Sniff network traffic | TLS encrypted, no plaintext |
| Rate Limiting | 1000 requests in 10 seconds | 429 after limit reached |
| IDOR | Change account ID in URL | Only own accounts accessible |
| Business Logic | Transfer negative amount | Validation error |
| Business Logic | Transfer to frozen account | Business error |

---

## 9. Chaos Engineering

### Principles
- Start with steady state hypothesis
- Introduce real-world failures
- Run in production (with safeguards)
- Automate and run continuously

### Chaos Scenarios

| Scenario | Method | Expected Behavior |
|----------|--------|-------------------|
| Service crash | Kill random pod | K8s restarts, no data loss |
| Database failover | Kill primary DB | Auto-failover < 30s |
| Kafka broker failure | Kill 1 of 5 brokers | Partitions rebalance, no message loss |
| Network partition | Block inter-service traffic | Circuit breaker opens, graceful degradation |
| High latency | Inject 5s delay to Account Service | Payment Service times out, compensates |
| Memory pressure | Fill service memory to 90% | OOM kill → restart, no corruption |
| Disk full | Fill disk on DB node | Alerts fire, reads still work |
| DNS failure | Block DNS resolution | Cached connections still work, alert |
| Region failure | Simulate full AZ outage | Traffic routes to healthy AZ |

### Tools
- **Chaos Mesh** (Kubernetes-native chaos)
- **Litmus Chaos** (workflows)
- **Gremlin** (managed chaos)

---

## 10. Test Data Management

### Strategy

| Environment | Data Source | Refresh Frequency |
|-------------|-----------|-------------------|
| Unit Tests | In-memory / factories | Every test run |
| Integration | Testcontainers + seed | Every test run |
| E2E (staging) | Anonymized production snapshot | Weekly |
| Performance | Generated synthetic data (realistic volumes) | Before each run |

### Test Customer Personas

| Persona | ID | KYC | Accounts | Cards | Loans | Purpose |
|---------|------|-----|----------|-------|-------|---------|
| New Customer | test_new_01 | Level 0 | 0 | 0 | 0 | Registration flow |
| Basic Customer | test_basic_01 | Level 1 | 2 | 1 | 0 | Basic transactions |
| Premium Customer | test_prem_01 | Level 2 | 5 | 3 | 2 | Full feature testing |
| Frozen Customer | test_frozen_01 | Level 1 | 1 (frozen) | 0 | 0 | Error path testing |
| Corporate | test_corp_01 | Level 3 | 8 | 5 | 1 | Corporate flows |
| High Risk | test_risk_01 | Level 1 | 1 | 1 | 0 | Fraud/compliance testing |

### Data Anonymization Rules

| Field | Method |
|-------|--------|
| Name | Faker-generated Vietnamese names |
| Email | hash + @test.omniledger.io |
| Phone | +849XXXXXXXX (random) |
| Account Number | Regenerated (valid Luhn) |
| Card Number | Tokenized test values |
| Address | Randomized real addresses |
| Amounts | Scaled by random factor |

---

## 11. CI/CD Pipeline Integration

### Pipeline Stages

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Build   │──▶│  Unit    │──▶│  SAST    │──▶│ Contract │──▶│ Integr.  │
│          │   │  Tests   │   │  Scan    │   │  Tests   │   │  Tests   │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
                                                                   │
                                                                   ▼
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Deploy  │◀──│  E2E     │◀──│  DAST    │◀──│ Deploy   │◀──│ Container│
│  Prod    │   │  Tests   │   │  Scan    │   │ Staging  │   │  Scan    │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
```

### Gate Criteria (Must Pass to Merge)

| Gate | Criteria | Block on Fail |
|------|----------|---------------|
| Unit Tests | All pass, coverage >= 80% | Yes |
| SAST | No critical/high findings | Yes |
| Contract Tests | All pass | Yes |
| Integration Tests | All pass | Yes |
| Container Scan | No critical CVEs | Yes |
| E2E (staging) | All P1 journeys pass | Yes (for release) |
| Performance | Within baseline ± 20% | Yes (for release) |

---

## 12. Test Reporting & Metrics

### Key Metrics

| Metric | Target | Alert If |
|--------|--------|----------|
| Unit test coverage | > 80% | < 75% |
| Integration test pass rate | 100% | < 98% |
| E2E test pass rate | > 99% | < 95% |
| Test execution time (unit) | < 2 min | > 5 min |
| Test execution time (integration) | < 10 min | > 15 min |
| Flaky test rate | < 2% | > 5% |
| Bug escape rate (prod bugs) | < 1 per sprint | > 3 per sprint |
| Mean time to detect (MTTD) | < 1 hour | > 4 hours |

### Reporting Tools
- **Test Results**: JUnit XML → GitHub Actions summary
- **Coverage**: Codecov / SonarQube dashboard
- **Performance**: Grafana k6 Cloud dashboard
- **Security**: Snyk dashboard + SonarQube
- **Flaky Tests**: Custom tracking, auto-quarantine after 3 flakes
