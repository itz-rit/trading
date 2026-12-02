# Business logic reconstruction

## Confidence boundary

These are evidence-based logical flows, not a reconstruction of private services. **Verified** elements are public documentation/policy statements. Dashed or explicitly marked steps are recommendations or unverified assumptions. Full diagrams: [sequence-diagrams.md](../architecture/sequence-diagrams.md).

### 1. Fiat-to-crypto purchase

**Documented:** identify enabled country/fiat and asset/network; create or resume customer; hosted KYC; check status/limits; get quote; confirm and create order; show payment instructions/expiry; track signed webhook and reconcile transaction status. Consumer coin pages additionally claim user enters amount, wallet address and pays using a local method.  
**Unknown:** exact payment method launch/redirect and payment provider callbacks, whether wallet validation occurs before order, on-chain transaction generation, confirmation thresholds and recovery rules.

### 2. Crypto-to-fiat sale

**Documented:** separate Offramp quote and create/status APIs; off-ramp quote takes crypto `quantity`, returns fiat amount/fees and potentially India TDS. The docs explicitly warn that Sell checks differ from Buy.  
**Unknown:** deposit address generation, blockchain deposit confirmations, payout account requirements/provider, bank payout status handling and settlement timing.

### 3. Quote, rate and fee calculation

**Documented:** quote operation describes fee breakdown and conversion rate; onramp outputs crypto quantity, offramp outputs fiat amount. Sample fields include rate, Onramp/client/gateway fees and gas; India tax withholding may apply. Price Compare warns displayed values are indicative, may change by ±0.3%, and exclude destination network gas.  
**Unknown:** market-data source, provider bidding, spread, fee formula/order, rounding rules, quote TTL, whether fees are fixed or percentage, and how the indicative ±0.3% threshold is enforced.

### 4. KYC/AML

**Documented:** public AML policy describes three-tier CDD and Basic KYC phone+OTP plus government ID, vendor checks, with Full KYC based on monthly transactions. It also mentions sanctions screening, risk-based reviews, monitoring, possible restriction/termination. WhiteLabel docs use hosted KYC URL and status/limits.  
**Unknown:** vendors, KYC thresholds and jurisdictional variations, biometric capture, status taxonomy, appeal process and precise decision/retention periods.

### 5. Payment initiation, confirmation and crypto settlement

**Documented:** order creates payment instructions and expiry; official docs advise status lookups plus signed webhook and server reconciliation. Marketing says delivery to self-custody wallet and describes non-custodial operation.  
**Unknown:** actual partner processor, proof of payment, order state transitions, treasury/liquidity routing, blockchain signing/custody design, retry/finality policy and whether a quote/order is provider-custodial or noncustodial.

### 6. Tracking, errors and refunds

**Documented:** API docs list status queries, order cancellation, webhook delivery, error reference and transaction-status categories. Top-level API success is not transaction completion. AML/legal terms reserve restrictions and acknowledge external payment/blockchain risks.  
**Unknown:** exact failure codes, retryable cases, refund rules, who initiates fiat refund, timing, fee/tax treatment, address correction, manual support flow and finality/rollback procedure.

### 7. Business widget

**Documented:** web, hosted link and mobile SDK integration options; widget presents supported login, verification, quote and payment steps. Public app ID is appropriate client-side; merchant API secret is server-side. Backend must verify final order status before crediting an application balance. Webhook documentation exists.  
**Unknown:** SDK event names for all products, client origin restrictions, callback semantics, partner-specific configuration and exact settlement/commerce contracts.

### 8. Gift-card, card and salary products

Gift cards appear in marketing and policy scope, but no public consumer purchase path/flow was found. Crypto card page is a waitlist, not proof of issued product. Salary payouts have no public route/evidence. Do not model these as an observed Onramp transaction workflow. Any independently built equivalents require a newly defined contract and vendor/compliance review.
