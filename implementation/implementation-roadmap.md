# Implementation roadmap

This roadmap is for a future independent implementation. **No application development has been started.** Each phase is gated on product, legal and provider decisions.

| Phase | Deliverables | Exit criteria |
|---|---|---|
| 0. Product/legal decisions | Target jurisdictions, Buy/Sell scope, custody model, partner/provider shortlist, supported rails, KYC data map, fee disclosure, risk appetite | Written approvals and vendor capability contracts; no ambiguous settlement responsibility |
| 1. Foundation | Repo/tooling, CI, environment separation, DB migrations, secrets, audit logging, OpenAPI contracts | Build/test pipeline; threat model; no secrets in clients |
| 2. Identity and catalog | Account/session, MFA/recovery, fiat/asset/network catalogs, KYC adapter in sandbox | Authorization tests, eligibility configuration, KYC state model reviewed |
| 3. Quote and fee | Pricing adapters, fee/tax components, fixed precision quote snapshot and TTL | Deterministic fixtures; quote display and expiry tests; reconciliation of displayed costs |
| 4. Buy sandbox flow | Order state machine, idempotency, payment adapter, hosted payment, event/outbox, status endpoint | Sandbox payment events and retries; no duplicate orders; payment-to-settlement reconciliation |
| 5. Settlement and support | Chain adapter, wallet validation, signer boundary if needed, confirmations, cancellation/refund runbook, support operations | Testnet/sandbox E2E; manual review and failure recovery drill |
| 6. Sell sandbox flow | Crypto deposit verification, quote, payout account checks, payout adapter | Idempotency, AML gates, refund/payout failure tests; no production money |
| 7. Partner integration | Tenant config, app IDs, signed requests, widget/client, webhook signing and redelivery | Partner isolation tests; callback reconciliation; security review |
| 8. Production readiness | Compliance attestation, penetration test by authorized firm, DR/load test, operational staffing, incident and customer-support plans | Formal go/no-go, licenses/contracts and on-call readiness |

## Out of initial scope until separately approved

Gift-card catalogue/fulfilment, crypto card issuance, salary payouts, cross-chain swap, white-label product cloning, or any production transaction. These are not verified workflows in the research.
