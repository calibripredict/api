# Errors

Calibri uses conventional HTTP status codes, plus a machine-readable **dot-coded** error string in the body.

## HTTP status codes

| Code | Reason                | Description                                                            |
| ---- | --------------------- | ---------------------------------------------------------------------- |
| 400  | Bad Request           | Your request is invalid.                                               |
| 401  | Unauthorized          | Apikey / secret / HMAC signature incorrect, or session missing/expired |
| 403  | Forbidden             | You are authenticated, but unauthorized to access this endpoint.       |
| 404  | Not Found             | Invalid endpoint or resource.                                          |
| 405  | Method Not Allowed    | Invalid method for endpoint eg POST instead of GET.                    |
| 422  | Unprocessible Entity  | The server understood the request, but the data provided is incorrect. |
| 429  | Too Many Requests     | You're sending too many requests too quickly. Slow down!               |
| 500  | Internal Server Error | We had a problem with our server. Try again later.                     |
| 503  | Service Unavailable   | We're temporarily offline for maintenance. Please try again later.     |

## Error body

Errors carry a machine-readable **code** array in the body. Match on the code, not the HTTP status or human text:

```json
{ "errors": ["market.order.insufficient_balance"] }
```

Codes are namespaced by domain (`market.order.*`, `public.*`, `account.*`, `identity.*`, `prediction.*`). The catalog below lists the codes you are most likely to encounter as an integrator; new codes may be added over time, so treat an unknown code as a generic failure of its HTTP class.

## Trading &amp; orders (pythia)

| Code | Typical status | Meaning |
| ---- | -------------- | ------- |
| `market.order.invalid_side` | 422 | `side` must be `yes` or `no` |
| `market.order.invalid_ord_type` | 422 | `ord_type` must be `limit` or `market` |
| `market.order.invalid_price` | 422 | Price outside `0.01`–`0.99` |
| `market.order.price_too_high` / `market.order.price_too_low` | 422 | Price beyond the market's allowed band |
| `market.order.invalid_volume` | 422 | Volume missing or malformed |
| `market.order.amount_too_small` / `market.order.amount_too_large` | 422 | Order size below/above market limits |
| `market.order.missing_price` / `market.order.missing_volume` / `market.order.missing_market` | 422 | Required field absent |
| `market.order.insufficient_balance` | 422 | Not enough collateral in the relevant pool |
| `market.order.post_only_would_match` | 422 | A `post_only` order would have taken liquidity |
| `market.order.account_not_active` | 403 | Account is not in an active state |
| `market.order.kyc_required` | 403 | KYC level below the market's minimum |
| `market.order.cannot_cancel` | 422 | Order is already terminal / fully matched |
| `market.order.not_found` | 404 | Order does not exist or isn't yours |
| `market.market.doesnt_exist` / `public.market.doesnt_exist` | 404 | Unknown market |
| `market.engine.not_found` / `market.order.engine.not_found` | 404 | Market engine unavailable |
| `market.order.insufficient_market_liquidity` | 422 | Market order can't be filled to the requested size |
| `market.order.spend_amount_*` | 422 | Misuse of `spend_amount` / `max_spend` / `use_max_available` (market orders only, mutually exclusive with volume) |
| `public.k_line.invalid_period` / `public.k_line.non_integer_period` | 400 | Bad k-line `period` |
| `prediction.event.not_found` | 404 | Unknown event slug |
| `prediction.contract.not_voidable` | 422 | Contract cannot be voided |
| `auth.required` | 401 | Authentication required |
| `server.error` | 500 | Unexpected server error |

## Self-custody — Safe, relay &amp; session keys (atlas)

| Code | Typical status | Meaning |
| ---- | -------------- | ------- |
| `Market is not CTF-registered` | 404 | No on-chain condition exists for this market yet |
| `signed_order with signature is required` | 422 | The order was posted without a `signed_order` |
| `Member safe is not settlement-ready` | 422 | Approvals outstanding — relay `safe_setup.calls` first |
| `signed_order maker is not a Safe registered to this member` | 422 | The `maker` is not your Safe |
| `signed_order signature does not match the signer` | 422 | The signature does not verify |
| `Your trading key has expired or been revoked — approve with your passkey` | 422 | The [session key](#session-trading-keys) grant is no longer valid |
| `safe does not belong to this member` | 400 | The relayed Safe is not yours |
| `Session keys are not enabled` | 400 | This deployment has no session-key contracts |
| `Session keys require a passkey wallet` | 400 | The member has no passkey wallet |

<aside class="notice">
There are no deposit, withdrawal, or beneficiary error codes: Calibri holds no balance for you, so funding and withdrawal are on-chain actions on your own Safe rather than API calls.
</aside>

## Identity &amp; sessions (persona)

| Code | Typical status | Meaning |
| ---- | -------------- | ------- |
| `identity.session.invalid_params` | 401 | Wrong email / password |
| `identity.session.missing_otp` | 401 | 2FA code required |
| `identity.session.invalid_otp` | 401 | 2FA code incorrect |
| `identity.session.otp_rate_limited` | 429 | Too many 2FA attempts |
| `identity.wallet.already_linked` | 409 | Wallet already linked to this account |
| `identity.wallet.account_already_linked` | 409 | Wallet already linked to a different account |

## Signed (non-custodial) orders (atlas)

Signed-order rejections are returned as `422` with a descriptive message, e.g. `signed_order with signature is required for non-custodial orders`, `Member safe is not settlement-ready`, or `signed_order signature does not match the signer`. See [Place signed order](#place-signed-order) for the full server-side validation list.
