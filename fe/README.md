# OmniLedger - Frontend Applications

## Overview

The frontend layer consists of three applications serving different user groups:

| Application | Target | Technology | Platform |
|-------------|--------|-----------|----------|
| Web Portal | Customers | React + TypeScript | Browser (Desktop/Mobile) |
| Mobile App | Customers | React Native | iOS + Android |
| Admin Dashboard | Internal Staff | React + TypeScript | Browser (Desktop) |

## Shared Design System

All frontend applications share a common design system:

### Design Tokens
```
Colors:
├── Primary: #1A56DB (Trust Blue)
├── Secondary: #047857 (Growth Green)
├── Accent: #D97706 (Premium Gold)
├── Danger: #DC2626 (Alert Red)
├── Neutral: #1F2937 → #F9FAFB (Gray scale)
└── Background: #FFFFFF / #F3F4F6

Typography:
├── Font: Inter (Primary), JetBrains Mono (Code/Numbers)
├── Scale: 12px, 14px, 16px, 18px, 20px, 24px, 32px, 48px
└── Weight: 400 (Regular), 500 (Medium), 600 (Semibold), 700 (Bold)

Spacing: 4px base unit (4, 8, 12, 16, 20, 24, 32, 40, 48, 64)
Border Radius: 4px, 8px, 12px, 16px, 9999px (pill)
Shadows: sm, md, lg, xl (elevation system)
```

### Component Library
```
@omniledger/ui
├── Primitives (Button, Input, Select, Checkbox, Radio)
├── Layout (Container, Grid, Stack, Divider)
├── Navigation (Navbar, Sidebar, Tabs, Breadcrumb)
├── Data Display (Table, Card, Badge, Avatar, Stat)
├── Feedback (Alert, Toast, Modal, Drawer, Skeleton)
├── Forms (FormField, DatePicker, FileUpload, OTPInput)
└── Banking (AccountCard, TransactionRow, AmountDisplay, CurrencySelect)
```

## Monorepo Structure

```
fe/
├── packages/
│   ├── ui/                    # Shared component library
│   │   ├── src/components/
│   │   ├── src/hooks/
│   │   ├── src/utils/
│   │   └── package.json
│   ├── api-client/            # Auto-generated API client
│   │   ├── src/services/
│   │   ├── src/types/
│   │   └── package.json
│   └── shared/                # Shared utilities
│       ├── src/constants/
│       ├── src/formatters/
│       ├── src/validators/
│       └── package.json
├── apps/
│   ├── web/                   # Web portal
│   ├── app/                   # Mobile app
│   └── admin/                 # Admin dashboard
├── tools/
│   ├── eslint-config/
│   └── tsconfig/
├── package.json               # Root workspace
├── turbo.json                 # Turborepo config
└── pnpm-workspace.yaml
```

## State Management Strategy

| Category | Solution | Use Case |
|----------|----------|----------|
| Server State | TanStack Query (React Query) | API data, caching, sync |
| Client State | Zustand | UI state, preferences |
| Form State | React Hook Form + Zod | Form validation |
| URL State | Next.js router / React Navigation | Navigation state |

## API Integration

### Auto-generated Client
- Generated from OpenAPI spec using `openapi-typescript-codegen`
- Type-safe request/response handling
- Automatic token injection via interceptors
- Request retry with exponential backoff
- Offline queue for mobile

### Real-time Communication
- **WebSocket** for notifications and live updates
- **Server-Sent Events (SSE)** for transaction status
- **Optimistic updates** for better perceived performance

## Security (Frontend)

- **Token storage**: Secure storage (mobile) / httpOnly cookies (web)
- **XSS prevention**: Content Security Policy, input sanitization
- **Certificate pinning**: Mobile app
- **Biometric gate**: Sensitive operations require re-auth
- **Session timeout**: Auto-logout after inactivity
- **Anti-tampering**: Integrity checks on mobile builds
