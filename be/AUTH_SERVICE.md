# Auth Service

## Overview

The Auth Service handles authentication, authorization, session management, and security operations. It implements OAuth 2.0 / OpenID Connect with Keycloak as the identity provider.

## Bounded Context

- **Aggregate Root**: UserCredential, Session
- **Entities**: MFADevice, LoginAttempt, ApiKey
- **Value Objects**: AccessToken, RefreshToken, SessionId
- **Domain Events**: UserLoggedIn, MFAVerified, SessionExpired, PasswordChanged

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /v1/auth/register | Register credentials |
| POST | /v1/auth/login | Login (username/password) |
| POST | /v1/auth/login/biometric | Biometric login |
| POST | /v1/auth/mfa/verify | Verify MFA code |
| POST | /v1/auth/mfa/setup | Setup MFA device |
| POST | /v1/auth/token/refresh | Refresh access token |
| POST | /v1/auth/token/revoke | Revoke token |
| POST | /v1/auth/password/change | Change password |
| POST | /v1/auth/password/reset | Reset password |
| GET | /v1/auth/sessions | List active sessions |
| DELETE | /v1/auth/sessions/{id} | Terminate session |

## Authentication Flows

### Standard Login
```
1. Client sends credentials (email/phone + password)
2. Validate credentials against hashed password (Argon2id)
3. Check if MFA is enabled
4. If MFA: return MFA challenge
5. Client submits MFA code
6. Issue access token (15min) + refresh token (7 days)
7. Create session record
8. Publish UserLoggedIn event
```

### Biometric Login (Mobile)
```
1. Client sends biometric assertion (FIDO2/WebAuthn)
2. Verify assertion against registered device
3. Issue tokens (skip MFA - biometric IS the second factor)
4. Create session record
```

### Token Refresh
```
1. Client sends refresh token
2. Validate refresh token (not expired, not revoked)
3. Check session is still valid
4. Issue new access token
5. Optionally rotate refresh token
```

## Security Measures

### Password Policy
- Minimum 8 characters
- Must contain: uppercase, lowercase, number, special character
- Cannot be in breached password database (HaveIBeenPwned)
- Cannot reuse last 10 passwords
- Expires every 90 days (optional, configurable)

### Brute Force Protection
- Account lockout after 5 failed attempts (30 min)
- Progressive delays: 1s, 2s, 4s, 8s, 16s
- CAPTCHA after 3 failed attempts
- IP-based rate limiting
- Geo-velocity checks

### Session Management
- Maximum 5 concurrent sessions per customer
- Session bound to device fingerprint
- Automatic expiry on inactivity (30 min)
- Force logout on password change

## Business Rules

1. MFA mandatory for all customers
2. Biometric login available only on registered devices
3. Password change requires current password verification
4. Admin accounts require hardware key (FIDO2)
5. API keys scoped to specific permissions
6. Token revocation propagated within 5 seconds
7. All auth events logged for compliance

## Domain Events Published

| Event | Trigger | Consumers |
|-------|---------|-----------|
| UserLoggedIn | Successful login | Audit, Notification (new device) |
| LoginFailed | Failed attempt | Audit, Fraud Detection |
| MFAEnabled | MFA setup complete | Notification |
| PasswordChanged | Password update | Notification, Audit |
| SessionTerminated | Logout/force | Audit |
| AccountLocked | Too many failures | Notification, Audit |

## Dependencies

- **Downstream**: Keycloak (IdP), Redis (sessions/rate-limiting)
- **Upstream**: All services (token validation via middleware)
