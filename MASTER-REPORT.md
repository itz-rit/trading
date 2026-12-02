# Onramp.money technical research — master report

**Target:** https://onramp.money/  
**Research snapshot:** 2026-12-02  
**Scope:** public pages, public documentation, passive browser resource metadata and independent implementation design.  
**Implementation:** Not started, as requested.

## Executive summary

Onramp’s public surface presents consumer fiat-to-crypto and crypto-to-fiat products, swap, business/widget/API integration, NFT checkout and crypto-card waitlist. Its official developer docs are substantially more informative than the live customer app pages available in this session: the docs describe hosted verification, quote/order/status operations, request signing, payment instructions/expiry and signed webhooks. The linked `/main/buy` and `/main/sell` routes failed to render, while profile showed only a loading shell. Gift-card claims are public but no checkout path was found; salary payout was not found. No payment or crypto transaction was attempted.

Observable site output uses SvelteKit-style `/_app/immutable/assets` paths (framework inference), loads Microsoft Clarity and Cloudflare Insights, and references first-party public resources on `api.onramp.money`. Exact live response status/payloads were not captured. Public API docs provide example schemas and status fixtures, not a credential-free live API. No internal Onramp database, provider roster, server framework or hosting architecture can be verified; the architecture/design files are explicitly independent recommendations.

## Completion tracker

| Stage | Status | Notes |
|---|---|---|
| 1. Website discovery | Partially complete | Sitemap core (20 routes), coin directory, experience directory, linked footer routes and principal product pages inventoried. All requested routes checked for a public route; inaccessible/unlisted flows recorded. ~353 coin detail pages and 26 experience children not individually opened. |
| 2. Frontend | Partial | Public homepage snapshot/screenshot, asset markers, scripts and docs UI observed. Framework confidence high but inferential. Product UI/state/form validation/responsive behavior not fully accessible. |
| 3. API/network | Partial, safe | Public docs reviewed; 2 homepage API resource URLs observed. No live API call, credentials, request-body/status capture or WebSocket observed. |
| 4. Business logic | Documented with boundaries | Documentation-based sequence and unknown edges recorded; no consumer transaction observed. |
| 5. Backend architecture | Complete as independent recommendation | Service boundaries, communication and failure handling designed; not claimed as target internals. |
| 6. Database design | Complete as independent recommendation | PostgreSQL ERD, entities, indexes, consistency described. |
| 7. Security | Defensive recommendations complete | Public claims summarized; no vulnerability assessment conducted. |
| 8. Technology stack | Complete as recommendation | Proposed alternatives and observed/inferred split. |
| 9. Documentation | Complete for deliverable set | See links below; content records pending items and evidence URLs. |

## Key observed evidence

- [Homepage](https://onramp.money/) promotes Buy/Sell, local payment methods, countries/tokens, business use cases and FAQ. A screenshot captured the top desktop viewport including cookie choice and Buy/Sell tiles.
- [Business page](https://onramp.money/business/) links to public [WhiteLabel docs](https://docs-whitelabel.onramp.money/onramp#overview).
- [Widget docs](https://docs-widget.onramp.money/onramp) publish widget integration modes and API reference, including Buy/Sell/Swap/checkout/merchant checkout categories, HMAC-SHA512 request signing and server-side order verification.
- [WhiteLabel docs](https://docs-whitelabel.onramp.money/onramp#overview) describe customer/hosted KYC/limits/quote/order/payment instructions/expiry and signed webhook reconciliation.
- [robots.txt](https://onramp.money/robots.txt) identifies a sitemap and crawler disallows for `/app/`, `/main/`, and `/referral`. Linked public `/main` routes were attempted but did not expose working user screens.
- [Public AML policy](https://onramp.money/legal/kyc-aml-policy/) and [compliance statement](https://onramp.money/legal/compliance-statement/) state KYC/AML and jurisdictional claims; these were not independently verified.

## Deliverables

### Research

- [Website inventory](research/website-inventory.md)
- [Page analysis](research/page-analysis.md)
- [Feature analysis](research/feature-analysis.md)
- [Frontend analysis](research/frontend-analysis.md)
- [API analysis](research/api-analysis.md)
- [Network analysis](research/network-analysis.md)
- [Business logic](research/business-logic.md)
- [Security analysis](research/security-analysis.md)

### Architecture

- [System architecture](architecture/system-architecture.md)
- [Backend architecture](architecture/backend-architecture.md)
- [Database design](architecture/database-design.md)
- [API design](architecture/api-design.md)
- [Sequence diagrams](architecture/sequence-diagrams.md)
- [Integration architecture](architecture/integration-architecture.md)

### Implementation planning (recommendations only)

- [Recommended tech stack](implementation/recommended-tech-stack.md)
- [Project folder structure](implementation/project-folder-structure.md)
- [Implementation roadmap](implementation/implementation-roadmap.md)
- [Testing strategy](implementation/testing-strategy.md)
- [Deployment plan](implementation/deployment-plan.md)

## Inaccessible / unresolved

1. Main Buy/Sell route rendered neither in direct browser navigation nor web text retrieval; Profile only showed loading imagery. Authentication and actual customer interaction remain unknown.
2. No live quote/price table responses; no API call was sent. The visible docs’ response samples are fixtures, not captured server responses.
3. No exact API status codes, full error payloads, rate limits, idempotency semantics, request/response schemas for all operations or webhook signature/retry details were verified.
4. No payment processor, KYC vendor, liquidity source, blockchain RPC/indexer, card issuer, cloud host, server framework or database was positively identified.
5. Gift card product is referenced but no consumer route or purchase journey found. Salary payouts have no observed page or public documentation in the inspected surface. Swap docs are present but no customer UI rendered.
6. Refund conditions, payout failure behavior, blockchain confirmation threshold and final settlement mechanics remain unknown.
7. Individual coin pages beyond BTC/ETH and the 26 Experience ecosystem subpages need a systematic per-route pass.
8. Only a desktop homepage screenshot was captured; screenshot image was displayed in-session, not saved as a workspace asset. Mobile/responsive behavior remains untested.

## Recommended next research pass

With explicit partner sandbox access (not provided here): capture full API doc contracts per operation; test quote/verification/order lifecycle using test fixtures only; inspect webhook signing/retry details; request product/legal clarification for gift cards, salary payouts and refunds; test mobile layouts and remaining public route templates. Do not use production credentials or transact real value.

## Evidence grading

- **VERIFIED:** directly seen in an official public page, sitemap, browser resource record or official developer doc.
- **INFERRED:** interpretation of evidence (for example SvelteKit based on immutable asset paths).
- **UNKNOWN:** inaccessible, not published, or not safely verified. Recommendations are labeled as such throughout and are not target findings.
