# Independent system architecture

This architecture is a recommendation for an independent fiat/crypto platform, not a claim about Onramp's private backend. Observable Onramp facts are in the research files; all components below are proposed.

## Logical architecture

```mermaid
flowchart LR
  Browser[Web app / mobile client] --> Edge[CDN + WAF + API gateway]
  Partner[Partner backend] --> Edge
  Edge --> BFF[Public API / BFF]
  BFF --> Identity[Identity & session]
  BFF --> Quote[Quote & pricing]
  BFF --> Txn[Transaction orchestrator]
  BFF --> PartnerAPI[Partner integration API]
  Txn --> Payment[Payment adapter]
  Txn --> KYC[KYC/AML adapter]
  Txn --> Chain[Blockchain adapter]
  Txn --> Notify[Notification service]
  Txn --> DB[(PostgreSQL)]
  Txn --> Outbox[Transactional outbox]
  Outbox --> Queue[Durable queue]
  Queue --> Workers[Provider/webhook/settlement workers]
  Workers --> Payment
  Workers --> Chain
  Workers --> Notify
  Payment -->|signed callback| Webhook[Webhook ingress]
  Chain -->|provider event/poll| Webhook
  Webhook --> Queue
  BFF --> Cache[(Redis; ephemeral/cache only)]
  Txn --> Audit[Audit & observability]
  Workers --> Audit
  Identity --> Audit
```

## Boundaries and responsibilities

- **Web/mobile/BFF:** presentation, validated commands, safe session handling, configuration and rate-limited reads. Client is never authoritative for price/payment status.
- **Identity service:** user/session, device/session risk, MFA, consent and account recovery. Store only references to KYC evidence at this boundary.
- **Quote service:** normalized pricing-provider adapters, fees/taxes, quote persistence, expiry and immutable calculation snapshot.
- **Transaction orchestrator:** owns state machine and durable workflow; atomically stores state transitions and outbox events.
- **Payment adapter:** payment initiation/status/refunds via contracted processors; provider-specific models isolated behind a canonical interface.
- **KYC/AML adapter:** hosted verification or API vendor, sanctions screening, result mapping and manual review queue.
- **Blockchain adapter:** network/provider abstraction, transaction broadcast/confirmation and destination validation; keys isolated in a dedicated signer/HSM custody system if required.
- **Partner integration:** tenant keys, callback URLs, partner limits, order association, signed event delivery and reconciliation.
- **Notifications:** templates and delivery for email/SMS/push; no financial state authority.
- **Audit/monitoring:** append-only business/security events, correlation IDs, metrics, tracing, alerting and incident workflows.

## Service communication and consistency

- Synchronous HTTP/gRPC for bounded reads/commands: identity, config, quote, order creation.
- Durable message broker for callbacks and long-running payment/KYC/blockchain workflows.
- Use an outbox committed in the same SQL transaction as business state, then publish at-least-once; consumers are idempotent.
- Order state is authoritative in PostgreSQL; provider data is evidence, not the canonical order state.
- Never rely on a single callback. Reconcile from provider status API and chain finality on scheduled jobs.
- Define timeouts, retry classes, circuit breakers, DLQ, manual review and compensating refund/payout actions per provider.

## Failure handling

| Failure | Safe behavior |
|---|---|
| Quote provider unavailable | Return retriable quote-unavailable error; do not create stale-priced order. |
| KYC pending/down | Keep order creation blocked or pending according to compliance policy; never treat timeout as approval. |
| Payment callback duplicated/out of order | Persist unique event ID, validate legal transition, enqueue reconciliation, no duplicate settlement. |
| Payment accepted but downstream uncertain | Preserve `PAYMENT_REVIEW`/`SETTLEMENT_PENDING`; reconcile before refund or chain delivery. |
| Chain broadcast RPC timeout | Query known transaction hash/provider before retrying; avoid double-spend/double broadcast. |
| Notification outage | Transaction continues; persist notification task and retry independently. |
| Partial provider outage | Circuit-break provider, route only to explicitly eligible alternate provider, preserve quote/consent boundary. |

## Deployment topology

Separate public edge/API, private services/workers, managed SQL, managed Redis, durable queue and secret manager across isolated environments. Production and sandbox must have different credentials and provider accounts. See [deployment-plan.md](../implementation/deployment-plan.md).
