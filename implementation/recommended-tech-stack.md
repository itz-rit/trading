# Recommended technology stack

Recommendations for an independent build, not observed Onramp internals.

| Layer | Recommendation | Alternatives / trade-off |
|---|---|---|
| Web frontend | TypeScript + React + Next.js or Vite SPA, accessible component primitives, React Hook Form + Zod | SvelteKit is viable if SSR/content matters; Onramp's `/_app/immutable/assets` makes SvelteKit a high-confidence inference for marketing pages, not evidence for the product app. |
| Mobile | React Native if sharing TypeScript models; native Swift/Kotlin when payments/secure UX merit platform-specific work | Keep signing keys/financial secrets out of client code. |
| Backend | TypeScript/NestJS or Go; start as modular monolith with ports/adapters and transactional outbox | Go offers lean workers; TypeScript maximizes frontend contract sharing. |
| Database | PostgreSQL with migrations, row/tenant scoping, transactional state machine | Avoid NoSQL as primary source of financial state. |
| Cache | Redis for short-lived cache, throttling and ephemeral coordination only | Never cache authoritative transaction status without bounded staleness and reconciliation. |
| Queue | Managed durable queue (SQS/SNS, Pub/Sub, or Kafka when event scale needs it) | Start with managed queue + outbox; do not start with Kafka without throughput/retention needs. |
| Object storage | Encrypted private object store for KYC artifacts with KMS, short retention and strict access | Prefer provider-hosted KYC evidence storage if compliant and contractually acceptable. |
| Payments | Region-specific licensed payment providers behind capability-based adapters | Vendor selection requires jurisdiction, authorization, settlement and refund diligence. |
| KYC/AML | Contracted identity/sanctions provider plus internal review workflow | Use hosted verification where feasible; compliance/legal sign-off required. |
| Blockchain | Chain-specific maintained SDKs (e.g. viem/ethers for EVM; Solana web3.js for Solana); managed RPC/indexer | Add network support only after custody, signing, finality and monitoring design. |
| Hosting | Managed cloud containers/serverless in selected jurisdiction, private network for workers/data, CDN/WAF at edge | Choose provider based on compliance, residency and vendor diligence. |
| Observability | OpenTelemetry, structured redacted logs, metrics/traces, error monitoring, alert manager | Add business metrics for quote latency, payment settlement, webhook lag and stuck-order age. |
| Secrets and keys | Cloud KMS/Secrets Manager; HSM or dedicated signer for any platform-controlled keys | Never hold user seed phrases or expose merchant secrets to web/mobile. |

## Selection principles

1. Choose payment, KYC, liquidity, chain and hosting vendors only after country/product capability and regulatory review.
2. Use decimal money representations and auditable fee snapshots.
3. Keep provider adapters replaceable; no service should assume all countries/assets have the same behavior.
4. Keep production credentials and data isolated from test.
5. Build only core Buy/Sell workflows first; gift cards, card issuance, salary payout and swaps need separate business and compliance requirements.
