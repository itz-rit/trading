# Relational database design

Proposed PostgreSQL schema for an independent platform. All money amounts are decimal/numeric or integer minor units with an explicit currency; never use floating point for ledger/fees. Encrypt or tokenize sensitive data. This is not a description of Onramp's database.

## Entity relationship diagram

```mermaid
erDiagram
  USERS ||--o{ ACCOUNTS : owns
  USERS ||--o{ KYC_CASES : verifies
  USERS ||--o{ WALLET_REFERENCES : registers
  USERS ||--o{ QUOTES : requests
  USERS ||--o{ TRANSACTIONS : initiates
  TENANTS ||--o{ ACCOUNTS : scopes
  TENANTS ||--o{ TRANSACTIONS : owns
  FIAT_CURRENCIES ||--o{ QUOTES : fiat
  CRYPTO_ASSETS ||--o{ QUOTES : asset
  BLOCKCHAIN_NETWORKS ||--o{ CRYPTO_ASSETS : supports
  QUOTES ||--o{ TRANSACTIONS : consumed_by
  TRANSACTIONS ||--o{ PAYMENTS : uses
  PAYMENT_PROVIDERS ||--o{ PAYMENTS : processes
  TRANSACTIONS ||--o{ TRANSACTION_EVENTS : has
  TRANSACTIONS ||--o{ FEES : assesses
  TRANSACTIONS ||--o{ WALLET_REFERENCES : destination
  USERS ||--o{ AUDIT_LOGS : actor
  TRANSACTIONS ||--o{ AUDIT_LOGS : subject
```

## Tables and key columns

| Table | Columns (minimum) | Constraints/notes |
|---|---|---|
| `users` | `id UUID PK`, normalized `email`, `phone_e164`, `status`, `created_at`, `updated_at`, `deleted_at` | Unique normalized contact where present; store no raw credentials here. |
| `accounts` | `id`, `user_id FK`, nullable `tenant_id FK`, `type`, `status`, `country_code`, `created_at` | Separate personal/partner accounts; tenant scope mandatory on partner data. |
| `fiat_currencies` | `code PK`, `name`, `minor_units`, `enabled`, `country_code` | Configuration is versioned or effective-dated for auditability. |
| `blockchain_networks` | `id`, `chain_code UNIQUE`, `name`, `address_format`, `confirmations_required`, `enabled` | Network is not interchangeable with token. |
| `crypto_assets` | `id`, `symbol`, `name`, `network_id FK`, `contract_address`, `decimals`, `enabled` | Unique `(network_id, contract_address)` where applicable; native asset has explicit representation. |
| `kyc_cases` | `id`, `user_id FK`, `provider`, `provider_case_ref`, `tier`, `status`, `decision_at`, `expires_at`, `evidence_ref`, `created_at` | Evidence stored separately encrypted; retain provider result and decision audit. |
| `wallet_references` | `id`, `user_id FK`, `network_id FK`, `address`, `label`, `verified_at`, `status` | Normalize address only per network rules; no private key/seed. |
| `quotes` | `id`, `user_id FK`, `tenant_id`, `side`, `fiat_code`, `crypto_asset_id`, `fiat_amount`, `crypto_amount`, `rate`, `fee_snapshot JSONB`, `provider_ref`, `expires_at`, `created_at` | Immutable once issued. Store fixed-precision decimals and source/version fields. |
| `transactions` | `id`, `public_ref UNIQUE`, `user_id FK`, `tenant_id`, `quote_id FK`, `side`, `status`, `fiat_code`, `crypto_asset_id`, `fiat_amount`, `crypto_amount`, `wallet_reference_id`, `idempotency_key`, `version`, `created_at`, `updated_at` | Unique `(tenant_id, idempotency_key)`; amount/currency snapshot does not follow mutable quote/catalog. |
| `payments` | `id`, `transaction_id FK`, `provider_id FK`, `provider_payment_ref`, `method_code`, `amount`, `currency`, `status`, `expires_at`, `confirmed_at`, `refund_status` | Unique provider reference; never store PAN/CVV or bank login credentials. |
| `payment_providers` | `id`, `name`, `country_code`, `method_code`, `status`, `config_ref` | `config_ref` points to secrets manager, not raw credentials. |
| `fees` | `id`, `transaction_id FK`, `kind`, `amount`, `currency`, `basis`, `calculation_version`, `created_at` | Append fee snapshots; separate platform, provider, network and tax fees. |
| `transaction_events` | `id`, `transaction_id FK`, `event_type`, `from_status`, `to_status`, `source`, `provider_event_id`, `payload_ref`, `created_at` | Unique event/provider ID for dedupe; append-only. |
| `webhook_deliveries` | `id`, `tenant_id`, `event_id`, `destination_ref`, `attempt`, `status`, `next_attempt_at`, `response_code`, `created_at` | Unique `(tenant_id,event_id,destination_ref)`; callback URL validated. |
| `audit_logs` | `id`, `actor_type`, `actor_id`, `tenant_id`, `action`, `object_type`, `object_id`, `request_id`, `reason`, `metadata_redacted`, `created_at` | Append-only, restricted access, redact PII/secrets. |
| `idempotency_records` | `tenant_id`, `key`, `request_hash`, `response_ref`, `status`, timestamps | Composite PK `(tenant_id,key)`; reject differing hash on key reuse. |

## Indexes

- `transactions(user_id, created_at DESC)`, `transactions(tenant_id, created_at DESC)`, unique `transactions(public_ref)`.
- Unique partial index on `(tenant_id, idempotency_key)` when key is present.
- `transactions(status, updated_at)` for work/reconciliation queues.
- `payments(provider_id, provider_payment_ref)` unique where non-null; `payments(transaction_id, created_at DESC)`.
- `transaction_events(transaction_id, created_at)`; unique `(source, provider_event_id)` where present.
- `quotes(user_id, created_at DESC)` and partial expiry index on `quotes(expires_at)` for unconsumed quotes.
- `kyc_cases(user_id, created_at DESC)` and `kyc_cases(status, updated_at)`.
- `wallet_references(user_id, network_id, status)`.
- `audit_logs(object_type, object_id, created_at)` and `audit_logs(tenant_id, created_at)`.
- Currency, asset and network lookup indexes on stable keys; add GIN only for queryable, non-sensitive JSON.

## Consistency and retention requirements

1. Use one ACID SQL transaction for order row + idempotency reservation + initial event + outbox event.
2. Never hold SQL locks during provider HTTP calls. Use optimistic `version`/expected status updates.
3. Maintain an append-only event trail; current status is a projection guarded by legal transition rules.
4. Provider callbacks and queue jobs are at-least-once; enforce unique event IDs and idempotent consumers.
5. Quotes are immutable and transaction copies all priced components; changing catalog/fee config cannot change an active order.
6. Financial posting should use a separate balanced ledger (not included as a shortcut here) if the platform holds or accounts for customer/provider liabilities.
7. PII/KYC retention and deletion must follow jurisdiction-specific policy, legal holds and evidence requirements.
