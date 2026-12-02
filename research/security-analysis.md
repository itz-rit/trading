# Security analysis

This is defensive architecture guidance and a public-document review, **not** a penetration test or a claim that Onramp has the controls below. The public Bug Bounty page explicitly requests non-disruptive testing and excludes third-party services and sandbox/test properties. No vulnerability probing was performed.

## Publicly stated controls / requirements

- Compliance Statement claims industry-standard encryption, access management, secure storage, network/application safeguards, sanctions screening, KYC, transaction monitoring and recordkeeping.
- AML policy describes CDD, sanctions lists and possible account restrictions.
- WhiteLabel/widget documentation says keep merchant API secrets server-side, use HMAC-SHA512 request signing, and verify transaction status server-side.
- Docs describe signed webhook notifications; full signature canonicalization and replay rules were not fully extracted.
- Privacy and terms describe personal, identity and financial data processing. Public legal copy is not evidence of deployment implementation or independent assurance.

## Independent implementation controls (recommendations)

| Area | Recommended control |
|---|---|
| Authentication | Short-lived access tokens with rotating refresh tokens, secure HttpOnly/SameSite cookies for browser sessions, MFA for sensitive actions and step-up confirmation. Separate partner machine credentials. |
| Authorization | Deny-by-default RBAC/ABAC, tenant scoping in every query, ownership checks on every quote/order/profile, staff least privilege and audited support access. |
| Session management | Rotate on login/privilege change, revoke on logout/password change, secure cookie flags, bounded idle/absolute expiry, CSRF protection for cookie-authenticated mutations. |
| API security | TLS, schema validation, strict content types, allowlisted CORS, output filtering, pagination caps, versioned contracts, per-user/tenant/IP rate limits, timeouts and safe error responses. |
| Secrets | KMS/HSM-backed secret storage; never ship API keys or signing secrets to browser/mobile; rotation, scoped credentials, environment separation and leak detection. |
| Encryption/privacy | TLS in transit, envelope encryption at rest for sensitive fields, key rotation, minimize/retention-bound PII, segregate identity evidence, redact logs, provide access/deletion process subject to law. |
| Payment integrity | Immutable quote version/expiry; recompute/validate amounts server-side; never trust browser amount, status or callback; bind customer, currency, asset, network, destination and merchant order IDs. |
| Idempotency | Require client idempotency key on creates; unique DB constraint on `(tenant_id, idempotency_key)`; store request hash/response; replay returns same result; reject key reuse with different payload. |
| Webhooks | Verify exact raw-body signature with constant-time compare; timestamp tolerance; unique event ID/replay ledger; acknowledge quickly; process asynchronously; retry with backoff; periodic reconciliation. |
| Fraud/AML | Risk-based identity, sanctions/PEP controls, velocity/device/address/payment monitoring and human review/escalation. Tune per jurisdiction and avoid asserting provider capability until contracted. |
| Audit | Append-only actor/action/object/time/request correlation/security decision log; tamper-evident storage; restricted access; retention policy and alerting. Avoid secrets and raw identity images in ordinary logs. |
| Availability | Circuit breakers, provider timeouts, durable outbox, DLQ/manual operations, reconciliation jobs and idempotent retry; fail closed for missing payment proof. |
| Client safety | Validate wallet address against selected chain; show network and amount; require confirmation; never request wallet private keys or seed phrases. |

## Threat-driven review priorities

1. Money movement and state integrity: quote expiry/change, duplicate order creation, webhook replay, out-of-order provider events, cross-tenant record access.
2. Identity evidence and sensitive PII exposure: access controls, retention, support tooling and redaction.
3. Partner integration: merchant signing-key protection, tenant isolation, webhook authenticity and callback destination allowlisting.
4. Payment-provider and chain disruption: reconciliation, uncertainty states, duplicate settlement prevention and refunds.
5. Abuse: account takeover, OTP abuse, brute-force/credential stuffing, payment fraud, sanctions evasion; use layered rate and risk controls.

These are design-review questions, not findings about the target.
