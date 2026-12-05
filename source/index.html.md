---
title: Calibri API Documentation

# language_tabs: # must be one of https://git.io/vQNgJ
#   - shell

toc_footers:
  - <a href="https://calibri.io" target="_blank">Calibri</a>

includes:
  - errors

search: true

code_clipboard: true
---

# Introduction

Welcome to the Calibri API Documentation. Calibri is a **binary prediction-market exchange**: each market resolves to one of two outcomes, **YES** or **NO**, and prices are probabilities between `0.01` and `0.99` where **YES + NO = 1.00**. You trade outcome contracts on a single combined order book; at settlement the winning side pays the full `1.00` per contract and the losing side `0.00`. The platform fee is charged **once, at trade time** — settlement (and on-chain redemption) pay the full `1.00` per winning contract, with no further fee.

The data model is **events → markets → contracts**: an *event* is the real-world question, a *market* is its tradable YES/NO book, and a matched buy/sell becomes a *contract* held to settlement.

**Calibri is fully self-custodial.** There is no deposit into Calibri's custody
and no operator-held balance. Your USDC lives in **your own 1-of-1 Gnosis Safe**
on-chain, every order is an **EIP-712 signature you produce**, and settlement is
enforced by the on-chain Conditional Tokens contracts. Calibri can never move
your funds — it can only match orders you have cryptographically signed.

