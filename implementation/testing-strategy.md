# Testing strategy

## Layers

- **Unit:** fee arithmetic/rounding, quote expiry, status transition guard, idempotency fingerprint, network address normalization, risk decision mapping.
- **Property-based:** amounts and decimals across currencies/assets; repeated command idempotency; event reorder/duplication; legal transition invariant.
- **API/contract:** OpenAPI schema and consumer/provider contract tests for payment, KYC, chain and notification adapters.
- **Database integration:** concurrent order creates, unique constraints, transaction/outbox atomicity, tenant-scoped access, migration rollback/forward.
- **Workflow integration:** sandboxed quote → payment → callback → settlement; callback replay/out-of-order; provider timeout and reconciliation.
- **End-to-end:** accessible signup, KYC handoff, quote confirmation, payment handoff, status tracking, cancel/failure/refund notice using sandbox only.
- **Security/privacy:** authorization and tenant isolation, CSRF, rate limits, session lifecycle, signature replay handling, PII redaction/retention, secret scanning.
- **Resilience:** queue redelivery, DLQ, provider outage/circuit breaker, webhook delivery failure, chain RPC timeout, duplicate broadcast prevention.
- **Operational:** dashboards, alerts, restore/DR, manual-review and refund runbooks, reconciliation discrepancy drill.

## Critical invariants

1. A quote is immutable and cannot be consumed after expiry.
2. Repeating an idempotent create with the same body returns the same order; a different body with the same key is rejected.
3. No client-supplied state can cause a payment/crypto transaction to become completed.
4. Every state transition has one durable event and actor/source.
5. Duplicate or stale callbacks do not cause duplicate payment, refund or settlement.
6. User/tenant A can never read or mutate user/tenant B's order.
7. KYC timeout is not approval; payment ambiguity is not completion.
8. Never persist full card data, wallet secrets or API signing secrets in logs/ordinary DB fields.

## Environments and fixtures

Use synthetic identities, sandbox payment providers, testnets and deterministic provider fixtures. Keep separate database and credentials per environment. No live transaction testing. Test quote samples are non-production fixtures with clearly bounded values.

## Release gates

Require full critical workflow suite, migration verification, dependency/security scanning, manual failure/reconciliation drill, review of supported-market matrix and compliance approval before production.
