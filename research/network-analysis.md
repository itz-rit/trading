# Network analysis

## Method and limits

Public marketing pages and public API docs were observed in a browser. Only passive homepage performance-resource entries were read. No credentials were supplied, no transaction endpoints were called, no forms submitted, no API tester used, no private routes enumerated, and no WebSocket probing was performed. `robots.txt` disallows `/main/` and `/app/`; linked public `/main/buy`, `/main/sell`, and `/main/profile` pages were tried but Buy/Sell returned browser load failures and Profile showed only a loading shell.

## Browser-observed first-party requests

| Host | Path | Method / status / request payload | Evidence |
|---|---|---|---|
| `api.onramp.money` | `/onramp/api/v4/common/public/firebaseConfig` | Resource timing proves URL was requested; method, status, payload and response body not exposed in captured Performance entry. Query key `collection` observed; value omitted. | Homepage performance resource entries |
| `api.onramp.money` | `/onramp/api/v2/buy/public/merchantDetails` | Resource timing proves URL was requested; method, status, payload and response body not exposed in captured Performance entry. Query key `appId` observed; value omitted. | Homepage performance resource entries |

These are observed public-page resources only. Do not extrapolate undocumented endpoints from their names. A response-event capture on a later reload returned no API response events, likely because resources were cached or requests did not repeat; thus no status codes were verified from live traffic.

## Publicly documented API routes

### Widget API

- Quote: `POST https://api.onramp.money/onramp/api/v2/common/transaction/quotes`
- Order status: `POST https://api.onramp.money/onramp/api/v2/common/transaction/orderStatus`
- Request signing headers include `x-onramp-apikey`, `x-onramp-timestamp`, `x-onramp-payload`, and `x-onramp-signature`; HMAC-SHA512. Details and sample schema: [api-analysis.md](./api-analysis.md).
- Other named reference operations are in API docs: country/config lookup, price ticker, widget link, merchant orders/intent, webhook setup/resend/test. All exact operation names are in [api-analysis.md](./api-analysis.md).

### WhiteLabel API

- `GET /v2/whiteLabel/public/listSupportedFiat` is explicitly linked in the guide.
- Reference categories published: configuration, customer/KYC/KYB, bank accounts, on/off-ramp, deposits, Scan & Pay, swap, support, webhook config and event webhooks.
- Exact per-operation methods, route paths and payload examples are available in the linked docs behind the docs UI; only the names shown in the navigation were inventoried. No live request attempted.

## Third-party network integrations observed or linked

- Microsoft Clarity JS and tag: `scripts.clarity.ms`, `www.clarity.ms`, `c.clarity.ms`, `g.clarity.ms`.
- Cloudflare Insights: `static.cloudflareinsights.com`.
- Fonts: `fonts.googleapis.com`.
- Coin details embed CoinGecko image URLs in rendered content; Experience directory references CoinMarketCap images.
- External destinations linked: Google Play, Apple App Store, Calendly, Tally, Google Forms, Freshdesk, UptimeRobot, Google Drive, social media and email.
- Payment, KYC, AML screening, liquidity, blockchain RPC/indexer, push, email/SMS and wallet providers are not established by observed live network requests. Privacy/legal pages state vendors are used generically but do not identify their exact operational roles.

## Response, authentication and transport evidence

- HTTP methods/status codes: UNKNOWN for the two live homepage resource entries.
- API docs show signed API key + timestamp + payload + HMAC-SHA512 signature for merchant API operations; not tested live.
- No WebSocket connections were documented or observed.
- No request bodies or personal/financial data were collected. No protected endpoint or credential boundary was bypassed.
- The docs UI shows example `200` response fixtures for quote and order status, but those are static examples, not network responses.

## Reproduction pointers

Public pages: https://onramp.money/ and https://docs-widget.onramp.money/onramp. This is a dated observation only; real API traffic can vary by geo, consent, cache, app configuration, and site release.
