# API analysis

**Scope:** public official docs only; no key/secret entered and no API tester request sent. Published examples are illustrative, not live API responses. Avoid treating documented provider API as an endpoint specification for an independent implementation.

## Official documentation surfaces

- Widget/API docs: https://docs-widget.onramp.money/onramp
- White-label API docs: https://docs-whitelabel.onramp.money/onramp#overview
- Both docs show Production/Test selectors and API Key/Secret input fields. Test support is described as partner/onboarding provisioned; production credentials are not public.

## Widget API reference surfaced in the docs

The API tab lists these resource groups and operations. Exact base path for the first documented operations appears as `https://api.onramp.money/onramp/api/...`; every operation may use a different resource path.

| Group | Documented operations |
|---|---|
| Getting started | GET Current Timestamp; GET All Country Configuration |
| Configuration | POST All Config Mapping; All Chain Mapping; Coin Limits Mapping; Sell Coin Limits; Fiat Limits; Gas Fee Mapping; Price Ticker |
| Transactions | POST Get Quote (Onramp/Offramp); Generate Widget Link; Order Status; Merchant Transaction History |
| Crypto Merchant Widget | POST Create Intent; Create Order; Get Order; Cancel Order; Extend Order Time; Get History |
| Webhooks | POST Set/Update Webhook URL; Resend Webhook; Send Dummy Webhook |

The docs navigation contains many more WhiteLabel operations; names and methods are recorded in [network-analysis.md](./network-analysis.md). The reference pages (not every operation) were examined, so unlisted resource paths, payloads and response types remain to be collected.

## WhiteLabel API reference navigation inventory

The following operation names and methods were visible in the official WhiteLabel API sidebar. This inventory confirms published API surface categories, but **does not claim the exact path, full payload, response, auth behavior, or live availability for each operation**. The clickable docs use section identifiers; do not convert those identifiers into guessed network paths.

| Category | Method and operation names |
|---|---|
| Getting started | GET List Supported Fiat Currencies; GET Current Timestamp |
| Coin/network/fiat configuration | POST All Chain Mapping; POST Coin Limits Mapping; POST All Config Mapping; GET All Country Configuration; GET Payment Methods; POST Price Ticker; GET List All Coins; GET List All Networks |
| User | POST Create User / Get KYC URL; PUT Update Customer Details; POST Get KYC Status; POST Get User Limits; POST Update Client Customer ID |
| KYC submission | POST Get KYC Requirements; POST Submit KYC Details; POST Submit KYC Files; POST Fetch KYC URL; GET Get KYC Info |
| KYB | GET Get KYB Requirements; POST Submit KYB Details; POST Upload KYB Files; POST Get KYB Status |
| Banking | POST Get Bank Widget URL; POST List Fiat Accounts; POST Add Fiat Account; POST Get Bank/Payment Details; POST Get Bank List; GET Get Micro Deposit Data; POST Get Bank Account Status |
| Onramp | POST Get Onramp Quote; POST Create Onramp Transaction; POST Get Onramp Transaction; POST Get User's Onramp Transactions; POST Get All Onramp Transactions; PUT Update Reference ID; PUT Cancel Order |
| Offramp | POST Get Offramp Quote; POST Create Offramp Transaction; POST Get Offramp Transaction; POST Get User's Offramp Transactions; POST Get All Offramp Transactions; POST Update Offramp Transaction Hash |
| Deposit | POST Create Deposit Request; GET Get Deposit Status; GET Get Deposit Balance; GET Get Deposit History |
| Scan & Pay | POST Get Scan & Pay Quote; POST Create Scan & Pay Order; POST Get Scan & Pay Order Status |
| Swap | POST Get Swap Quote; POST Create Swap Transaction; POST Get Swap Transaction History; GET Get Swap Network List |
| Support (marked “Coming soon...” in docs) | POST Create Support Ticket; POST Get Support Ticket; POST Get All Support Tickets |
| Webhook configuration | POST Set/Update Webhook URL |
| Documented webhook event schemas | KYC status, KYB status, Onramp transaction update, Offramp transaction update, Swap transaction update, Scan & Pay order update, virtual account update, fiat account added |

The docs navigation showed these operations behind an API reference UI, with a credential box and “Try It” pane. No key was entered and no request executed. WhiteLabel overview explicitly says partner account enablement can restrict operations and pair/limits; the presence of a reference entry is not a guarantee of authorization.

### Verified published quote contract

- `POST https://api.onramp.money/onramp/api/v2/common/transaction/quotes`
- Required headers: `Content-Type: application/json`, `x-onramp-apikey`, `x-onramp-timestamp` (Unix milliseconds), `x-onramp-payload` (Base64 JSON binding body and timestamp), `x-onramp-signature` (HMAC-SHA512).
- Body: `type` (1 onramp or 2 offramp), coin selector (`coinCode` preferred over `coinId`), network selector (`network` preferred over `chainId`), fiat selector (`countryCode` preferred over `fiatType`); `fiatAmount` for onramp, `quantity` for offramp.
- Response sample in docs has `status`, `code`, and `data` with `rate`, `quantity`, `onrampFee`, `clientFee`, `gatewayFee`, `gasFee`. India off-ramp may include `tdsFee`. This is a documentation sample with example status 200; it is not a request executed during this investigation.

### Verified published status contract

- `POST https://api.onramp.money/onramp/api/v2/common/transaction/orderStatus`
- Body: required `orderId`, `type` (1/2).
- Response sample: `{status:1, code:200, data:{orderStatus:4}}`.
- Docs explicitly state top-level API `status` signals API success, not transaction completion; interpret operation-specific status fields and reconcile.

## WhiteLabel API documented workflow

The WhiteLabel guide says to:

1. Confirm account-enabled countries, methods and asset/network pairs.
2. `GET /v2/whiteLabel/public/listSupportedFiat` for current Buy/Sell fiat lists; availability in a general list does not guarantee account/pair eligibility.
3. Create/resume customer; retain `customerId` and partner `clientCustomerId`; open hosted KYC URL.
4. Check KYC status and limits, request a quote, create order after confirmation.
5. Show order payment instructions/expiry; consume signed notifications and reconcile through transaction API.

Guide warns that Sell, Swap and banking eligibility differ from Buy and must not be reverse-engineered by symmetry. Exact base URL, complete payload schemas and response structures require partner-enabled docs/API reference and were not reconstructed from this overview.

## Auth, status and webhook

- Widget API docs publish HMAC-SHA512 request signing and say merchant secrets stay server-side. The API key is sent in `x-onramp-apikey`; request body and timestamp are bound in a Base64 payload header; a signature header is required.
- White-label docs describe request signing and signed notifications; configured webhook operations are present in both references.
- Exact webhook signature verification canonicalization, retry schedule, delivery ordering, and status enum meanings were not completely extracted. Treat these as integration blockers until the full guide and partner contract are verified.

## API gaps

- No public unauthenticated success/status or failure response was captured.
- No WebSocket URL or public streaming contract was found.
- No API auth requirements/status codes were tested against the live API.
- No customer, quote, order, card, payout or KYC records were created.
- Rate limits, idempotency key semantics, pagination, error shape, expiry guarantees and refund endpoints remain UNKNOWN unless specified in full partner docs.

For observed API resource names and public website resources, see [network-analysis.md](./network-analysis.md); for a separate, recommended API contract, see [api-design.md](../architecture/api-design.md).
