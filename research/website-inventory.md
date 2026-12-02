# Website inventory

**Research date:** 2026-12-02 (local browser session; public pages only)  
**Evidence labels:** VERIFIED = directly observed in a public page, sitemap, robots file, or official docs; INFERRED = the most likely interpretation of that evidence; UNKNOWN = not exposed or not safely verified. This is a snapshot, not a claim that the site remains unchanged.

## Route inventory and status

| Route / URL | Purpose and observed state | Status |
|---|---|---|
| [Home](https://onramp.money/) | Marketing landing page, country/token links, Buy/Sell selector and CTAs, FAQ, platform and partner claims. Cookie consent was visible. | VERIFIED |
| [About](https://onramp.money/about/) | Company, partnerships, product modules and company claims. | VERIFIED |
| [Business](https://onramp.money/business/) | Business value proposition, use cases, API-doc link, signup and Calendly CTAs. | VERIFIED |
| [Affiliate Program](https://onramp.money/affiliate-program/) | Referral commission tiers and email-based onboarding. | VERIFIED |
| [Bug Bounty](https://onramp.money/bug-bounty/) | Scope, responsible disclosure and exclusions. | VERIFIED |
| [Careers](https://onramp.money/careers/) | Culture and job roles; page reported no openings. | VERIFIED |
| [Contact](https://onramp.money/contact/) | Meeting booking and callback form (name, company email, mobile). Form was not submitted. | VERIFIED |
| [Crypto Card](https://onramp.money/crypto-card/) | Promotional waitlist page; email and residence-country fields; not submitted. Browser load failed in one attempt; server-rendered public content was retrieved. | VERIFIED (content); interaction UNKNOWN |
| [NFT Checkout](https://onramp.money/nft-checkout/) | UPI/NFT marketplace pitch, flow description and external meeting-booking CTA. | VERIFIED |
| [Price Compare](https://onramp.money/price-compare/) | Public comparison UI concept with currency and amount controls; displayed indicative quote caveat; live data did not populate in text fetch. | VERIFIED (page); response UNKNOWN |
| [Supported Tokens](https://onramp.money/supported-token/) | Buy/Sell/Fiat tabs and search/catalog UI; fetch showed “Fetching coins list”. | VERIFIED |
| [Coin directory](https://onramp.money/coins) | Directory page advertises 355 supported coin detail pages and lists asset URLs. | VERIFIED |
| [Bitcoin detail](https://onramp.money/coins/bitcoin) | Example coin SEO/detail template with market data, chart period controls, Buy CTA, how-to, claims and FAQ. | VERIFIED |
| [Ethereum detail](https://onramp.money/coins/ethereum) | Same detail template observed for a second asset. | VERIFIED |
| `/coins/{slug}` | Sitemap contains a large set of coin URLs; directory title says 355. Only Bitcoin and Ethereum pages were inspected individually. | VERIFIED family; remaining individual pages pending |
| [Legal index](https://onramp.money/legal/) | Index to platform/corporate terms, privacy, AML, compliance, risk. | VERIFIED |
| [Platform terms](https://onramp.money/legal/terms-and-conditions/) | Public terms; displayed effective 2025-11-21, with authoritative PDF link. | VERIFIED |
| [Corporate terms](https://onramp.money/legal/corporate-terms-and-conditions/) | Public corporate terms; last updated 2026-06-01. | VERIFIED |
| [Privacy policy](https://onramp.money/legal/privacy-policy/) | Public policy; effective 2025-11-21. | VERIFIED |
| [KYC/AML policy](https://onramp.money/legal/kyc-aml-policy/) | Public AML/KYC policy; displayed last updated 2023-06-23. | VERIFIED |
| [Compliance statement](https://onramp.money/legal/compliance-statement/) | Public compliance statement; effective 2026-06-01. Names entities/approach; not a substitute for independent license verification. | VERIFIED (claim published) |
| [Risk disclosure](https://onramp.money/legal/risk-disclosure/) | Public crypto risk document; version 1, updated 2024-06-06. | VERIFIED |
| [News](https://onramp.money/news/) | Public news listing; currently “No news to show here”. | VERIFIED |
| [Download](https://onramp.money/download/) | App Store / Google Play links and browser Buy link. | VERIFIED |
| [Experience](https://onramp.money/experience/) | Ecosystem directory. Contains 26 visible ecosystem detail links; individual child routes not individually audited. | VERIFIED directory; children pending |
| [Channel Verification](https://onramp.money/channel-verification/) | Channel selector and Verify action with anti-scam guidance. No verification query submitted. | VERIFIED |
| `/experience/{ecosystem}/` | Child paths exposed by the Experience page: ethereum, celo, avalanche, zilliqa, filecoin, polygon, osmosis, flow, polkadot, tron, near, binance_ecosystem, solana, tezos, okx_ecosystem, ton, optimism, btc, cardano, algorand, icp, hedera, chiliz, ripple, atom, fantom. Not individually opened. | VERIFIED URL family; page details pending |
| [Main Buy](https://onramp.money/main/buy/?appId=1) | Public website CTA points here. Browser direct load failed; fetch produced no rendered content. No form interaction attempted. | UNKNOWN beyond link |
| [Main Sell](https://onramp.money/main/sell/?appId=1) | Public website CTA points here. Browser direct load failed; fetch produced no rendered content. | UNKNOWN beyond link |
| [Main Profile](https://onramp.money/main/profile/?appId=1) | Opened to a logo/loading-only snapshot; no profile functionality observable. | UNKNOWN beyond shell |
| `/main/swap`, gift-card and user account subroutes | No direct public route established from the inspected navigation. Relevant products appear in marketing copy and API/widget docs. | UNKNOWN |
| `/salary-payouts/` | Requested as a topic but no route was found in the inspected navigation/sitemap; no public workflow evidence found. | UNKNOWN |
| `/buy-xaut` | Link surfaced in the contact-page footer; direct text fetch returned no content. | UNKNOWN |

### Sitemap scope

`https://onramp.money/robots.txt` points to `https://onramp.money/sitemap.xml`, which indexes `sitemap-core.xml` and `sitemap-coins.xml`. The core sitemap listed 20 routes. The coin sitemap contains the `/coins/{slug}` family; the coin directory currently says 355. The public Experience directory exposes 26 child routes not listed in the core sitemap.

Robots.txt disallows `/app/`, `/main/`, and `/referral`. These are crawler directives, not proof of authentication or access control. Only the public Buy/Sell/Profile links were tested; no attempt was made to enumerate protected or unlinked app endpoints. See [network-analysis.md](./network-analysis.md).

## Evidence and screenshots

- Captured an in-session browser screenshot of the homepage top viewport. It showed the announcement bar, menu/logo, Get Started, Buy/Sell selector, BTC/ETH choices, and cookie consent with Accept/Reject. The screenshot was displayed in the research conversation; it is not stored as a workspace image file.
- Browser accessibility snapshots and public rendered text were used for other pages. No screenshot is claimed for pages that were not captured.
- Evidence URLs are included in each route row and the report files. External redirects observed include Google Play, Apple App Store, Calendly, Tally, Google Forms, Freshdesk, UptimeRobot, and email links; no external forms were submitted.

## Completion tracker

| Investigation | State |
|---|---|
| Sitemap, robots and first-party navigation | Complete for routes discovered in this session |
| Marketing/legal routes listed above | Inspected via public page text; not every control exercised |
| Coin detail route family | Directory plus two examples complete; remaining ~353 detail pages pending individual inspection |
| Experience ecosystem route family | Directory complete; all 26 detail pages pending |
| Web widget/API documentation | Public documentation inspected; no credentials used and no API tester requests sent |
| Main Buy/Sell/Profile flows | Incomplete: pages failed or rendered shell only |
| Gift-card purchase, swap, salary payouts, transaction status/refund | No end-user workflow verified; public claims/docs only |
| Network request/response inspection | Limited to homepage performance resource records; response details not captured |
| Independent implementation | Not started, per instruction |
