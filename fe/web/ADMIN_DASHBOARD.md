# OmniLedger - Admin Dashboard

## Overview

The Admin Dashboard is an internal-facing web application for bank operators, compliance officers, and system administrators to manage operations, customer support, and system configuration.

## Technology Stack

| Category | Technology |
|----------|-----------|
| Framework | React 18+ with Vite |
| Language | TypeScript 5.x |
| UI Library | Ant Design 5.x |
| State Management | TanStack Query + Zustand |
| Data Tables | TanStack Table |
| Charts | Apache ECharts |
| Auth | Keycloak OIDC |
| Deployment | Internal network (VPN required) |

## Project Structure

```
admin/
├── src/
│   ├── pages/
│   │   ├── dashboard/           # System overview
│   │   ├── customers/           # Customer management
│   │   │   ├── list.tsx
│   │   │   ├── detail.tsx
│   │   │   └── kyc-review.tsx
│   │   ├── accounts/            # Account management
│   │   │   ├── list.tsx
│   │   │   ├── detail.tsx
│   │   │   └── freeze.tsx
│   │   ├── transactions/        # Transaction monitoring
│   │   │   ├── list.tsx
│   │   │   ├── detail.tsx
│   │   │   └── suspicious.tsx
│   │   ├── loans/               # Loan management
│   │   │   ├── applications.tsx
│   │   │   ├── review.tsx
│   │   │   └── active.tsx
│   │   ├── compliance/          # AML/Compliance
│   │   │   ├── alerts.tsx
│   │   │   ├── sar.tsx
│   │   │   └── sanctions.tsx
│   │   ├── reports/             # Reporting
│   │   ├── users/               # Admin user management
│   │   └── settings/            # System configuration
│   ├── components/
│   ├── hooks/
│   ├── services/
│   └── types/
└── package.json
```

## Key Features

### 1. Operations Dashboard
- Real-time transaction volume chart
- System health status (all services)
- Failed transaction alerts
- Queue depth monitoring
- Daily/weekly/monthly KPIs

### 2. Customer Management
- Customer search (name, email, phone, ID)
- Customer detail view (360-degree)
- KYC review and approval workflow
- Account freeze/unfreeze
- Customer communication history
- Risk score adjustment

### 3. Transaction Monitoring
- Real-time transaction feed
- Suspicious transaction alerts (ML-flagged)
- Manual investigation workflow
- Transaction reversal (with approval)
- Batch processing status

### 4. Compliance Module
- AML alerts queue
- Suspicious Activity Report (SAR) filing
- Sanctions hit review
- PEP management
- Regulatory report generation
- Audit trail viewer

### 5. Reporting
- Daily settlement reports
- Revenue reports
- Customer acquisition metrics
- Loan portfolio analysis
- Card issuance statistics
- Custom report builder

## Access Control

| Role | Access |
|------|--------|
| L1 Support | View customer info, transactions |
| L2 Support | + Freeze accounts, reset passwords |
| Supervisor | + Approve high-value operations |
| Compliance | + Audit logs, SAR filing, sanctions |
| Admin | Full system access + configuration |

## Audit Requirements

- All admin actions logged with operator ID
- Screen recording for compliance-sensitive operations
- Two-person rule for critical operations (4-eyes principle)
- Session timeout: 15 minutes inactive
- IP restriction to internal network