Use this API to browse events and markets, place and cancel signed orders, view
your positions and contracts, and stream order-book and account updates over
WebSocket. Start at [Self-custodial trading](#self-custodial-trading).

<aside class="notice">
A custodial mode — where Calibri holds your funds and orders need no signature — is <strong>not offered</strong>. If that changes, it will be documented here.
</aside>

🚀 Looking for features we haven't added yet? <a href="https://support.calibri.io/contact" target="_blank">Reach out to us</a>


# Getting started

The API suite consists of public and private endpoints. Private endpoints require your requests to be signed for authentication. In order to sign your requests, you will need to create and API key and secret, and have 2FA enabled:

1. Sign into your account <a href="https://calibri.io" target="_blank">Calibri</a>
2. Head to the <strong>Profile</strong> page by clicking the profile icon at the top right
3. Enable 2FA
4. Create a new API key
5. Save your new API key and Secret and do not share it with anyone

Use your API key and secret to sign your requests for all private endpoints. (Public endpoints do not require authentication)

All private requests use the following base URLs:

- Base url REST: `https://calibri.io/api/v2/atlas`
- Base url Websocket: `wss://calibri.io/api/v2/websocket`

For identity and session management (sign-in):

- Base url: `https://calibri.io/api/v2/persona`

# Authentication

There are **two ways** to authenticate a private request, and they map to two kinds of caller:

- **API key (HMAC signing)** — for server-to-server integrations and bots. You mint an API key + secret and sign every request with an HMAC-SHA256 header trio. This is the path documented immediately below.
- **Session (cookie + CSRF)** — for browser / wallet clients. You log in through the [Identity & Sessions](#identity-sessions) endpoints (email + password, social, or Sign-In-With-Ethereum) and receive an HTTP-only session cookie. Subsequent requests are authenticated by that cookie; unsafe methods also carry a `csrf_token`.

Both paths resolve to the **same member identity** downstream. The gateway validates the credential (HMAC signature or session), then forwards a trusted, short-lived JWT to the engine and orchestrator on the internal network — so the engine and the orchestrator see the same authenticated member regardless of which path you used.

Authentication proves **who you are**. It does not authorise the movement of any funds: every order additionally carries your own [EIP-712 signature](#place-signed-order), and every transfer out of your Safe is a transaction you sign. A compromised API key or session can therefore read your account, but cannot spend from your Safe.

Public endpoints require no authentication.

## API-key (HMAC) authentication

> Authentication:

```javascript
// sign.js — the signature covers the REQUEST, not just the credential.

const crypto = require("crypto");
const apiKey = "123456...";
const secret = "ABCDEF...";

// path = the request target EXACTLY as you send it, query string included.
// body = the raw request body bytes, byte-for-byte; "" for GET/DELETE.
module.exports = (method, path, body = "") => {
  const nonce = String(Date.now());
  const message = nonce + apiKey + method.toUpperCase() + path + body;
  const signature = crypto
    .createHmac("sha256", secret)
    .update(message)
    .digest("hex");

  return {
    "Content-Type": "application/json;charset=utf-8",
    "X-Auth-Apikey": apiKey,
    "X-Auth-Nonce": nonce,
    "X-Auth-Signature": signature,
  };
};
```

> Example — the exact string signed for a POST:

```text
1700000000000abc123POST/api/v2/atlas/account/orders{"market":"1","side":"yes"}
└─ nonce ────┘└ kid ┘└ M ┘└─ path (query included) ─────────────┘└─ raw body ───────────┘
```

<aside class="notice">
Ensure you have <strong>Enabled 2FA</strong> and <strong>Created your API key</strong>.
</aside>

To securely access the private endpoints, each request requires authentication headers.

Generate a new signature for each new request, and add these headers to the request.

1. <strong>X-Auth-Nonce</strong>: Current timestamp in milliseconds UTC time.
2. <strong>X-Auth-Apikey</strong>: Your API key
3. <strong>X-Auth-Signature</strong>: HMAC-SHA256 of the canonical message below, keyed with your API secret, hex-encoded.

### The canonical message

```
nonce + apiKey + METHOD + path + body
```

Concatenated with **no separators**. Each part is exact:

| Part      | Rule |
| --------- | ---- |
| `nonce`   | The same value you send in `X-Auth-Nonce` — Unix milliseconds, as a decimal string |
| `apiKey`  | The same value you send in `X-Auth-Apikey` |
| `METHOD`  | HTTP method, **upper-cased** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| `path`    | The request target **exactly as sent**, including the leading `/`, the full `/api/v2/...` prefix, and the **query string** if there is one. Not URL-normalised, not stripped |
| `body`    | The raw request body, byte-for-byte identical to what you transmit. The **empty string** for `GET`/`DELETE` and any bodyless request |

Because the query string and body are covered, one signature authorises exactly
**one** request: it cannot be replayed against a different path, a different
method, a different `limit=`, or different body contents.

<aside class="warning">
<strong>This replaced an older scheme.</strong> Signatures used to cover only <code>nonce + apiKey</code>. Keys signing the old way are still accepted during migration, and every such request is logged so the remaining clients can be chased down — but the legacy form <strong>will be switched off</strong>. Update your signing now.
</aside>

<aside class="notice">
Sign the body you actually send. If your HTTP client re-serialises JSON (reordering keys, changing whitespace) after you compute the signature, the signature will not match. Build the body string first, sign that string, and transmit it verbatim.
</aside>

## Session authentication (cookie + CSRF)

> Log in, then reuse the session cookie:

```shell
# 1. Log in — the response Set-Cookie header holds your session
curl -X POST https://calibri.io/api/v2/persona/identity/sessions \
  -c cookies.txt -H 'content-type: application/json' \
  -d '{"email":"user@example.com","password":"••••••••"}'
# → 201 { "uid": "IDABC123", ..., "csrf_token": "9f2c…" }

# 2. Reuse the cookie on any private request
curl https://calibri.io/api/v2/atlas/account/balances -b cookies.txt

# 3. Unsafe methods (POST/PUT/PATCH/DELETE) also send the CSRF token
curl -X POST https://calibri.io/api/v2/atlas/account/orders \
  -b cookies.txt -H 'content-type: application/json' \
  -H 'X-CSRF-Token: 9f2c…' -d '{ ... }'
```

Browser and wallet clients authenticate with a **session** rather than an API key:

1. **Log in** via one of the [Identity & Sessions](#identity-sessions) endpoints — email + password, social, or Sign-In-With-Ethereum. On success the server sets an **HTTP-only session cookie** and returns a **`csrf_token`** in the body.
2. **Send the cookie** on every subsequent request (browsers do this automatically; server-side clients persist and replay it, e.g. `curl -b cookies.txt`).
3. **Include the CSRF token** on state-changing requests (`POST`/`PUT`/`PATCH`/`DELETE`) via the `X-CSRF-Token` header. Safe `GET` requests need only the cookie.
4. **Log out** with `DELETE /api/v2/persona/identity/sessions` to invalidate the session.

<aside class="notice">
Use <strong>API-key (HMAC)</strong> for automated integrations and <strong>sessions</strong> for interactive/browser and wallet clients. You do not need both for a given request — either credential authenticates it.
</aside>

# Example using Authentication

## <span class="request-type__get">GET</span> Account balances

> Send the authenticated request — the same `method` and `path` go into the signature and into the call:

```javascript
// getBalances.js
const axios = require("axios");
const sign = require("./sign");

getBalances = async () => {
  const baseUrl = "https://calibri.io";
  const method = "GET";
  const path = `/api/v2/atlas/account/balances?nonzero=true`;
  const headers = sign(method, path); // no body on a GET

  try {
    const results = await axios({ method, url: `${baseUrl}${path}`, headers });
    console.log(JSON.stringify(results.data, undefined, 2));
  } catch (err) {
    console.log(err);
  }
};
```

> A POST signs the body it sends, verbatim:

```javascript
// placeOrder.js
const axios = require("axios");
const sign = require("./sign");

placeOrder = async () => {
  const baseUrl = "https://calibri.io";
  const method = "POST";
  const path = `/api/v2/atlas/account/orders`;

  // Serialise ONCE, sign that exact string, and send that exact string.
  const body = JSON.stringify({
    market: "12",
    side: "yes",
    ord_type: "limit",
    price: "0.60",
    volume: "100",
    signed_order: { /* … see Place signed order … */ },
  });

  const headers = sign(method, path, body);
  const results = await axios({
    method,
    url: `${baseUrl}${path}`,
    headers,
    data: body,
  });
  console.log(results.data);
};
```

> Account balances response:

```json
[
  {
    "currency": "usdc",
    "balance": "0",
    "locked": "0",
    "balance_safe": "1250.00",
    "locked_safe": "60.00"
  }
]
```

`https://calibri.io/api/v2/atlas/account/balances`

Returns your balances per currency. The fields that matter are **`balance_safe`**
(available) and **`locked_safe`** (reserved by resting orders) — the off-chain
**mirror** of the USDC held in your own on-chain Safe.

`balance` and `locked` are the operator-held pool. Calibri does not operate
one, so they are **always `"0"`**; they remain on the row for schema
stability. See [Balances](#balances).

<aside class="warning">
<code>balance_safe</code> is a <strong>mirror</strong>, not the authority. Your Safe's on-chain USDC balance is. Settlement pulls real collateral from the Safe, so the Safe must actually hold the funds.
</aside>

# Identity & Sessions

Account identity, login/logout, and KYC live in the **persona** service. All paths below are prefixed with the persona base URL:

- Base URL: `https://calibri.io/api/v2/persona`

Responses are plain JSON objects (no envelope). Errors are returned as `{ "errors": ["<code>"] }` (see [Error codes](#errors)). A successful login/signup sets an HTTP-only **session cookie** and returns a **`csrf_token`**; send that cookie on later requests and the token via `X-CSRF-Token` on unsafe methods (see [Session authentication](#session-authentication-cookie-csrf)).

## <span class="request-type__post">POST</span> Register

`POST /api/v2/persona/identity/users`

> Body

```json
{
  "entity_type": "individual",
  "email": "user@example.com",
  "password": "••••••••",
  "refid": "R4NDOM"
}
```

### Description

Create a new account. `refid` (a referral code) is optional. On success an email-verification code is issued; confirm it with [Confirm email](#confirm-email). Returns the newly created user object.

### Parameters

| Name        | Type   | Description                                     | Required |
| ----------- | ------ | ----------------------------------------------- | -------- |
| entity_type | string | `individual` (default) or `business`            | No       |
| email       | string | Account email                                   | Yes      |
| password    | string | Account password                                | Yes      |
| refid       | string | Referral code of the referrer                   | No       |
| data        | object | Optional signup metadata                        | No       |

### Responses

| Code | Meaning |
| ---- | ------- |
| 201  | Account created |
| 422  | Validation error (email taken, weak password, …) |

## <span class="request-type__post">POST</span> Log in (email + password)

`POST /api/v2/persona/identity/sessions`

> Body

```json
{
  "email": "user@example.com",
  "password": "••••••••",
  "otp_code": "123456"
}
```

> Response

```json
{
  "id": 42,
  "uid": "IDABC123",
  "email": "user@example.com",
  "role": "member",
  "level": 3,
  "state": "active",
  "otp": false,
  "entity_type": "individual",
  "wallet_address": null,
  "referral_code": "R4NDOM",
  "referral_link": "https://calibri.io/r/R4NDOM",
  "can_change_password": true,
  "can_link_wallet": true,
  "labels": [],
  "phones": [],
  "profiles": [],
  "csrf_token": "9f2c…"
}
```

### Description

Authenticate with email and password. If the account has 2FA enabled, `otp_code` is required. On success a session cookie is set and the full user object (with `csrf_token`) is returned.

### Parameters

| Name             | Type   | Description                                    | Required |
| ---------------- | ------ | ---------------------------------------------- | -------- |
| email            | string | Account email                                  | Yes      |
| password         | string | Account password                               | Yes      |
| otp_code         | string | 6-digit 2FA code (when 2FA is enabled)         | 2FA      |
| captcha_response | string | Captcha token (when captcha is enforced)       | No       |

### Responses

| Code | Meaning |
| ---- | ------- |
| 201  | Logged in; session cookie set |
| 401  | `identity.session.invalid_params`, `identity.session.missing_otp`, or `identity.session.invalid_otp` |
| 429  | `identity.session.otp_rate_limited` |

## <span class="request-type__post">POST</span> Log in (social)

`POST /api/v2/persona/identity/sessions/social`

### Description

Exchange a Google or Apple identity token for a Calibri session. Body carries the provider token; on success a session cookie is set and the user object returned (same shape as email login). New social users are created on first login.

## <span class="request-type__post">POST</span> Sign in with Ethereum — nonce

`POST /api/v2/persona/identity/sessions/web3/nonce`

> Body

```json
{ "address": "0xE1188438C85C98aADFf1a88f97764E607B4978C3" }
```

> Response

```json
{ "nonce": "9f2c8b1a…" }
```

### Description

Step 1 of Sign-In-With-Ethereum (SIWE / EIP-4361). Pass your wallet address; receive a one-time `nonce` to embed in the SIWE message you sign in step 2. A temporary cookie is set to bind the nonce to your session.

## <span class="request-type__post">POST</span> Sign in with Ethereum — login

`POST /api/v2/persona/identity/sessions/web3`

> Body

```json
{
  "message": "<EIP-4361 message containing the nonce>",
  "signature": "0x<siwe signature>",
  "referral_code": "R4NDOM"
}
```

> Response

```json
{
  "id": 87,
  "uid": "CC4BF46C",
  "email": "0xe118…@wallet.calibri",
  "wallet_address": "0xE1188438C85C98aADFf1a88f97764E607B4978C3",
  "state": "active",
  "level": 1,
  "is_new_user": true,
  "csrf_token": "9f2c…"
}
```

### Description

Step 2 of SIWE. Submit the signed EIP-4361 `message` and its `signature`. If no account exists for the recovered wallet address, one is created (`is_new_user: true`) and `referral_code` is applied. On success a session cookie is set. `otp_code` is required if the wallet-linked account has 2FA enabled. This is the entry point for [self-custodial trading](#self-custodial-trading).

### Parameters

| Name          | Type   | Description                                   | Required |
| ------------- | ------ | --------------------------------------------- | -------- |
| message       | string | The EIP-4361 message (must contain the nonce) | Yes      |
| signature     | string | Wallet signature over `message`               | Yes      |
| referral_code | string | Referral code (new users only)                | No       |
| otp_code      | string | 6-digit 2FA code (when enabled)               | 2FA      |

## <span class="request-type__delete">DELETE</span> Log out

`DELETE /api/v2/persona/identity/sessions`

### Description

Invalidate the current session and clear the session cookie. Requires the session cookie (and CSRF token).

## <span class="request-type__get">GET</span> Current user &amp; KYC status

`GET /api/v2/persona/resource/users/me`

> Response

```json
{
  "id": 42,
  "uid": "IDABC123",
  "email": "user@example.com",
  "level": 3,
  "state": "active",
  "entity_type": "individual",
  "wallet_address": "0xE118…",
  "can_change_password": true,
  "can_link_wallet": false,
  "labels": [],
  "kyc": {
    "email":    { "status": "verified",  "position": 1 },
    "phone":    { "status": "available", "position": 2 },
    "profile":  { "status": "pending",   "position": 3 },
    "pep":      { "status": "available", "position": 6 },
    "document": { "status": "available", "position": 7 }
  }
}
```

### Description

The authenticated user, including a **`kyc` map** describing each verification step and its status. `level` is the aggregate KYC level that gates trading and withdrawal actions. Each `kyc.<item>.status` is one of `required`, `available`, `pending`, `verified`, `rejected`, or `not_available`.

## <span class="request-type__get">GET</span> KYC profile

`GET /api/v2/persona/resource/profiles/me`

### Description

Returns an array of the member's KYC profile records. Each profile carries `first_name`, `last_name`, `dob`, `address`, `postcode`, `city`, `country`, `state`, `metadata`, `source_of_funds`, `occupation`, `created_at`, and `updated_at`.

## <span class="request-type__post">POST</span> Submit / update KYC profile

`POST /api/v2/persona/resource/profiles`<br/>
`PUT /api/v2/persona/resource/profiles`

### Description

Create or update your KYC profile. All profile fields are optional individually; send `"confirm": true` to submit the profile for verification (which moves the `profile` KYC item to `pending`). Document, phone, and PEP steps are handled by their own `resource/documents`, `resource/phones`, and `resource/pep_checks` endpoints.

## <span class="request-type__post">POST</span> Link wallet

`POST /api/v2/persona/resource/users/wallet`

> Body

```json
{ "message": "<EIP-4361 message>", "signature": "0x<siwe signature>" }
```

> Response

```json
{ "wallet_address": "0xE1188438C85C98aADFf1a88f97764E607B4978C3" }
```

### Description

Link a self-custody wallet to an existing (email) account via SIWE. The linked wallet becomes the owner of your Safe and the signer on your orders.

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Wallet linked |
| 409  | `identity.wallet.already_linked` / `identity.wallet.account_already_linked` |

## <span class="request-type__put">PUT</span> Change password

`PUT /api/v2/persona/resource/users/password`

> Body

```json
{ "old_password": "••••••••", "new_password": "••••••••••" }
```

> Response

```json
{ "message": "Password updated successfully" }
```

## <span class="request-type__post">POST</span> Password reset

`POST /api/v2/persona/identity/users/password/generate_code`<br/>
`POST /api/v2/persona/identity/users/password/confirm_code`

### Description

Forgotten-password flow. `generate_code` (body `{ "email" }`) emails a reset code; `confirm_code` (body `{ "reset_password_code", "password", "confirm_password" }`) sets the new password. Both are open (no session).

## <span class="request-type__post">POST</span> Confirm email

`POST /api/v2/persona/identity/users/email/generate_code`<br/>
`POST /api/v2/persona/identity/users/email/confirm_code`

### Description

Email-verification flow. `generate_code` (re)sends the verification code to the account email; `confirm_code` (body `{ "confirmation_code" }`) marks the email verified, advancing the `email` KYC item to `verified`.

# Prediction Markets

Calibri's prediction-market endpoints. The model is **events → markets → contracts**:

- An **event** is the real-world question (e.g. *"Will X happen by date Y?"*) and carries one or more markets.
- A **market** is the tradable book for one binary outcome pair (**YES / NO**). Prices are probabilities in `[0.01, 0.99]`; **YES + NO = 1.00**. Volume is denominated in *contracts*; each winning contract settles to the full `1.00` of the quote currency (USDC), each losing contract to `0.00`. The platform fee is taken once at trade time, not at settlement.
- A **contract** is a matched position (a YES holder vs a NO holder) held until the event resolves.

**Maker rebate:** the resting (maker) side of a matched trade earns a rebate — a percentage of the taker fee — credited automatically at settlement.

Public endpoints need no authentication. Order placement and account data require [authentication](#authentication) (API key or session).

- Public base URL: `https://calibri.io/api/v2/pythia/public`
- Trading base URL: `https://calibri.io/api/v2/pythia`
- Account base URL: `https://calibri.io/api/v2/atlas/account`

### Caching

Every public market-data route sends a `Cache-Control` header, so a shared
cache or CDN may serve it. Treat these as the freshness contract:

| Route class | Header |
| ----------- | ------ |
| Browse — events, markets, tags, series, leaderboard, activity | `public, max-age=15, stale-while-revalidate=30` |
| Live market data — order book, depth, ticker, tickers, k-line, recent contracts | `public, max-age=5, stale-while-revalidate=10` |
| [Asset history](#asset-price-history) over a **closed** range | `public, max-age=31536000, immutable` |
| [Asset history](#asset-price-history) over a range running up to now | `public, max-age=5, stale-while-revalidate=10` |
| Any non-`200` response | `no-store` |

Authenticated routes are never marked `public`. For a live view of an open
market, use the [WebSocket](#websocket) rather than polling inside the TTL.

## How trading works here

Every order on Calibri is self-custodial. In summary:

| | |
| --- | --- |
| **Custody of funds** | Your own 1-of-1 Gnosis Safe on-chain (USDC); withdrawable even if the operator is down |
| **Balances** | `balance_safe` (available) / `locked_safe` (reserved) on the [balances endpoint](#all-balances) |
| **Placing orders** | An [EIP-712-signed order](#place-signed-order) to `POST /api/v2/atlas/account/orders`; atlas validates the signature and relays it to the engine |
| **Order collateral** | Locks `locked_safe` — the mirror of your on-chain Safe USDC — plus a [taker-fee reserve](#the-fee-is-reserved-when-you-place-not-when-you-fill) |
| **Contracts** | Each leg is stamped `custody: "self"`; `settlement_status` carries the on-chain mint badge |
| **Settlement** | On-chain: a complete set of outcome tokens is minted from the collateral both legs provide |
| **Wins / payout** | **Not auto-paid** — you [redeem payouts](#redeeming-payouts) yourself; USDC lands in your Safe, then you move it out whenever you like |
| **Fees** | Taker fee at trade time, pulled on-chain from your Safe at settlement. No settlement or redemption fee |
| **Gas** | None for you — the operator relays every Safe transaction (deploy, approvals, settlement, redeem) and pays the gas; you only ever sign |

See [Self-custodial trading](#self-custodial-trading) for the full flow.

## <span class="request-type__get">GET</span> List events

`GET /api/v2/pythia/public/events`

> Response

```json
[
  {
    "id": 12,
    "slug": "will-x-happen",
    "title": "Will X happen by 2027?",
    "description": "…",
    "category": "politics",
    "image_url": "https://…",
    "status": "active",
    "featured": true,
    "outcome_structure": "one_winner",
    "display_type": "probability",
    "created_at": "2026-06-01T00:00:00Z",
    "effective_taker_fee_rate_bps": 100,
    "series": { "id": 4, "slug": "atp", "title": "ATP Tour", "frequency": "daily", "generated": false },
    "tags": [ { "id": 9, "slug": "wimbledon", "label": "Wimbledon" } ],
    "markets": [
      {
        "id": 34,
        "event_id": 12,
        "title": "Will X happen?",
        "description": "…",
        "rules": "…",
        "category": "politics",
        "quote_currency": "usdc",
        "image_url": null,
        "status": "active",
        "result": null,
        "resolution_source": "https://…",
        "open_at": "2026-06-01T00:00:00Z",
        "close_at": "2027-01-01T00:00:00Z",
        "determination_at": "2027-01-01T06:00:00Z",
        "outcome_labels": ["Yes", "No"],
        "group_item_title": "Atlanta Hawks",
        "event_rank": 1,
        "event_slug": "will-x-happen",
        "event_title": "Will X happen by 2027?",
        "ctf_yes_token_id": "713…",
        "ctf_no_token_id": "451…",
        "settlement_fee_rate": "0.00",
        "market_id": "will-x-happen"
      }
    ]
  }
]
```

### Description

Returns the catalogue of events, each enriched with its child markets. An event carries its title, slug, category, `status` (see [Market & event lifecycle](#market-event-lifecycle)), and `effective_taker_fee_rate_bps` (the resolved taker-fee rate in basis points — see [Fees](#fees)). Each child market carries per-market aggregates (last price / best bid-ask / 24h volume) sourced from the live ticker and order book, plus the full market metadata described under [Market fields](#market-fields).

### Grouping: series vs tags

Two different things, and they are not interchangeable:

- **`series`** — the **feed** the event came from (a rolling five-minute BTC market, an ATP season). **At most one** per event, and usually **absent** entirely: a one-off question has no feed behind it. `frequency` is how often the feed produces events; `generated` is `true` when the platform mints each window from one template, i.e. every window asks the **same** question.
- **`tags`** — the editorial **shelves** the event sits on. **Many** per event, always present (possibly `[]`), and deliberately not taxonomic: one `wimbledon` tag can collect the winner race and every individual match, which share no series.

<aside class="notice">
<strong>Rolling series collapse.</strong> A generated series (or a sub-daily one) publishes many near-identical events — 288 a day for a five-minute feed — so the browse list returns it as a <strong>single</strong> entry. To expand it and get every window, ask for the feed by name: <code>?series=&lt;slug&gt;</code>. Filtering by series is a drill-in and is never collapsed.
</aside>

### Display shape

| Field | Values | Meaning |
| ----- | ------ | ------- |
| `outcome_structure` | `independent` (default), `one_winner`, `ladder` | How the event's markets relate. `one_winner`: at most one market resolves YES, prices sum to ~100%. `ladder`: nested thresholds over one variable, several legs may resolve YES together, ordered by `event_rank`. Display and validation only — no collateral netting is implemented |
| `display_type` | `probability` (default), `price_feed` | Which chart source to draw: the markets' own YES probability, or an underlying price feed with a reference line |
| `price_feed` | object, omitted when unset | `{source, symbol, reference_price}` for the `price_feed` layout. Passed through opaquely. Its `symbol` is the key for the [asset history endpoints](#asset-price-history) |

### Parameters

| Name        | In    | Description                                                                 | Required |
| ----------- | ----- | --------------------------------------------------------------------------- | -------- |
| category    | query | Filter by category                                                          | No       |
| status      | query | Filter by event status. `resolved` covers `determined` + `settled`          | No       |
| tag         | query | Filter to one tag slug                                                      | No       |
| series      | query | Filter to one series slug — **expands** that series' windows (no collapsing) | No       |
| sort        | query | Sort order (e.g. `newest`, by volume / close time)                          | No       |
| reverse     | query | Reverse the sort (`true` / `false`)                                         | No       |
| market_sort | query | Order of the `markets[]` array within each event                            | No       |
| limit       | query | Page size, applied **after** rolling-series collapse                        | No       |

## <span class="request-type__get">GET</span> Tags

`GET /api/v2/pythia/public/tags`

> Response

```json
[
  { "id": 9, "slug": "wimbledon", "label": "Wimbledon", "event_count": 41 }
]
```

### Description

Every tag that currently has at least one **active** event on it, with its event count, busiest first (ties break alphabetically by label). Derived from the live event cache, so an empty shelf never appears. Use it to build a hub/browse navigation, then drill in with [`/public/events?tag=<slug>`](#list-events).

## <span class="request-type__get">GET</span> Series

`GET /api/v2/pythia/public/series`

> Response

```json
[
  {
    "id": 4,
    "slug": "btc-up-down-5m",
    "title": "Bitcoin 5-minute",
    "frequency": "five_minutely",
    "generated": true,
    "event_count": 288
  }
]
```

### Description

Every series currently backing at least one active event, with its event count, busiest first. Same derivation as [Tags](#tags). Drill in with [`/public/events?series=<slug>`](#list-events), which returns the individual windows rather than the collapsed card.

## <span class="request-type__get">GET</span> Event by slug

`GET /api/v2/pythia/public/events/{slug}`

### Description

Returns a single **event** with its markets by slug — the same enriched object as one element of [List events](#list-events), not wrapped in an array.

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Event returned |
| 404  | `prediction.event.not_found` |

## <span class="request-type__get">GET</span> List markets

`GET /api/v2/pythia/public/markets`

### Description

Every market as a flat list. **The list and the detail return the same object** — both are rendered by one payload builder, so a client can build an order (including a [signed](#place-signed-order) one) straight from the list without a per-market follow-up call. See [Market fields](#market-fields).

Previously this route returned only ten trading-config fields; it now returns the full market metadata. The old fields (`name`, `base_unit`, `quote_unit`, `min_price`, `max_price`, `min_amount`, `amount_precision`, `price_precision`) are still present for markets the engine is actively trading, and are absent for settled markets, which the engine no longer holds.

### Parameters

| Name       | In    | Description                                                                         | Required |
| ---------- | ----- | ------------------------------------------------------------------------------------ | -------- |
| status     | query | Filter on the published status below. `resolved` covers `determined` + `settled`; `all` (or omitted) returns everything | No |
| base_unit  | query | Filter by base unit                                                                 | No       |
| quote_unit | query | Filter by quote unit                                                                | No       |
| ordering   | query | `asc` (default) / `desc`                                                            | No       |

## <span class="request-type__get">GET</span> Market detail

`GET /api/v2/pythia/public/markets/{market}`

### Description

A single market — the same object as one element of [List markets](#list-markets). Falls back to stored data for settled / voided markets so historical markets and bookmarked links remain readable. 404 `public.market.doesnt_exist` for an unknown market.

## Market fields

Every market object — in [List events](#list-events), [List markets](#list-markets), or [Market detail](#market-detail) — carries the fields below.

| Field | Description |
| ----- | ----------- |
| `id` / `market_id` | The market identifier used everywhere else (order book, order placement, WebSocket streams) |
| `event_id`, `event_slug`, `event_title` | The parent event. Carried on **every** market object, including ones already nested inside their event, so a market pulled out of a list never loses its context. A market has no slug of its own and is routed as `/event/{event_slug}?market={id}` |
| `title`, `description`, `rules`, `category`, `image_url` | Display metadata |
| `quote_currency` | Settlement currency (`usdc`) |
| `status` | Published lifecycle state — see the vocabulary below |
| `result` | The outcome once determined; `null` before |
| `open_at` / `close_at` | When trading opens / stops |
| `determination_at` | When the outcome is **expected to become knowable**. Distinct from `close_at`, which is only when trading stops. Omitted when the outcome is expected at close. Some markets legitimately wait hours after close for an authoritative report to publish — this field is what tells you the wait is designed rather than stuck |
| `outcome_labels` | `[yesLabel, noLabel]` — display names for the two legs, defaulting to `["Yes","No"]` (never null). **Display only**: settlement, the CTF condition, and every ledger row remain YES/NO |
| `group_item_title` | This market's short label **within** its event ("Atlanta Hawks", "O/U 2.5"). `null` means derive one from the title |
| `event_rank` | The operator's manual ordering of this market within its event, ascending. `null` = unranked; when no market in an event is ranked, sort by probability descending |
| `ctf_yes_token_id` / `ctf_no_token_id` | The on-chain ERC-1155 position ids for the two legs. Omitted until the market is CTF-registered. **A token id is the market-and-outcome identifier** — derived from (resolver, questionId, collateral), naming exactly one outcome of one market and never changing — which is why a [signed order](#place-signed-order) carries a `token_id` and no market field |
| `settlement_panel` | The published, ordered list of authorities the outcome may be determined from — see below. Omitted when no panel governs the market (the normal case for machine-settled markets) |
| `price_settlement` | For a market settled from an exchange candle: `{symbol, candle_start, granularity_seconds, open, close, tie}` — the numbers that actually decided it. Reproducible: re-request that candle and you get these values. `tie` is `true` when close equalled open exactly (ties resolve up). Omitted otherwise |

<aside class="notice">
<code>aasm_state</code> is <strong>no longer emitted</strong>. It duplicated <code>status</code> under a second name and carried unsanitised internal states. Read <code>status</code>.
</aside>

### Published status vocabulary

The internal lifecycle has more states than the API publishes. Operational
steps — and in particular anything that would disclose an in-progress review to
holders of a position — are collapsed to the nearest state you can act on.
Unknown future states fall through to `closed`.

| Published `status` | Meaning |
| ------------------ | ------- |
| `active` | **Open for trading.** This is the only value that accepts orders |
| `closed` | Trading has stopped, outcome not yet final |
| `determined` | The outcome is known; payout may still be in flight |
| `settled` | Resolved and paid out |
| `cancelled` | Cancelled |
| `voided` | Voided — every outcome contract pays `0.50` USDC, and the taker fee is refunded (see [Voids and postponements](#voids-and-postponements)) |

`?status=` filters on this published value, so filtering cannot be used to
recover a state the payload withholds.

### Settlement panel

```json
{
  "id": 3,
  "name": "Official league results",
  "description": "Where two primaries disagree, the higher-ranked source governs.",
  "terms_url": "https://…",
  "inherited_from_series": true,
  "entries": [
    { "tier": "primary",  "name": "ATP Tour official results", "url": "https://…" },
    { "tier": "fallback", "name": "ESPN",                      "url": "https://…" }
  ]
}
```

The ordered hierarchy a manual settlement is judged against, published **before**
you trade rather than kept in an admin tool. `entries` is already ordered —
primaries first, then fallbacks, each by rank — and **the order is the content**:
it is what decides the outcome when two sources disagree. `tier` is `primary`
(consult first) or `fallback` (only where no primary has spoken).
`inherited_from_series` is `true` when the panel comes from the market's series
rather than the market itself.

## <span class="request-type__get">GET</span> Order book

`GET /api/v2/pythia/public/markets/{market}/order-book`

> Response

```json
{
  "yes_bids": [ { "side": "yes", "price": "0.60", "volume": "250" } ],
  "no_bids":  [ { "side": "no",  "price": "0.40", "volume": "180" } ]
}
```

### Description

Aggregated combined order book for the market. Because YES + NO = 1.00, the single book is expressed as YES bids and NO bids; each level is `{ side, price, volume }` only — **no order IDs, timestamps, or owner data are exposed**. Use [Depth](#depth) for a `bids`/`asks` array view.

### Parameters

| Name       | In    | Description                                    | Required |
| ---------- | ----- | ---------------------------------------------- | -------- |
| asks_limit | query | Levels per side, 1–200 (default 20)            | No       |
| bids_limit | query | Levels per side, 1–200 (default 20)            | No       |

## <span class="request-type__get">GET</span> Depth

`GET /api/v2/pythia/public/markets/{market}/depth`

> Response

```json
{
  "asks": [ ["0.62", "150"], ["0.63", "80"] ],
  "bids": [ ["0.60", "100"], ["0.59", "75"] ],
  "timestamp": 1795000000
}
```

### Description

Depth-limited view of the same book as an `{ asks, bids }` pair of `[price, volume]` levels (aggregated per price, sorted best-first), plus a server `timestamp` (Unix seconds). `limit` (query, 1–100, default 100) caps the number of levels per side. 404 `public.market.doesnt_exist` for an unknown market.

## <span class="request-type__get">GET</span> Recent contracts

`GET /api/v2/pythia/public/markets/{market}/contracts/recent`

> Response

```json
[
  {
    "id": 5012,
    "market_id": "will-x-happen",
    "price": "0.60",
    "volume": "100",
    "state": "matched",
    "created_at": 1795000000
  }
]
```

### Description

The public trade tape — recently matched contracts (each a YES/NO pairing at a price + volume) for the market, newest first. `limit` (query, 1–1000, default 100) caps the row count. `created_at` is Unix seconds.

## <span class="request-type__get">GET</span> Ticker

`GET /api/v2/pythia/public/markets/{market}/ticker`

> Response

```json
{
  "at": 1795000000,
  "ticker": {
    "buy": "0.60",
    "sell": "0.62",
    "low": "0.55",
    "high": "0.66",
    "last": "0.61",
    "open": "0.58",
    "vol": "12500",
    "amount": "7600.00",
    "avg_price": "0.608",
    "price_change_percent": "+5.17%"
  }
}
```

### Description

Rolling 24h ticker for one market. `buy`/`sell` are best bid/ask; `open`/`last`/`high`/`low` are prices over the window; `vol` is contract volume, `amount` the quote-currency volume, `avg_price` the VWAP. 404 `public.market.doesnt_exist` for an unknown market. See the [TickerEntry](#tickerentry) model.

## <span class="request-type__get">GET</span> All tickers

`GET /api/v2/pythia/public/tickers`

> Response

```json
{
  "will-x-happen": {
    "at": 1795000000,
    "ticker": { "buy": "0.60", "sell": "0.62", "low": "0.55", "high": "0.66",
                "last": "0.61", "open": "0.58", "vol": "12500", "amount": "7600.00",
                "avg_price": "0.608", "price_change_percent": "+5.17%" }
  }
}
```

### Description

A snapshot of the [ticker](#ticker) for **every** market, keyed by market id.

## <span class="request-type__get">GET</span> K-line (candles)

`GET /api/v2/pythia/public/markets/{market}/k-line`

> Response

```json
[
  [1795000000, "0.58", "0.62", "0.55", "0.61", "12500"]
]
```

### Description

OHLC candlestick history. Each row is `[timestamp, open, high, low, close, volume]` (timestamp in Unix seconds). Query params: `period` (minutes — one of `1, 5, 15, 30, 60, 120, 240, 360, 720, 1440, 4320, 10080`, default `1`), `time_from` / `time_to` (Unix seconds), and `limit` (1–10000, default 30). 400 `public.k_line.invalid_period` / `public.k_line.non_integer_period` for a bad period.

# Asset price history

Price history for the **underlying asset** a price-feed market is judged
against — not for the market's own probability, which is what
[K-line](#k-line-candles) and [Ticker](#ticker) serve.

These endpoints are keyed by **symbol** (a Coinbase product id such as
`BTC-USD`), never by market. That is deliberate: the history belongs to the
asset, so one `BTC-USD` series answers **every** window ever cut from it —
including windows that will not exist until tomorrow. Get the symbol from an
event's `price_feed.symbol` (see [Display shape](#display-shape)) or from a
settled market's `price_settlement.symbol`.

All are public and set their own `Cache-Control`: a range that has closed can
never change and is served `immutable`; a range running up to now gets the same
5-second TTL as other live data.

## <span class="request-type__get">GET</span> Asset symbols

`GET /api/v2/pythia/public/assets`

> Response

```json
{ "symbols": ["BTC-USD", "ETH-USD"] }
```

### Description

The symbols with recorded history. Read this rather than hard-coding a product list.

## <span class="request-type__get">GET</span> Asset prices (ticks)

`GET /api/v2/pythia/public/assets/{symbol}/prices?from=<unix>&to=<unix>`

> Response

```json
{
  "symbol": "BTC-USD",
  "from": 1795000000,
  "to": 1795000300,
  "points": [ { "t": 1795000001, "p": 64210.15 } ],
  "complete": true
}
```

### Description

The recorded tick stream over a **closed** time range, oldest first — the shape
that draws one window. `t` is Unix **seconds**, matching the live WebSocket
tick, so a historical fetch and a live subscription concatenate without a time
conversion in the middle.

`complete` says whether the range has finished (`to` is more than 30 seconds in
the past) or is still filling. A client drawing a live window uses it to decide
whether to also open a [`crypto.{symbol}`](#crypto-price-feed) subscription.

### Parameters

| Name  | In    | Description                                                            | Required |
| ----- | ----- | ---------------------------------------------------------------------- | -------- |
| from  | query | Range start, Unix seconds                                              | **Yes**  |
| to    | query | Range end, Unix seconds; must be after `from`                          | **Yes**  |
| limit | query | Max points, 1–5000 (default 5000)                                      | No       |

Both bounds are required — this endpoint draws a window, and a window has two
ends. For long ranges use [Asset candles](#asset-candles) instead.

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Points returned |
| 400  | Bad symbol format, or a missing/invalid range |

## <span class="request-type__get">GET</span> Asset candles

`GET /api/v2/pythia/public/assets/{symbol}/candles?granularity=1m&to=<unix>`

> Response

```json
{
  "symbol": "BTC-USD",
  "granularity": "1m",
  "candles": [ { "t": 1795000000, "o": 64200.0, "h": 64260.5, "l": 64180.0, "c": 64210.15, "v": 12.4 } ],
  "next_to": 1794999999,
  "has_more": true
}
```

### Description

OHLC candles at or before `to`, oldest first. These are the **exchange's own
published candles, stored verbatim** — not recomputed from sampled ticks. A
candle derived from samples has systematically narrower wicks, and a member who
trades off the chart is paid off the exchange's candle, so the two have to be
the same numbers by construction.

**Paged backward only.** To fetch the next page, send the returned `next_to` as
your new `to`. `has_more` is `false` when the page came back short, which means
the recorded history starts here — stop scrolling.

### Parameters

| Name        | In    | Description                                                                   | Required |
| ----------- | ----- | ------------------------------------------------------------------------------ | -------- |
| granularity | query | A width the exchange itself publishes (e.g. `1m`, `5m`, `15m`, `1h`, `6h`, `1d`). Default `1m` | No |
| to          | query | Page cursor — newest candle to return, Unix seconds. Defaults to now          | No       |
| limit       | query | Candles per page, 1–1000 (default 300)                                        | No       |

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Candles returned |
| 400  | Bad symbol format, or an unsupported `granularity` |

## <span class="request-type__get">GET</span> Asset window

`GET /api/v2/pythia/public/assets/{symbol}/window?start=<unix>&granularity_seconds=300`

> Response

```json
{
  "symbol": "BTC-USD",
  "window_start": 1795000000,
  "window_end": 1795000300,
  "granularity_seconds": 300,
  "complete": true,
  "confirmed": true,
  "open": 64200.0,
  "high": 64260.5,
  "low": 64180.0,
  "close": 64231.7
}
```

### Description

The exchange's own candle for **one window** — the price to beat, and the price
so far. This is the figure a candle-direction market settles on, so a client
should display these values rather than deriving an open from its own first
observed tick.

Two distinct flags, and the distinction matters:

- **`complete`** — the window is over **by the clock**.
- **`confirmed`** — the stored candle was read **after** its bucket closed, so it can no longer change.

In the seconds between a window closing and the poller re-reading it, `complete`
is `true` while `confirmed` is still `false` and `close` is a mid-formation
value. Do not present an unconfirmed close as final.

`open`/`high`/`low`/`close` are **omitted entirely** when the poller has not yet
read the bucket — normal in the first seconds of a window. Show a placeholder;
do not invent an open.

### Parameters

| Name                | In    | Description                                                                                     | Required |
| ------------------- | ----- | ------------------------------------------------------------------------------------------------ | -------- |
| start               | query | The window's opening instant, Unix seconds. Must fall on a `granularity_seconds` boundary       | **Yes**  |
| granularity_seconds | query | Window width in seconds; must be a width the exchange publishes. Default `300`                   | No       |

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Window returned (possibly with no candle yet) |
| 400  | Bad symbol, missing `start`, unsupported width, or a `start` that is not on a boundary |

## <span class="request-type__get">GET</span> Leaderboard

`GET /api/v2/pythia/public/leaderboard`

> Response

```json
[
  {
    "rank": 1,
    "uid": "IDABC123",
    "username": "alice***",
    "total_pnl": 1284.50,
    "trades": 96,
    "contracts": 140,
    "wins": 88,
    "win_rate": 0.6285,
    "currency": "usdc"
  }
]
```

### Description

Top members ranked by **realized PnL on settled contracts**. Public — no auth. `username` is a privacy-masked display name (opted-in display name, else a masked-email / `Trader-xxxx` form). A member with settled contracts in multiple currencies appears once per currency.

### Parameters

| Name   | In    | Description                                     | Required |
| ------ | ----- | ----------------------------------------------- | -------- |
| period | query | `all` (default), `24h`, `7d`, or `30d`          | No       |
| limit  | query | Rows, 1–500 (default 100)                        | No       |

## <span class="request-type__get">GET</span> Activity

`GET /api/v2/pythia/public/activity`

> Response

```json
[
  {
    "id": "c-5012",
    "type": "large_trade",
    "title": "Will X happen?",
    "description": "100 YES @ 0.60",
    "amount": 60.00,
    "currency": "usdc",
    "side": "yes",
    "market_id": "will-x-happen",
    "event_slug": "will-x-happen",
    "created_at": "2026-07-20T10:00:00Z"
  }
]
```

### Description

A unified, recent platform-activity feed across trades, large trades, settlements, and newly activated markets. Public — no auth. `type` is one of `trade`, `large_trade`, `settlement`, or `new_market`.

### Parameters

| Name  | In    | Description                                                        | Required |
| ----- | ----- | ----------------------------------------------------------------- | -------- |
| type  | query | Filter: `trades`, `settlements`, or `new_markets` (omit for all)  | No       |
| limit | query | Rows, 1–200 (default 50)                                           | No       |

## <span class="request-type__get">GET</span> Your orders

`GET /api/v2/pythia/orders`<br/>
`GET /api/v2/pythia/orders/{id}`

> Response (list)

```json
[
  {
    "id": 90231,
    "market": "will-x-happen",
    "side": "yes",
    "ord_type": "limit",
    "price": "0.60",
    "state": "wait",
    "origin_volume": "100",
    "remaining_volume": "40",
    "filled_volume": "60",
    "locked": "24.00",
    "contracts_count": 1,
    "created_at": "2026-07-20T10:00:00Z",
    "updated_at": "2026-07-20T10:05:00Z"
  }
]
```

### Description

List your prediction orders, or fetch one by id. Each element has the same shape as the [Place signed order](#place-signed-order) response (see the [Order](#order) model). **Open** orders (`state = wait`) are served live from the engine; **terminal** orders (`done` / `cancel` / `reject`) come from history. `GET /orders/{id}` returns a single order; 404 `market.order.not_found` if it isn't yours or doesn't exist.

<aside class="notice">
Orders are <strong>read</strong> from the engine here, but <strong>placed</strong> through atlas at <a href="#place-signed-order"><code>POST /api/v2/atlas/account/orders</code></a>, which is where the signature is attached. Posting an unsigned order straight to the engine is not a supported path.
</aside>

### Parameters

| Name      | In    | Description                                                     | Required |
| --------- | ----- | -------------------------------------------------------------- | -------- |
| market    | query | Filter by market id                                            | No       |
| state     | query | Filter by order state (`wait`, `done`, `cancel`, `reject`)     | No       |
| type      | query | Filter by side (`yes` / `no`)                                  | No       |
| ord_type  | query | Filter by `limit` / `market`                                   | No       |
| has_trades| query | Only orders that formed at least one contract                  | No       |
| time_from | query | Start time (Unix seconds)                                      | No       |
| time_to   | query | End time (Unix seconds)                                        | No       |
| order_by  | query | `asc` / `desc`                                                 | No       |
| limit     | query | Page size                                                      | No       |

## <span class="request-type__post">POST</span> Cancel order

`POST /api/v2/pythia/orders/{id}/cancel`

### Description

Cancels a resting order and releases its locked collateral — and any unconsumed [taker-fee reserve](#the-fee-is-reserved-when-you-place-not-when-you-fill) — back to `locked_safe`. Only the unmatched remainder is cancellable; matched positions have already become contracts and are held to settlement. Returns the updated [Order](#order) (now `state: "cancel"`).

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Order canceled; remaining collateral released |
| 404  | `market.order.not_found` |
| 422  | `market.order.cannot_cancel` (already terminal / fully matched) |

## <span class="request-type__get">GET</span> Your contracts / positions

`GET /api/v2/atlas/account/contracts`<br/>
`GET /api/v2/atlas/account/contracts/{id}`

> Response

```json
[
  {
    "id": 501,
    "market_id": "will-x-happen",
    "market_title": "Will X happen?",
    "quote_currency": "usdc",
    "side": "yes",
    "price": 0.60,
    "avg_price": 0.60,
    "volume": 100,
    "funds_spent": 60,
    "taker_fee_amount": "0.17",
    "taker_fee_refunded": false,
    "custody": "self",
    "state": "active",
    "settlement_status": "confirmed",
    "settlement_status_raw": "matched",
    "created_at": "2026-07-20T10:00:00Z",
    "settled_at": null
  }
]
```

### Description

Your matched positions. Each contract shows the market, your side (YES/NO), contract count, `funds_spent`, `taker_fee_amount`, and — once the event resolves — the settled `state` (`settled_yes` / `settled_no` / `voided`) and `settled_at`. You can only view contracts you are a party to. This endpoint is paginated (see [Pagination](#pagination)).

Filter with `state` (`active` / `settled_yes` / `settled_no` / `voided`, the shorthand `settled`, or a comma list), `market_id`, `order_id`, `page`, `limit`.

`custody` is `"self"` on every leg — it is stamped server-side from your session, never from a request field. `settlement_status` is the **on-chain mint badge**: `pending` → `confirmed`, or `reversed` if the market is voided. `settlement_status_raw` is the internal state-machine value.

A winning contract settles to the **full `1.00` per contract**; the platform fee (`taker_fee_amount`) was already taken at trade time. Payouts are **not** credited automatically — you [redeem](#redeeming-payouts) them yourself.

## <span class="request-type__get">GET</span> Pending rewards

`GET /api/v2/atlas/account/rewards/pending`

> Response

```json
{ "currency": "usdc", "total": "3.20", "maker": "2.00", "referral": "1.20" }
```

### Description

Your live **accrued-but-not-yet-paid** reward balance, split into the **maker rebate** and **referral** components. Rewards accrue as you trade and are swept to your balance on a daily cadence, independent of whether the underlying markets have settled — poll this to show the balance ticking up. Query `currency` (default `usdc`). See [Fees & rewards](#fees).

## <span class="request-type__get">GET</span> Market-request eligibility

`GET /api/v2/atlas/account/market_requests/eligibility`

> Response

```json
{ "completed_contracts": 12, "required_contracts": 10, "eligible": true }
```

### Description

Whether you may suggest a new market. Eligibility requires a minimum number of completed (settled) contracts; the response reports your count, the threshold, and the boolean gate.

## <span class="request-type__get">GET</span> Your market requests

`GET /api/v2/atlas/account/market_requests`

> Response

```json
[
  {
    "id": 77,
    "title": "Will Y happen by 2028?",
    "description": "…",
    "category": "sports",
    "resolution_source": "https://…",
    "close_date": "2028-01-01",
    "status": "pending",
    "admin_notes": null,
    "created_at": "2026-07-20T10:00:00Z",
    "updated_at": "2026-07-20T10:00:00Z",
    "reviewed_at": null
  }
]
```

### Description

Your submitted market suggestions and their review `status` (paginated). `admin_notes` and `reviewed_at` populate once a reviewer acts.

## <span class="request-type__post">POST</span> Suggest a market

`POST /api/v2/atlas/account/market_requests`

> Body

```json
{
  "title": "Will Y happen by 2028?",
  "description": "Optional context.",
  "category": "sports",
  "resolution_source": "https://…",
  "close_date": "2028-01-01"
}
```

### Description

Submit a new market suggestion for review. Only `title` and `category` are required. Gated by your trading history and rate limits.

### Responses

| Code | Meaning |
| ---- | ------- |
| 201  | Suggestion submitted |
| 403  | Not eligible (fewer than the required completed contracts) |
| 422  | Duplicate title / validation error |
| 429  | Pending-request cap or daily-cap exceeded |

# Self-custodial trading

This is how **all** trading on Calibri works. Your funds stay in your own
on-chain wallet; you never deposit into Calibri's custody, because there is no
Calibri custody.

The trust model is wallet-custody: **Calibri can never move your funds.** It can
only match orders you have cryptographically signed, and settlement is enforced
by the on-chain Conditional Tokens contracts. What you do still trust Calibri
for is **reporting the correct outcome at resolution** — and that is bounded by
an on-chain escalation ladder that releases your funds if it never does. See
[Resolution, UMA & the deadman switch](#resolution-uma-the-deadman-switch).

### The flow

1. **Sign in** — with a passkey, or by connecting a wallet (Sign-In-With-Ethereum). Either way your Safe is derived from what owns it.
2. **Fetch the market's CTF config** (below). It returns your per-member Safe (`proxy_address`), the exchange address, chain id, the YES/NO ERC-1155 token ids, and a `safe_setup` block if your Safe still needs trading approvals.
3. **If `safe_status` is `setup_required`**, sign each `safe_setup.calls[].hash` and relay it (gaslessly) via [Relay Safe transaction](#relay-safe-transaction) to make the Safe trade-ready. Do not place orders before this clears.
4. **Fund the Safe** — send USDC to `proxy_address` on-chain. No API call is involved.
5. **Build and sign an EIP-712 order** (the CTF Exchange `Order` struct — see below): `maker` = your Safe, `signer` = your EOA (or the Safe itself for a passkey wallet), and the `signature_type` the config gave you.
6. **Submit the signed order** via [Place signed order](#place-signed-order). Calibri fully validates it server-side, then places it on the book.
7. **Matching and settlement happen on-chain.** When your order matches, a complete set of outcome tokens is minted from the collateral both legs provide. Funds move only via the Conditional Tokens contracts.
8. **Redeem your payouts yourself.** When the event resolves, your winning contracts become redeemable but are **not** auto-paid. Sign a `redeemPositions` call and relay it (gaslessly) — USDC lands back in your Safe. See [Redeeming payouts](#redeeming-payouts).
9. **Move funds out whenever you like** — a Safe `USDC.transfer` you sign. No permission required from Calibri. See [Withdrawing](#withdrawing).

### The Safe

Every member trades through a **1-of-1 [Gnosis Safe](https://safe.global)**. The Safe holds your USDC on-chain, is the `maker` on your signed orders, and is the destination for both funding and redeemed payouts.

- **Ownership.** The Safe is owned either by your **wallet EOA** (which then signs) or, for a passkey wallet, by a **WebAuthn signer contract** derived from your credential. That choice determines your [signature type](#signature-types); `ctf-config` reports both, so you never infer it.
- **Deployment & registration (one-time, gasless).** The first time you resolve your CTF config, Calibri's operator **deploys your Safe for you** and pays the gas (idempotent — repeated calls return the same address). It is then registered so the on-chain watcher can map Safe transfers back to your account. Your Safe address is returned as `proxy_address`, its owner as `owner_address`.
- **Funding.** Send **USDC to your Safe address on-chain** (a normal ERC-20 transfer — anyone can fund it). The watcher credits your off-chain `balance_safe` mirror. Settlement pulls your **real** collateral from the Safe, so the Safe must actually hold the USDC — `balance_safe` is only the mirror.
- **Making the Safe trade-ready.** Before its first trade the Safe must approve USDC to the exchange, set Conditional-Tokens `setApprovalForAll` for the exchange, and grant a **capped** USDC allowance to the operator for the taker fee collected at settlement. These come back in `safe_setup.calls`; sign each as a Safe transaction and relay it. Where MultiSend is configured they arrive as a single call (`operation: 1`) so one signature covers all three. The fee allowance is bounded, not unlimited, and setup recurs when it depletes.

Two endpoints expose this: [CTF config](#ctf-config) (per-market — adds the market's condition and token ids, needed to build an order) and [CTF wallet](#ctf-wallet) (member-level — the same funding config without any market fields, for a wallet/funding page).

### Balances

Your on-chain Safe funds are mirrored off-chain as **`balance_safe`** (available) and **`locked_safe`** (reserved by resting orders and their fee reserve) on the [balances endpoint](#all-balances). `balance` and `locked` are the operator-held pool, which Calibri does not operate — they are always `"0"`.

```json
{
  "currency": "usdc",
  "balance": "0",
  "locked": "0",
  "balance_safe": "150.00",
  "locked_safe": "40.00"
}
```

## <span class="request-type__get">GET</span> CTF config

`GET /api/v2/atlas/account/wallet/markets/{id}`

> Response

```json
{
  "exchange_address": "0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9",
  "conditional_tokens_address": "0x...",
  "usdc_address": "0x...",
  "chain_id": 137,
  "blockchain_key": "polygon",
  "domain_name": "Calibri CTF Exchange",
  "proxy_address": "0x0DECE7d83f8D47CD8dD8278c0F22c361C58577BD",
  "owner_address": "0xE1188438C85C98aADFf1a88f97764E607B4978C3",
  "signature_type": 2,
  "session_keys_enabled": true,
  "safe_setup": {
    "ready": false,
    "calls": [
      { "to": "0x...", "data": "0x...", "operation": 0, "nonce": 0, "hash": "0x..." }
    ]
  },
  "safe_status": "ready",
  "condition_id": "0x...",
  "yes_token_id": "713...",
  "no_token_id": "451..."
}
```

### Description

Everything the browser needs to build and sign an order for a CTF-registered market: the exchange, Conditional-Tokens and USDC contract addresses, the chain, your Safe (`proxy_address`) and its owner (`owner_address`), the market's `condition_id` and YES/NO token ids, and any one-time `safe_setup`.

- **`domain_name`** is the EIP-712 domain `name` **this deployment's** exchange was constructed with. It is hashed into the domain separator, and each environment signs under its own name (testnets deliberately differ from production). **You must sign with the served value** or the signature is unrecoverable — never hard-code it, and never copy it from this page.
- **`signature_type`** is what your Safe's owner requires: `2` (POLY_GNOSIS_SAFE) for a wallet-EOA-owned Safe, `3` (POLY_1271) for a **passkey**-owned Safe, or `0` (EOA-direct) when there is no Safe. See [Signature types](#signature-types).
- **`owner_address`** is what owns the Safe — your linked wallet EOA, or for a passkey member the secp256r1 signer contract (informational in that case; the browser signs with the credential, not with this address). Served so a client can detect that the wallet currently connected is a **different** account: only the owner can sign for the Safe, and a deposit from any other account lands in a Safe that account cannot withdraw from.
- **`session_keys_enabled`** — whether this deployment has [session trading keys](#session-trading-keys) switched on. Browser capability says nothing about whether the contracts are deployed, so read it here rather than inferring it.
- **`safe_setup.calls`** is non-empty only while the Safe still needs approvals — sign each `hash` and relay it (see [Relay Safe transaction](#relay-safe-transaction)); when already trade-ready it is `{ "ready": true, "calls": [] }`.
- **`safe_status`** — the single field that answers "can this member trade?":

| Value | Meaning |
| ----- | ------- |
| `ready` | Safe resolved and trade-ready |
| `setup_required` | Safe resolved but approvals are outstanding — sign and relay `safe_setup.calls` first. **An order placed before this clears will rest and then fail to settle** |
| `error` | Lookup or deploy call failed — retryable |
| `unavailable` | An owner exists but no Safe factory is configured (EOA-direct fallback) |
| `unlinked` | No owner at all — no wallet linked and no passkey enrolled, so no Safe can be derived |

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Config returned |
| 404  | `Market is not CTF-registered` — no on-chain condition exists for it yet, so it cannot be traded |

## <span class="request-type__get">GET</span> CTF wallet

`GET /api/v2/atlas/account/wallet`

### Description

Member-level funding config — the **same body as [CTF config](#ctf-config) minus the market fields** (`condition_id`, `yes_token_id`, `no_token_id`). Use it to build a wallet / deposit / Safe-setup page that is not tied to a specific market: it returns your `proxy_address` (deposit destination), `owner_address`, `signature_type`, `safe_setup`, and `safe_status`.

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Wallet config returned |

## <span class="request-type__post">POST</span> Relay Safe transaction

`POST /api/v2/atlas/account/wallet/relay`

> Body

```json
{
  "safe": "0x0DECE7d83f8D47CD8dD8278c0F22c361C58577BD",
  "to": "0x... (exchange for approvals, ConditionalTokens for redeem, USDC for withdraw)",
  "value": "0",
  "data": "0x... (encoded call: approve / setApprovalForAll / redeemPositions / transfer)",
  "operation": 0,
  "signature": "0x... (member EOA SafeTx signature)"
}
```

> Response

```json
{ "tx": "0x... (submitted tx hash, or null)" }
```

### Description

**Gasless relay for any Safe transaction** — the operator executes `Safe.execTransaction` and pays the gas; you only sign. This one endpoint backs all three self-custody actions that move Safe funds:

- **Safe setup** — the `approve` / `setApprovalForAll` calls from `ctf-config`'s `safe_setup` (one-time).
- **[Redeeming payouts](#redeeming-payouts)** — a `redeemPositions` call against the Conditional Tokens contract.
- **Withdrawing** — a `USDC.transfer(to, amount)` out of the Safe.

You sign the payload as a **Safe `SafeTx` (EIP-712)** with your wallet EOA. The domain is `{ verifyingContract: <your Safe address>, chainId }` (name/version omitted); the typed struct is:

```
SafeTx(
  address to, uint256 value, bytes data, uint8 operation,
  uint256 safeTxGas, uint256 baseGas, uint256 gasPrice,
  address gasToken, address refundReceiver, uint256 nonce
)
```

with `value` / `safeTxGas` / `baseGas` / `gasPrice = 0`, `gasToken` / `refundReceiver = 0x0`, `operation = 0` (CALL), and `nonce` = the Safe's current on-chain `nonce()`. When relaying several setup calls, submit them **in order** (sequential nonces).

### Body fields

| Field     | Type   | Description                                                             | Required |
| --------- | ------ | ---------------------------------------------------------------------- | -------- |
| safe      | string | Your own Safe address (must match your registered Safe)                | Yes      |
| to        | string | Target contract (exchange / ConditionalTokens / USDC)                  | Yes      |
| data      | string | ABI-encoded calldata for the action                                    | Yes      |
| signature | string | Your EOA `SafeTx` EIP-712 signature                                     | Yes      |
| value     | string | Wei value (defaults `"0"`)                                             | No       |
| operation | number | `0` = CALL (default)                                                    | No       |

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Relayed; returns the submitted tx hash (or `null`) |
| 400  | Missing field, or `safe does not belong to this member` (the Safe must be your own) |

# Session trading keys

A **passkey-owned Safe** has no secp256k1 key, so every order would otherwise
need a WebAuthn ceremony — acceptable for a deposit, hostile for trading. A
**session key** is a browser-held P-256 keypair that the member's passkey
authorises **once**; it then signs orders with no further prompt until it
expires or is revoked.

**What a session key can and cannot do:**

- It is **never a Safe owner**. It can only make `Safe.isValidSignature` accept a **CTF order hash**, and only when the **exchange** is the caller.
- **Withdraw, redeem, and allowance changes remain passkey-only**, regardless of any grant.
- Revocation is **on-chain and immediate**, and does kill resting orders signed by that key.
- **Expiry is enforced at order intake, not on-chain.** A resting order signed while the grant was live still settles months later — expiry bounds what may *enter* the book, not what may settle.

Available only when [`ctf-config`](#ctf-config) reports `session_keys_enabled: true`
and the member has a passkey wallet. Where it is unavailable, the fallback is
the pre-existing behaviour: prompt the passkey per order.

## <span class="request-type__get">GET</span> Session key status

`GET /api/v2/atlas/account/wallet/session-key`

> Response (enabled)

```json
{
  "enabled": true,
  "safe": "0x0DECE7…",
  "handler_installed": true,
  "last_key_id": "7",
  "max_ttl": 15552000,
  "default_ttl": 2592000,
  "idle_lock_seconds": 900
}
```

> Response (not available on this deployment)

```json
{ "enabled": false }
```

### Description

Whether session keys are usable, whether the Safe's session-aware fallback
handler is installed, the highest grant id issued (**every order signature
carries the grant id**, so read this *after* relaying an authorisation), and the
policy numbers.

- **`max_ttl`** — the registry's immutable on-chain ceiling.
- **`default_ttl`** — the (tighter) grant length this deployment actually hands out.
- **`idle_lock_seconds`** — how long a device may hold an unlocked key without placing an order before it must be unlocked again. Served rather than compiled into the client; a missing value must never be read as "no lock".

`{"enabled": false}` is returned — never an error — when the deployment has no
session contracts, the service is unreachable, or the member has no passkey
wallet.

## <span class="request-type__post">POST</span> Authorise a session key

`POST /api/v2/atlas/account/wallet/session-key`

> Body

```json
{ "x": "0x…", "y": "0x…", "expires_at": 1797600000 }
```

> Response

```json
{
  "safe": "0x0DECE7…",
  "handler_installed": false,
  "expires_at": 1797600000,
  "calls": [ { "to": "0x…", "data": "0x…", "operation": 0, "nonce": 4, "hash": "0x…" } ]
}
```

### Description

Returns the Safe call(s) to authorise a browser-held P-256 public key
(`x`, `y` — the credential's curve coordinates). **Nothing is authorised until
you sign the returned `hash` with your passkey and relay it via
[Relay Safe transaction](#relay-safe-transaction).** Then re-read
[status](#session-key-status) to pick up the assigned `last_key_id`.

`expires_at` (Unix seconds) is optional and is **clamped down** to product
policy — asking for longer than `default_ttl` returns the ceiling rather than an
error; asking for less gets exactly what you asked for.

### Parameters

| Name       | Type   | Description                                    | Required |
| ---------- | ------ | ---------------------------------------------- | -------- |
| x          | string | P-256 public key X coordinate                  | Yes      |
| y          | string | P-256 public key Y coordinate                  | Yes      |
| expires_at | number | Requested expiry, Unix seconds (clamped down)  | No       |

### Responses

| Code | Meaning |
| ---- | ------- |
| 200  | Calls returned — sign and relay them |
| 400  | `Session keys are not enabled`, `x and y are required`, or `Session keys require a passkey wallet` |

## <span class="request-type__delete">DELETE</span> Revoke a session key

`DELETE /api/v2/atlas/account/wallet/session-key`

> Body (optional)

```json
{ "key_id": "7" }
```

> Response

```json
{ "safe": "0x0DECE7…", "all": true, "calls": [ { "to": "0x…", "data": "0x…", "hash": "0x…" } ] }
```

### Description

Returns the Safe call to revoke — **one** grant when `key_id` is supplied, **every
outstanding grant** otherwise (`all: true`). Sign it with your passkey and relay it;
revocation takes effect the moment it lands. Revoke-all costs constant gas however
many grants exist, because it is the emergency path.

## Signing an order with a session key

A session-signed order is placed on the **same** [signed-order
route](#place-signed-order) with `signature_type: 3` (POLY_1271). Only the
`signature` field differs:

```
signature = abi.encode(uint256 keyId, bytes32 r, bytes32 s)
```

That is exactly **96 bytes** (`0x` + 192 hex characters). A passkey-signed
envelope — the WebAuthn assertion wrapped as a Safe contract signature — is far
longer, so the server distinguishes the two by length alone and the grant id is
read out of the signature itself, never from a client-supplied field.

Everything else on the order is unchanged: `maker == signer ==` your Safe,
`side: 0`, `fee_rate_bps: "0"`, and the amount rules in [Place signed
order](#place-signed-order).

An expired or revoked grant is rejected at intake with `422` and the message
*"Your trading key has expired or been revoked — approve with your passkey"* —
re-authorise and retry.

<aside class="notice">
There is deliberately <strong>no per-order size cap</strong> on session-signed orders: a cap is defeated by splitting one order into twenty. What bounds a compromised session instead is that it can only reach the CTF Exchange, it locks after the idle timeout, and it is revocable on-chain immediately — and unlike a session on a custodial exchange, it provably cannot withdraw.
</aside>

## <span class="request-type__post">POST</span> Place signed order

`POST /api/v2/atlas/account/orders`

> Body

```json
{
  "market": "12",
  "side": "yes",
  "ord_type": "limit",
  "volume": "100",
  "price": "0.60",
  "post_only": false,
  "signed_order": {
    "salt": "5821...",
    "maker": "0x0DECE7d83f8D47CD8dD8278c0F22c361C58577BD",
    "signer": "0xE1188438C85C98aADFf1a88f97764E607B4978C3",
    "taker": "0x0000000000000000000000000000000000000000",
    "token_id": "713...",
    "maker_amount": "60000000",
    "taker_amount": "100000000",
    "expiration": "1788000000",
    "nonce": "0",
    "fee_rate_bps": "0",
    "side": 0,
    "signature_type": 2,
    "signature": "0x..."
  }
}
```

### Description

**The order-placement endpoint.** The `signed_order` is an EIP-712 signature over the CTF Exchange `Order` struct, signed by your wallet (or your Safe, for a passkey member). Atlas validates it, relays it to the engine with `orchestrated=true` (which stamps the resulting order and contract `custody="self"`), and attaches the signature to the order row. If the attach fails, atlas cancels the engine order so no unsignable orphan is left. The response is the engine order object (see the [Order](#order) model).

**EIP-712 domain:** `{ name: <domain_name from ctf-config>, version: "1", chainId, verifyingContract: exchange_address }`. Sign with the **served `domain_name`** — never hard-code it. It differs per deployment and per network.

**`Order` struct fields** (typed-data names are camelCase): `salt` (uint256), `maker` (address — your Safe for `signatureType` 2 and 3), `signer` (address — your EOA for types 2/0, **the Safe itself** for type 3), `taker` (address — `0x0`, public), `tokenId` (uint256 — the YES or NO ERC-1155 token id for your side, from [`ctf-config`](#ctf-config) or straight off the [market payload](#market-fields)), `makerAmount` (uint256 — USDC collateral in), `takerAmount` (uint256 — outcome tokens out), `expiration` (uint256 — unix seconds, non-zero), `nonce` (uint256), `feeRateBps` (uint256 — must be `0`), `side` (uint8 — `0` = BUY), `signatureType` (uint8 — see below).

### Signature types

Which type applies depends on **what owns your Safe**. `ctf-config` returns the
right one in `signature_type`, so you never have to infer it.

| Type | Owner of the Safe | `maker` / `signer` | How it is signed |
| ---- | ----------------- | ------------------ | ---------------- |
| `2` — POLY_GNOSIS_SAFE | Your wallet EOA | `maker` = Safe, `signer` = your EOA | Your wallet signs the typed data; the exchange ECDSA-recovers `signer` and requires `getSafeAddress(signer) == maker` |
| `3` — POLY_1271 | A **passkey** signer contract | `maker` = `signer` = **the Safe** | A WebAuthn assertion (or a [session-key envelope](#signing-an-order-with-a-session-key)) wrapped as an EIP-1271 contract signature and validated on-chain |
| `0` — EOA | — (no Safe) | Both your EOA | Direct EOA signing; a fallback path |

<aside class="warning">
For <code>POLY_1271</code> the exchange performs <strong>no address derivation</strong> — it requires <code>signer == maker</code>, that <code>maker</code> has code, and that <code>isValidSignatureNow(maker, hash, sig)</code> passes. That is what allows a <em>contract</em> to own the Safe. A passkey order sent as type <code>2</code> can never work: that path recovers an ECDSA key which does not exist.
</aside>

**Amounts / units (6-decimal).** USDC and the CTF outcome tokens are **both** 6-decimal. 1 contract = 1 outcome token = `1e6` base units. With `legPrice` = your order's **own** side price (a NO order signs the NO price, not `1 − yes`):

- `taker_amount == round(volume × 1e6)`
- `maker_amount == round(legPrice × volume × 1e6)`
- The implied price `maker_amount / taker_amount` must equal `price` within `1e-4`.

YES vs NO is carried **only** by `tokenId` — `side` is always BUY (`0`) for both legs (each leg buys and mints its outcome).

**Server-side validation (rejects with 422 before anything is placed):** must be a `limit` order; price ∈ `(0,1)`; market CTF-registered with token ids; `token_id` matches the side's token; `taker == 0x0`; `fee_rate_bps == 0`; `side == 0`; expiration non-zero, unexpired, within 365 days; amounts match volume + price as above; the maker must be a Safe **registered to you** and settlement-ready; and the **signature must verify**. A tampered order is rejected, never placed.

By signature type, the identity checks are:

- **Type 2 / 0** — `signer` must equal your member EOA, `maker` must be your derived Safe (type 2) or that same EOA (type 0), and the signature must **ECDSA-recover to `signer`**.
- **Type 3** — `signer` must equal `maker`, that address must be a Safe registered to your member, and the signature is verified by **calling the Safe itself** (EIP-1271). Where the signature is a [session-key envelope](#signing-an-order-with-a-session-key), the grant must also still be within its expiry.

A verification that cannot be completed (blockchain service unreachable, Safe
readiness unknown) **fails closed** — the order is rejected rather than placed
unverified.

> All big-int `signed_order` fields are **decimal strings** (including `fee_rate_bps`); only `side` and `signature_type` are numbers. For a POLY_GNOSIS_SAFE order the signature is still your EOA signing this same typed data — only `maker` and `signatureType` change.

### Parameters

| Name         | Type   | Description                                              | Required |
| ------------ | ------ | ------------------------------------------------------- | -------- |
| market       | string | Market id                                               | Yes      |
| side         | string | `yes` or `no`                                           | Yes      |
| ord_type     | string | `limit` or `market`                                     | Yes      |
| volume       | string | Number of contracts                                        | Yes      |
| price        | string | Limit price `0.01`–`0.99`                               | Yes      |
| post_only    | boolean | Reject if the order would take liquidity               | No       |
| signed_order | object | The EIP-712-signed `Order` (fields above)               | Yes      |

### Responses

| Code | Meaning |
| ---- | ------- |
| 201  | Signed order accepted and placed |
| 422  | `signed_order with signature is required` or signature/validation failure |

## Funding your wallet

Your trading collateral stays in **your own Safe**, never in Calibri's custody. To fund:

1. Read your Safe/proxy address (`proxy_address`) from [CTF config](#ctf-config) or [CTF wallet](#ctf-wallet).
2. Send **USDC to that address** on-chain (a normal ERC-20 transfer — anyone can fund it).

Calibri's on-chain watcher detects the transfer and credits your **`balance_safe`** on your [balances row](#all-balances), so the funds are immediately usable on the order book. The funding itself is an on-chain action you control; no API call is required for it.

## Matching & settlement

Orders match and settle **entirely on-chain** via three contracts:

- **CTF Exchange** (`exchange_address` from `ctf-config`) — settles a match with `matchOrders`, **minting a complete set** of outcome tokens from the collateral both legs provide (both legs are BUYs). `matchOrders` is operator-only: Calibri submits the transaction and pays the gas, but it can only submit orders both parties have signed.
- **Gnosis Conditional Tokens** — your YES/NO positions are **ERC-1155 outcome tokens** minted at settlement. A complete YES + NO set is always worth `1.00` USDC.
- **CalibriResolver** — at event resolution Calibri reports the outcome on-chain; the winning outcome token becomes redeemable for the **full `1.00` USDC per contract**, the losing token for `0.00`. There is **no redemption fee** — the platform fee was already taken at trade time, pulled on-chain from the taker's Safe at settlement.

Because settlement is on-chain, an order only fills when its on-chain transaction succeeds — there is no off-chain promise of backing. **Your payouts are not credited automatically** — once the market resolves you redeem them yourself (next section).

## Redeeming payouts

This is the step people most often miss. **Winners are not auto-paid.** On-chain resolution only makes your winning outcome token *redeemable*; you must claim it yourself. The claim is gasless — you sign, the operator executes and pays the gas.

**The win lifecycle:**

1. **Market resolves on-chain.** Calibri reports the outcome via `CalibriResolver`. Your winning outcome token is now redeemable for `1.00` USDC/contract (full amount, no fee); the losing token is worth `0`.
2. **You redeem.** Build a `redeemPositions` call, sign it as a Safe `SafeTx`, and relay it via [Relay Safe transaction](#relay-safe-transaction). The operator executes it and pays the gas.
3. **USDC lands in your Safe** and is mirrored to your off-chain `balance_safe`.
4. **You withdraw** from the Safe whenever you like (next section).

**The `redeemPositions` call** (target `to` = `conditional_tokens_address` from [ctf-config](#ctf-config)):

```
redeemPositions(
  address   collateralToken,     // usdc_address
  bytes32   parentCollectionId,  // 0x0000...0000 (32 zero bytes)
  bytes32   conditionId,         // condition_id from ctf-config
  uint256[] indexSets            // [1, 2] — sweeps BOTH outcome positions in one tx
)
```

`indexSets = [1, 2]` redeems both sides the Safe holds for the condition at once: the winning side pays out its `1.00`/contract, the losing side pays `0`. ABI-encode this as the `data` and relay it as a Safe `USDC`-collateral redemption:

```shell
curl -X POST https://calibri.io/api/v2/atlas/account/wallet/relay \
  -b cookies.txt -H 'content-type: application/json' \
  -d '{
    "safe": "0x0DECE7...",
    "to": "0x... (conditional_tokens_address)",
    "value": "0",
    "data": "0x... (encoded redeemPositions call)",
    "operation": 0,
    "signature": "0x... (your EOA SafeTx signature)"
  }'
# → { "tx": "0x<redemption tx hash>" }
```

After the tx confirms, the redeemed USDC shows in your `balance_safe` on the [balances endpoint](#all-balances).

## Withdrawing

Your funds remain in **your own Safe** the whole time, so you withdraw by moving USDC out of it on-chain — you never need Calibri's permission or co-operation. In practice this is a Safe `USDC.transfer(to, amount)` you sign and relay gaslessly through [Relay Safe transaction](#relay-safe-transaction), exactly like a redemption. When the funds leave the Safe, Calibri's watcher reconciles your off-chain mirror: it debits `balance_safe` and cancels any resting orders those funds were collateralising.

Only your **available (`balance_safe`)** funds are freely withdrawable. Collateral locked in a resting order (`locked_safe`) or an **open (matched) contract** is held until it is released or the contract settles.

## Resolution, UMA &amp; the deadman switch

Every market has a scheduled resolution time (`resolveBy`). What happens from there is a **permissionless escalation ladder** enforced by `CalibriResolver` — the one thing you trust Calibri for is reporting the **correct outcome on time**, and that trust is bounded at every step.

1. **Operator report (the normal path).** At or after `resolveBy`, Calibri reports the outcome on-chain (`report → reportPayouts`). Your winning outcome token becomes redeemable for the full `1.00` USDC/contract (see [Redeeming payouts](#redeeming-payouts)); the losing token for `0`. This is a single call per market and is what happens in virtually all cases.
2. **Grace window → UMA escalation (≈ 7 days).** If Calibri has **not** reported by `resolveBy + grace window`, resolution becomes **permissionless**: *anyone* may call `escalateToUMA(questionId)` to push the question to **UMA's Optimistic Oracle**, which returns the *true* outcome trustlessly — so a market still settles to the correct result, and winners are paid, even if Calibri never acts. (The grace window is a configured value, currently **7 days**; the resolver contract bounds it to 1 hour–14 days. UMA escalation applies only on deployments with an Optimistic Oracle configured; without one, a market skips straight to the deadman void below.)
3. **Deadman `forceVoid` → 50/50 (hard cap, ≈ 30 days).** As a last resort, once `resolveBy + grace window + UMA extension` has elapsed (a strictly-later hard cap, currently **30 days**), *anyone* may call `forceVoid(questionId)`. This resolves the market to an **equal `[1,1]` payout**: every YES and every NO contract redeems for `0.50` USDC, directly from the on-chain contracts.

A **voided** market (whether admin- or deadman-voided) pays `0.50` per contract on both sides — see [Voids and postponements](#voids-and-postponements) for why that is not a refund of what you paid. Because each step is permissionless and enforced on-chain, your funds are never frozen: you either get paid the correct outcome (operator or UMA), or — once the deadman cap elapses — you redeem the `0.50` per contract straight from the contracts. This is the liveness guarantee that makes the model genuinely self-custodial.

<aside class="notice">These windows (7-day grace, 30-day hard cap) are the resolver's configured defaults and may differ per deployment.</aside>

## Voids and postponements

A market is **voided** when its question can no longer be answered — the fixture is abandoned, the event is cancelled, or nobody reported an outcome before the [deadman cap](#resolution-uma-the-deadman-switch) elapsed. A void is the same whichever way it happens:

- **Every contract pays `0.50` USDC, YES and NO alike.** The on-chain payout vector is `[1,1]`, and the off-chain ledger pays the same figure from the market's escrow.
- **The taker fee on every matched trade is refunded.**
- **Resting (unmatched) orders are cancelled** and their locked collateral released in full — they never became positions.
- **Self-custodial holders redeem** the `0.50` per contract themselves, exactly like a win (see [Redeeming payouts](#redeeming-payouts)).

<aside class="warning">
A void is <strong>not</strong> a refund of what you paid. If you bought YES at <code>0.20</code> you receive <code>0.50</code> per contract; if you bought at <code>0.90</code> you receive <code>0.50</code>. The outcome tokens carry no record of purchase price — the chain can only pay one figure per outcome — and once contracts have changed hands on the book there is no single purchase price to return. Price in cancellation risk when you buy far from <code>0.50</code>.
</aside>

**Postponed, not cancelled.** When a fixture is delayed rather than abandoned, Calibri can **reschedule** the market instead of voiding it: trading reopens, every position stays exactly as traded, and the close moves to the new fixture time. Open orders were cancelled when the market first closed, so re-place any you still want. A reschedule is bounded by the on-chain clock: the new close must fall no later than **7 days after the market's original `resolveBy`**, because past that point [UMA escalation](#resolution-uma-the-deadman-switch) is open to anyone. A fixture pushed further out than that is voided at `0.50` per contract.

## Worked example: a trade end-to-end

A complete walk-through — buy **100 YES contracts at 0.60** on market `12` from a self-custody wallet. Replace addresses, ids, and amounts with your own.

**Step 1 — Sign in with your wallet (SIWE).** Request a nonce, sign the EIP-4361 message with your wallet, and exchange it for a session cookie.

```shell
# 1a. get a nonce (also sets a temporary cookie)
curl -X POST https://calibri.io/api/v2/persona/identity/sessions/web3/nonce \
  -c cookies.txt -H 'content-type: application/json' \
  -d '{"address":"0xE1188438C85C98aADFf1a88f97764E607B4978C3"}'
# → { "nonce": "9f2c..." }

# 1b. sign the SIWE message in your wallet, then exchange it for a session
curl -X POST https://calibri.io/api/v2/persona/identity/sessions/web3 \
  -b cookies.txt -c cookies.txt -H 'content-type: application/json' \
  -d '{"message":"<EIP-4361 message>","signature":"0x<siwe signature>"}'
# → { "uid": "CC4BF46C", "csrf_token": "..." }   (session cookie now in cookies.txt)
```

**Step 2 — Fetch the market's CTF config.** This returns your Safe, the exchange, the YES/NO token ids, and any one-time approvals.

```shell
curl https://calibri.io/api/v2/atlas/account/wallet/markets/12 \
  -b cookies.txt
```

```json
{
  "exchange_address": "0xCf7Ed3AccA5a467e9e704C703E8D87F634fB0Fc9",
  "chain_id": 137,
  "domain_name": "Calibri CTF Exchange",
  "condition_id": "0x...",
  "yes_token_id": "7138...",
  "no_token_id": "4519...",
  "proxy_address": "0x0DECE7d83f8D47CD8dD8278c0F22c361C58577BD",
  "signature_type": 2,
  "safe_setup": { "ready": false, "calls": [ { "to": "0x...", "data": "0x...", "operation": 0, "nonce": 0, "hash": "0x9ab..." } ] }
}
```

**Step 3 — One-time: make the Safe trade-ready.** Only when `safe_setup.ready` is `false`. Sign each `call.hash` in your wallet and relay it (Calibri pays the gas).

```shell
curl -X POST https://calibri.io/api/v2/atlas/account/wallet/relay \
  -b cookies.txt -H 'content-type: application/json' \
  -d '{"safe":"0x0DECE7...","to":"0x...","data":"0x...","operation":0,"signature":"0x<sig over call.hash>"}'
```

**Step 4 — Fund (one-time / top-up).** Send USDC on-chain to your `proxy_address`. Calibri's watcher credits your `balance_safe` — no API call needed.

**Step 5 — Build and sign the EIP-712 order.** `maker` = your Safe, `signer` = your EOA. For a YES buy, use `yes_token_id`; amounts are 6-decimal USDC (`0.60 × 100 = 60` USDC collateral for `100` contracts).

```javascript
import { privateKeyToAccount } from 'viem/accounts'
const account = privateKeyToAccount('0x<your-eoa-key>')

const order = {
  salt:          BigInt('0x' + crypto.randomBytes(8).toString('hex')),
  maker:         cfg.proxy_address,                                  // your Safe
  signer:        account.address,                                   // your EOA
  taker:         '0x0000000000000000000000000000000000000000',
  tokenId:       BigInt(cfg.yes_token_id),                          // YES for a YES buy
  makerAmount:   60_000000n,                                        // 0.60 × 100, 6-dec USDC
  takerAmount:   100_000000n,                                       // 100 contracts, 6-dec
  expiration:    BigInt(Math.floor(Date.now()/1000) + 7*86400),
  nonce:         0n,
  feeRateBps:    0n,
  side:          0,                                                 // 0 = BUY
  signatureType: cfg.signature_type,                               // 2 = POLY_GNOSIS_SAFE
}

const signature = await account.signTypedData({
  domain: { name: cfg.domain_name, version: '1',   // the served domain_name — do not hard-code
            chainId: cfg.chain_id, verifyingContract: cfg.exchange_address },
  types:  { Order: [
    { name:'salt', type:'uint256' }, { name:'maker', type:'address' },
    { name:'signer', type:'address' }, { name:'taker', type:'address' },
    { name:'tokenId', type:'uint256' }, { name:'makerAmount', type:'uint256' },
    { name:'takerAmount', type:'uint256' }, { name:'expiration', type:'uint256' },
    { name:'nonce', type:'uint256' }, { name:'feeRateBps', type:'uint256' },
    { name:'side', type:'uint8' }, { name:'signatureType', type:'uint8' } ] },
  primaryType: 'Order',
  message: order,
})
```

**Step 6 — Submit the signed order.** Field names in `signed_order` are snake_case.

```shell
curl -X POST https://calibri.io/api/v2/atlas/account/orders \
  -b cookies.txt -H 'content-type: application/json' \
  -d '{
    "market":"12", "side":"yes", "ord_type":"limit", "volume":"100", "price":"0.60",
    "signed_order": {
      "salt":"5821...", "maker":"0x0DECE7...", "signer":"0xE11884...",
      "taker":"0x0000000000000000000000000000000000000000",
      "token_id":"7138...", "maker_amount":"60000000", "taker_amount":"100000000",
      "expiration":"1788000000", "nonce":"0", "fee_rate_bps":"0",
      "side":0, "signature_type":2, "signature":"0x..."
    }
  }'
# → 201 { "id": 305, "state": "wait", "remaining_volume": "100", ... }
```

**Step 7 — Track it.** Your order rests on the shared book until matched; matching and settlement then happen on-chain.

```shell
curl https://calibri.io/api/v2/pythia/orders/305 -b cookies.txt           # order state
curl https://calibri.io/api/v2/atlas/account/contracts -b cookies.txt  # your positions
```

**Step 8 — When the event resolves, redeem.** Your winning contracts are now worth the full `1.00` USDC each (no redemption fee — the fee was taken at trade time), but are **not** auto-paid. Sign a `redeemPositions` Safe tx and relay it (see [Redeeming payouts](#redeeming-payouts)); the USDC lands in your Safe (`balance_safe`), ready to withdraw. If Calibri never resolves, the [deadman switch](#resolution-uma-the-deadman-switch) voids the market and each contract redeems for `0.50`.

# Combos

A **combo** is one position over two or more markets ("legs"). You pick a side on each leg, and the combo pays `1.00` USDC per contract only if **every** leg goes your way. Combos are not traded on an order book: you ask for a price, market makers answer within a short quote window, and you accept the best price by signing one order. The API names these objects `combinations` and the price requests `rfqs` (requests for quote); in the app they are called combos.

**Units.** Every amount is a string in six-decimal base units: `1000000` = 1 USDC = 1 contract. Prices are on the same scale (`161549` = `0.161549`, a 16.15% chance).

**The flow.**

1. Read the rules and the markets that can be legs: [Combo rules](#combo-rules).
2. Once per wallet, sign the opt-in batch: [Combo opt-in](#combo-opt-in).
3. Ask for a price with your legs, `direction` and `amount`: [Ask for a combo price](#ask-for-a-combo-price). The price arrives when the quote window closes (`quote_window_ms`, 400 ms by default), on the `rfq` WebSocket stream and from [One combo request](#one-combo-request).
4. Accept before `expires_at_ms` (`accept_window_ms`, 10 seconds by default) by signing `order_to_sign`: [Accept a combo price](#accept-a-combo-price).
5. Follow the fill (`matched` → `mined` → `confirmed`). The contracts then show in [Your combo positions](#your-combo-positions).

**The price.** `final_price` has the fee inside it. For each maker quote at price `p` on `s` contracts the fee is `floor(s × fee_rate × p × (1 − p))` with `fee_rate` = `0.05`; only the member pays it, makers pay nothing. A buy of `amount` USDC buys `amount ÷ final_price` contracts, and `returns` (the contracts) is what the combo pays if every leg wins. A sell (cash-out) receives `contracts × (p − fee per contract)`. When makers offer less than you asked for, you pay `member_usdc`, which is less than `amount`.

**How a combo resolves.** As soon as one leg resolves against your side, the combo pays `0`. When every leg has resolved your way, it pays `1.00` per contract. A void leg pays half, so it halves the combo's payout; two void legs quarter it. In general a combo pays the product of its legs' payouts (each leg's `payout` is `numerator / denominator`).

<aside class="notice">
Combo requests can be turned off per deployment. While they are, every route here except positions, activity and the holder exits (redeem, compress, merge, collect) answers <code>404 combinations.disabled</code>. Holders can always exit.
</aside>

## <span class="request-type__get">GET</span> Combo rules

`GET /api/v2/atlas/public/combinations/eligible`<br/>
`GET /api/v2/atlas/public/combinations/eligible?event_id={id}`

> Response

```json
{
  "enabled": true,
  "label": "Combo",
  "min_legs": 2,
  "max_legs": 50,
  "min_stake": "1000000",
  "max_stake": "1000000000",
  "session_stake_cap": "1000000000",
  "quote_window_ms": 400,
  "accept_window_ms": 10000,
  "fee_rate": "50000",
  "max_buy_quote_price": "909090",
  "requests_per_minute": 15,
  "markets": [
    { "market_id": 101, "event_id": 12, "title": "Will X happen?", "combo_status": "enabled" }
  ]
}
```

### Description

Public, no session. The limits a slip needs before it asks for a price, and the markets that can be legs right now: enabled for combos, active, registered on-chain and not past their close. Cacheable for 5 seconds. `event_id` narrows `markets` to one event.

| Field | Meaning |
| ----- | ------- |
| `min_legs` / `max_legs` | Legs per combo. A buy needs at least 2 |
| `min_stake` / `max_stake` | Smallest and largest buy `amount` in USDC base units (`max_stake` also caps a sell, in contracts) |
| `session_stake_cap` | Largest accept a [session key](#session-trading-keys) may sign; above it, sign with the passkey |
| `quote_window_ms` | How long makers have to answer a request |
| `accept_window_ms` | How long you have to accept a price |
| `fee_rate` | The fee rate, on the six-decimal scale (`50000` = `0.05`) |
| `max_buy_quote_price` | The highest maker price accepted when you buy |
| `requests_per_minute` | Price requests allowed per rolling minute |

## <span class="request-type__get">GET</span> One combo

`GET /api/v2/atlas/public/combinations/{combo_key}`

> Response

```json
{
  "combo_key": "0x4f1c…",
  "market_id": 9001,
  "leg_count": 2,
  "legs": [
    { "market_id": 101, "side": "yes", "title": "Will X happen?", "event_id": 12, "state": "settled", "close_at": "2026-12-06T18:00:00.000Z", "price": null, "shown_price": null, "payout": { "numerator": "1", "denominator": "1" } },
    { "market_id": 102, "side": "no", "title": "Will Y happen?", "event_id": 14, "state": "active", "close_at": "2026-12-07T18:00:00.000Z", "price": "470000", "shown_price": null, "payout": null }
  ],
  "state": "active",
  "payout": null
}
```

### Description

Public, no session. One combo by its `combo_key`, with its legs, each leg's state and recorded `payout` for the chosen side, the state of the combo's own market, and once it has settled the ratio it paid (`payout.yes_numerator / payout.yes_denominator`). A leg's `price` is its market's last price for the chosen side. 404 `combination.not_found`.

## <span class="request-type__post">POST</span> Combo opt-in

`POST /api/v2/atlas/account/combinations/opt-in`

> Response

```json
{
  "opted_in": false,
  "safe": "0x0dece7d83f8d47cd8dd8278c0f22c361c58577bd",
  "nonce": "14",
  "calls": [{ "to": "0x…", "data": "0x…", "operation": 1, "nonce": "14", "hash": "0x…" }],
  "explains": ["handler", "usdc_approval", "token_approval"]
}
```

### Description

Builds the one-time Safe transaction that lets your wallet trade combos. It holds only the steps your Safe still needs, named in `explains`:

| `explains` | What it does |
| ---------- | ------------ |
| `handler` | Moves the Safe to the fallback handler that lets your trading key approve combo orders as well as single-market orders. Existing session keys keep working |
| `usdc_approval` | Lets the combo settlement contract take USDC when you accept a buy, in the same transaction as the purchase |
| `token_approval` | Lets the settlement contract move your combo contracts when you accept a cash-out |

Sign the returned call with your passkey and relay it through [Relay Safe transaction](#relay-safe-transaction). Nothing moves until you relay it. When the Safe is already opted in the answer is `opted_in: true` with no calls.

| Code | Meaning |
| ---- | ------- |
| 409 | `wallet.deposit_required` / `wallet.deploying` (no first deposit yet, or the Safe is still deploying) |
| 422 | `wallet.modified` (your wallet is under review) |
| 503 | `wallet.state_pending` (an earlier relay is not final yet; retry) |

## <span class="request-type__post">POST</span> Ask for a combo price

`POST /api/v2/atlas/account/combinations/rfqs`

> Body

```json
{
  "legs": [
    { "market_id": 101, "side": "yes" },
    { "market_id": 102, "side": "yes" },
    { "market_id": 103, "side": "no" }
  ],
  "direction": "buy",
  "amount": "10000000"
}
```

> Response (201)

```json
{
  "id": "0x9a3e…",
  "status": "open",
  "direction": "buy",
  "amount": "10000000",
  "combo_key": "0x4f1c…",
  "market_id": null,
  "legs": [
    { "market_id": 101, "side": "yes", "title": "Will X happen?", "event_id": 12, "state": "active", "close_at": "2026-12-06T18:00:00.000Z", "price": "620000", "shown_price": null, "payout": null }
  ],
  "final_price": null,
  "shares": null,
  "member_usdc": null,
  "fee": null,
  "returns": null,
  "estimated_price": "157728",
  "created_at_ms": 1765000000000,
  "window_closes_at_ms": 1765000000400,
  "expires_at_ms": null,
  "order_to_sign": null,
  "fill": null,
  "failure": null
}
```

### Description

Asks makers for a price on your legs. One market may appear once, on either side.

| Field | Type | Description | Required |
| ----- | ---- | ----------- | -------- |
| legs | array | 1 to `max_legs` `{market_id, side}`, `side` `yes` or `no`. A buy needs at least 2 | Yes |
| direction | string | `buy`, or `sell` to cash out a combo you hold | Yes |
| amount | string | Base units: USDC to spend for a buy, contracts to sell for a sell | Yes |

The answer is the request in status `open`. `estimated_price` is the product of the legs' last prices, before any quote and without the fee. The price arrives when the window closes: an `rfq.closed` frame on the `rfq` WebSocket stream, or read [One combo request](#one-combo-request). A sell's legs are those of the combo you hold; once one of its legs has resolved, [compress](#combo-holder-exits) that leg out first and sell the smaller combo.

| Code | Meaning |
| ---- | ------- |
| 409 | `combination.not_opted_in` (sign the [opt-in](#combo-opt-in) first) |
| 422 | `combination.too_many_legs`, `combination.too_few_legs`, `combination.legs_duplicate`, `combination.leg_not_eligible` (`legs` lists them), `combination.legs_conflict` (two legs that cannot both win; `legs` is the pair), `rfq.amount_invalid`, `rfq.amount_too_small`, `rfq.amount_too_large`, `rfq.insufficient_balance`, `rfq.insufficient_position`, `wallet.modified` |
| 429 | `rfq.limit` (`requests_per_minute`, with `Retry-After`), `rfq.too_many_open` |
| 503 | `rfq.unavailable`, `combination.fee_mismatch` |

## <span class="request-type__get">GET</span> One combo request

`GET /api/v2/atlas/account/combinations/rfqs/{id}`<br/>
`GET /api/v2/atlas/account/combinations/rfqs?status={status}&page=1&limit=25`

> Response (quoted)

```json
{
  "id": "0x9a3e…",
  "status": "quoted",
  "direction": "buy",
  "amount": "10000000",
  "combo_key": "0x4f1c…",
  "market_id": 9001,
  "legs": [
    { "market_id": 101, "side": "yes", "title": "Will X happen?", "event_id": 12, "state": "active", "close_at": "2026-12-06T18:00:00.000Z", "price": "620000", "shown_price": "624966", "payout": null },
    { "market_id": 102, "side": "yes", "title": "Will Y happen?", "event_id": 14, "state": "active", "close_at": "2026-12-07T18:00:00.000Z", "price": "530000", "shown_price": "534245", "payout": null },
    { "market_id": 103, "side": "no", "title": "Will Z happen?", "event_id": 15, "state": "active", "close_at": "2026-12-07T20:00:00.000Z", "price": "480000", "shown_price": "483845", "payout": null }
  ],
  "final_price": "161549",
  "shares": "61900819",
  "member_usdc": "9999999",
  "fee": "405372",
  "returns": "61900819",
  "estimated_price": "157728",
  "created_at_ms": 1765000000000,
  "window_closes_at_ms": 1765000000400,
  "expires_at_ms": 1765000010450,
  "order_to_sign": {
    "domain": { "name": "Calibri Combinations", "version": "1", "chainId": 137, "verifyingContract": "0x…" },
    "types": { "Order": [
      { "name": "rfqId", "type": "bytes32" }, { "name": "member", "type": "address" },
      { "name": "comboKey", "type": "bytes32" }, { "name": "direction", "type": "uint8" },
      { "name": "amount", "type": "uint256" }, { "name": "limit", "type": "uint256" },
      { "name": "expiry", "type": "uint256" }, { "name": "nonce", "type": "uint256" }
    ] },
    "primaryType": "Order",
    "message": { "rfqId": "0x9a3e…", "member": "0x0dec…", "comboKey": "0x4f1c…", "direction": 0, "amount": "10000000", "limit": "161549", "expiry": 1765000130, "nonce": "0x…" },
    "order_hash": "0x…",
    "session_digest": "0x…"
  },
  "fill": null,
  "failure": null
}
```

### Description

One of your requests (404 `rfq.not_found` for one that is not yours), or your requests newest first, filtered by `status` and paginated in headers (see [Pagination](#pagination)).

Once quoted:

| Field | Meaning |
| ----- | ------- |
| `final_price` | The price per contract with the fee inside: the chance the combo states, and the order's `limit` |
| `shares` | Contracts the price buys (or sells) |
| `member_usdc` | Buy: what you pay. Sell: what you receive |
| `fee` | The fee inside the price, in USDC |
| `returns` | Buy: what the combo pays if every leg wins (one USDC per contract). Sell: what you receive |
| `expires_at_ms` | Accept before this (server clock) |
| `legs[].shown_price` | Each leg's price scaled so the legs multiply to `final_price` |
| `order_to_sign` | The EIP-712 order to sign, unchanged. `direction` 0 is a buy, 1 a sell |

`status` moves `open` → `quoted` or `no_quotes`; `quoted` → `accepted`, `expired` or `withdrawn`; `accepted` → `filling` → `filled`, `partially_filled` (makers offered less than the amount) or `failed`. After an accept, `fill` is `{status, tx, filled_shares, filled_usdc, filled_fee}` with `status` `matched`, `mined`, `retrying`, `confirmed` or `failed`, and a failed request carries `failure: {reason, party}`.

## <span class="request-type__post">POST</span> Accept a combo price

`POST /api/v2/atlas/account/combinations/rfqs/{id}/accept`

> Body

```json
{ "signature": "0x…", "signature_kind": "session" }
```

### Description

Accepts the quoted price with your signature over `order_to_sign`, exactly as returned. Answers the request in status `accepted`; a repeat returns the first answer. Progress then arrives on the `rfq` stream as `fill.status` frames.

| `signature_kind` | What signs |
| ---------------- | ---------- |
| `session` | Your [session trading key](#session-trading-keys) signs `order_to_sign.session_digest`. Up to `session_stake_cap` |
| `passkey` | Your passkey signs `order_hash`, wrapped as a Safe contract signature |
| `owner` | Your wallet's owner key signs the typed data |

A price lasts `accept_window_ms` (10 seconds by default), so turn on a session key before you ask for a price: a passkey prompt may not finish in time.

| Code | Meaning |
| ---- | ------- |
| 409 | `rfq.expired`, `rfq.no_quotes`, `rfq.not_quoted`, `rfq.leg_closed`, `combination.not_opted_in` |
| 422 | `order.signature_invalid`, `session.grant_not_live`, `session.not_installed`, `session.stake_cap` (sign with the passkey), `wallet.modified` |

## <span class="request-type__delete">DELETE</span> Withdraw a combo request

`DELETE /api/v2/atlas/account/combinations/rfqs/{id}`

### Description

Withdraws a request that is still `open` or `quoted` and returns it in status `withdrawn`. 409 `rfq.not_withdrawable` once it has been accepted or has ended.

## <span class="request-type__get">GET</span> Your combo positions

`GET /api/v2/atlas/account/combinations/positions?state=open`<br/>
`GET /api/v2/atlas/account/combinations/positions?state=settled`

> Response

```json
[
  {
    "combo_key": "0x4f1c…",
    "market_id": 9001,
    "legs": [
      { "market_id": 101, "side": "yes", "title": "Will X happen?", "event_id": 12, "event_slug": "will-x-happen", "state": "settled", "close_at": "2026-12-06T18:00:00.000Z", "price": null, "shown_price": null, "payout": { "numerator": "1", "denominator": "1" } },
      { "market_id": 102, "side": "yes", "title": "Will Y happen?", "event_id": 14, "event_slug": "will-y-happen", "state": "active", "close_at": "2026-12-07T18:00:00.000Z", "price": null, "shown_price": null, "payout": null }
    ],
    "yes": { "qty": "61900819", "pending_qty": "0", "locked_qty": "0" },
    "no": { "qty": "0", "pending_qty": "0", "locked_qty": "0" },
    "cost": "9999999",
    "current_return": "61900819",
    "status": "open",
    "actions": { "sell": false, "compress": [0], "redeem": { "yes": false, "no": false }, "merge": false, "collect": false },
    "claim": null,
    "deferred": []
  }
]
```

### Description

The combos your Safe holds (`state=open`, the default) or has settled (`state=settled`). `yes` is the "all legs win" side, `no` the "not all legs win" side.

| Field | Meaning |
| ----- | ------- |
| `qty` | The whole holding, including `pending_qty` (a fill not confirmed yet) and `locked_qty` (offered in a cash-out request). Free = `qty − pending_qty − locked_qty` |
| `cost` | What you paid |
| `current_return` | What the holding pays if every unresolved leg goes your way; after settlement, what is still to collect |
| `status` | `pending` (a fill not confirmed), `awaiting_result` (a leg has closed and has no result yet), `redeemable`, `settled` or `open` |
| `actions.sell` | A cash-out request is possible now: nothing pending, nothing settled, no leg closed without a result |
| `actions.compress` | Indexes of resolved legs that can be settled out of the combo |
| `actions.redeem` | Which side can be redeemed now |
| `claim` | After settlement: `{value, redeemed}` in USDC |
| `legs[].payout` | The leg's recorded payout for your side: `1/1` won, `0/1` lost, `1/2` void |

## <span class="request-type__get">GET</span> Your combo activity

`GET /api/v2/atlas/account/combinations/activity?limit=50&page=1`<br/>
`GET /api/v2/atlas/account/combinations/activity?after={cursor}&limit=50`<br/>
`GET /api/v2/atlas/account/combinations/activity?since_ms={ms}&limit=50`

> Response

```json
[
  { "kind": "fill", "combo_key": "0x4f1c…", "market_id": 9001, "side": "yes", "amount": "61900819", "usdc": "9999999", "tx": "0x…", "at_ms": 1765000012000, "cursor": "001765000012000:f:00000000000000000042", "rfq_id": "0x9a3e…", "direction": "buy" }
]
```

### Description

Your combo history: fills (a sold fill is a cash-out), `merge`, `compress`, `redeem`, `transfer_in`, `transfer_out`, `settlement`, and `result_deferred` / `result_claimed` for a result kept for you and later collected. Newest first by `page`; with `after` (a row's `cursor`) or `since_ms`, oldest first, so you can read the whole history page by page. `Total` in the headers counts every row. `amount` is contracts and `usdc` is USDC, both in base units.

## <span class="request-type__post">POST</span> Combo holder exits

`POST /api/v2/atlas/account/combinations/redeem` — `{ "combo_key": "0x…", "side": "yes" }`<br/>
`POST /api/v2/atlas/account/combinations/compress` — `{ "combo_key": "0x…", "side": "yes", "leg": { "market_id": 101 }, "amount": "61900819" }`<br/>
`POST /api/v2/atlas/account/combinations/merge` — `{ "combo_key": "0x…", "amount": "1000000" }`<br/>
`POST /api/v2/atlas/account/combinations/collect` — `{ "op_id": "42" }`

> Response

```json
{
  "operation_id": 77,
  "safe": "0x0dece7d83f8d47cd8dd8278c0f22c361c58577bd",
  "nonce": "15",
  "calls": [{ "to": "0x…", "data": "0x…", "operation": 0, "nonce": "15", "hash": "0x…" }],
  "resumable": false
}
```

### Description

Each route builds a Safe transaction for you to sign and relay through [Relay Safe transaction](#relay-safe-transaction). Nothing moves until you relay it, and Calibri pays the network fee. These work even while new combo requests are turned off.

| Route | What it does |
| ----- | ------------ |
| `redeem` | Pays out the whole free balance of `side` once its value is known: `yes` when every leg has resolved, `no` as soon as a leg loses. Else 422 `combination.not_redeemable` |
| `compress` | Settles one resolved leg out of the combo: `amount` contracts become the same combo without that leg, at the value the leg paid (a won leg keeps them all, a void leg keeps half). Compressing the last leg pays USDC. 422 `combination.leg_not_resolved` before the leg has a result |
| `merge` | Swaps `amount` pairs of one `yes` and one `no` contract for `amount` USDC |
| `collect` | Collects a result an earlier operation kept for you (`actions.collect`, `deferred[]`) |

Refusals: 404 `combination.not_found`; 422 `combination.position_pending` (a fill not confirmed yet), `combination.insufficient_position`, `wallet.modified` (a wallet under review may only redeem); 503 `wallet.state_pending`. The relay checks your holdings again and answers 409 `combination.plan_stale` when they changed: build again.

## Combo WebSocket stream

Subscribe to the private `rfq` stream (`?stream=rfq`, see [Websocket](#websocket)) to follow your requests. Each frame is `{"rfq": <message>}`:

| `type` | When |
| ------ | ---- |
| `rfq.created` | Your request was opened; `rfq` is the request |
| `rfq.closed` | The quote window closed, or the request was withdrawn; `rfq` is the request with its price, or `no_quotes` |
| `fill.status` | Your accepted fill moved: `status` (`matched`, `mined`, `retrying`, `confirmed`, `failed`), `tx`, `filled_shares`, `filled_usdc`, `filled_fee`, and `failure` when it failed |
| `error` | A refusal, with its `code` |


# Public

## <span class="request-type__get">GET</span> Alive

`/public/health/alive`

### Description

Check that the trade engine is running. Occasionally the trade engine will be temporarily taken offline for udpates and general maintenance. Maintenence will usually not take longer than a few minutes.

### Responses

| Code | Description                                   |
| ---- | --------------------------------------------- |
| 200  | Trade engine is running, trading is available |

## <span class="request-type__get">GET</span> Currencies

`GET /api/v2/atlas/public/currencies`<br/>
`GET /api/v2/atlas/public/currencies/{id}`

> Response

```json
[
  {
    "id": "usdc",
    "name": "USD Coin",
    "symbol": "USDC",
    "type": "coin",
    "precision": 6,
    "subunit_to_unit": 1000000,
    "min_collection_amount": "0.10",
    "withdraw_fee": "1.00",
    "deposit_fee": "0",
    "position": 1,
    "visible": true,
    "deposit_enabled": true,
    "withdrawal_enabled": true,
    "blockchain_key": "polygon",
    "icon_url": "https://…",
    "min_confirmations": 12,
    "explorer_transaction": "https://polygonscan.com/tx/#{txid}",
    "explorer_address": "https://polygonscan.com/address/#{address}",
    "min_withdraw_amount": "1.00",
    "min_deposit_amount": "0.10"
  }
]
```

### Description

The currency registry. `GET /currencies/{id}` returns one. Collateral is **USDC** (6-decimal) on the chain named by `blockchain_key`; use `explorer_address` / `explorer_transaction` to link out. See the [Currency](#currency) model.

<aside class="notice">
Several fields on this model (<code>deposit_fee</code>, <code>withdraw_fee</code>, <code>min_withdraw_amount</code>, <code>deposit_enabled</code>, <code>withdrawal_enabled</code>, the layer-two fields) describe an <strong>operator-custodied</strong> funding flow that Calibri does not run. They are retained for schema stability and should be ignored — funding and withdrawal happen on your own Safe. See <a href="#funding-your-wallet">Funding your wallet</a>.
</aside>

## <span class="request-type__get">GET</span> Server timestamp

`GET /api/v2/atlas/public/timestamp`

> Response

```json
{ "timestamp": 1795000000000 }
```

### Description

Server time in Unix **milliseconds** — use it to check clock skew before signing HMAC requests (`X-Auth-Nonce`).

# Account

## <span class="request-type__get">GET</span> Get transaction history

`/account/transactions`

### Description

Retrieve your ledger history with flexible filtering options — trades, referral earnings, and maker rewards.

Transactions can be filtered by currency (matches both credit and debit currencies), transaction type, time range, and specific transaction ID. Results are paginated and can be ordered by creation time.

### Parameters

| Name      | Located in | Description                                                                                                 | Required | Schema  |
| --------- | ---------- | ----------------------------------------------------------------------------------------------------------- | -------- | ------- |
| currency  | query      | Filter by currency code (matches credit or debit currency, e.g., "btc", "usdc")                             | No       | string  |
| type      | query      | Filter by transaction type: 'trade', 'referral', 'maker_reward'                                             | No       | string  |
| txid      | query      | Filter by specific transaction ID                                                                           | No       | string  |
| time_from | query      | Start timestamp (Unix timestamp in seconds)                                                                 | No       | integer |
| time_to   | query      | End timestamp (Unix timestamp in seconds)                                                                   | No       | integer |
| order_by  | query      | Sort order: 'asc' or 'desc' (default: 'desc')                                                               | No       | string  |
| page      | query      | Page number (default: 1, min: 1)                                                                            | No       | integer |
| limit     | query      | Results per page (default: 50, min: 1, max: 1000)                                                           | No       | integer |

### Response Headers

| Header   | Description                  |
| -------- | ---------------------------- |
| Total    | Total number of transactions |
| Page     | Current page number          |
| Per-Page | Number of results per page   |

### Responses

| Code | Description                   | Schema                          |
| ---- | ----------------------------- | ------------------------------- |
| 200  | Transaction history retrieved | [ [Transaction](#transaction) ] |
| 401  | Authentication required       | Error array                     |
| 422  | Validation error              | Error array                     |

### Example Request

```javascript
const axios = require("axios");
const sign = require("./sign");

getTransactions = async () => {
  const baseUrl = "https://calibri.io";
  const method = "GET";
  // The query string is part of the signed path — sign this exact string.
  const path = `/api/v2/atlas/account/transactions?currency=usdc&type=deposit&limit=25&page=1`;
  const url = `${baseUrl}${path}`;
  const headers = sign(method, path);

  const axiosConfig = {
    method: method,
    url: url,
    headers: headers,
  };

  try {
    const results = await axios(axiosConfig);
    console.log(JSON.stringify(results.data, undefined, 2));
  } catch (err) {
    console.log(err);
  }
};

getTransactions();
```

## <span class="request-type__get">GET</span> Balance

`/account/balances/{currency}`

### Description

Get single account balance by currency code eg. 'btc'

### Parameters

| Name     | Located in | Description        | Required | Schema |
| -------- | ---------- | ------------------ | -------- | ------ |
| currency | path       | The currency code. | Yes      | string |

### Responses

| Code | Description                     | Schema              |
| ---- | ------------------------------- | ------------------- |
| 200  | Get account balance by currency | [Account](#account) |

## <span class="request-type__get">GET</span> All balances

`/account/balances`

### Description

Get account balances for all currencies

### Parameters

| Name    | Located in | Description                                                | Required | Schema  |
| ------- | ---------- | ---------------------------------------------------------- | -------- | ------- |
| limit   | query      | Limit the number of returned paginations. Defaults to 100. | No       | integer |
| page    | query      | Paginated page number.                                     | No       | integer |
| nonzero | query      | Filter non zero balances.                                  | No       | Boolean |

### Responses

| Code | Description       | Schema                  |
| ---- | ----------------- | ----------------------- |
| 200  | Array of balances | [ [Account](#account) ] |

<aside class="notice">
Funding and withdrawal are <strong>on-chain actions on your own Safe</strong>, not API calls — see <a href="#funding-your-wallet">Funding your wallet</a> and <a href="#withdrawing">Withdrawing</a>. Calibri holds no balance for you, so there are no deposit, withdrawal, beneficiary, or internal-transfer endpoints, and no funding fees.
</aside>

## <span class="request-type__get">GET</span> Account limits

`GET /api/v2/atlas/account/limits`

### Description

Your account limits. Useful for pre-validating an action before submission.

## <span class="request-type__get">GET</span> PnL by asset

`GET /api/v2/atlas/account/stats/pnl`

> Response

```json
[
  {
    "currency": "usdc",
    "pnl_currency": "usdc",
    "total_credit": "1200.00",
    "total_debit": "1000.00",
    "average_buy_price": "0.55",
    "average_sell_price": "0.62",
    "average_balance_price": "1.00",
    "total_balance_value": "200.00"
  }
]
```

### Description

Per-asset profit-and-loss summary. Query `pnl_currency` to value the result in a chosen currency (default `usdc`).

## <span class="request-type__get">GET</span> Referral earnings

`GET /api/v2/atlas/account/referrals/earnings`

> Response

```json
{
  "total_earned_by_currency": { "usdc": "12.50" },
  "by_referred": [
    { "earned_by_currency": { "usdc": "5.00" }, "last_trade_at": "2026-07-19T10:00:00Z" }
  ]
}
```

### Description

Commission you have earned from members you referred, in total and broken down per referred member.

## <span class="request-type__get">GET</span> Preferences

`GET /api/v2/atlas/account/preferences`<br/>
`PUT /api/v2/atlas/account/preferences`

### Description

Read or update member preferences (e.g. leaderboard opt-out and other display settings). `PUT` accepts the fields to change.

# Fees

Calibri charges **one trading fee**: a **taker fee**, paid by the taker (the side that crosses the book and fills a resting order). **Makers pay no fee.** The fee is charged **once, at the moment of the trade** — settlement and on-chain redemption take **no further fee**, so a winning contract always pays the full `1.00`.

### The fee is price-dependent (a bell curve)

The taker fee is **not** a flat percentage of notional. It peaks at price `0.50` and falls to zero at the extremes (`0.00` and `1.00`), following:

```
fee = rate × volume × price × (1 − price)
```

where `price` is the trade price (a probability in `(0,1)`), `volume` is the number of contracts, and `rate` is the market's taker rate. In practice: you pay the most fee on coin-flip prices (near `0.50`) and very little on lopsided prices (near `0.05` or `0.95`), and the fee scales with your fill size. Any sub-unit residue rounds **up**.

In the usual notation, `fee = C × rate × P × (1 − P)`: 100 contracts at `P = 0.50` with `rate = 0.07` gives `$1.75`. Note it is **not** `rate × volume × min(P, 1 − P)`: that has the same shape and is **double** this at mid-market.

### The fee is reserved when you place, not when you fill

Placing an order locks the maximum taker fee that fill could incur, **on top of**
the collateral, so a fee is never taken out of the collateral backing a contract.
A limit order reserves `ceil(rate × volume × price × (1 − price))`; a market order
reserves a conservative `ceil(max_spend × rate)`; a `post_only` order reserves
**nothing**, because it can never be a taker. The unconsumed remainder is released
when the order rests, completes, or is cancelled. Size your available-balance
checks against `collateral + max fee`.

### Where the rate comes from

The `rate` is expressed in **basis points** (`10000 bps = 100%`) and resolved **per market** — a per-event override, else the market's fee-category default, else a global fallback. **Rates are operator-set and vary by market**, so this document does not quote a number. Discover the applicable rate from the data, not from here:

- **Per market:** `effective_taker_fee_rate_bps` on the [event/market payload](#list-events).

The applicable rate is bound into the order you sign, so you always sign for the fee you will pay. The on-chain `fee_rate_bps` field on the order itself is `0`; the taker fee is collected separately on-chain from your Safe at settlement, against the capped allowance you granted during Safe setup.

### Rewards — maker rebate & referral

Two rewards are funded from the taker fee, each a percentage of it (operator-set per category, and may be zero — no rate is quoted here):

- **Maker rebate** — when your **resting** order is filled (you provided liquidity), you earn a share of the taker's fee.
- **Referral reward** — when a member you referred trades **as the taker**, you (the referrer) earn a share of their fee.

Rewards **accrue as you trade** (a `pending` record is written; no money moves for the reward at trade time) and are paid out on a **daily sweep, independent of market settlement**. Watch the balance accrue live via [Pending rewards](#pending-rewards); payouts are made on-chain to your Safe. If a market is **voided**, your taker fee is refunded and each contract pays `0.50` (see [Voids and postponements](#voids-and-postponements)); still-pending rewards are removed, but rewards already paid are **not** clawed back.

# Websocket

```javascript
// The upgrade request is signed like any other GET: the path INCLUDING
// the ?stream= query string, and an empty body.
const sign = require("./sign");

const path =
  "/api/v2/websocket/private?stream=12.ob-inc&stream=order&stream=trade&stream=balance";

const headers = sign("GET", path); // GET, path-with-query, no body
```

The high performance websocket provides near realtime updates on the orderbook, your orders and balances.

The orderbook endpoint does not require authenticaiton, while the private endpoints (orders, trades, and balances) do require authentication.

<aside class="warning">
The private upgrade request is HMAC-signed exactly like a REST call, so the signed <code>path</code> must include the <strong>full <code>?stream=…</code> query string</strong> you connect with. Signing the bare path will fail.
</aside>

To connect to the private endpoints on the websocket, send the authentication headers with the connection request, similar to the REST authentication, and subscribe to the streams you are interested in.
You can combine multiple subscriptions in one request, and also provide the subscriptions at the same time as connecting - ie. you only need 1x request to get fully connected.

You can also combine the public and private streams into one so that you only need to maintain 1x connection for example `?stream=12.ob-inc&stream=order&stream=trade&stream=balance`

### Channel reference

Subscribe by adding one or more `stream=` query params to the connection URL. `{market}` is a market id; `{period}` a k-line period.

| Stream | Type | Auth | Payload |
| ------ | ---- | ---- | ------- |
| `{market}.ob-snap` | public | none | Full order-book snapshot (sent once on subscribe) — [Snapshot](#websocket-orderbook-snapshot) |
| `{market}.ob-inc` | public | none | Order-book increments — [Increment](#websocket-orderbook-increment). Subscribing to `.ob-inc` also delivers an initial `.ob-snap` |
| `{market}.kline-{period}` | public | none | OHLC candle updates — `[ts, o, h, l, c, v]` |
| `{market}.trades` | public | none | Public trade tape (matched contracts) |
| `crypto.{symbol}` | public | none | Underlying-asset price ticks — [Crypto price feed](#crypto-price-feed) |
| `order` | private | session / HMAC | Your [order](#order-stream) create/update/fill/cancel events |
| `trade` | private | session / HMAC | Your [own fills](#trade-stream) |
| `balance` | private | session / HMAC | Your [balance](#balance-stream) changes |

Each incoming message is a JSON object keyed by the stream name (e.g. `{ "12.ob-inc": { … } }`, `{ "order": { … } }`), so a single handler can switch on the key. Order-book increments carry a `sequence` — if it skips, re-subscribe to get a fresh `.ob-snap` and resume.

<aside class="notice">
The private <code>order</code> / <code>trade</code> / <code>balance</code> field shapes shown in the examples below are the current contract; individual field names in the private-stream serializers may evolve — key your integration on the stream name and parse defensively.
</aside>

## <span class="request-type__get">SUBSCRIBE</span> Orderbook

```javascript
const WebSocket = require("ws");

async function connectWssPublic() {
  try {
    const baseUrl = `wss://calibri.io/api/v2`;
    const streams = "?stream=12.ob-inc&stream=15.ob-inc";
    const path = `/websocket/public${streams}`;

    ws = new WebSocket(`${baseUrl}${path}`);
  } catch (err) {
    console.log(err);
  }

  ws.on("open", () => {
    console.log("Connected to websocket");
  });

  ws.on("message", function message(data) {
    data = JSON.parse(data);
    console.log(JSON.stringify(data, undefined, 2));

    if (["ob-snap", "ob-inc"].includes(data)) {
      // handle all subscribed markets
      // updateOrderBook(data);
    }
  });
}

connectWssPublic();
```

`?stream={market}.ob-inc`

### Description

Subscribe to orderbook updates for the specified market. You can subscribe to multiple markets at the same time by adding each market as a param, eg

`?stream=12.ob-inc&15.ob-inc`

Note: if the amount is empty "", the order has been removed from the orderbook

### Parameters

| Name            | Located in | Description                        | Required | Schema |
| --------------- | ---------- | ---------------------------------- | -------- | ------ |
| {market}-ob.inc | query      | Name of the market to subscribe to | yes      | string |

### Responses

| Description | Schema                                          |
| ----------- | ----------------------------------------------- |
| snapshot    | [ [Snapshot](#websocket-orderbook-snapshot) ]   |
| increment   | [ [Increment](#websocket-orderbook-increment) ] |

## <span class="request-type__get">SUBSCRIBE</span> K-Line

```javascript
const WebSocket = require("ws");

async function connectWssPublic() {
  try {
    const baseUrl = `wss://calibri.io/api/v2`;
    const streams = "?stream=12.kline-15m";
    const path = `/websocket/public${streams}`;

    ws = new WebSocket(`${baseUrl}${path}`);
  } catch (err) {
    console.log(err);
  }

  ws.on("open", () => {
    console.log("Connected to websocket");
  });

  ws.on("message", function message(data) {
    data = JSON.parse(data);
    console.log(JSON.stringify(data, undefined, 2));

    if (["kline-"].includes(data)) {
      // handle all subscribed markets
      // updateOrderBook(data);
    }
  });
}

connectWssPublic();
```

`?stream={market}.kline-{period}`

### Description

Subscribe to the K-LINE (OHLC) for the specified market to get updates on the OHLC for each period. Similary to the otherendpoints, you can combine streams into a single subscription request.

### Parameters

| Name     | Located in | Description                                                                                            | Required | Schema |
| -------- | ---------- | ------------------------------------------------------------------------------------------------------ | -------- | ------ |
| {market} | query      | Name of the market to subscribe to                                                                     | yes      | string |
| {period} | query      | The period to get updates at "1m", "5m", "15m", "30m", "1h", "2h", "4h", "6h", "12h", "1d", "3d", "1w" | yes      | string |

### Responses

| Name                    | Type     | Description                                        |
| ----------------------- | -------- | -------------------------------------------------- |
| {market}.kline-{period} | object   | Key name of the OHLC for the market and period     |
| OHLC for that period    | [number] | Array of Timestamp, Open, High, Low, Close, Volume |

## <span class="request-type__get">SUBSCRIBE</span> Crypto price feed

```javascript
const ws = new WebSocket(
  "wss://calibri.io/api/v2/websocket/public?stream=crypto.BTC-USD"
);

ws.on("message", (raw) => {
  const data = JSON.parse(raw);
  const tick = data["crypto.BTC-USD"];
  if (!tick) return;
  // tick.price is the live price; tick.bucket_open is the level to beat.
});
```

> Message:

```json
{
  "crypto.BTC-USD": {
    "product_id": "BTC-USD",
    "price": 64231.7,
    "timestamp": 1795000123,
    "bucket_start": 1795000000,
    "bucket_open": 64200.0,
    "bucket_seconds": 300
  }
}
```

`?stream=crypto.{symbol}`

### Description

Live ticks for an **underlying asset** — the same venue the candle-direction
markets settle against, republished on our own socket so every client sees one
consistent view. Public, no authentication. `{symbol}` is a Coinbase product id
(`BTC-USD`); [`GET /public/assets`](#asset-symbols) lists what is being recorded.

Throttled to roughly one message per second, newest-wins — the underlying
exchange ticker fires on every match, which is far more than a chart needs.

| Field | Description |
| ----- | ----------- |
| `product_id` | The symbol |
| `price` | Latest price |
| `timestamp` | Unix **seconds** — the same unit [asset prices](#asset-prices-ticks) uses, so history and live ticks concatenate directly |
| `bucket_start` | Opening instant of the candle currently forming |
| `bucket_open` | That candle's open — the level a candle-direction window is judged against, so a client arriving mid-window still sees it |
| `bucket_seconds` | Width of the forming candle |

<aside class="notice">
<code>bucket_open</code> is the first price <strong>this feed</strong> observed in the bucket — the same tick as the exchange's candle open in all but pathological cases. It is for <strong>drawing</strong>. Settlement always reads the authoritative candle; for the definitive number use <a href="#asset-window">Asset window</a>, whose <code>confirmed</code> flag tells you when it can no longer change.
</aside>

This feed is **disabled by default** per deployment — a deployment does not open
an outbound exchange connection unless it asked to. Where it is off, no
`crypto.*` messages are delivered.

## <span class="request-type__get">SUBSCRIBE</span> Private

```javascript
async function connectWssPrivate() {
  try {
    const baseUrl = `wss://calibri.io/api/v2`;
    const streams =
      "?stream=12.ob-inc&stream=15.ob-inc&stream=order&stream=trade&stream=balance";
    const path = `/websocket/private${streams}`;

    // Sign the FULL path, query string included.
    const headers = sign("GET", `/api/v2${path}`);

    ws = new WebSocket(`${baseUrl}${path}`, { headers });
  } catch (err) {
    console.log(err);
  }

  ws.on("open", () => {
    console.log("Connected to websocket");
  });

  ws.on("message", (data) => {
    data = JSON.parse(data);
    console.log(JSON.stringify(data, undefined, 2));

    if (data["12.ob-snap"] || data["12.ob-inc"]) {
      // handle orderbook updates for subscribed markets
      // updateOrderBook(data);
    }
    if (data["order"]) {
      // handleOwnOrderUpdate(data);
    }
    if (data["trade"]) {
      // handleOwnTradeUpdate(data);
    }
    if (data["balance"]) {
      // handleBalanceUpdate(data);
    }
  });
}

connectWssPrivate();
```

Subscribe to your account and receive real-time updates on your orders, trades, and balances.

**Important:** You can subscribe to ALL streams (both public and private) in a single WebSocket connection using the `/websocket/private` endpoint. This is the recommended approach as it minimizes connection overhead and provides a unified stream of all market events.

**Private streams only:**

`?stream=order&stream=trade&stream=balance`

**Combining public orderbook + private streams (recommended):**

`?stream=12.ob-inc&stream=order&stream=trade&stream=balance`

**Benefits of combining streams:**

- Single WebSocket connection for all updates
- Synchronized view of orderbook changes and your order executions
- Real-time balance updates as trades execute
- Reduced latency and connection overhead

### Order Stream

**Subscription:** `?stream=order`

Receive real-time updates when your orders are created, updated, filled, or canceled.

**Response Format:**

```json
{
  "order": {
    "id": 173757,
    "side": "yes",
    "ord_type": "limit",
    "price": "0.60",
    "state": "wait",
    "market": "12",
    "created_at": "2023-12-08T08:46:59+01:00",
    "updated_at": "2023-12-08T08:46:59+01:00",
    "origin_volume": "100",
    "remaining_volume": "100",
    "locked": "60.0",
    "contracts_count": 0
  }
}
```

**Order Update Triggers:**

- Order created and accepted
- Order partially filled
- Order fully filled (state changes to "done")
- Order canceled
- Order rejected

### Trade Stream

**Subscription:** `?stream=trade`

Receive real-time updates when your orders are matched and trades are executed.

**Response Format:**

```json
{
  "trade": {
    "id": 12345,
    "order_id": 173757,
    "price": "0.60",
    "amount": "100",
    "total": "60.0",
    "market": "12",
    "side": "yes",
    "taker_type": "no",
    "fee_currency": "usdc",
    "fee": "0.002",
    "fee_amount": "0.12",
    "created_at": "2023-12-08T08:47:01+01:00"
  }
}
```

**Trade Event Triggers:**

- Your limit order is matched (you are the maker)
- Your market order is executed (you are the taker)
- Your order is partially filled

### Balance Stream

**Subscription:** `?stream=balance`

Receive real-time updates when your account balances change. Balance updates are triggered by trading activity, order placement, and order cancellation.

**Response Format:**

```json
{
  "balance": {
    "currency": "usdc",
    "balance": "10000.00",
    "locked": "60.00",
    "available": "9940.00",
    "updated_at": 1702027621000
  }
}
```

**Response Fields:**

| Field      | Type    | Description                                                      |
| ---------- | ------- | ---------------------------------------------------------------- |
| currency   | string  | Currency code (`usdc`)                                           |
| balance    | string  | Total balance (available + locked). String for decimal precision |
| locked     | string  | Amount currently locked in open orders and their fee reserve     |
| available  | string  | Available balance for trading (balance - locked)                 |
| updated_at | integer | Unix timestamp in milliseconds when balance was updated          |

<aside class="notice">
These figures track the pool that collateralises your orders — the off-chain mirror of your Safe, i.e. <code>balance_safe</code> / <code>locked_safe</code> on the <a href="#all-balances">balances endpoint</a>. The stream reflects engine-side movements. Funds arriving in or leaving your Safe on-chain are reconciled by the watcher and are best read from the balances endpoint.
</aside>

**Balance Update Triggers:**

1. **Order Creation** - Locks USDC collateral, plus the taker-fee reserve, when an order is placed
2. **Order Cancellation** - Unlocks the collateral and any unconsumed fee reserve when the unmatched remainder is canceled
3. **Partial Fill** - Each partial fill keeps the matched collateral locked against the new contract
4. **Order Rejection** - Collateral unlock if order validation fails after initial lock
5. **Redemption** - USDC returns to your Safe after you [redeem](#redeeming-payouts) a winning position, and the mirror is credited
6. **Void** - A voided market pays `0.50` per contract on both outcomes and refunds the taker fee

<aside class="warning">
Settlement does <strong>not</strong> credit a winner automatically. On-chain resolution only makes the winning outcome token redeemable — the balance moves when <strong>you redeem</strong>. Do not wait on a balance event at resolution time.
</aside>

**Example 1: Order Creation (Collateral Lock)**

When you place a YES order for 100 contracts @ `0.60` USDC, `60.00` USDC of collateral is locked — plus the taker-fee reserve (`1.68` at a 7% rate; see [Fees](#fees)):

```json
{
  "balance": {
    "currency": "usdc",
    "balance": "10000.00",
    "locked": "61.68",
    "available": "9938.32",
    "updated_at": 1702027621000
  }
}
```

**Example 2: Order Cancellation (Collateral Unlock)**

When you cancel the unmatched remainder, the locked USDC and the unconsumed fee reserve are released:

```json
{
  "balance": {
    "currency": "usdc",
    "balance": "10000.00",
    "locked": "0.00",
    "available": "10000.00",
    "updated_at": 1702027625000
  }
}
```

**Example 3: Redemption (after you claim a win)**

Resolution alone moves nothing. Once you [redeem](#redeeming-payouts), each winning contract pays the full `1.00` USDC into your Safe (no settlement or redemption fee — the platform fee was taken at trade time) and the mirror is credited:

```json
{
  "balance": {
    "currency": "usdc",
    "balance": "10040.00",
    "locked": "0.00",
    "available": "10040.00",
    "updated_at": 1702027630000
  }
}
```

**Example 4: Partial Fill**

When your order is partially filled (50 of 100 contracts match), the matched collateral remains locked against the new contract:

```json
{
  "balance": {
    "currency": "usdc",
    "balance": "10000.00",
    "locked": "61.68",
    "available": "9938.32",
    "updated_at": 1702027635000
  }
}
```

**Important Notes:**

- **Atomic Updates**: Balance updates are atomic - you receive one update per currency per event
- **Single Settlement Currency**: Markets are collateralised and settled in **USDC** - balance updates track your USDC collateral and payouts
- **Timestamp Precision**: The `updated_at` field uses **Unix milliseconds** (not seconds)
- **String Values**: Balance values are strings to preserve decimal precision - parse them as decimals, not floats
- **Rapid Updates**: Multiple rapid trades may result in several balance updates in quick succession
- **Fee Inclusion**: Fees are already deducted from the amounts shown in balance updates

**Edge Cases:**

- **Insufficient Funds**: No balance update is sent (order is rejected before locking funds)
- **Self-Trade Prevention**: If a self-trade is prevented, balance may lock and then immediately unlock
- **Partial Fills**: Each partial fill of an order triggers a balance update reflecting the locked collateral
- **Maker rebate vs Taker Fees**: The taker pays the fee; the resting maker earns a rebate (a percentage of the taker fee), paid by a daily sweep

**Integration Example:**

```javascript
ws.on("message", (data) => {
  data = JSON.parse(data);

  if (data["balance"]) {
    const { currency, balance, locked, available, updated_at } = data.balance;

    console.log(`Balance Update: ${currency}`);
    console.log(`  Total: ${balance}`);
    console.log(`  Locked: ${locked}`);
    console.log(`  Available: ${available}`);
    console.log(`  Updated: ${new Date(updated_at).toISOString()}`);

    // Update your UI
    updateBalanceDisplay(currency, available, locked);
  }

  if (data["order"]) {
    // Handle order updates
    handleOrderUpdate(data.order);
  }

  if (data["trade"]) {
    // Handle trade updates - expect balance updates to follow immediately
    handleTradeUpdate(data.trade);
  }
});
```

# Models

### Pagination

Two pagination conventions are in use, depending on the service:

- **Atlas account endpoints** (transactions, deposits, withdrawals, contracts, market requests, …) are **page-based** and return the totals in HTTP **response headers**, with the items as a plain array in the body. Request with `page` and `limit`; read the headers below.

| Header   | Description                            | Example |
| -------- | -------------------------------------- | ------- |
| Page     | Current page number                    | 1       |
| Per-Page | Number of items per page               | 100     |
| Total    | Total number of items across all pages | 150     |

- **Public market-data reads** (events, markets, order book, tickers, k-line, leaderboard, activity, recent contracts) take a **`limit`** query parameter only (some also accept `time_from` / `time_to`) and do **not** emit pagination headers — they return the most-recent / top-N slice directly.

### Market &amp; event lifecycle

An **event** (the real-world question) and each of its **markets** (a tradable YES/NO book) advance through a state machine as the question opens, closes, and resolves. Two internal vocabularies exist — the orchestrator's fine-grained lifecycle and the engine's trading-gate states — but as an integrator you only need the **customer-facing status** below, which is what appears in the `status` / `state` field on event and market payloads:

| Status | Meaning for trading | Under the hood |
| ------ | ------------------- | -------------- |
| `active` | **Open for trading** — orders accepted | engine market state `open` |
| `closed` | Past its close time — **no new orders**; awaiting resolution | engine `frozen`; also covers the internal `resolving` / review steps |
| `determined` | Outcome decided; payout may still be in flight | engine `settling` |
| `settled` | Resolved and paid out — winners `1.00`/contract, losers `0` | engine `settled` |
| `cancelled` | Cancelled before resolution | — |
| `voided` | Every position's collateral (and taker fee) refunded | on-chain `[1,1]` for CTF markets |

<aside class="notice">
Internal states are <strong>collapsed</strong> into the list above before publication — operational steps, and in particular anything that would disclose an in-progress settlement review, are never emitted. A state the platform adds later that this list does not name is published as <code>closed</code>. Do not branch on any value outside this table, and do not read <code>aasm_state</code> — it is no longer emitted.
</aside>

Notes:

- Markets resolve **on-chain** via the [escalation ladder](#resolution-uma-the-deadman-switch): operator report → UMA → deadman void.
- The engine gates order acceptance on the trading state: orders are accepted only while a market is effectively `open` (`active`). A `frozen` / `closed` market rejects new orders and refunds resting ones.
- Terminal statuses (`settled`, `voided`, `canceled`) never transition further.

### Ticker

| Name   | Type                        | Description                     |
| ------ | --------------------------- | ------------------------------- |
| at     | integer                     | Timestamp of ticker             |
| ticker | [TickerEntry](#tickerentry) | Ticker entry for specified time |

### TickerEntry

| Name                 | Type    | Description                                                                                   |
| -------------------- | ------- | --------------------------------------------------------------------------------------------- |
| low                  | double  | The lowest trade price during last 24 hours (0.0 if no trades executed during last 24 hours)  |
| high                 | double  | The highest trade price during last 24 hours (0.0 if no trades executed during last 24 hours) |
| open                 | double  | Price of the first trade executed 24 hours ago or less                                        |
| last                 | double  | The last executed trade price                                                                 |
| volume               | double  | Total volume of trades executed during last 24 hours                                          |
| amount               | double  | Total amount of trades executed during last 24 hours                                          |
| vol                  | double  | Alias to volume                                                                               |
| avg_price            | double  | Average price more precisely VWAP (volume weighted average price)                             |
| price_change_percent | string  | Price change over the last 24 hours                                                           |
| at                   | integer | Timestamp of ticker                                                                           |

### Orderbook entry

| Name   | Type   | Description                                                                                                           |
| ------ | ------ | --------------------------------------------------------------------------------------------------------------------- |
| price  | number | The price of the order                                                                                                |
| amount | number | The amount of the order at that price. Note: if the amount is empty "", the order has been removed from the orderbook |

### Trade

| Name            | Type    | Description                                             |
| --------------- | ------- | ------------------------------------------------------- |
| id              | string  | Trade ID.                                               |
| price           | double  | Trade price.                                            |
| amount          | double  | Trade amount.                                           |
| total           | double  | Trade total (Amount \* Price).                          |
| fee_currency    | double  | Currency user's fees were charged in.                   |
| fee             | double  | Percentage of fee user was charged for performed trade. |
| fee_amount      | double  | Amount of fee user was charged for performed trade.     |
| market          | string  | Trade market id.                                        |
| created_at      | string  | Trade create time in iso8601 format.                    |
| taker_type      | string  | Trade taker order type (sell or buy).                   |
| side            | string  | Trade side.                                             |
| order_id        | integer | Order id.                                               |
| custom_order_id | integer | Optional custom Order id if supplied.                   |

### Order

| Name             | Type              | Description                                             |
| ---------------- | ----------------- | ------------------------------------------------------- |
| id               | integer           | Unique order id.                                        |
| custom_order_id  | string            | Custom order id if supplied during order creation.      |
| side             | string            | Either 'yes' or 'no'.                                   |
| ord_type         | string            | Type of order, either 'limit' or 'market'.              |
| post_only        | boolean           | If the Limit order was submitted as post_only .         |
| price            | double            | Probability price per contract `0.01`–`0.99` (in USDC).    |
| state            | string            | Current state of the order [Order states](#states)      |
| market           | string            | The market in which the order is placed, e.g. '12'.     |
| created_at       | string            | Order create time in iso8601 format.                    |
| updated_at       | string            | Order updated time in iso8601 format.                   |
| origin_volume    | double            | The original number of contracts of the order.             |
| remaining_volume | double            | The remaining (unmatched) contracts of the order.          |
| filled_volume    | double            | The matched contract volume of the order.               |
| contracts_count  | integer           | Number of contracts formed from this order.             |
| locked           | double            | Collateral currently locked for this order (USDC). A separate [taker-fee reserve](#the-fee-is-reserved-when-you-place-not-when-you-fill) is held alongside it and released when unused. |
| quote_currency   | string            | Settlement currency for the market (e.g. 'usdc').       |

### Market

The full field list is under [Market fields](#market-fields). The table below is
the **trading-config** half of the object — supplied by the engine, and therefore
present only for markets it is currently trading. A settled market is dropped
from the engine but still served from storage, so these fields are absent there
while the metadata fields remain.

| Name             | Type   | Description                                  |
| ---------------- | ------ | -------------------------------------------- |
| id               | string | Unique market id eg '12'                      |
| name             | string | Market name.                                 |
| base_unit        | string | Outcome contract unit.                       |
| quote_unit       | string | Settlement currency (e.g. 'usdc').           |
| min_price        | double | Minimum order price (probability, e.g. 0.01).|
| max_price        | double | Maximum order price (probability, e.g. 0.99).|
| min_amount       | double | Minimum order size in contracts.                |
| amount_precision | double | Precision for order amount.                  |
| price_precision  | double | Precision for order price.                   |
| status           | string | Published lifecycle state — see [the vocabulary](#published-status-vocabulary). Replaces the removed `aasm_state` |

### Currency

| Name                          | Type   | Description                                                           |
| ----------------------------- | ------ | --------------------------------------------------------------------- |
| id                            | string | Currency code.                                                        |
| name                          | string | Currency name                                                         |
| symbol                        | string | Currency symbol                                                       |
| explorer_transaction          | string | Currency transaction exprorer url template                            |
| explorer_address              | string | Currency address exprorer url template                                |
| type                          | string | Currency type                                                         |
| deposit_enabled               | string | Currency deposit possibility status (true/false).                     |
| withdrawal_enabled            | string | Currency withdrawal possibility status (true/false).                  |
| deposit_fee                   | string | Currency deposit fee                                                  |
| min_deposit_amount            | string | Minimal deposit amount                                                |
| withdraw_fee                  | string | Currency withdraw fee                                                 |
| min_withdraw_amount           | string | Minimal withdraw amount                                               |
| withdraw_limit_24h            | string | Currency 24h withdraw limit                                           |
| withdraw_limit_72h            | string | Currency 72h withdraw limit                                           |
| base_factor                   | string | Currency base factor                                                  |
| precision                     | string | Currency precision                                                    |
| position                      | string | Position used for defining currencies order                           |
| icon_url                      | string | Currency icon                                                         |
| min_confirmations             | string | Number of confirmations required for confirming deposit or withdrawal |
| layer_two_withdraw_fee        | string | (Layer two dependant) The base layer two withdraw fee                 |
| layer_two_max_deposit_amount  | string | (Layer two dependant) The maximum deposit amount                      |
| layer_two_max_withdraw_amount | string | (Layer two dependant) The maxumum withdrawal amount                   |

### Transaction

| Name                     | Type    | Description                                                                            |
| ------------------------ | ------- | -------------------------------------------------------------------------------------- |
| id                       | integer | Unique transaction identifier                                                          |
| type                     | string  | Transaction type (trade, referral, maker_reward)                                       |
| reference_type           | string  | Related entity type (Order, Contract, etc.)                                            |
| reference_id             | integer | Related entity ID                                                                      |
| credit_currency          | string  | Currency received (if applicable)                                                      |
| credit_amount            | decimal | Amount received                                                                        |
| debit_currency           | string  | Currency sent (if applicable)                                                          |
| debit_amount             | decimal | Amount sent                                                                            |
| fee_currency             | string  | Fee currency                                                                           |
| fee                      | decimal | Fee amount                                                                             |
| blockchain_key           | string  | Blockchain identifier (for crypto transactions)                                        |
| blockchain_name          | string  | Blockchain name                                                                        |
| market_id                | string  | Market ID (for trades)                                                                 |
| order_id                 | string  | Order ID (for trades)                                                                  |
| price                    | decimal | Trade price (for trades)                                                               |
| origin_volume            | decimal | Original order volume (for trades)                                                     |
| payment_method_provider  | string  | Payment provider (for provider-backed transactions)                                    |
| payment_method_name      | string  | Payment method name                                                                    |
| payment_method_precision | integer | Decimal precision for payment method                                                   |
| payment_method_icon_url  | string  | Payment method icon URL                                                                |
| description              | string  | Transaction description                                                                |
| member_description       | string  | Your personal note for this transaction                                                |
| sender                   | string  | Sender information                                                                     |
| receiver                 | string  | Receiver information                                                                   |
| state                    | string  | Transaction state                                                                      |
| address                  | string  | Blockchain address (for crypto transactions)                                           |
| txid                     | string  | Transaction ID (blockchain txid or internal reference)                                 |
| paid_at                  | string  | Payment completion timestamp (ISO8601)                                                 |
| created_at               | string  | Transaction creation timestamp (ISO8601)                                               |
| updated_at               | string  | Last update timestamp (ISO8601)                                                        |

### Account

Your funds are `balance_safe` / `locked_safe` — the off-chain mirror of the USDC in your on-chain Safe. `balance` and `locked` are the operator-held pool, which Calibri does not operate; they are always `"0"` and are retained only for schema stability. There is **no** `total` field — earlier versions of this document claimed one, and the API has never returned it. All values are decimal strings.

| Name         | Type   | Description                                                        |
| ------------ | ------ | ----------------------------------------------------------------- |
| currency     | string | Currency code.                                                    |
| balance_safe | string | **Available balance** — mirror of the USDC in your on-chain Safe. |
| locked_safe  | string | **Reserved** by resting signed orders and their taker-fee reserve. |
| balance      | string | Operator-held pool — always `"0"`.                                |
| locked       | string | Operator-held pool — always `"0"`.                                |

### Websocket orderbook snapshot

| Name             | Type                                  | Description                                                                  |
| ---------------- | ------------------------------------- | ---------------------------------------------------------------------------- |
| {market}.ob-snap | Object                                | The object key for the subscription                                          |
| asks             | [[Orderbook entry](#orderbook-entry)] | Array of ask / sell orderbook entries.                                       |
| bids             | [[Orderbook entry](#orderbook-entry)] | Array of bid / buy orderbook entries.                                        |
| sequence         | integer                               | The current sequence of the orderbook, used to ensure updates are sequential |

### Websocket orderbook increment

| Name            | Type                                  | Description                                                                  |
| --------------- | ------------------------------------- | ---------------------------------------------------------------------------- |
| {market}.ob-inc | Object                                | The object key for the subscription                                          |
| asks            | [[Orderbook entry](#orderbook-entry)] | Array of ask / sell orderbook entries.                                       |
| bids            | [[Orderbook entry](#orderbook-entry)] | Array of bid / buy orderbook entries.                                        |
| sequence        | integer                               | The current sequence of the orderbook, used to ensure updates are sequential |

```json
{
  "12.ob-snap": {
    "asks": [
      ["0.62", "150"],
      ["0.63", "80"],
      ["0.65", "200"]
    ],
    "bids": [
      ["0.60", "100"],
      ["0.59", "75"],
      ["0.58", "120"],
      ["0.55", "300"]
    ],
    "sequence": 9712
  }
}
```

### States

| Order states | Description                                                                                      |
| ------------ | ------------------------------------------------------------------------------------------------ |
| pending      | Initial state - order has been submitted (but is not yet placed / confirmed)                     |
| wait         | Order has been placed and is available on the orderbook                                          |
| done         | Order has been completely filled                                                                 |
| cancel       | The order has been cancelled (A cancelled limit order may still have executed trades against it) |
| reject       | The order submission was rejected                                                                |

| Contract states | Description |
| --------------- | ----------- |
| active          | Matched and held to settlement |
| settled_yes     | Resolved YES — the YES leg redeems `1.00`/contract |
| settled_no      | Resolved NO — the NO leg redeems `1.00`/contract |
| voided          | Refunded — every leg reclaims its collateral and its taker fee |

| `settlement_status` | Description |
| ------------------- | ----------- |
| pending             | On-chain mint submitted, not yet confirmed |
| confirmed           | Complete set minted on-chain |
| reversed            | Unwound after an on-chain void |

