# Integration architecture

## Observed external relationships

| Integration class | Evidence | Confidence |
|---|---|---|
| Local payment methods | Marketing identifies UPI, SEPA, PIX and country-specific methods. | VERIFIED as claims |
| Liquidity providers | Home FAQ says liquidity is sourced from multiple providers. No provider names or live traffic were observed. | VERIFIED as claim; identities UNKNOWN |
| KYC/AML vendors | AML policy says third-party vendors compare submitted identity details with government data; privacy policy permits service-provider processing. | VERIFIED generic claim; vendors UNKNOWN |
| Blockchain/network coverage | Marketing names Ethereum, Polygon, BSC, Solana, NEAR, Optimism, Arbitrum, Tron and others. No RPC/chain API observed. | VERIFIED as claims |
| Analytics/edge | Browser loaded Microsoft Clarity scripts and Cloudflare Insights. | VERIFIED |
| Developer surfaces | API docs, app stores, Calendly/Tally/Google Forms, Freshdesk and UptimeRobot. | VERIFIED links/scripts |
| Payment providers, issuer, custodian, chain indexer | Not identifiable from collected public network evidence. | UNKNOWN |

## Recommended adapter boundary

Define internal ports instead of coupling product services to external contracts:

- `PaymentProvider`: create intent, verify payment, cancel, refund, process signed event.
- `KycProvider`: create session, query status, receive signed event, request deletion/retention.
- `PricingProvider`: quote/availability with source timestamp, market/provider reference.
- `ChainProvider`: validate address, estimate fee, submit transaction, query confirmations/finality.
- `NotificationProvider`: send email/SMS/push with idempotent delivery reference.

Each adapter must include a capability matrix keyed by country, currency, payment method, asset/network and account contract; enablement must be configuration, not optimistic fallback.

## Security and reliability

- Separate vendor credentials per environment, tenant and minimum scope; store in KMS/secrets manager.
- Verify callbacks using provider-specific raw-body signatures and replay controls. No trust in IP allowlists alone.
- Persist external request/correlation references and normalized status; encrypt/redact raw payloads.
- Retry only idempotent transient failures with bounded exponential backoff+jitter; DLQ terminal failures.
- Reconcile against provider status after webhook or timeout; track eventual-consistency window and manual review.
- Contract-test sandbox fixtures and version changes; make disabling one provider reversible and auditable.
- Treat provider choices, settlement assets and terms as regulated product decisions, not purely technical routing.

## Onramp docs as a potential integration

Public Widget and WhiteLabel documentation describes partner onboarding, app IDs/credentials, signed requests, hosted KYC, quote/order/status and webhook flows. This research does not authorize or configure an integration. Partner API keys, enabled countries, exact endpoint contracts and production status are unknown; obtain contractual onboarding and use an approved sandbox before implementation.
