# Frontend analysis

## Observed technologies and evidence grades

| Finding | Grade | Evidence |
|---|---|---|
| Main marketing site uses SvelteKit-style build output | INFERRED (high confidence) | First-party pages load `/_app/immutable/assets/...` CSS/assets, a SvelteKit convention. No public source map/package manifest or build manifest was inspected to prove framework. |
| Marketing site is hydrated/client-rendered | INFERRED | Browser snapshot updated over time, runtime carousel/social activity visible, and immutable CSS asset bundles load. |
| Main site serves first-party API requests from `api.onramp.money` | VERIFIED (resource timing only) | Homepage performance entries recorded `/onramp/api/v4/common/public/firebaseConfig` and `/onramp/api/v2/buy/public/merchantDetails`. Method/status/body were not available from this observation. |
| Microsoft Clarity and Cloudflare Insights scripts load on homepage | VERIFIED | Script URLs observed: `scripts.clarity.ms`, `www.clarity.ms/tag/...`, `static.cloudflareinsights.com/beacon.min.js`. A site-specific analytics consent choice was visible; no choice was made. |
| Developer docs frontend uses an app bundle and Tailwind CDN | VERIFIED | Widget docs loaded `assets/index-Phyw9oGN.js`, `cdn.tailwindcss.com/`, Google Fonts, and Cloudflare Insights; console warned against Tailwind CDN for production. This characterizes the docs site, not necessarily product frontend. |
| UI framework, state management, form library of product app | UNKNOWN | No source/package data or inspectable Buy/Sell/profile app was available. |

## Component and interaction patterns

- Marketing pages repeat top app-download strip, hamburger/logo header, Get Started CTA, footer navigation and legal links.
- Homepage uses a Buy/Sell mode switch and token cards; one browser screenshot also showed a cookie notice with Accept/Reject.
- Public marketing pages appear to use image-heavy components and route-based content. Coin pages use repeated educational sections and data/chart widgets.
- Contact and crypto-card pages publish form fields; submit behavior, client validation and error/success feedback were not exercised.
- Docs sites use a persistent left navigation, Docs/API tabs, environment picker, credential fields, request/response pane, code samples and interactive parameter tables. No API credentials were entered and no “Send Request” action used.

## Routing and assets

- Paths include conventional trailing slashes for marketing pages; coin and some utility routes omit them.
- `/_app/immutable/assets/<hashed-name>` and `/_app/immutable/entry/...`-style files support a SvelteKit inference, not definitive proof.
- Third-party visual assets include CoinGecko logos/prices, CoinMarketCap ecosystem icons, Google Fonts and CDN-delivered analytics. Specific attribution/integration responsibilities need verification.
- No complete asset manifest was exposed; no proprietary assets were copied.

## Responsive behavior

- Only a desktop-width homepage screenshot was captured. A hamburger icon was present at this width, likely an adaptive/collapsed navigation, but the mobile layout was not tested.
- Do not infer breakpoints, mobile menu behavior, accessibility compliance or keyboard support from appearance.

## Validation and state

- The cookie UI offers Accept/Reject.
- Crypto-card text exposes email and country fields; Contact exposes name, company email and mobile fields.
- No client-side validation rules, state-management library, persistent storage model, API error mapping or form submission response were verified.
- No login, profile, KYC form or live trade controls were submitted or accessed with credentials.

## Reproducibility / evidence

Public pages: [home](https://onramp.money/), [contact](https://onramp.money/contact/), [card](https://onramp.money/crypto-card/), [Bitcoin detail](https://onramp.money/coins/bitcoin), [widget docs](https://docs-widget.onramp.money/onramp). Source technology conclusions are intentionally graded; see [network-analysis.md](./network-analysis.md).
