# Page analysis

This records interface elements and navigation visible from public page text and a browser snapshot. It does not imply access to live trading, authenticated services, or mobile-only screens. See [website-inventory.md](./website-inventory.md) for all discovered routes and remaining route backlog.

## Public page components and workflows

### Home — https://onramp.money/

- **Purpose:** consumer entry point plus business integration discovery.
- **Components:** top app-download strip; crypto-card waitlist banner; hamburger/logo/Get Started navigation; user-count and country/token claims; Buy/Sell selector with BTC/ETH/USDT/BNB examples; partner logos; payment-rail and chain sections; app-download panel; product/use-case sections; country links; compliance copy; FAQ; footer.
- **Inputs and validation:** Buy/Sell tab and asset/country/amount selection are suggested by visible controls; actual inputs beyond the asset tiles were not fully enumerated. No validation observed. Cookie notice offers Accept/Reject; neither action was used.
- **Interactions/navigation:** CTA links into `/main/buy/?appId=1` and `/main/sell/?appId=1`, supported-token tabs, card waitlist, app download, legal, and business pages. Main Buy/Sell pages did not load in the browser attempt.
- **Responsive evidence:** screenshot is a desktop-width viewport with a hamburger menu and partially clipped lower content. Mobile layout was not tested.

### Buy, Sell and Profile

- Marketing and Download page links establish Buy and Sell URLs with `appId=1`; Profile was visible in the global navigation and uses `/main/profile/?appId=1`.
- Direct Buy/Sell opens returned `ERR_FAILED`; text fetch returned no page content. Profile showed only image/skeleton elements. Therefore form fields, validation, login, KYC sequence, redirect rules, quote calculation and error states cannot be described as observed.
- Avoid entering account details or testing payment controls without an authorized sandbox and explicit test credentials.

### Business — https://onramp.money/business/

- **Purpose:** merchant/partner discovery.
- **Components:** capability badges (country reach, KYC/AML, customization); Integrate Now and Book a Demo CTAs; feature and industry grids; testimonials; API docs link.
- **Workflow:** Integrate Now navigates to Google Forms-based playground signup; Book a Demo to Calendly. API documentation links to the white-label guide.
- **Forms:** none rendered on the landing page itself; external onboarding not completed.

### Affiliate — https://onramp.money/affiliate-program/

- **Purpose:** partner/referral acquisition.
- **Components:** eligibility/use-case list, fee-sharing tables and email CTA to `partnerships@onramp.money`.
- **Workflow:** email-led enrollment. Published fee ranges are marketing claims, not a verified payout contract.

### NFT Checkout — https://onramp.money/nft-checkout/

- **Purpose:** business-facing NFT checkout pitch, particularly UPI purchase.
- **Components:** hero, marketplace logos, three-step flow (visit store, select NFT, checkout via Onramp/UPI), meeting CTA to Tally.
- **Workflow:** the page describes an external NFT checkout handoff but does not expose a live checkout form or payment transaction.

### Crypto Card — https://onramp.money/crypto-card/

- **Purpose:** waitlist promotion, not an observed issued card.
- **Components:** claim list (zero FX markup, transparent pricing, USDC rewards, global merchant acceptance), FAQ accordion labels, email field, residence-country selector, Join waitlist CTA.
- **Validation/behavior:** fields are visible in rendered text. The page was not successfully opened in the interactive browser and no form was submitted; validation, persistence, consent and response state are unknown.

### Supported assets and coin pages

- **Supported Tokens** exposes Buy/Sell/Fiat tabs, search affordance and network columns; initial content said it was fetching the list.
- **Coin directory** enumerates asset-detail routes. Bitcoin and Ethereum examples contain price/market data, selectable chart ranges (`7D`, `1M`, `3M`, `6M`), asset facts, educational content, three purchase steps, benefits, tips, FAQs and a Buy CTA pointing at a widget anchor.
- Individual coin templates appear similar, but this is an inference from two examples. Chart provider, actual live data source and widget content were not inspected.

### Price Compare — https://onramp.money/price-compare/

- Page displays currency and amount choices (`€100`, `€1k`, `€10k` in fetched text), provider/fee/exchange-rate columns, an indicative-price disclaimer (±0.3% execution variance; chain gas excluded), and a Buy/Book a call CTA.
- Provider rows were not populated in the fetched representation; do not infer provider list, quote API or whether the comparison is real-time.

### Legal, contact, channel verification, news, career and download

- Legal index links to six policy documents. Each offers an HTML copy and a PDF described as authoritative.
- Contact shows full name/company email/mobile fields, Submit and Calendly. No submit was made; validation/recipient is unknown.
- Channel Verification shows a channel selector and Verify action plus anti-scam notices. No selection or query was submitted.
- News page displayed no stories. Careers page displayed “No Openings” and a “See Open Roles” in-page anchor. Download page links to iOS/Android stores and web Buy.

## User-requested topics not exposed as direct page workflows

Gift-card purchases are mentioned in home/about/footer copy and widget/merchant API concepts, but no public consumer gift-card route or purchase UI was established. Swap is described in marketing and appears in developer documentation/API categories, but no user transaction page rendered. Salary payout is absent from inspected navigation, sitemap and docs index; it remains unknown. Profile/account settings remain unobservable due the shell-only page. Detailed evidence, claims versus observations, and access constraints are in [feature-analysis.md](./feature-analysis.md).
