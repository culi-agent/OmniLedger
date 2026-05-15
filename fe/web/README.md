# OmniLedger - Web Portal

## Overview

The Web Portal is the primary internet banking interface for retail and corporate customers, built with Next.js 14+ (App Router) and TypeScript.

## Technology Stack

| Category | Technology |
|----------|-----------|
| Framework | Next.js 14+ (App Router) |
| Language | TypeScript 5.x |
| Styling | TailwindCSS + Radix UI |
| State Management | TanStack Query + Zustand |
| Forms | React Hook Form + Zod |
| Charts | Recharts / Visx |
| Testing | Vitest + Playwright |
| Build | Turbopack |
| Deployment | Vercel / AWS CloudFront |

## Project Structure

```
web/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Auth layout group
│   │   ├── login/
│   │   ├── register/
│   │   ├── forgot-password/
│   │   └── verify-otp/
│   ├── (dashboard)/              # Authenticated layout
│   │   ├── layout.tsx            # Dashboard layout with sidebar
│   │   ├── page.tsx              # Dashboard home
│   │   ├── accounts/
│   │   │   ├── page.tsx          # Account list
│   │   │   └── [id]/
│   │   │       ├── page.tsx      # Account detail
│   │   │       └── statements/
│   │   ├── transfers/
│   │   │   ├── page.tsx          # Transfer hub
│   │   │   ├── internal/
│   │   │   ├── external/
│   │   │   └── international/
│   │   ├── cards/
│   │   │   ├── page.tsx          # Card list
│   │   │   └── [id]/
│   │   ├── payments/
│   │   │   ├── bills/
│   │   │   └── scheduled/
│   │   ├── loans/
│   │   │   ├── page.tsx          # Loan overview
│   │   │   ├── apply/
│   │   │   └── [id]/
│   │   ├── notifications/
│   │   ├── settings/
│   │   │   ├── profile/
│   │   │   ├── security/
│   │   │   └── preferences/
│   │   └── support/
│   ├── api/                      # API routes (BFF)
│   └── layout.tsx                # Root layout
├── components/
│   ├── accounts/                 # Account-specific components
│   ├── transfers/                # Transfer components
│   ├── cards/                    # Card components
│   ├── common/                   # Shared components
│   └── layout/                   # Layout components
├── hooks/                        # Custom hooks
│   ├── useAccounts.ts
│   ├── useTransfer.ts
│   ├── useAuth.ts
│   └── useWebSocket.ts
├── lib/                          # Utilities
│   ├── api/                      # API client configuration
│   ├── auth/                     # Auth utilities
│   ├── formatters/               # Currency, date formatters
│   └── validators/               # Validation schemas
├── stores/                       # Zustand stores
│   ├── authStore.ts
│   └── uiStore.ts
├── styles/                       # Global styles
├── public/                       # Static assets
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

## Key Pages & Features

### 1. Dashboard (Home)
- Account balance summary (all accounts)
- Recent transactions (last 5)
- Quick transfer shortcut
- Spending analytics chart (monthly)
- Notification badges
- Exchange rates widget

### 2. Accounts
- List all accounts with balances
- Account detail with transaction history
- Download statements (PDF/CSV)
- Account settings (nickname, alerts)
- Fixed deposit management

### 3. Transfers
- Internal transfer (own accounts / same bank)
- External transfer (other banks via NAPAS/Citad)
- International transfer (SWIFT)
- Saved beneficiaries
- Scheduled/recurring transfers
- Transfer confirmation with OTP

### 4. Cards
- Virtual card issuance (instant)
- Card details (masked number, expiry)
- Spending limits management
- Transaction history per card
- Block/unblock card
- Card settings (contactless, online, international)

### 5. Loans
- Loan eligibility calculator
- Loan application flow (multi-step form)
- Active loans overview
- Repayment schedule
- Make early payment

### 6. Settings
- Profile management
- Security (password, MFA, devices)
- Notification preferences
- Language & currency preferences
- Linked accounts

## Responsive Design

| Breakpoint | Target | Layout |
|-----------|--------|--------|
| < 640px | Mobile | Single column, bottom nav |
| 640-1024px | Tablet | Collapsible sidebar |
| > 1024px | Desktop | Full sidebar + content |

## Performance Targets

| Metric | Target |
|--------|--------|
| LCP (Largest Contentful Paint) | < 1.5s |
| FID (First Input Delay) | < 100ms |
| CLS (Cumulative Layout Shift) | < 0.1 |
| Bundle Size (initial) | < 200KB gzipped |
| Time to Interactive | < 2.5s |

## Accessibility

- WCAG 2.1 Level AA compliance
- Keyboard navigation for all interactions
- Screen reader compatible (ARIA labels)
- High contrast mode support
- Focus management for modals/dialogs
- Error announcements for form validation
