# OmniLedger - Mobile Application

## Overview

The Mobile Application provides native banking experience on iOS and Android using React Native with Expo, featuring biometric authentication, push notifications, and offline capabilities.

## Technology Stack

| Category | Technology |
|----------|-----------|
| Framework | React Native 0.73+ (Expo SDK 50+) |
| Language | TypeScript 5.x |
| Navigation | React Navigation 6 |
| State Management | TanStack Query + Zustand + MMKV |
| UI Components | React Native Paper + Custom |
| Animations | Reanimated 3 + Gesture Handler |
| Biometrics | expo-local-authentication |
| Push Notifications | expo-notifications + FCM/APNs |
| Secure Storage | expo-secure-store |
| Testing | Jest + Detox (E2E) |

## Project Structure

```
app/
├── src/
│   ├── app/                     # Expo Router (file-based routing)
│   │   ├── (auth)/              # Authentication screens
│   │   │   ├── login.tsx
│   │   │   ├── register.tsx
│   │   │   ├── biometric.tsx
│   │   │   └── otp-verify.tsx
│   │   ├── (tabs)/             # Main tab navigator
│   │   │   ├── _layout.tsx     # Tab bar configuration
│   │   │   ├── index.tsx       # Home/Dashboard
│   │   │   ├── accounts.tsx    # Accounts tab
│   │   │   ├── transfer.tsx    # Quick transfer
│   │   │   ├── cards.tsx       # Cards tab
│   │   │   └── more.tsx        # More options
│   │   ├── accounts/
│   │   │   ├── [id].tsx        # Account detail
│   │   │   └── statements.tsx
│   │   ├── transfer/
│   │   │   ├── internal.tsx
│   │   │   ├── external.tsx
│   │   │   ├── confirm.tsx
│   │   │   └── result.tsx
│   │   ├── cards/
│   │   │   ├── [id].tsx
│   │   │   └── new-card.tsx
│   │   ├── notifications/
│   │   ├── settings/
│   │   │   ├── profile.tsx
│   │   │   ├── security.tsx
│   │   │   └── preferences.tsx
│   │   └── _layout.tsx         # Root layout
│   ├── components/
│   │   ├── accounts/
│   │   ├── transfer/
│   │   ├── cards/
│   │   ├── common/
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── BottomSheet.tsx
│   │   │   ├── BiometricPrompt.tsx
│   │   │   └── PinInput.tsx
│   │   └── layout/
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   ├── useBiometric.ts
│   │   ├── useAccounts.ts
│   │   ├── useTransfer.ts
│   │   └── usePushNotification.ts
│   ├── services/
│   │   ├── api/               # API client
│   │   ├── storage/           # Secure storage
│   │   ├── biometric/         # Biometric auth
│   │   └── notification/      # Push notification handlers
│   ├── stores/
│   │   ├── authStore.ts
│   │   ├── accountStore.ts
│   │   └── settingsStore.ts
│   ├── utils/
│   │   ├── formatters.ts
│   │   ├── validators.ts
│   │   └── constants.ts
│   ├── theme/
│   │   ├── colors.ts
│   │   ├── typography.ts
│   │   └── spacing.ts
│   └── types/
│       └── index.ts
├── assets/
│   ├── images/
│   ├── icons/
│   └── animations/            # Lottie animations
├── e2e/                       # Detox E2E tests
├── app.json                   # Expo config
├── eas.json                   # EAS Build config
├── metro.config.js
├── tsconfig.json
└── package.json
```

## Key Screens & Features

### 1. Authentication
- **Login**: Email/Phone + Password
- **Biometric unlock**: Face ID / Fingerprint (subsequent launches)
- **PIN fallback**: 6-digit PIN when biometric unavailable
- **OTP verification**: SMS/Email OTP for sensitive operations

### 2. Dashboard (Home Tab)
- Greeting with customer name
- Total balance across accounts (tap to show/hide)
- Quick actions: Transfer, Pay Bills, QR Pay, Top-up
- Recent transactions (last 10)
- Card carousel (swipeable)
- Promotional banners

### 3. Accounts Tab
- Account cards with balance (swipeable carousel)
- Transaction list with search & filter
- Pull-to-refresh
- Transaction detail bottom sheet
- Share receipt

### 4. Quick Transfer
- Amount input with numpad
- Beneficiary selection (recent, saved, new)
- Confirmation screen with biometric/OTP
- Success animation (Lottie)
- Share transfer receipt

### 5. Cards Tab
- Physical/Virtual card display (flip animation)
- Card actions: Block, Freeze, Settings
- Spending summary (donut chart)
- Card transaction history

### 6. Notifications
- Push notification handling
- In-app notification center
- Rich notifications (images, actions)
- Deep linking from notifications

## Mobile-Specific Features

### Biometric Security
```
App Launch Flow:
├── App opens
├── Check biometric availability
├── If registered: Show biometric prompt
│   ├── Success → Load dashboard
│   └── Failure → Show PIN input
├── If not registered: Show login screen
└── After login: Offer biometric setup
```

### Offline Capability
- **Cached data**: Account balances, recent transactions (MMKV)
- **Offline queue**: Transfers queued when offline, executed on reconnect
- **Sync strategy**: Background sync every 30 seconds when online
- **Stale indicators**: UI shows data freshness

### Push Notifications
- Transaction alerts (real-time)
- Security alerts (login from new device)
- Payment reminders (loan/bill due)
- Promotional messages (opt-in)
- Rich notifications with actions (Approve/Deny)

### QR Code Features
- **QR Pay**: Scan merchant QR to pay (VietQR format)
- **QR Transfer**: Generate QR for receiving money
- **QR Login**: Scan QR on web to authenticate mobile

## Platform-Specific Considerations

### iOS
- Face ID / Touch ID integration
- Apple Pay integration (future)
- Haptic feedback for transactions
- Widget for balance display (WidgetKit)
- App Clips for quick payments

### Android
- Fingerprint / Face Unlock
- Google Pay integration (future)
- Material You dynamic theming
- Home screen widget
- Instant App for onboarding

## Performance Targets

| Metric | Target |
|--------|--------|
| App Launch (cold) | < 2s |
| App Launch (warm) | < 500ms |
| Screen transition | < 300ms |
| API response display | < 1s |
| App size (iOS) | < 50MB |
| App size (Android) | < 40MB |
| Memory usage | < 150MB |
| Battery impact | Minimal (< 2%/hr active) |

## Build & Release

### EAS Build Configuration
```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "channel": "preview"
    },
    "production": {
      "channel": "production",
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {
      "ios": { "appleId": "...", "ascAppId": "..." },
      "android": { "serviceAccountKeyPath": "..." }
    }
  }
}
```

### Release Strategy
- **OTA Updates**: Minor fixes via Expo Updates (no store review)
- **Native Updates**: Major changes require store submission
- **Beta Testing**: TestFlight (iOS) + Internal Testing (Android)
- **Staged Rollout**: 10% → 25% → 50% → 100%
- **Rollback**: Instant via EAS Update channel switching
