# Workflow sequence diagrams

These diagrams combine documented public flow fragments and recommended independent architecture. They are **not verified private Onramp internals**. Solid arrows represent a proposed interaction; explicit `UNKNOWN` notes identify undocumented behavior.

## 1. Buy crypto: quote, verification and order

```mermaid
sequenceDiagram
  actor U as User
  participant C as Client
  participant API as Platform API
  participant K as KYC/AML provider
  participant Q as Quote service
  participant DB as Order DB
  U->>C: Select country, fiat, asset/network, amount
  C->>API: Request quote
  API->>Q: Validate pair and calculate rate/fees
  Q-->>C: Quote + expiry + itemized costs
  U->>C: Confirm quote
  C->>API: Create/resume customer
  API->>K: Start hosted KYC if required
  K-->>C: Hosted verification URL
  K-->>API: Signed/result status
  API->>DB: Persist identity state and audit
  C->>API: Check KYC/limits, create order (idempotent)
  API->>DB: Store order + outbox atomically
  API-->>C: Order/payment next action
```

**Documented:** WhiteLabel order creation requires eligible customer; quotes can precede verification. Exact customer UX and provider details unknown.

## 2. Fee and quote generation

```mermaid
sequenceDiagram
  actor U as User
  participant C as Client
  participant Q as Quote service
  participant P as Pricing/liquidity adapters
  participant F as Fee rules
  participant DB as Quote store
  U->>C: Choose side/pair/amount
  C->>Q: Quote request
  Q->>P: Fetch permitted rates
  P-->>Q: Provider prices / availability
  Q->>F: Calculate provider/platform/network/tax amounts
  F-->>Q: Versioned fee breakdown
  Q->>DB: Persist immutable quote and expiry
  Q-->>C: Total pay, receive, rate, fees, expiry
  Note over C,Q: Independent recommended flow. Onramp quote fields verified in docs; provider aggregation formula unknown.
```

## 3. Fiat payment initiation and confirmation

```mermaid
sequenceDiagram
  actor U as User
  participant API as Transaction API
  participant DB as Order DB + outbox
  participant W as Worker
  participant Pay as Payment provider
  participant Hook as Webhook ingress
  U->>API: Confirm valid quote / payment method
  API->>DB: Create order + idempotency + outbox
  W->>Pay: Create payment session/instructions
  Pay-->>W: Provider reference + instructions + expiry
  W->>DB: Record payment state
  API-->>U: Payment next action
  Pay->>Hook: Signed payment event
  Hook->>DB: Persist/dedupe event
  Hook-->>Pay: Acknowledge durable receipt
  Hook->>W: Queue reconciliation
  W->>Pay: Verify provider status
  W->>DB: Transition only on verified evidence
```

Provider/payment interface is proposed; target provider and callbacks are unknown.

## 4. KYC/AML review

```mermaid
sequenceDiagram
  actor U as User
  participant C as Client
  participant API as User/KYC API
  participant K as KYC vendor
  participant R as Risk/compliance queue
  U->>C: Submit phone/identity through hosted flow
  C->>API: Create/resume verification session
  API->>K: Create hosted session
  K-->>C: Short-lived verification URL
  K->>API: Signed status callback
  API->>R: Map and evaluate result/limits
  R-->>API: eligible / pending / rejected / review
  API-->>C: Status + allowed next step (no sensitive score)
```

Public AML policy describes tiers and vendor verification; vendor and exact status types unknown.

## 5. Crypto settlement and status tracking

```mermaid
sequenceDiagram
  participant W as Settlement worker
  participant DB as Order DB
  participant B as Blockchain adapter
  participant N as Network/RPC
  participant H as Webhook ingress
  participant U as User/partner
  W->>DB: Claim PAYMENT_CONFIRMED order
  W->>B: Validate destination/network/amount
  B->>N: Broadcast or verify settlement
  N-->>B: Tx hash / pending / error
  B->>DB: Save tx reference and SETTLEMENT_PENDING
  N-->>H: Confirmation/finality signal (provider or poll)
  H->>DB: Store event and enqueue reconcile
  W->>N: Verify finality/state
  W->>DB: Complete transition + audit/outbox
  W-->>U: Notify transaction completion
  U->>DB: Status query
  DB-->>U: Current state + redacted event history
```

The public pages claim direct-to-wallet delivery; settlement signing/custody and confirmation policy are unknown.

## 6. Failure, cancellation and refund

```mermaid
sequenceDiagram
  participant Pay as Payment provider
  participant API as Platform
  participant DB as Order DB
  participant Ops as Reconciliation/manual review
  participant User as User
  Pay-->>API: Failed/expired/ambiguous event
  API->>DB: Persist event once; mark PAYMENT_REVIEW or FAILED
  API->>Ops: Queue reconciliation with evidence
  Ops->>Pay: Verify final payment status
  alt Confirmed no payment
    Ops->>DB: Mark FAILED or EXPIRED
  else Payment captured and settlement impossible
    Ops->>Pay: Initiate refund (policy/provider required)
    Pay-->>Ops: Refund reference/status
    Ops->>DB: REFUND_PENDING then REFUNDED only on confirmation
  end
  DB-->>User: Status and support next action
```

Refund is a recommended independent design; no public target refund API or guarantee was verified.

## 7. Business widget and partner callbacks

```mermaid
sequenceDiagram
  actor EndUser
  participant Widget
  participant Partner as Partner backend
  participant API as Onramp-like API
  participant Hook as Partner webhook endpoint
  EndUser->>Widget: Start product flow (public app ID)
  Widget->>API: User-facing quote/KYC/payment flow
  Partner->>API: Signed server-side status verification
  API-->>Partner: Current order state
  API->>Hook: Signed event, event ID, timestamp
  Hook->>Partner: Durable enqueue + dedupe
  Partner->>API: Reconcile status before granting benefit
  Partner-->>EndUser: Product access only after confirmed completion
```

Public docs explicitly advise server-side final status verification and no API secret in frontend. Merchant-specific callbacks and idempotency behavior require full partner contract.
