# Backend architecture

Independent proposed design; it does not describe Onramp's internal services. Service boundaries can initially be modules in a well-structured modular monolith, then split when scaling/ownership warrants it.

## Services

| Service | Owns | Interfaces / dependencies |
|---|---|---|
| User service | User profile, contact verification, account status, consent, wallet destination references | Auth, KYC, transaction |
| Authentication service | Credentials/identity provider, sessions, MFA, recovery, partner API credential metadata | User DB, KMS, audit |
| Quote service | FX/crypto quote snapshots, provider selection, fees/taxes, TTL | Pricing/liquidity providers, currency/asset catalog |
| Payment service | Payment intent, payment-method state, provider references, refund status | Payment provider adapters, transaction orchestrator |
| Transaction service | State machine, idempotency, events, customer/order association, reconciliation | Quote, payment, KYC, blockchain, queue |
| Blockchain integration | Chain/network config, address validation, broadcast and confirmation references | RPC/indexer vendors, isolated signing boundary |
| KYC integration | Verification session, provider result, AML/sanctions decision, review status | KYC/AML vendors, secure evidence store |
| Notification service | Templates, preferences, delivery attempts | Email/SMS/push providers |
| Business integration service | Tenant configuration, app IDs, fee share, callbacks, partner limits and keys | Auth, transaction, audit |
| Audit/monitoring service | Append-only audit records, metrics, traces, security alerts | All service events |

## Transaction orchestration

Use an explicit finite-state machine rather than a chain of request handlers:

`CREATED → KYC_PENDING/ELIGIBLE → QUOTED → ORDER_PENDING → PAYMENT_PENDING → PAYMENT_CONFIRMED → SETTLEMENT_PENDING → COMPLETED`

Possible terminal or review states: `EXPIRED`, `CANCELLED`, `FAILED`, `REFUND_PENDING`, `REFUNDED`, `MANUAL_REVIEW`. Do not automatically transition `FAILED` to `REFUNDED`; refund must be a separate provider-confirmed action. State graph and transition policy are recommended, not observed target status names.

For purchase, atomic local commit records quote snapshot, order, idempotency mapping and outbox event. Provider calls execute outside the SQL transaction. A worker records provider response with version-checked transition and publishes the next event.

## Communication

- Public command endpoints synchronously validate and persist intent; respond with order ID and next-action state.
- Events are delivered at least once; consumers deduplicate by `event_id` and enforce transition version.
- Every callback is acknowledged only after durable insertion, then processed asynchronously.
- Reconciliation worker compares local state with provider/API and chain; discrepancies go to a review queue with evidence, not automatic optimistic completion.
- Separate business API authentication from end-user session authentication.

## Operational controls

- Per-provider timeouts, circuit breakers, concurrency caps and health status.
- Retry only transient network/5xx errors and only idempotent actions; dead-letter after bounded retries.
- Versioned adapters normalize provider-specific statuses but retain raw response references in encrypted restricted storage when lawful.
- Trace correlation IDs across API request, transaction, provider request, callback, ledger entry and notification.
- Staff/manual operations require reason codes, dual approval for financial adjustments, audit event and reconciliation.
