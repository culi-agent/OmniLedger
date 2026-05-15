# Notification Service

## Overview

The Notification Service handles multi-channel notification delivery (push, email, SMS, in-app) with preference management, templating, and delivery tracking.

## Bounded Context

- **Aggregate Root**: Notification
- **Entities**: NotificationPreference, Template
- **Value Objects**: NotificationId, Channel, Priority
- **Domain Events**: NotificationSent, NotificationDelivered, NotificationFailed

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /v1/notifications | List user notifications |
| GET | /v1/notifications/{id} | Get notification detail |
| PUT | /v1/notifications/{id}/read | Mark as read |
| PUT | /v1/notifications/read-all | Mark all as read |
| GET | /v1/notifications/preferences | Get preferences |
| PUT | /v1/notifications/preferences | Update preferences |
| POST | /v1/notifications/send (internal) | Send notification |

## Channels

| Channel | Provider | Use Case |
|---------|----------|----------|
| Push | Firebase Cloud Messaging | Real-time alerts |
| Email | SendGrid | Statements, marketing |
| SMS | Twilio | OTP, critical alerts |
| In-App | WebSocket | Real-time in-app feed |

## Notification Templates

```json
{
  "template_id": "PAYMENT_COMPLETED",
  "channels": {
    "push": {
      "title": "Transfer Successful",
      "body": "You sent {{amount}} {{currency}} to {{recipient}}. Ref: {{reference}}"
    },
    "email": {
      "subject": "Transaction Confirmation - {{reference}}",
      "template_file": "payment_completed.html"
    },
    "sms": {
      "body": "OmniLedger: {{amount}} {{currency}} sent to {{recipient}}. Balance: {{balance}}"
    }
  }
}
```

## Notification Categories

| Category | Default Channels | Priority |
|----------|-----------------|----------|
| Security | Push + SMS + Email | Critical |
| Transactions | Push + SMS | High |
| Account Updates | Push + Email | Medium |
| Promotions | Push + Email | Low |
| System | In-App | Low |

## Business Rules

1. Security notifications cannot be disabled
2. Quiet hours (22:00-07:00) respected for non-critical
3. SMS rate limited to 10/hour per customer
4. Push delivery retry: 3 attempts with exponential backoff
5. Email bounce handling with auto-disable after 3 hard bounces
6. Notification retention: 90 days in-app, indefinite for email
7. Batch notifications aggregated (e.g., daily statement)

## Event Consumption

| Source Event | Action |
|-------------|--------|
| PaymentCompleted | Send transaction confirmation |
| PaymentFailed | Send failure notification |
| CardBlocked | Send security alert |
| LoanApproved | Send approval notification |
| LoginFromNewDevice | Send security alert |
| AccountFrozen | Send account status alert |

## Dependencies

- **Downstream**: FCM (push), SendGrid (email), Twilio (SMS)
- **Upstream**: All services publish notification commands
