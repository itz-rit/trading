# Recommended independent API design

This contract is an implementation proposal, not Onramp's private API or a copy of partner docs. Use versioned REST/JSON for user-facing operations; isolate provider-specific APIs behind adapters.

## Public endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/v1/catalog/fiat-currencies` | Public enabled fiat list, scoped by country/region. |
| GET | `/v1/catalog/assets?network=...` | Public assets/networks; paginate and include precision. |
| POST | `/v1/quotes` | Generate short-lived buy/sell quote, requiring side, pair, amount, country and optional payment method. |
| POST | `/v1/transactions` | Create order from valid quote; requires idempotency key and destination/account reference. |
| GET | `/v1/transactions/{transactionId}` | User/tenant-authorized state and next action. |
| POST | `/v1/transactions/{id}/cancel` | Idempotent cancellation request where allowed. |
| POST | `/v1/transactions/{id}/payment-intent` | Request payment method instructions/session after eligibility. |
| GET | `/v1/transactions/{id}/events` | Authorized paginated event history (redacted). |
| POST | `/v1/users` / `/v1/sessions` | Account creation/session; use OIDC or secure session policy. |
| POST | `/v1/kyc/sessions` | Start hosted verification; return short-lived vendor URL. |
| GET | `/v1/kyc/status` | User's own verification state and limits. |
| POST | `/v1/webhooks/payment/{provider}` | Provider ingress, raw body signature validation and durable event insertion. |
| POST | `/v1/partner/webhooks/{tenant}` | Partner notification endpoint is outbound; partners configure an allowlisted destination separately. |

## Example schemas

`POST /v1/quotes` request:

```json
{
  "side": "buy",
  "countryCode": "IN",
  "fiatCurrency": "INR",
  "fiatAmount": "1000.00",
  "assetId": "asset-id",
  "networkId": "network-id",
  "paymentMethod": "configured-method"
}
```

Response: `quoteId`, decimal-string amounts, rate, itemized fees/taxes, `expiresAt`, `priceVersion`, and allowed payment method. The client must display total charge and expected receive quantity before confirming.

`POST /v1/transactions` requires `Idempotency-Key` and `{quoteId, destinationWalletReferenceId, termsVersion}`. Return `202 Accepted` with transaction state and next action, not an assertion of settlement.

## Error contract

Use structured errors: `{code, message, requestId, retryable, fieldErrors?}`. Examples: `QUOTE_EXPIRED`, `PAIR_UNAVAILABLE`, `KYC_REQUIRED`, `LIMIT_EXCEEDED`, `PAYMENT_PENDING`, `TRANSACTION_NOT_CANCELLABLE`, `RATE_LIMITED`. Never reveal internal provider error details or user existence.

## Security and semantics

- Authenticate user endpoints; verify object ownership on each read and mutation.
- Partner credentials use asymmetric signatures or HMAC over method/path/body digest/timestamp/nonce, server-side only; rotate and scope by tenant.
- Every create/cancel uses idempotency; amounts are decimal strings; all timestamps RFC3339 UTC.
- Enforce limits and eligibility again at create, even if quote generated earlier.
- Webhook endpoint verifies signature on raw bytes, dedupes event ID, responds only after durable enqueue. Partner webhook delivery supports event ID, timestamp, signature, bounded retries and replay tooling.
- Do not expose raw KYC documents, payment credentials, provider IDs or sensitive risk signals.
