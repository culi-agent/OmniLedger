# Customer Service

## Overview

The Customer Service manages customer lifecycle including registration, profile management, KYC verification, and customer data.

## Bounded Context

- **Aggregate Root**: Customer
- **Entities**: Address, IdentityDocument, ContactInfo
- **Value Objects**: CustomerId, Email, PhoneNumber, NationalId
- **Domain Events**: CustomerCreated, CustomerVerified, CustomerUpdated, KYCCompleted

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | /v1/customers | Create new customer |
| GET | /v1/customers/{id} | Get customer details |
| PUT | /v1/customers/{id} | Update customer profile |
| DELETE | /v1/customers/{id} | Soft delete customer |
| GET | /v1/customers | List customers (admin) |
| POST | /v1/customers/{id}/verify | Trigger KYC verification |
| GET | /v1/customers/{id}/documents | Get customer documents |
| POST | /v1/customers/{id}/documents | Upload identity document |

## gRPC Interface

```protobuf
syntax = "proto3";
package omniledger.customer.v1;

service CustomerService {
  rpc GetCustomer(GetCustomerRequest) returns (Customer);
  rpc CreateCustomer(CreateCustomerRequest) returns (Customer);
  rpc UpdateCustomer(UpdateCustomerRequest) returns (Customer);
  rpc VerifyCustomer(VerifyCustomerRequest) returns (VerificationResult);
  rpc SearchCustomers(SearchCustomersRequest) returns (CustomerList);
}

message Customer {
  string id = 1;
  string type = 2;
  string status = 3;
  string first_name = 4;
  string last_name = 5;
  string email = 6;
  string phone = 7;
  string kyc_status = 8;
  int32 kyc_level = 9;
  google.protobuf.Timestamp created_at = 10;
}
```

## Domain Events Published

| Event | Trigger | Consumers |
|-------|---------|-----------|
| CustomerCreated | New registration | Account, Notification, Audit |
| CustomerVerified | KYC approved | Account, Card, Loan |
| CustomerUpdated | Profile change | Notification, Audit |
| CustomerSuspended | Compliance action | Account, Card, Payment |
| KYCStatusChanged | Verification step | Notification, Compliance |

## Business Rules

1. Email and phone must be unique across all customers
2. Customer must complete KYC Level 1 before account creation
3. KYC Level 2 required for transactions > 50,000,000 VND
4. Customer data must be retained for 7 years after account closure
5. PII data encrypted at rest with customer-specific keys
6. Rate limit: 10 profile updates per hour

## Dependencies

- **Downstream**: KYC Service (verification), Notification Service (welcome email)
- **Upstream**: Account Service, Card Service, Loan Service (customer data queries)
