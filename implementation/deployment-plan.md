# Deployment plan

## Environments

- **Local:** synthetic data, mock provider adapters, no production secrets.
- **Development:** isolated sandbox accounts, ephemeral test data.
- **Staging:** production-like infrastructure with testnet/payment sandbox, privacy-safe test identities.
- **Production:** region/residency-aware deployment, isolated credentials/accounts, controlled release and audit.

No public target hosting stack was verified; this plan is an independent recommendation.

## Delivery pipeline

1. Pull request: formatting, static types/lint, unit tests, dependency and secret scans.
2. Build immutable signed artifacts; generate SBOM and provenance.
3. Deploy staging; migrations are backward-compatible and run as a separately authorized job.
4. Run contract/integration/E2E suites, security checks and reconciliation smoke tests.
5. Production progressive rollout (canary/blue-green), health checks, alerts and explicit rollback plan.

## Runtime topology

CDN/WAF → public API ingress → stateless API instances; private worker network → managed queue/providers; private DB subnet → PostgreSQL; Redis only for ephemeral/cache; private encrypted object storage; KMS/secrets manager. Restrict egress to approved provider endpoints where practicable.

## Operations

- Alerts: API availability/latency, provider error ratio, quote failures, callback signature rejects, queue age, stuck transactions, payment/settlement mismatch, refund age, DB saturation and KYC backlog.
- SLOs should be set with provider dependencies and market scope; do not promise settlement times absent provider evidence.
- Backups encrypted, PITR tested, recovery objectives agreed; perform restore drills.
- Runbooks cover provider outage, compromised key, late/duplicate callback, payment ambiguity, chain congestion, data incident and mistaken release.
- Admin actions require least privilege, step-up auth, reason code, dual control for financial adjustments and immutable audit.
- Retain logs and PII according to approved jurisdictional schedule; redact identifiers from general analytics.
