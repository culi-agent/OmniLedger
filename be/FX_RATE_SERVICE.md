# FX Rate Service

## Overview

The FX Rate Service provides real-time foreign exchange rates, rate locking for transactions, and historical rate data for reporting.

## Bounded Context

- **Aggregate Root**: ExchangeRate
- **Entities**: RateLock, RateHistory
- **Value Objects**: CurrencyPair, Spread, Rate
- **Domain Events**: RateUpdated, RateLocked, RateExpired

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | /v1/fx/rates | Get all current rates |
| GET | /v1/fx/rates/{pair} | Get specific pair rate |
| POST | /v1/fx/convert | Convert amount |
| POST | /v1/fx/lock | Lock rate for transaction |
| GET | /v1/fx/history/{pair} | Historical rates |

## Supported Currencies

VND, USD, EUR, GBP, JPY, AUD, SGD, HKD, CHF, CAD, KRW, THB, MYR, CNY, TWD

## Business Rules

1. Rates updated every 30 seconds from market data providers
2. Rate lock valid for 30 seconds (configurable)
3. Spread applied: 0.5% for retail, 0.1% for premium
4. Historical data retained for 10 years
5. Weekend/holiday rates: last available rate + spread adjustment

## Data Source

- Primary: Reuters/Bloomberg feed
- Fallback: Central Bank published rates
- Cache: Redis with 30s TTL

## Dependencies

- **Downstream**: Market data providers, Redis
- **Upstream**: Payment Service (international transfers), Report Service
