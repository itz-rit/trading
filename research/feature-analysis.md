# Feature analysis

## Evidence rules

Published marketing or legal text verifies that Onramp makes a claim, not that the backend implements it exactly as described. API documentation verifies the published contract/schema, not a successful live call. No transaction was initiated.

## Feature matrix

| Feature | Observable evidence | Verified behavior | Unknown / not tested |
|---|---|---|---|
| Fiat-to-crypto purchase | Home, Bitcoin/Ethereum detail pages, widget guide, white-label API guide | Home promotes local payment rails. Coin detail instructs amount → wallet address → local payment. White-label guide describes customer, KYC, quote, order and payment instructions. | Live product form, current supported pair/limits, live quote, actual payment provider, confirmation event, delivery and transaction errors. |
| Crypto-to-fiat sale | Home, docs navigation and API reference category | Official docs list separate Offramp quote/create/status operations and state Sell has operation-specific checks. | Actual asset transfer, deposit confirmation, bank payout rail, beneficiary validation, payout failure/refund. |
| Swap | Home/about marketing, widget docs and API reference | Docs expose Swap product and quote/create/history/network-list operations. Home says users can swap. | Customer flow, routing/price/fees/slippage, required approvals, chain interactions, supported pairs and status lifecycle. |
| User profile | Home navigation `/main/profile/?appId=1` | Public profile link exists. | Authentication, account data, 2FA, history, editing or session behavior; page snapshot only showed images/skeleton. |
| Business/widget | Business page and `docs-widget.onramp.money/onramp` | Docs publish widget/web/React Native/Android/iOS paths, Buy/Sell/Checkout/Swap product categories, public app ID distinction, backend verification and webhook guidance. | Actual app ID provisioning, partner configuration, integration run, SDK behavior in a consuming app. |
| Custom API | `docs-whitelabel.onramp.money/onramp` | Public guide describes signed server-side requests, customer IDs, hosted KYC, limits, quote/order, expiry, webhooks and transaction reconciliation. | Live merchant API success/latency and actual enabled account scope; no credentials supplied. |
| NFT checkout | Public NFT page | Marketing flow: NFT store → select NFT → checkout with UPI via Onramp; business meeting CTA. | Marketplace SDK, funds flow, settlement asset, provider, refund. |
| Gift cards | Homepage/about/footer product copy; privacy/terms scope mention purchases | Onramp publicly claims crypto-funded gift cards; privacy policy and terms include gift-card purchases in service scope. | Customer entry point, country/brand catalogue, quote, fulfilment and refund flow. |
| Crypto card | `/crypto-card/` marketing page | Waitlist fields and card claims appear in fetched public text. | Issuer, cardholder legal entity, eligibility, product availability, card funding rails, rewards terms and actual signup response. |
| Salary payouts | No route or workflow discovered | None beyond task request. | Product existence, beneficiaries, currencies, authorization and settlement. |
| Price comparison | `/price-compare/` | Page claims live comparison and publishes a ±0.3% indicative quote caveat, excluding network/gas fees. | Provider data source, API, update cadence, exact fee calculation and populated result set. |
| Identity/KYC | AML policy and developer docs | Public AML policy describes Basic KYC with phone+OTP and government ID, Full KYC based on monthly volume, vendor checks; docs describe hosted KYC/status/requirements operations. | Vendor identities, thresholds per jurisdiction, document retention, exact journey, biometric requirements in product. |
| Transaction/payment tracking | Developer docs list quote/order/status, event/webhook and cancel operations | API documentation distinguishes API success from transaction completion and recommends reconciliation. | Actual status enum semantics and failure/refund guarantees beyond documented samples. |

## High-level observed public workflow

1. Select an advertised product/currency/asset or open an integration path.
2. In documented integration flows, identify an enabled country and asset/network, establish a customer, complete required verification, check limits, fetch a quote, confirm, create order and show payment instructions/expiry.
3. Use status API plus signed notifications and reconcile before recognizing a completed transaction.

Steps in this sequence are verified as documentation descriptions, not observed consumer interactions. Consumer-facing UI and all money movement are untested. See [sequence-diagrams.md](../architecture/sequence-diagrams.md) for independently proposed complete flows.

## Published numerical claims (not independently validated)

The site variously claims 480+ tokens, 22 fiat currencies, 75+ countries, 1.7M+ users, 400+ partners and specific transaction times/fees. Different pages show different snapshots (for example 30+ versus 75+ countries); values should be treated as marketing content and reconciled with current API onboarding configuration before implementing a product catalogue.
