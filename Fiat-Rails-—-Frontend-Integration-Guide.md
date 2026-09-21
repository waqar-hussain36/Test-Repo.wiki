# Fiat Rails — Frontend Integration Guide

> **Scope:** every HTTP endpoint exposed by the `fiat` module of `sahal_wallet_be` — user-facing first, then admin — with complete request payloads, complete response bodies, and every enum value that can appear in either.
>
> **Sections mirror the controllers.** Each `### 8.x` / `### 9.x` block is one controller file, so a FE task board can be tracked section by section.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture — Where the Frontend Sits](#2-architecture--where-the-frontend-sits)
3. [Conventions](#3-conventions)
4. [Authentication & Headers](#4-authentication--headers)
5. [Enumerations Reference](#5-enumerations-reference)
6. [Error Codes Reference](#6-error-codes-reference)
7. [End-to-End Flows](#7-end-to-end-flows)
8. [User APIs](#8-user-apis)
   - [8.1 Fiat Catalog — `FiatCatalogController`](#81-fiat-catalog--fiatcatalogcontroller)
     - [8.1.1 List Currencies](#811-list-currencies)
     - [8.1.2 Limits & Headroom](#812-limits--headroom)
     - [8.1.3 Conversion Assets](#813-conversion-assets)
     - [8.1.4 Provider Wallets](#814-provider-wallets)
   - [8.2 Fiat KYC — `FiatKycController`](#82-fiat-kyc--fiatkyccontroller)
     - [8.2.1 Read KYC (5 views)](#821-read-kyc-5-views)
     - [8.2.2 Start a Verification Session](#822-start-a-verification-session)
     - [8.2.3 Update the KYC Profile](#823-update-the-kyc-profile)
     - [8.2.4 Submit a Collected Profile](#824-submit-a-collected-profile)
   - [8.3 Fiat Accounts — `FiatAccountController`](#83-fiat-accounts--fiataccountcontroller)
     - [8.3.1 Open a Virtual Account](#831-open-a-virtual-account)
     - [8.3.2 Read Accounts (3 views)](#832-read-accounts-3-views)
     - [8.3.3 Update an Account](#833-update-an-account)
     - [8.3.4 Close an Account](#834-close-an-account)
   - [8.4 Fiat Beneficiary — `FiatBeneficiaryController`](#84-fiat-beneficiary--fiatbeneficiarycontroller)
     - [8.4.1 Register a Counterparty](#841-register-a-counterparty)
     - [8.4.2 List Counterparties / Payout Destinations](#842-list-counterparties--payout-destinations)
     - [8.4.3 Correct a Payout Destination](#843-correct-a-payout-destination)
     - [8.4.4 Remove a Counterparty](#844-remove-a-counterparty)
   - [8.5 Fiat Withdrawal — `FiatWithdrawalController`](#85-fiat-withdrawal--fiatwithdrawalcontroller)
     - [8.5.1 Preview a Payout](#851-preview-a-payout)
     - [8.5.2 Request a Payout](#852-request-a-payout)
     - [8.5.3 Register a Payout Destination](#853-register-a-payout-destination)
     - [8.5.4 Retire a Payout Destination](#854-retire-a-payout-destination)
   - [8.6 Fiat Mint — `FiatMintController`](#86-fiat-mint--fiatmintcontroller)
     - [8.6.1 Mint Quote](#861-mint-quote)
     - [8.6.2 Execute Mint](#862-execute-mint)
   - [8.7 Fiat Burn — `FiatBurnController`](#87-fiat-burn--fiatburncontroller)
     - [8.7.1 Burn Quote](#871-burn-quote)
     - [8.7.2 Execute Burn](#872-execute-burn)
     - [8.7.3 Answer a Re-quote](#873-answer-a-re-quote)
   - [8.8 Fiat Transactions — `FiatTransactionController`](#88-fiat-transactions--fiattransactioncontroller)
     - [8.8.1 Read Transactions (3 views)](#881-read-transactions-3-views)
9. [Admin APIs](#9-admin-apis)
   - [9.1 Admin Fiat Config — `AdminFiatConfigController`](#91-admin-fiat-config--adminfiatconfigcontroller)
     - [9.1.1 Currencies](#911-currencies)
     - [9.1.2 Account Schemes](#912-account-schemes)
     - [9.1.3 Providers](#913-providers)
     - [9.1.4 Provider Licences](#914-provider-licences)
     - [9.1.5 Provider Capabilities](#915-provider-capabilities)
     - [9.1.6 Token Mappings](#916-token-mappings)
     - [9.1.7 Limit Policies](#917-limit-policies)
   - [9.2 Admin Fiat Ops — `AdminFiatOpsController`](#92-admin-fiat-ops--adminfiatopscontroller)
     - [9.2.1 Withdrawal Review Queue](#921-withdrawal-review-queue)
     - [9.2.2 Approve a Held Withdrawal](#922-approve-a-held-withdrawal)
     - [9.2.3 Reject a Held Withdrawal](#923-reject-a-held-withdrawal)
     - [9.2.4 Sync Provider Catalogue](#924-sync-provider-catalogue)
     - [9.2.5 Failed Provider Events](#925-failed-provider-events)
     - [9.2.6 Run the Sweep](#926-run-the-sweep)
     - [9.2.7 Run Reconciliation](#927-run-reconciliation)
     - [9.2.8 Stuck Orders — List & Detail](#928-stuck-orders--list--detail)
     - [9.2.9 Retry a Stuck Order](#929-retry-a-stuck-order)
     - [9.2.10 Close a Stuck Order](#9210-close-a-stuck-order)
10. [Appendix A — Route Index](#10-appendix-a--route-index)
11. [Appendix B — Signature Message Flow](#11-appendix-b--signature-message-flow)

---

## 1. Overview

The **Fiat Rails** module gives a Sahal Wallet user a real, bank-addressable **virtual account** in a supported fiat currency and four ways to move money through it:

| Movement | Direction | Endpoint family |
|---|---|---|
| **Deposit** | bank → virtual account | no endpoint — money arrives on the rails returned by `GET /fiat/accounts` and is credited by the provider event path |
| **Withdrawal** | virtual account → bank | `/fiat/withdrawal` |
| **Mint** | fiat balance → on-chain token (e.g. AUDD) | `/fiat/mint` |
| **Burn** | on-chain token → fiat balance | `/fiat/burn` |

Everything sits behind a **provider abstraction**. No response in this module ever names a provider and no request lets a client pick one: which provider serves a currency is a routing decision resolved server-side from `fiat_provider_capability` rows.

> **The client never sends identity on a money route.** Verified legal name, address and account-holder fields are already held against the user from KYC. Re-sending verified identity is how two copies of it come to disagree — so account opening, beneficiary registration and payouts take only what the user genuinely chooses.

> **Every identifier a client sends is OURS.** `accountRef`, `beneficiaryRef`, `tokenId`, `merchantGroupId`, `tierId`, `countryId` are all internal ids. The provider's own references are resolved server-side at the moment the call is made.

---

## 2. Architecture — Where the Frontend Sits

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                              HIGH-LEVEL FLOW                                  │
│                                                                               │
│   FE (User App)            sahal_wallet_be              Fiat Provider         │
│        │                         │                            │               │
│  GET /fiat/currencies ──────────►│  routing table projected   │               │
│        │◄────────────────────────│  (provider stripped out)   │               │
│        │                         │                            │               │
│  POST /fiat/kyc/session ────────►│ create customer + submit ─►│               │
│        │◄─── redirectUrl ────────│                            │               │
│        │                         │                            │               │
│  POST /fiat/accounts ───────────►│ open VA + rails ──────────►│               │
│        │◄─── accountRef, rails ──│                            │               │
│        │                         │                            │               │
│  (user's bank sends money) ───────────────────────────────────►               │
│        │                         │◄── DEPOSIT_RECEIVED ───────│               │
│        │                         │    (consumed by            │               │
│        │                         │     sahal-transactions-    │               │
│        │                         │     consumer, ledger       │               │
│        │                         │     posted)                │               │
│        │                         │                            │               │
│  GET /fiat/transactions ────────►│  statement / detail        │               │
│        │◄────────────────────────│                            │               │
│                                                                               │
│   Admin App              /admin/fiat/config  → what a corridor MAY do         │
│                          /admin/fiat/ops     → actioning live customer money  │
└───────────────────────────────────────────────────────────────────────────────┘
```

### Key Principles

| Responsibility | Frontend | Backend | Provider |
|---|---|---|---|
| Choose currency / corridor | ✅ | ❌ | ❌ |
| Choose which provider serves it | ❌ | ✅ | ❌ |
| Hold verified identity | ❌ | ✅ | ✅ |
| Generate bank coordinates (BSB, account no., PayID) | ❌ | ❌ | ✅ |
| Sign a sensitive operation with the wallet | ✅ | verifies | ❌ |
| Broadcast the on-chain transfer for a burn | ✅ | verifies on-chain | ❌ |
| Credit / debit the ledger | ❌ | ✅ | ❌ |
| Approve a held withdrawal | ❌ | ✅ (`FIAT-OPS`) | ❌ |

---

## 3. Conventions

### 3.1 Base URL & Swagger

| Environment | API base | Swagger |
|---|---|---|
| Staging | `https://api-sahal-v2-staging.mrhb.network` | `https://api-sahal-v2-staging.mrhb.network/api` |

There is **no global route prefix** — `POST /fiat/mint` is exactly that path.

### 3.2 Response envelope

Every fiat endpoint answers in the same envelope:

```jsonc
{
  "message": "Success",
  "data":    { /* endpoint-specific */ },
  "status":  200
}
```

> ✅ **Every successful fiat route returns HTTP `200`, including `POST` and `PUT`.**

### 3.3 List envelope

```jsonc
{
  "message": "Success",
  "data": { "currencies": [ /* … */ ], "totalCount": 1 },
  "status": 200
}
```

A view that logically returns **one row** — `GET /fiat/accounts?view=RAIL_INSTRUCTIONS`, `GET /fiat/kyc?view=REQUIREMENTS`, `view=STATUS`, `view=SESSION`, and `GET /fiat/transactions?view=DETAIL` — answers with that record **directly under `data`**, with no array wrapper and no `totalCount`. It is not a one-element list; nothing to page through, nothing to count.

### 3.4 Money — `MoneyType`

Fiat amounts are **never JSON numbers**. Serialising money as an IEEE-754 double reintroduces at the API boundary exactly the precision loss the `numeric(38,0)` columns exist to prevent.

```jsonc
{
  "amount": "125000",        // minor units, as a STRING
  "currency": "AUD",
  "scale": 2,                // decimal places — never hardcode 2
  "decimalAmount": "1250",   // the same value in MAJOR units, still a string
  "display": "A$1,250"       // server-rendered; locale formatting is not a client rule
}
```

| Field | Type | Description |
|---|---|---|
| `amount` | `string` | Minor units (cents). `"125000"` = A$1,250.00 at `scale: 2` |
| `currency` | `string` | ISO-4217 code |
| `scale` | `number` | Decimal places for this currency. `2` for AUD, `0` for JPY |
| `decimalAmount` | `string` | Major units, no symbol, no grouping — bind this to a numeric input |
| `display` | `string` | Ready-to-render string. Use this in the UI |

### 3.5 Token amounts — `TokenAmountType`

```jsonc
{
  "amount": "100000000",     // base units, as a STRING
  "decimals": 6,
  "symbol": "AUDD",
  "chain": "60",
  "decimalAmount": "100",    // whole tokens
  "display": "100 AUDD"
}
```

### 3.6 Amounts the client **sends**

Requests carry **human-decimal strings**, not minor/base units.

| Field | Shape | Example | Rule |
|---|---|---|---|
| `amount` | `string` matching `^(?=\d*[1-9])\d{1,20}(\.\d{1,18})?$` | `"10.50"` | Fiat, major units. **Minimum 1 whole unit** — `"0"`, `"0.50"` and `"0.99"` are all a `400`. More decimals than the currency's `scale` → `FIAT_AMOUNT_TOO_PRECISE` (**refused, never rounded**). An amount that is well formed but still under the floor → `FIAT_AMOUNT_BELOW_MINIMUM` |
| `tokenAmount` | same pattern | `"10.5"` | Whole tokens, **not** base units. **Minimum 1 whole token.** More decimals than the asset's `decimals` → `FIAT_AMOUNT_TOO_PRECISE`. An amount at or above the floor that still prices to less than one minor unit of the settlement currency → `FIAT_AMOUNT_BELOW_MINIMUM` |

> ⚠️ Amounts are **refused rather than rounded**. Only the person who typed the amount can decide how it should round.

### 3.7 Ids

| Id | Type on the wire | Source |
|---|---|---|
| `accountRef` | `string` (`"acc_7Kd92mQx"`) | `GET /fiat/accounts` |
| `beneficiaryRef` | numeric `string` (`"1183"`), or a `ben_...` handle | `GET /fiat/beneficiary` |
| `railId` | numeric `string` (`"4021"`) | `GET /fiat/accounts?view=WITH_RAILS` |
| `transactionId` | numeric `string` (`"90412"`) | any money route |
| `orderId` | numeric `string` (`"77401"`) | `POST /fiat/burn/execute` |
| `quoteId` | numeric `string` (`"5581"`) | `POST /fiat/mint/quote`, `POST /fiat/burn/quote` |
| `sessionId` | numeric `string` (`"77120"`) | `POST /fiat/kyc/session` |
| `tokenId` | `number` (`42`) | `GET /fiat/conversion/assets` (the asset's `id`) |
| `merchantGroupId` / `tierId` | `number` | `GET /fiat/kyc?view=MERCHANT_GROUPS` / `?view=TIERS` |
| `countryId` | `number` | `GET /countries` (geo module) |
| admin config `id` | `number` | `GET /admin/fiat/config/*` |

> **Bigints travel as strings** so large values survive JSON. Do not `parseInt` them for round-tripping.

### 3.8 Pagination

One paginator across the whole fiat surface: `PaginationDTO`'s `pageNum` / `pageSize`.

| Param | Type | Default | Constraints |
|---|---|---|---|
| `pageNum` | `number` | `0` | Whole number, zero-based, `>= 0` |
| `pageSize` | `number` | `10` | Whole number, `1`–`1000` |

Both are validated before the query runs: a fractional value, a negative `pageNum`, or a `pageSize` above `1000` is rejected with `400 Bad Request` and never reaches the database.

**Used by:** `GET /fiat/transactions`, `GET /fiat/beneficiary` (including `asPayoutAccounts=true`), all `GET /admin/fiat/config/*`, `GET /admin/fiat/ops/withdrawals`, `GET /admin/fiat/ops/events`, `GET /admin/fiat/ops/stuck/orders`.

> Every list endpoint on this surface — user-facing and admin alike — paginates the same way. There is no offset-based paginator anywhere in the fiat module.

### 3.9 Chains

The chain is **never a request input** anywhere on the fiat surface — it is always derived from `tokenId` or from the quote.

| `blockChain` | Chain | `chainType` |
|---|---|---|
| `60` | Ethereum (EVM family) | `evm` |
| `501` | Solana | `svm` |

> Only **EVM** and **SVM** are accepted by the fiat integration today (`FIAT_SUPPORTED_CHAIN_TYPES`). Anything else → `FIAT_CHAIN_NOT_SUPPORTED`.

### 3.10 `walletInfo`

Wherever a wallet address is required, it uses the codebase's standard shape and **exactly one** chain family must be present:

```jsonc
{ "walletInfo": { "evm": "0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489" } }
```
or
```jsonc
{ "walletInfo": { "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff" } }
```

| Field | Type | Required | Description |
|---|---|---|---|
| `evm` | `string` | one of | EVM address, 42–48 chars, checksum-agnostic (normalised to lowercase server-side) |
| `svm` | `string` | one of | Solana address, 34–62 chars |

> Sending both, or neither, fails with `Supply exactly one wallet address, on one of: evm, svm`.

---

## 4. Authentication & Headers

There are **three** access layers on this module. Read each endpoint's *Request Headers* table — they are not interchangeable.

### 4.1 Layer 1 — JWT (`JwtAuthGuard`)

| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `Content-Type` | `application/json` |

Applies to every read and to the routes explicitly marked *JWT only*.

### 4.2 Layer 2 — JWT + wallet signature (`JwtSignatureAuth`)

Sensitive money operations additionally require a **single-use wallet signature bound to that flow**.

| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Signature over the exact message returned by `POST /user/auth/message`. Hex for EVM, base58 for SVM, JSON `{pub_key, signature}` for Cosmos |
| `messageKey` | The `messageKey` from that same response. **Consumed on first use — success or failure.** |
| `Content-Type` | `application/json` |

The message must have been generated with the **purpose** the route demands, or the request 401s with a purpose mismatch. See [Appendix B](#11-appendix-b--signature-message-flow).

| Route | Required `purpose` |
|---|---|
| `POST /fiat/accounts` | `fiat_account_open` |
| `PUT /fiat/accounts` | `fiat_account_policy` |
| `PUT /fiat/accounts/close` | `fiat_account_close` |
| `POST /fiat/beneficiary` | `fiat_beneficiary` |
| `PUT /fiat/beneficiary/account` | `fiat_beneficiary` |
| `DELETE /fiat/beneficiary` | `fiat_beneficiary` |
| `POST /fiat/withdrawal/account` | `fiat_beneficiary` |
| `DELETE /fiat/withdrawal/account` | `fiat_beneficiary` |
| `POST /fiat/withdrawal` | `fiat_withdrawal` |
| `POST /fiat/mint` | `fiat_mint` |
| `POST /fiat/burn/execute` | `fiat_burn` |
| `PUT /fiat/burn` | `fiat_burn` |

> ⚠️ **`fiat_beneficiary` gates add, update *and* delete.** It covers `POST`/`PUT`/`DELETE /fiat/beneficiary` and `POST`/`DELETE /fiat/withdrawal/account` alike — every route that adds, corrects, removes or retires a counterparty needs `signature` + `messageKey` headers under this one purpose.

### 4.3 Layer 3 — Admin (`AdminAuthGuard` + `@Roles`)

| Header | Value |
|---|---|
| `Authorization` | Admin token (verified against the admin service) |
| `Content-Type` | `application/json` |

| Role | Owns |
|---|---|
| `FIAT-ADMIN` | `/admin/fiat/config/*` — what a corridor is *allowed* to do. **Also** the stuck-orders queue (§9.2.8–§9.2.10), as either role |
| `FIAT-OPS` | `/admin/fiat/ops/*` — actioning live customer money |

> The split is deliberate: raising a user's limit and approving their withdrawal must not sit in one pair of hands.

#### 4.3.1 What the audit trail records about the operator

> Every admin route that alters anything writes a `fiat_admin_action` row, and that row identifies the person who acted.
>
> `AdminAuthGuard` verifies the token against the admin service and gets back a record like:
>
> ```jsonc
> { "id": 89, "name": "Zaigham", "email": "zaigham.javed@yopmail.com",
>   "adminType": "SUB_ADMIN", "roles": ["SUPER"], "isAuthorized": true }
> ```
>
> All of it except `isAuthorized` is stored, as a **JSON object** in `admin_ref`:
>
> | Field | Example | Note |
> |---|---|---|
> | `id` | `89` | The admin service's own id — the stable handle across everything this operator ever did |
> | `name` | `"Zaigham"` | |
> | `email` | `"zaigham.javed@yopmail.com"` | |
> | `adminType` | `"SUB_ADMIN"` | |
> | `roles` | `["SUPER"]` | The roles the **admin holds** |
>

> To read "everything admin 89 did", filter `admin_ref->>'id'`. That wants an expression index — see Appendix C.

---

> ⚠️ **One deliberate exception.** The stuck-orders routes (§9.2.8–§9.2.10) — viewing, retrying and closing a burn/mint that's stuck on a wrong-wallet transfer, an amount mismatch, or no provider outcome — accept **either** `FIAT-OPS` or `FIAT-ADMIN`, because both teams need to see and act on stuck money. Every other route keeps the one-role-per-surface split above.

### 4.4 `IdempotencyKey`

Required on the four routes that take it. A request without a non-blank `IdempotencyKey` header is rejected with `400 IdempotencyKey header is required` before anything runs. Send a client-generated UUID, and re-send the *same* key on a retry of the *same* logical operation.

**Why send one at all?**

- **Safe retries.** A dropped connection, a timeout, or an app killed mid-request all look identical from the client: there's no way to tell "never arrived" from "arrived, succeeded, response lost." Resending the same request with the same key lets the server recognise the retry and hand back the original result instead of doing the work twice.
- **No duplicate side effects.** On these four routes a duplicate write is never harmless — a second customer record at the provider, a second virtual account, a second payout, or a second mint debit. The key is what turns "accidentally fired twice" into a no-op.
- **Unambiguous errors instead of silent duplication.** `IDEMPOTENCY_KEY_REUSED` (422) tells you the same key was sent with a *different* payload — almost always a client bug, not a legitimate retry. `IDEMPOTENCY_IN_PROGRESS` (409) tells you the first attempt hasn't finished yet, so back off instead of firing a third request.
- **Matters most exactly where it's easiest to get wrong.** Slow connections, double-taps and app backgrounding are exactly the conditions most likely to send a request twice — and the ones where a user is least likely to notice until their balance looks wrong.

| Route | Why it matters here |
|---|---|
| `POST /fiat/kyc/session` | Two attempts = two customer writes at the provider |
| `POST /fiat/accounts` | Two provider calls; a retry could leave one user with two accounts in one currency |
| `POST /fiat/withdrawal` | The provider's payout call carries no key of its own — a retry is a **second payment** |
| `POST /fiat/mint` | The mint debit is committed before the provider is called |

| Header | Value |
|---|---|
| `IdempotencyKey` | `550e8400-e29b-41d4-a716-446655440000` |

Two failure modes, and the client's remedy differs:

| Code | HTTP | Meaning | Client should |
|---|---|---|---|
| `IDEMPOTENCY_IN_PROGRESS` | `409` | The same key is executing right now | Wait and poll, **do not** re-fire |
| `IDEMPOTENCY_KEY_REUSED` | `409` | The same key was already completed with a *different* payload | Generate a new key |

---

## 5. Enumerations Reference

> Every value below can appear in a payload or a response. Nothing is elided.

### 5.1 Accounts

#### `FIAT_ACCOUNT_STATUS` — `account.status`
| Value | Description |
|---|---|
| `PENDING` | Requested; the provider has not confirmed it yet |
| `ACTIVE` | Usable — deposits, withdrawals, mint, burn |
| `FROZEN` | Held by ops or the provider; no movement |
| `CLOSING` | Rails are being deactivated at the provider; residual settlement in progress |
| `CLOSED` | Fully closed |

#### `FIAT_COUNTERPARTY_RULE` — `depositRule`, `withdrawalRule`
> Ordered **least to most restrictive**. The effective rule is the *more* restrictive of the provider's ceiling and the user's setting — a user can always tighten and can never loosen past the corridor.

| Value | Rank | Description |
|---|---|---|
| `ANY` | 0 | Any counterparty may send in / be paid out to |
| `REGISTERED_ANY` | 1 | Only registered counterparties |
| `REGISTERED_SELF` | 2 | Only registered counterparties whose holder name matches the user's verified KYC name |

#### `FIAT_DEPOSIT_RAIL_STATUS` — `rails[].status`
| Value | Description |
|---|---|
| `ACTIVE` | Money sent to this rail will land |
| `INACTIVE` | Rail is down; do not display as a deposit target |

#### `FIAT_RESIDUAL_ACTION` — `residualInstruction.action`
| Value | Description |
|---|---|
| `PAYOUT_TO_BENEFICIARY` | Pay the remainder to an already-registered, payable beneficiary. Requires `beneficiaryRef` |
| `BLOCK_UNTIL_ZERO` | Refuse closure while anything remains. **Default**, and the only one needing no destination |

#### `FIAT_ACCOUNT_VIEW` — `GET /fiat/accounts?view=`
| Value | Description |
|---|---|
| `SUMMARY` | Balances only. **Default** |
| `WITH_RAILS` | Balances plus each account's masked rails |
| `RAIL_INSTRUCTIONS` | One rail, identifiers **decrypted**. Requires `accountRef` + `railId`; owner only |

#### `FIAT_ACCOUNT_OWNER_TYPE`
| Value | Description |
|---|---|
| `USER` | A customer's virtual account |
| `SYSTEM` | An internal account (see below) |

#### `FIAT_SYSTEM_ACCOUNT_TYPE` *(internal — never in a user response)*
| Value | Description |
|---|---|
| `SETTLEMENT` | The only asset account — cash held at the provider |
| `WITHDRAWAL_CLEARING` | Debited-but-not-settled payouts |
| `MINT_CLEARING` | Debited-but-not-settled mints |
| `BURN_CLEARING` | Burns awaiting settlement |
| `SUSPENSE` | Inbound credit nobody may have |
| `PLATFORM_FEE` | Fee revenue |
| `INTERPROVIDER_TRANSIT` | Contingent second asset, if collection and issuance sit at different providers |

### 5.2 KYC

#### `KYC_STATUS_AT_PROVIDER` — `providers[].status`
| Value | Description |
|---|---|
| `NOT_STARTED` | No attempt yet with this provider |
| `IN_PROGRESS` | Submitted; the provider is adjudicating |
| `APPROVED` | Verified. Account opening is unlocked |
| `REJECTED` | Provider refused. `outcomeReason` carries their wording verbatim |
| `EXPIRED` | Verification lapsed |
| `REVERIFICATION_REQUIRED` | A KYC-sensitive field (name / DOB / address) changed, so the provider reset the applicant and **discarded submitted documents**. Not "still pending" — the user must go through a session again |

#### `KYC_SESSION_STATUS` — `session.status`
| Value | Description |
|---|---|
| `PENDING` | Row created, nothing submitted |
| `AWAITING_USER` | Waiting on the user (typically the hosted redirect flow) |
| `SUBMITTED` | Identity submitted to the provider |
| `APPROVED` | Attempt succeeded |
| `REJECTED` | Provider returned a negative verdict |
| `EXPIRED` | The session lapsed |
| `FAILED` | The attempt **never reached the provider** (create/update/submit threw). Distinct from `REJECTED` (a real verdict) and `EXPIRED` (a session that existed and lapsed) |

#### `FIAT_KYC_VIEW` — `GET /fiat/kyc?view=`
| Value | Needs | Description |
|---|---|---|
| `STATUS` | — | Standing per corridor. **Default** |
| `REQUIREMENTS` | `currency` | Collection mode, field schema and document list for the corridor's provider |
| `SESSION` | `sessionId` | One attempt's progress. **Never re-serves `redirectUrl`** |
| `MERCHANT_GROUPS` | `currency` | The corridor provider's synced merchant groups (our ids) |
| `TIERS` | `currency` (+ optional `merchantGroupId`) | Tiers of those groups (our ids) |

#### `FIAT_KYC_MODE` — `kycMode`
| Value | Description |
|---|---|
| `HOSTED_REDIRECT` | The provider collects identity. We store **no** DOB, address, document number or image at all |
| `API_SUBMISSION` | We collect and submit identity via the API |
| `HYBRID` | Both — some fields by API, some in the provider's own flow |

#### `FIAT_KYC_TIER` — `tier`, `displayTier`, `kycTier`
| Value | Rank | Description |
|---|---|---|
| `TIER_0` | 0 | Unverified |
| `TIER_1` | 1 | Basic |
| `TIER_2` | 2 | Standard |
| `TIER_3` | 3 | Enhanced |

> Tiers are **per provider**, never global.

### 5.3 Beneficiaries

#### `BENEFICIARY_RELATIONSHIP` — `relationship`
| Value | Description |
|---|---|
| `SELF_NOMINATED` | The user's own bank account. `holderName` is matched against the verified KYC name |
| `THIRD_PARTY` | Somebody else's account |

#### `BENEFICIARY_DIRECTION` — `allowedDirection`
| Value | Description |
|---|---|
| `CREDIT_SOURCE` | May be the sender on an inbound deposit. **Touches no provider at all** — nomination is our control on inbound money |
| `DEBIT_DEST` | May be the destination of an outbound payout. Registers a withdrawal account at the provider |
| `BOTH` | Both of the above |

#### `BENEFICIARY_VERIFICATION_STATUS` — `verificationStatus`
| Value | Description |
|---|---|
| `PENDING` | Registered, not yet approved |
| `NAME_MATCHED` | Holder name matched the verified KYC name |
| `VERIFIED` | Usable |
| `REJECTED` | Refused |

### 5.4 Transactions & Orders

#### `FIAT_TRANSACTION_TYPE` — `type`
| Value | Description |
|---|---|
| `DEPOSIT` | Inbound bank credit |
| `WITHDRAWAL` | Outbound payout |
| `INTERNAL_TRANSFER` | Book transfer between two accounts we hold |
| `MINT` | Fiat → token |
| `BURN` | Token → fiat |
| `FEE` | A standalone fee posting |
| `REVERSAL` | The reversing leg of a failed/returned movement |
| `ADJUSTMENT` | Manual correction |

#### `FIAT_TRANSACTION_STATUS` — `status`
> The **money lifecycle** — is this committed, settled, reversed? Operational sub-state lives on `orderStatus`.

| Value | Description |
|---|---|
| `INITIATED` | Created, nothing committed |
| `AWAITING_APPROVAL` | Above the review threshold; debited and parked in `WITHDRAWAL_CLEARING` |
| `PROCESSING` | Committed and with the provider |
| `AWAITING_ONCHAIN` | Waiting on a chain confirmation |
| `COMPLETED` | Settled |
| `FAILED` | Definitively failed |
| `CANCELLED` | Cancelled before commitment |
| `REVERSED` | Reversed after commitment |

#### `FIAT_ORDER_STATUS` — `orderStatus` (mint & burn sub-state)
| Value | Applies to | Description |
|---|---|---|
| `PENDING` | MINT | Debit committed; the provider has not been called yet |
| `SUBMITTED` | MINT, BURN | Provider accepted and gave us a reference |
| `MINTED` | MINT | Tokens are on-chain; the fiat leg has not settled |
| `AWAITING_TRANSFER` | BURN | Address issued; waiting on the user's transfer |
| `TRANSFER_SEEN` | BURN | A hash was submitted. Either matched on-chain and forwarded, **or** the transaction simply hasn't been mined yet — see the callout below, this is not itself a problem state |
| `CONFIRMED` | BURN | Enough confirmations to hand to the provider |
| `EXPIRED` | BURN | The transfer window lapsed with nothing received |
| `TRANSFER_MISMATCH` | BURN | **Admin-only, not user-actionable.** The submitted transfer's on-chain sender, destination or amount did not match the order, or the transfer never appeared on chain within its retry window. Never returned to `POST /fiat/burn/execute` itself (which fails outright with `FIAT_BURN_TRANSFER_MISMATCH` in the real-mismatch case, or stays at `TRANSFER_SEEN` in the not-yet-on-chain case) — surfaces to the user later as a stalled transaction, and is resolved only through the admin stuck-orders queue (§9.2.8–§9.2.10) |
| `NEEDS_REVIEW` | MINT, BURN | **Burn:** amount or rate drifted after submission — the user must answer a re-quote (`PUT /fiat/burn`). **Mint (new):** the provider never gave any outcome for the mint at all (no reference, and it cannot be looked up by idempotency key) — there is no user-facing action for this case; it is resolved only through the admin stuck-orders queue |
| `COMPLETED` | MINT, BURN | Done |
| `FAILED` | MINT, BURN | Failed |

> `status` and `orderStatus` are **both** returned because no single value can say *"your tokens are in your wallet and the transaction is still open"* — a real state users will see.

> **A hash submitted before it's mined is not an error.** `POST /fiat/burn/execute` verifies the transfer on-chain before forwarding it, but a receipt that simply doesn't exist yet ("not on chain yet") is treated as routine, not as a mismatch: the call returns `200` with `orderStatus: TRANSFER_SEEN`, and the backend re-checks it once a minute on its own, up to a per-order deadline (`orderExpiresAt`, an internal column — **not** returned in any response; see §8.7.2). Only a **genuine** mismatch (wrong sender, wrong destination, wrong amount, a reverted transaction) or a transfer that still hasn't appeared by that deadline moves the order to `TRANSFER_MISMATCH`. Don't build UI that treats every non-`COMPLETED` `execute` response as a failure — poll the order (§8.8.1) instead of assuming.

#### `FIAT_ORDER_TYPE` / `FIAT_QUOTE_TYPE`
| Value | Description |
|---|---|
| `MINT` | Fiat → token |
| `BURN` | Token → fiat |

#### `FIAT_QUOTE_STATUS`
| Value | Description |
|---|---|
| `ACTIVE` | Unexpired and unconsumed |
| `CONSUMED` | Already used |
| `EXPIRED` | Window lapsed |

#### `BURN_CONSENT_DECISION` — `PUT /fiat/burn` `decision`
| Value | Description |
|---|---|
| `ACCEPT` | Settle at the re-quoted figure |
| `DECLINE` | Leave the order for an operator |

> There is deliberately **no cancel** — the tokens have already left the user's custody, so this is a choice between remedies.

#### `BURN_RESOLUTION` *(internal record of how a drifted burn was resolved)*
| Value | Description |
|---|---|
| `SETTLE_AT_SPOT` | Settled at the re-quoted rate |
| `HOLD` | Parked pending a decision |
| `ESCALATE` | Raised to an operator |

#### `FIAT_TRANSACTION_DIRECTION` — `direction`
| Value | Description |
|---|---|
| `IN` | Money entering the user's fiat balance |
| `OUT` | Money leaving it |

#### `FIAT_TRANSACTION_VIEW` — `GET /fiat/transactions?view=`
| Value | Description |
|---|---|
| `LIST` | Paginated statement. **Default** |
| `DETAIL` | One transaction, with `orderStatus`, `txHash`, `confirmations` and `timeline`. Implied when `transactionId` is supplied |
| `MERGED` | Fiat rows interleaved with the on-chain legs, linked by `linkedTransactionId` |

### 5.5 Limits & Operations

#### `FIAT_OPERATION` — `operations[]`, capability `operation`
| Value | Description |
|---|---|
| `ACCOUNT_ISSUANCE` | The corridor can issue a virtual account. **Absent = hide account opening** |
| `DEPOSIT` | Inbound bank credit supported |
| `WITHDRAW` | Payouts supported |
| `TRANSFER` | Internal transfers supported |
| `MINT` | Fiat → token supported |
| `BURN` | Token → fiat supported |

#### `FIAT_LIMIT_OPERATION` — limit `operation`
| Value | Description |
|---|---|
| `DEPOSIT` / `WITHDRAW` / `TRANSFER` / `MINT` / `BURN` | Metered per operation |
| `OUTFLOW` | **Pseudo-operation, not a route.** `WITHDRAW` and `MINT` both accrue against it — the only way an "A$5,000 out per day" cap survives having two ways out. Its `contributors` array names them |

#### `FIAT_LIMIT_PERIOD` — limit `period`
| Value | Window key |
|---|---|
| `PER_TX` | per transaction (no window) |
| `DAILY` | `yyyy-MM-dd` |
| `MONTHLY` | `yyyy-MM` |
| `YEARLY` | `yyyy` |

### 5.6 Providers & Schemes

#### `FIAT_PROVIDER_KEY`
| Value | Description |
|---|---|
| `AUDD_DIGITAL` | audd.digital. The only place a provider is named in code |

#### `FIAT_PROVIDER_STATUS`
| Value | Description |
|---|---|
| `ACTIVE` | Routable |
| `PAUSED` | Stops new routing; in-flight transactions run to completion and webhooks keep being accepted |
| `RETIRED` | Only reachable with no open transactions and no non-zero clearing balance |

#### `FIAT_LICENCE_TYPE`
| Value | Description |
|---|---|
| `BANK` | Banking licence |
| `ADI` | Authorised Deposit-taking Institution (AU) |
| `EMI` | E-Money Institution |
| `PI` | Payment Institution |
| `MSB` | Money Services Business |
| `ISSUER` | Token / instrument issuer |
| `OTHER` | Anything else |

#### `FIAT_PRODUCT` — capability `product`
| Value | Description |
|---|---|
| `FIAT_COLLECTION` | The bank side of the rail |
| `TOKEN_ISSUANCE` | The token side |

#### `ACCOUNT_SCHEME_TYPE` — `schemeType`
| Value | Description |
|---|---|
| `ACCOUNT_NUMBER` | Domestic account number routing (e.g. `AU_BSB`) |
| `IBAN` | IBAN routing |
| `ALIAS` | Alias routing (PayID, UPI, PIX) |

#### `PROVIDER_WALLET_STATUS` — `providerWallets[].status`
| Value | Description |
|---|---|
| `PENDING` | Registered but inside the provider's security hold. **A wait, not an error** |
| `ACTIVE` | Usable for mint / burn — the **only** usable status |
| `INACTIVE` | Not currently usable |
| `LOCKED` | Locked by the provider; needs support |
| `UPDATING` | Being amended at the provider |
| `REJECTED` | Refused by the provider; needs support |

### 5.7 Ops & Back Office

#### `FIAT_WITHDRAWAL_REVIEW_STATUS` — `reviewStatus`
| Value | Description |
|---|---|
| `NOT_REQUIRED` | Below the review threshold |
| `PENDING` | Held in the ops queue. **Default filter on the queue read** |
| `APPROVED` | Released |
| `REJECTED` | Refused and refunded |

#### `FIAT_PROVIDER_EVENT_STATUS` — `GET /admin/fiat/ops/events?status=`
| Value | Description |
|---|---|
| `RECEIVED` | In the inbox, unclaimed |
| `PROCESSING` | Claimed by a worker under a 5-minute lease |
| `PROCESSED` | Applied |
| `FAILED` | Dead letter. **Default filter** — retries exhausted after 8 attempts |
| `IGNORED` | Deliberately not applied |

#### `FIAT_PROVIDER_EVENT_TYPE` — event `type`
| Value | Description |
|---|---|
| `DEPOSIT_RECEIVED` | Inbound credit settled 💰 |
| `DEPOSIT_PENDING` | Money seen but not available (24h hold / compliance review) |
| `DEPOSIT_RETURNED` | Deposit returned to sender |
| `PAYOUT_SETTLED` | Payout landed 💰 |
| `PAYOUT_PENDING` | In flight at the bank. Drives display; moves nothing |
| `PAYOUT_FAILED` | Payout failed |
| `PAYOUT_RETURNED` | Payout bounced back |
| `MINT_SUBMITTED` | Mint accepted by the provider |
| `MINT_COMPLETED` | Mint settled 💰 |
| `MINT_FAILED` | Mint failed |
| `BURN_RECEIVED` | Burn transfer seen by the provider |
| `BURN_COMPLETED` | Burn settled 💰 |
| `BURN_FAILED` | Burn failed |
| `ACCOUNT_STATUS_CHANGED` | Provider changed an account's status |
| `KYC_STATUS_CHANGED` | Provider changed a KYC verdict |
| `UNMAPPED` | A payload the adapter has no mapping for. Stored, not dropped |

> 💰 The four money events are the **only** events permitted to move `SETTLEMENT`.

#### `RECONCILIATION_RUN_STATUS`
| Value | Description |
|---|---|
| `RUNNING` | Pass in flight |
| `COMPLETED` | Finished |
| `FAILED` | Pass errored |

#### `RECONCILIATION_BREAK_TYPE`
| Value | Description |
|---|---|
| `MISSING_IN_LEDGER` | The provider has a movement we hold no transaction for |
| `MISSING_AT_PROVIDER` | We hold a transaction the provider does not |
| `AMOUNT_MISMATCH` | Same movement, different amount |
| `STATUS_MISMATCH` | The provider reports a movement settled, but our own transaction for it is still stuck non-terminal past the grace window — most often a webhook the event path should have applied but silently didn't. Raised only for a transaction reconciliation cannot conclude by itself (a deposit has no mint/burn order or payout to settle it against): **not auto-fixed**, since only the event path knows how to route a deposit's credit |
| `IDENTITY_ASSERTION_FAILED` | The balance identity failed — money in our books twice, or attributed to nobody |
| `TRANSIT_AGED` | Interprovider transit older than the expected settlement window |

#### `RECONCILIATION_BREAK_STATUS`
| Value | Description |
|---|---|
| `OPEN` | Raised, untouched |
| `INVESTIGATING` | Being worked |
| `RESOLVED` | Closed |

#### `FIAT_PROVIDER_SYNC_TYPE` / `FIAT_PROVIDER_SYNC_STATUS`
| Enum | Value | Description |
|---|---|---|
| `FIAT_PROVIDER_SYNC_TYPE` | `BALANCE_RECORDS` | Per bank account — the provider's ledger for one virtual account |
| | `TRANSACTIONS` | Company-wide transaction feed |
| `FIAT_PROVIDER_SYNC_STATUS` | `IDLE` | No pass running |
| | `RUNNING` | Leased and in flight |
| | `FAILED` | Last pass failed; the cursor is untouched so a retry resumes |

#### `FIAT_LEDGER_RECORD_MATCH`
| Value | Description |
|---|---|
| `UNMATCHED` | Stored but not yet compared |
| `MATCHED` | Correlated to one of our transactions |
| `ORPHAN` | Provider movement we hold no transaction for — an ops item, not an error |

#### `FIAT_DEPOSIT_MATCH_STATUS`
| Value | Description |
|---|---|
| `MATCHED` | Attributed to a user |
| `UNATTRIBUTED` | Parked in suspense |
| `REJECTED_NOT_NOMINATED` | The sender was not a nominated counterparty |
| `RETURNED` | Returned to sender |

#### `FIAT_ADMIN_ACTION` / `FIAT_ADMIN_SUBJECT_TYPE` *(audit trail)*
| Enum | Values |
|---|---|
| `FIAT_ADMIN_ACTION` | `APPROVE_WITHDRAWAL`, `REJECT_WITHDRAWAL`, `ATTRIBUTE_SUSPENSE`, `RETURN_SUSPENSE`, `FREEZE_ACCOUNT`, `UNFREEZE_ACCOUNT`, `SET_LIMIT`, `PAUSE_PROVIDER`, `RESOLVE_BREAK`, `RESOLVE_BURN`, `VERIFY_BENEFICIARY`, `REJECT_BENEFICIARY`, `REPLAY_EVENT`, `RESYNC_TRANSACTION` |
| `FIAT_ADMIN_SUBJECT_TYPE` | `WITHDRAWAL`, `ACCOUNT`, `PROVIDER`, `LIMIT_POLICY`, `BREAK`, `DEPOSIT`, `BURN`, `BENEFICIARY`, `PROVIDER_EVENT`, `TRANSACTION` |

#### `FIAT_LEDGER_*` *(internal — never in a client response)*
| Enum | Values |
|---|---|
| `FIAT_LEDGER_DIRECTION` | `DEBIT`, `CREDIT` |
| `FIAT_LEDGER_ENTRY_TYPE` | `PRINCIPAL`, `FEE` |
| `FIAT_NORMAL_BALANCE` | `DEBIT`, `CREDIT` |
| `FIAT_LEDGER_POSTING_REF` | `DEPOSIT_CREDIT`, `DEPOSIT_SUSPENSE`, `DEPOSIT_RETURN`, `MINT_DEBIT`, `MINT_SETTLE`, `MINT_REVERSE`, `BURN_SETTLE`, `WITHDRAWAL_DEBIT`, `WITHDRAWAL_SETTLE`, `WITHDRAWAL_REVERSE`, `INTERNAL_TRANSFER`, `BALANCE_SYNC_CREDIT`, `BALANCE_SYNC_DEBIT` |
| `FIAT_IDEMPOTENCY_STATUS` | `IN_PROGRESS`, `COMPLETED` |

### 5.8 Auth & Roles

#### `AUTH_MESSAGE_PURPOSE` — `purpose` on `POST /user/auth/message`
> The purpose is **baked into the signed message text and stored alongside it**, and each guard declares which purpose it accepts — so a signature can only ever be used for the flow the user was actually shown when they signed it.

| Value | Used by |
|---|---|
| `registration` | Bulk register v2 *(not a fiat route)* |
| `login` | `POST /user/login` *(not a fiat route)* |
| `authorization_wallet_update` | Switching the account's bound authorization wallet *(not a fiat route)* |
| `sensitive_operation` | The guard's **default** for a route that declares no `@SignatureMessagePurpose` — currently used by no fiat route (every signature-gated fiat route declares its own narrower purpose) |
| `fiat_account_open` | `POST /fiat/accounts` |
| `fiat_account_policy` | `PUT /fiat/accounts` |
| `fiat_account_close` | `PUT /fiat/accounts/close` |
| `fiat_withdrawal` | `POST /fiat/withdrawal` |
| `fiat_transfer` | Internal transfer *(no endpoint on this surface yet)* |
| `fiat_mint` | `POST /fiat/mint` |
| `fiat_burn` | `POST /fiat/burn/execute`, `PUT /fiat/burn` — **not** `POST /fiat/burn/quote`, which needs no signature at all |
| `fiat_beneficiary` | `POST /fiat/beneficiary`, `PUT /fiat/beneficiary/account`, `DELETE /fiat/beneficiary`, `POST /fiat/withdrawal/account`, `DELETE /fiat/withdrawal/account` — add, update **and** delete of a beneficiary all share this one purpose |

#### `ROLES` — admin surface
| Value | Wire value | Owns |
|---|---|---|
| `FIAT_OPS` | `FIAT-OPS` | `/admin/fiat/ops/*` — queue actioning, suspense attribution, break resolution |
| `FIAT_ADMIN` | `FIAT-ADMIN` | `/admin/fiat/config/*` — limit policy and provider status |

> Other `ROLES` values (`SOUQ`, `SAHAL`, `SHARIAH`, `SBT`, `MPOWER`, `SUPER`, `MARKETING`, `MRHB-STORE`, `REVENUE`) exist in the enum but grant **nothing** on the fiat surface.

---

## 6. Error Codes Reference

### 6.1 Error envelope

Errors do **not** use the success envelope:

```jsonc
{
  "statusCode": 422,
  "message": "FIAT_INSUFFICIENT_BALANCE",
  "error": "Unprocessable Entity"
}
```

| HTTP | `error` | Typical meaning on this module |
|---|---|---|
| `400` | `Bad Request` | DTO validation failed. `message` names the field |
| `401` | `Unauthorized` | Missing/invalid JWT, bad signature, expired or purpose-mismatched `messageKey` |
| `403` | `Forbidden` | Authenticated but not permitted (wrong admin role, or a resource that is not yours) |
| `404` | `Not Found` | Named resource does not exist |
| `406` | `Not Acceptable` | The request is well-formed but not applicable — a missing conditional param, an empty update, a corridor that is unavailable |
| `409` | `Conflict` | State collision — idempotency, a consumed quote, an inactive account, a duplicate config row |
| `422` | `Unprocessable Entity` | Business-rule refusal — balance, limits, tolerance, ownership |
| `500` | `Internal Server Error` | Unhandled |

### 6.2 `FIAT_ERROR_CODE`

> Machine-readable codes returned in `message`. **Branch on these, never on English prose** — the prose is localisable, the codes are stable.

| Code | Typical HTTP | Description | Client remedy |
|---|---|---|---|
| `FIAT_KYC_REQUIRED` | `406` | The serving provider has not approved this user | Start a KYC session |
| `FIAT_KYC_ALREADY_VERIFIED` | `406` | Both our record and the provider's verdict read `APPROVED` | Nothing to submit |
| `FIAT_KYC_TIER_TOO_LOW` | `406` | Tier below what the operation requires | Upgrade tier |
| `FIAT_KYC_SUBMISSION_FAILED` | `422` | Customer accepted, KYC submission refused. Attempt recorded `FAILED` | New session |
| `FIAT_MERCHANT_GROUP_NOT_FOUND` | `404` | `merchantGroupId` matches no active synced group for the resolved provider | Re-read `view=MERCHANT_GROUPS` |
| `FIAT_MERCHANT_TIER_NOT_FOUND` | `404` | `tierId` matches no active tier of that group | Re-read `view=TIERS` |
| `FIAT_COUNTRY_NOT_FOUND` | `404` | `countryId` matches no `country` row | Re-read `GET /countries` |
| `FIAT_CUSTOMER_EMAIL_IN_USE` | `409` | The email belongs to a different user's customer record at this provider | **Not a retry** — ask for a different address |
| `FIAT_CUSTOMER_PHONE_IN_USE` | `409` | The phone number belongs to a different user's customer record at this provider | **Not a retry** — ask for a different number |
| `FIAT_ACCOUNT_NOT_FOUND` | `404` | No account of yours matches. Same code whether unknown or somebody else's — distinguishing them lets anyone enumerate references | — |
| `FIAT_ACCOUNT_NOT_ACTIVE` | `409` | Account is not `ACTIVE` | Show account status |
| `FIAT_ACCOUNT_HAS_INFLIGHT` | `409` | Closure refused — something is in flight | Wait |
| `FIAT_ACCOUNT_HAS_BALANCE` | `409` | Closure refused — a balance remains | Empty it, or send a `residualInstruction` |
| `FIAT_INSUFFICIENT_BALANCE` | `422` | Not enough available balance | Show `availableBalance` |
| `FIAT_LIMIT_EXCEEDED` | `422` | A cap would be breached | Show headroom from `GET /fiat/limits` |
| `FIAT_BENEFICIARY_NOT_VERIFIED` | `422` | Destination is not yet payable | Show `verificationStatus` / `usableFrom` |
| `FIAT_BENEFICIARY_IN_COOLDOWN` | `422` | Registered but still inside the cool-down | Show `usableFrom` |
| `FIAT_COUNTERPARTY_RULE_VIOLATION` | `422` | The counterparty is not permitted under the account's effective rule | Show the effective rule |
| `FIAT_BENEFICIARY_NOT_LINKED` | `422` | The beneficiary is not linked to the account the withdrawal is being made from | Link it first, or choose a linked account |
| `FIAT_RECIPIENT_NOT_FOUND` | `404` | Internal-transfer recipient unknown | — |
| `FIAT_RECIPIENT_NO_ACCOUNT` | `422` | Recipient has no account in that currency | Trigger an invite flow |
| `FIAT_QUOTE_EXPIRED` | `422` | Quote window lapsed | Re-quote |
| `FIAT_QUOTE_ALREADY_CONSUMED` | `409` | Quote already used | Re-quote |
| `FIAT_QUOTE_NOT_OWNED` | `403` | Quote belongs to another account | Re-quote |
| `FIAT_ADDRESS_NOT_OWNED` | `422` | The address is not in this user's wallet | — |
| `FIAT_ADDRESS_NOT_REGISTERED` | `422` | Address not registered with the provider | Register / re-sync |
| `FIAT_ADDRESS_REGISTRATION_PENDING` | `422` | Registered, still inside the provider's security hold. **A wait, not an error the user can fix** | Poll `GET /fiat/provider/wallets` |
| `FIAT_ADDRESS_REGISTRATION_REJECTED` | `422` | Provider rejected or locked it | Needs support, **not** a retry |
| `FIAT_TRUSTLINE_REQUIRED` | `422` | The chain needs a trustline to the asset first | User action in their wallet |
| `FIAT_BURN_TRANSFER_MISMATCH` | `422` | The submitted transfer's on-chain sender, destination or amount does not match the burn, or the transfer never appeared on chain within its retry window. **Not** returned for a hash that simply hasn't been mined yet within that window — see §5.4/§8.7.2 | Genuine mismatch: check the hash, do not resubmit the same one. Expired wait: nothing the user can do — the order is now in the admin queue |
| `FIAT_TX_HASH_INVALID_FORMAT` | `406` | Not a well-formed hash for the order's chain | Fix the hash |
| `FIAT_BURN_ALREADY_SUBMITTED` | `409` | Already handed to the provider, or being handed right now | **Never show a retry button** — show the order's state |
| `FIAT_BURN_TX_ALREADY_USED` | `409` | This hash is already recorded against a *different* burn order | The hash belongs elsewhere — not transient |
| `FIAT_BURN_NOT_IN_MISMATCH` | `409` | **Admin-only** (`POST /admin/fiat/ops/stuck/orders/retry`). A burn `TRANSFER_MISMATCH` case actioned twice, or an order that isn't one | Refresh the stuck-orders queue |
| `FIAT_STUCK_ORDER_NOT_OPEN` | `409` | **Admin-only** (`POST /admin/fiat/ops/stuck/orders/retry` or `/close`). The order is not currently `TRANSFER_MISMATCH`/`NEEDS_REVIEW` — actioned twice, or already resolved | Refresh the stuck-orders queue |
| `FIAT_STUCK_ORDER_ALREADY_SETTLED` | `409` | **Admin-only** (`POST /admin/fiat/ops/stuck/orders/close`). A burn the provider has already released the fiat for (the case carries a `settledFiatAmount`) cannot be closed with no credit — the customer's tokens are gone *and* the money is in our settlement account | Use `/retry` instead, which settles at the provider's figure |
| `FIAT_AMOUNT_TOO_PRECISE` | `422` | More fractional digits than the currency or the token supports. A burn is checked against **both**: the token's own `decimals`, and the settlement currency's `scale`, because nothing can pay out a fraction of a cent | Refused, not rounded — let the user re-enter |
| `FIAT_AMOUNT_BELOW_MINIMUM` | `422` | Below the smallest amount a trade may name — **one whole unit** of the currency or token (1.00 AUD, 1 AUDD). This is the provider's floor, not ours: their trade endpoint refuses a sub-unit amount with `bank_account.invalid_amount` and a message that names no bound, so it is refused here instead. Raised on mint, burn and withdrawal **before** the provider is called, so no quote is issued and nothing is debited. Amounts below 1 usually never reach this — request validation refuses them with a `400` first | Raise the amount to at least 1 |
| `FIAT_CHAIN_NOT_SUPPORTED` | `400` / `406` | A real `BLOCKCHAINS` value, but not one our fiat integration accepts. `400` when a request-body field carries it, `406` when it is reached through the asset the request names | Pick an EVM/SVM asset |
| `FIAT_CORRIDOR_UNAVAILABLE` | `406` / `503` | No routable provider for this currency+country+operation. A paused provider is temporary | Show "coming soon", retry later |
| `FIAT_WITHDRAWAL_NOT_IN_REVIEW` | `409` | A held withdrawal actioned twice, or by someone not permitted | Refresh the queue |
| `FIAT_PAYOUT_DESTINATION_UNAVAILABLE` | `404` / `422` | **Admin-only** (`POST /admin/fiat/ops/withdrawals/approve`). The beneficiary a held withdrawal was debited against no longer qualifies for a payout — deleted, unlinked as a payout destination, unverified, or back in cool-down — discovered before anything is approved. Nothing changed: the review is still `PENDING` | Reject the review to refund the customer, or retry the approval once the destination is fixed |
| `IDEMPOTENCY_IN_PROGRESS` | `409` | Same key executing right now | Poll — **do not re-fire** |
| `IDEMPOTENCY_KEY_REUSED` | `409` | Same key already completed with a different payload | New key |
| `FIAT_PROVIDER_VALIDATION_FAILED` | `422` | Provider rejected the payload on its own field validation. Their message is passed through **verbatim** | Show it as-is |
| `FIAT_PROVIDER_REJECTED` | `422` | Provider refused on a business rule of its own | Show it |
| `FIAT_PROVIDER_UNAVAILABLE` | `503` | Provider unreachable / timed out / 5xx. **The only code that is ours to retry rather than the user's to fix** | Retry with backoff |
| `FIAT_PROVIDER_FORBIDDEN` | `403` | Authenticated with the provider but not permitted | Ops issue |
| `FIAT_LEDGER_UNBALANCED` | `500` | A posting did not balance. **Never surfaced to a user; always alerted** | — |

---

## 7. End-to-End Flows

### 7.1 Onboarding → first deposit

```mermaid
flowchart TD
    A([App opens]) --> B[GET /fiat/currencies]
    B --> C{operations includes<br/>ACCOUNT_ISSUANCE?}
    C -- No --> C1[Hide account opening<br/>show unavailableReason]
    C -- Yes --> D{userState.kycStatus}
    D -- APPROVED --> H[Open account]
    D -- NOT_STARTED / REJECTED --> E[GET /fiat/kyc?view=REQUIREMENTS&currency=AUD]
    E --> E2[GET /fiat/kyc?view=MERCHANT_GROUPS&currency=AUD]
    E2 --> E3[GET /fiat/kyc?view=TIERS&currency=AUD]
    E3 --> F[POST /fiat/kyc/session<br/>IdempotencyKey]
    F --> F1{redirectUrl returned?}
    F1 -- Yes --> F2[Open the hosted flow<br/>URL is served ONCE]
    F1 -- No --> F3[Provider returned 202<br/>poll instead]
    F2 --> G[Poll GET /fiat/kyc?view=SESSION&sessionId=...]
    F3 --> G
    G --> G1{status}
    G1 -- APPROVED --> H[POST /fiat/accounts<br/>signature: fiat_account_open<br/>+ IdempotencyKey]
    G1 -- REJECTED --> G2[Show outcomeReason verbatim]
    G1 -- FAILED --> F
    H --> I[GET /fiat/accounts?view=RAIL_INSTRUCTIONS<br/>&accountRef=...&railId=...]
    I --> J[Show decrypted BSB / account number<br/>+ generated instructions text]
    J --> K([User's bank sends money])
    K --> L[Provider event → ledger credit]
    L --> M[GET /fiat/transactions → DEPOSIT COMPLETED]
```

### 7.2 Mint — fiat → token

```mermaid
flowchart TD
    A([User wants AUDD]) --> B[GET /fiat/conversion/assets?currency=AUD&operation=MINT]
    B --> C[GET /fiat/provider/wallets]
    C --> D{wallet status}
    D -- PENDING --> D1[Show 'not yet usable'<br/>provider security hold]
    D -- REJECTED / LOCKED --> D2[Show 'contact support']
    D -- ACTIVE --> E[POST /fiat/mint/quote<br/>amount, currency, tokenId, walletInfo]
    E --> F[Show rate, itemised fees,<br/>countdown from expiresInSeconds]
    F --> G[POST /user/auth/message<br/>purpose: fiat_mint]
    G --> H[Wallet signs message]
    H --> I[POST /fiat/mint<br/>quoteId + signature + messageKey<br/>+ IdempotencyKey]
    I --> J[status: PROCESSING<br/>orderStatus: SUBMITTED]
    J --> K[Poll GET /fiat/transactions?transactionId=...]
    K --> L{orderStatus}
    L -- MINTED --> M[Tokens on-chain,<br/>fiat leg still open]
    L -- COMPLETED --> N([Done])
    L -- FAILED --> O[MINT_REVERSE posts;<br/>balance returned]
```

### 7.3 Burn — token → fiat

```mermaid
flowchart TD
    A([User wants AUD]) --> B[POST /fiat/burn/quote<br/>tokenAmount, tokenId, currency,<br/>walletInfo<br/>— no signature required]
    B --> C[Response carries quoteId,<br/>transfer.toAddress, tolerance,<br/>orderStatus: AWAITING_TRANSFER]
    C --> D[User broadcasts the transfer<br/>from their own wallet]
    D --> E[POST /user/auth/message<br/>purpose: fiat_burn]
    E --> F[Wallet signs message]
    F --> G[POST /fiat/burn/execute<br/>quoteId + txHash<br/>+ signature + messageKey]
    G --> H[quote + transaction + order rows<br/>created in ONE transaction<br/>returns orderId, status TRANSFER_SEEN]
    H --> I[Backend verifies the transfer on-chain:<br/>token, amount, destination, sender]
    I --> J{verified?}
    J -- Not on chain yet --> J1[200 OK — orderStatus stays<br/>TRANSFER_SEEN, NOT an error]
    J1 --> J2[[Auto-retried every minute<br/>by the backend on its own]]
    J2 --> J3{found before its<br/>orderExpiresAt deadline?}
    J3 -- Yes --> K[Forwarded to the provider]
    J3 -- No, deadline passed --> J4[orderStatus: TRANSFER_MISMATCH<br/>no further auto-retry]
    J -- Genuine mismatch<br/>wrong sender/amount/destination, reverted --> J5[422 FIAT_BURN_TRANSFER_MISMATCH<br/>orderStatus: TRANSFER_MISMATCH]
    J -- Yes --> K
    J4 --> T[Left for admin —<br/>§9.2.8–§9.2.10 stuck-orders queue]
    J5 --> T
    K --> L[Poll GET /fiat/transactions?transactionId=...]
    L --> M{orderStatus}
    M -- COMPLETED --> N([Fiat credited])
    M -- NEEDS_REVIEW --> O[Settled outside tolerance]
    O --> P[POST /user/auth/message<br/>purpose: fiat_burn]
    P --> Q[Wallet signs message]
    Q --> R[PUT /fiat/burn<br/>orderId + decision + requoteId<br/>+ signature + messageKey]
    R --> S{decision}
    S -- ACCEPT --> N
    S -- DECLINE --> U[Left for an operator —<br/>same stuck-orders queue as T]
```

> ⚠️ **Only `quote` is unsigned.** `execute` and the re-quote decision (`PUT /fiat/burn`) both require a fresh `fiat_burn`-purpose signature — they are two separate signed calls, not one signature reused.

> ⚠️ **A burn quote writes nothing to the database.** It returns a `quoteId` held in cache for the transfer window. A quote the user walks away from simply expires — there is no order to cancel.

> ⚠️ **A `TRANSFER_SEEN` response from `execute` is not necessarily "in progress toward the provider."** It also covers "we haven't been able to confirm your transfer is on chain yet" — the backend keeps checking on its own, once a minute, up to an internal per-order deadline (default 15 minutes, not returned in any response). Do not show an error or ask the user to resubmit on this response; poll the order like any other in-flight state. Only a `422` (`FIAT_BURN_TRANSFER_MISMATCH`) or the order later showing `orderStatus: TRANSFER_MISMATCH` on a poll means something needs the user's or an operator's attention. See §5.4 and §8.7.2.

### 7.4 Withdrawal — fiat → bank

```mermaid
flowchart TD
    A([User wants a payout]) --> B{Destination registered?}
    B -- No --> C[POST /user/auth/message<br/>purpose: fiat_beneficiary]
    C --> D[POST /fiat/beneficiary<br/>allowedDirection: DEBIT_DEST or BOTH]
    D --> E[Registered at the provider<br/>in the same request]
    B -- Yes --> F[GET /fiat/beneficiary?asPayoutAccounts=true]
    E --> F
    F --> G{registered && usableFrom passed?}
    G -- No --> G1[Show cool-down / pending state]
    G -- Yes --> H[POST /fiat/withdrawal/preview<br/>amount, currency, beneficiaryRef]
    H --> I[Show fee, totalDebit,<br/>netToBeneficiary, expectedSettlement,<br/>reviewRequired]
    I --> J[POST /user/auth/message<br/>purpose: fiat_withdrawal]
    J --> K[POST /fiat/withdrawal<br/>+ signature + messageKey<br/>+ IdempotencyKey]
    K --> L{reviewRequired}
    L -- false --> M[status: PROCESSING<br/>debited immediately]
    L -- true --> N[status: AWAITING_APPROVAL<br/>parked in WITHDRAWAL_CLEARING]
    N --> O[Ops: POST /admin/fiat/ops/withdrawals/approve<br/>or /reject]
    O --> M
    M --> P([PAYOUT_SETTLED])
```

> **A withdrawal debits at request time, not at settlement.** That is why `pendingOut` exists on the account read — an app showing only `availableBalance` makes committed money look like it vanished. Always render `availableBalance` **and** `pendingOut`.

---

## 8. User APIs

> All routes below are authenticated as the end user. Swagger tag names are given per section so the FE team can find each group in `/api`.

---

### 8.1 Fiat Catalog — `FiatCatalogController`

**Swagger tag:** `Fiat catalog` · **Controller prefix:** `fiat` · **Guard:** `JwtAuthGuard` (class-level)

Discovery reads. Everything the app needs to decide *what to show* before the user commits to anything.

| # | Method | Path |
|---|---|---|
| 8.1.1 | `GET` | `/fiat/currencies` |
| 8.1.2 | `GET` | `/fiat/limits` |
| 8.1.3 | `GET` | `/fiat/conversion/assets` |
| 8.1.4 | `GET` | `/fiat/provider/wallets` |

---

#### 8.1.1 List Currencies

**`GET /fiat/currencies`**

The routing table **projected for this user**, with the provider stripped out — the client learns what it can do, never who does it.

> A provider that holds no balances declares no `ACCOUNT_ISSUANCE`, so that currency simply comes back without it and the app hides account opening with **no currency-specific code**.

> Unavailable corridors are returned **with a reason** rather than omitted, so "coming soon" does not require a hardcoded list.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20catalog/FiatCatalogController_listCurrencies)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
_None._

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "currencies": [
      {
        "code": "AUD",
        "name": "Australian Dollar",
        "symbol": "A$",
        "minorUnits": 2,
        "operations": ["ACCOUNT_ISSUANCE", "DEPOSIT", "WITHDRAW", "MINT", "BURN"],
        "schemes": [{ "code": "AU_BSB", "name": "BSB and account number" }],
        "tokens": [{ "supportedTokenId": 412, "symbol": "AUDD", "chains": ["60", "501"] }],
        "ceilings": { "depositRule": "REGISTERED_SELF", "withdrawalRule": "REGISTERED_SELF" },
        "unavailableReason": null,
        "userState": { "hasAccount": true, "kycStatus": "APPROVED", "tier": "TIER_2" }
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `code` | `string` | ISO-4217 code |
| `name` | `string` | Display name |
| `symbol` | `string` | Display symbol |
| `minorUnits` | `number` | Decimal places. **Use this as `scale`, never hardcode `2`** |
| `operations` | `FIAT_OPERATION[]` | What this corridor can do. **An absent operation means: hide that feature** |
| `schemes` | `{code, name}[]` | Account schemes usable for beneficiaries in this corridor. `code` feeds `POST /fiat/beneficiary.schemeCode` |
| `tokens` | `{supportedTokenId, symbol, chains[]}[]` | Tokens issued against this currency. `chains` are `BLOCKCHAINS` values as strings |
| `ceilings.depositRule` | `FIAT_COUNTERPARTY_RULE \| null` | The provider's ceiling — the user can tighten below this, never loosen past it |
| `ceilings.withdrawalRule` | `FIAT_COUNTERPARTY_RULE \| null` | Same, outbound |
| `unavailableReason` | `string \| null` | Non-null when the corridor is not currently routable. **Render it** |
| `userState` | `object` | This user's standing in this corridor — `hasAccount`, `kycStatus` (`KYC_STATUS_AT_PROVIDER`), `tier` (`FIAT_KYC_TIER`) |

##### Error Responses
| HTTP | `message` |
|---|---|
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.1.2 Limits & Headroom

**`GET /fiat/limits`**

Caps and remaining headroom for one currency.

> Without this the odometer is invisible until it stops you — and once signatures bind the amount, that means it stops you **after** you have signed.

> `contributors` names which operations share the `OUTFLOW` cap, since a user seeing separate withdrawal and mint limits will otherwise assume they add up.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20catalog/FiatCatalogController_limits)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars — e.g. `AUD` |

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "currency": "AUD",
    "tier": "TIER_2",
    "resetsAt": "2026-08-27T00:00:00.000Z",
    "limits": [
      {
        "operation": "OUTFLOW",
        "period": "DAILY",
        "max":       { "amount": "1000000", "currency": "AUD", "scale": 2, "decimalAmount": "10000", "display": "A$10,000" },
        "used":      { "amount": "125000",  "currency": "AUD", "scale": 2, "decimalAmount": "1250",  "display": "A$1,250" },
        "remaining": { "amount": "875000",  "currency": "AUD", "scale": 2, "decimalAmount": "8750",  "display": "A$8,750" },
        "maxCount": 20,
        "usedCount": 3,
        "contributors": ["WITHDRAW", "MINT"]
      }
    ]
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `currency` | `string` | The currency queried |
| `tier` | `FIAT_KYC_TIER \| null` | The tier these caps were read for. `null` = no tier granted yet |
| `resetsAt` | `ISO date` | When the current window rolls over (in the currency's `limitTimezone`) |
| `limits[].operation` | `FIAT_LIMIT_OPERATION` | What is metered |
| `limits[].period` | `FIAT_LIMIT_PERIOD` | The window |
| `limits[].max` | `MoneyType` | The cap |
| `limits[].used` | `MoneyType` | Consumed this window |
| `limits[].remaining` | `MoneyType` | Headroom — **this is what to display** |
| `limits[].maxCount` | `number` | Transaction-count cap for the window |
| `limits[].usedCount` | `number` | Transactions used |
| `limits[].contributors` | `string[]?` | Present on `OUTFLOW`. Operations that share this cap |

##### Error Responses
| HTTP | `message` |
|---|---|
| `406` | `FIAT_CORRIDOR_UNAVAILABLE` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.1.3 Conversion Assets

**`GET /fiat/conversion/assets`**

The tokens a mint or burn quote accepts as `tokenId`, for a currency — optionally narrowed to one operation. Each entry carries the token's details (its `id` is the `tokenId`, and `decimals` is the scale `tokenAmount` is expressed in), the fiat `currency` it converts against, and its `mintEnabled` and `burnEnabled` flags. Which tokens appear depends on the corridor serving this user; provider details are never returned.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20catalog/FiatCatalogController_conversionAssets)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars |
| `operation` | `string` | ❌ | Narrow to assets usable for one operation: `MINT` \| `BURN`. Omitted → both, with `mintEnabled` / `burnEnabled` flags so the client can filter itself |

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "assets": [
      {
        "id": 42,
        "name": "AUDD",
        "symbol": "AUDD",
        "blockChain": 60,
        "decimals": 6,
        "logoURI": "https://example.com/audd.png",
        "address": "0x4cCb0BB02FCABA27e82a56646E81d8c5bC4119a5",
        "isEnabled": true,
        "shariahTokenId": 310,
        "chainId": "1",
        "price": 0.65,
        "chainType": "evm",
        "currency": { "id": 1, "code": "AUD", "name": "Australian Dollar", "symbol": "A$", "minorUnits": 2 },
        "mintEnabled": true,
        "burnEnabled": true
      },
      {
        "id": 43,
        "name": "AUDD",
        "symbol": "AUDD",
        "blockChain": 501,
        "decimals": 6,
        "logoURI": "https://example.com/audd.png",
        "address": "AUDDttriLoBqDGxFSNBJ8t3ZXxZMXvqLN3eYRRoSSTf",
        "isEnabled": true,
        "shariahTokenId": 310,
        "chainId": "101",
        "price": 0.65,
        "chainType": "svm",
        "currency": { "id": 1, "code": "AUD", "name": "Australian Dollar", "symbol": "A$", "minorUnits": 2 },
        "mintEnabled": true,
        "burnEnabled": true
      }
    ],
    "totalCount": 2
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `id` | `number` | **The `tokenId` to send** on `/fiat/mint/quote` and `/fiat/burn/quote` |
| `name` | `string` | Token name |
| `symbol` | `string` | Token symbol |
| `blockChain` | `number` | `BLOCKCHAINS` value — `60` Ethereum, `501` Solana. Determines the chain; it is never a separate input |
| `decimals` | `number` | Token scale. **Validate `tokenAmount` precision against this** |
| `logoURI` | `string \| null` | Token logo |
| `address` | `string \| null` | Token contract / mint address |
| `isEnabled` | `boolean` | Whether the token is enabled on the platform |
| `shariahTokenId` | `number \| null` | Shariah token reference |
| `chainId` | `string \| null` | The chain's id, as a string |
| `price` | `number \| null` | Current price; `null` when unavailable |
| `chainType` | `string` | `evm` \| `svm` |
| `currency` | `object` | The fiat currency this token converts against: `id`, `code`, `name`, `symbol`, `minorUnits` |
| `mintEnabled` | `boolean` | Whether this token can be minted |
| `burnEnabled` | `boolean` | Whether this token can be burned |

##### Error Responses
| HTTP | `message` |
|---|---|
| `406` | `FIAT_CORRIDOR_UNAVAILABLE` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.1.4 Provider Wallets

**`GET /fiat/provider/wallets`**

This user's own addresses, projected **as the serving provider currently sees them** — registered or not, and their status where they are.

> Lets the app show "not yet usable" up front instead of only discovering it when a burn or mint quote refuses the address.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20catalog/FiatCatalogController_providerWallets)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
_None._

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "wallets": [
      {
        "address": "0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489",
        "blockChain": 60,
        "chainType": "evm",
        "status": "ACTIVE",
        "isTrustlineRequired": false,
        "isTrustlineEstablished": false
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `address` | `string` | The user's address, normalised |
| `blockChain` | `number` | `BLOCKCHAINS` value |
| `chainType` | `string` | `evm` \| `svm` |
| `status` | `PROVIDER_WALLET_STATUS` | `ACTIVE` is the **only** usable value |
| `isTrustlineRequired` | `boolean` | Chain requires a trustline to the asset |
| `isTrustlineEstablished` | `boolean` | Whether it is already established |

> A new wallet is placed under a **provider security hold** — `PENDING` is a real state a mint has to wait on, not a formality. Registering at onboarding is what keeps that hold off the critical path of the user's first mint.

##### Error Responses
| HTTP | `message` |
|---|---|
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

### 8.2 Fiat KYC — `FiatKycController`

**Swagger tag:** `Fiat KYC` · **Controller prefix:** `fiat/kyc` · **Guard:** `JwtAuthGuard` (class-level)

> These routes **coexist with `POST /user/kyc` rather than replacing it.** The split is by *who adjudicates*: the legacy route is Sahal ops verifying by hand and gates existing platform features; these routes carry the **fiat provider's** verdict and gate account opening and tiered limits. Both write `user_kyc`, and they deliberately write different columns.

| # | Method | Path |
|---|---|---|
| 8.2.1 | `GET` | `/fiat/kyc` |
| 8.2.2 | `POST` | `/fiat/kyc/session` |
| 8.2.3 | `PUT` | `/fiat/kyc/profile` |
| 8.2.4 | `PUT` | `/fiat/kyc/session` |

---

#### 8.2.1 Read KYC (5 views)

**`GET /fiat/kyc`**

One read with filters, replacing what would be five routes. `STATUS`, `REQUIREMENTS` and `SESSION` each answer with exactly one record and are served **directly under `data`**, with no list wrapper. `MERCHANT_GROUPS` and `TIERS` are genuine lists and answer `{ merchantGroups, totalCount }` / `{ tiers, totalCount }` respectively.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20KYC/FiatKycController_getKyc)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `view` | `FIAT_KYC_VIEW` | ❌ | `STATUS` (default) \| `REQUIREMENTS` \| `SESSION` \| `MERCHANT_GROUPS` \| `TIERS` |
| `currency` | `string` | conditional | **Required** when `view` is `REQUIREMENTS`, `MERCHANT_GROUPS` or `TIERS`. Exactly 3 chars |
| `sessionId` | `string` | conditional | **Required** when `view=SESSION` |
| `merchantGroupId` | `number` | ❌ | Narrows `view=TIERS` to one group (OUR id). Ignored by every other view |

---

##### View `STATUS` (default)

Where the user stands, per corridor.

```jsonc
{
  "message": "Success",
  "data": {
    "displayTier": "TIER_2",
    "providers": [
      { "currency": "AUD", "status": "APPROVED", "tier": "TIER_2", "outcomeReason": null }
    ]
  },
  "status": 200
}
```

> A single record — served directly under `data`, not wrapped in a list.

| Field | Type | Description |
|---|---|---|
| `displayTier` | `FIAT_KYC_TIER \| null` | The tier to show in the UI |
| `providers[].currency` | `string` | Corridor |
| `providers[].status` | `KYC_STATUS_AT_PROVIDER` | Standing with that corridor's provider |
| `providers[].tier` | `FIAT_KYC_TIER \| null` | Tier granted by that provider |
| `providers[].outcomeReason` | `string \| null` | The provider's own wording, **verbatim** — do not paraphrase a regulated decision |

---

##### View `REQUIREMENTS`

What the corridor's provider needs collected, and in what shape. **Render the form from this response** rather than hardcoding one — a second provider with different requirements then becomes a config change instead of an app release.

```jsonc
{
  "message": "Success",
  "data": {
    "currency": "AUD",
    "kycMode": "HYBRID",
    "requiredTier": "TIER_2",
    "schema": {
      "required": ["firstName", "lastName", "email", "phoneNumber", "dob", "address"],
      "address": { "required": ["line1", "city", "state", "postcode"] },
      "documentTypes": ["PASSPORT", "DRIVERS_LICENCE"]
    }
  },
  "status": 200
}
```

> A single record — served directly under `data`, not wrapped in a list.

| Field | Type | Description |
|---|---|---|
| `currency` | `string` | Corridor |
| `kycMode` | `FIAT_KYC_MODE` | `HOSTED_REDIRECT` \| `API_SUBMISSION` \| `HYBRID` |
| `requiredTier` | `FIAT_KYC_TIER \| null` | Tier the corridor requires |
| `schema.required` | `string[]` | Fields to collect on `POST /fiat/kyc/session` |
| `schema.address.required` | `string[]` | Address sub-fields to collect |
| `schema.documentTypes` | `string[]` | Values accepted by `documentType` on `PUT /fiat/kyc/session` |

---

##### View `SESSION`

Attempt-level progress. **Never re-serves `redirectUrl`** — that is a bearer capability, returned only once at creation.

```jsonc
{
  "message": "Success",
  "data": { "sessionId": "77120", "status": "AWAITING_USER", "attemptNo": 1, "expiresAt": "2026-08-27T04:11:00.000Z" },
  "status": 200
}
```

> A single record — served directly under `data`, not wrapped in a list.

| Field | Type | Description |
|---|---|---|
| `sessionId` | `string` | The attempt |
| `status` | `KYC_SESSION_STATUS` | Attempt state |
| `attemptNo` | `number` | 1-based attempt counter |
| `expiresAt` | `ISO date \| null` | Attempt expiry |

---

##### View `MERCHANT_GROUPS`

The corridor provider's merchant groups, **from our own database**, kept in sync on a schedule — never a live provider call.

```jsonc
{
  "message": "Success",
  "data": {
    "merchantGroups": [
      { "id": 3, "name": "Default",   "isDefault": true },
      { "id": 4, "name": "Partner A", "isDefault": false }
    ],
    "totalCount": 2
  },
  "status": 200
}
```

| Field | Type | Description |
|---|---|---|
| `id` | `number` | **OURS.** This is what `POST /fiat/kyc/session` takes as `merchantGroupId`. The provider's own reference is never exposed |
| `name` | `string` | Display name |
| `isDefault` | `boolean` | The provider's default group |

---

##### View `TIERS`

The tiers of those groups, on the same terms.

```jsonc
{
  "message": "Success",
  "data": {
    "tiers": [
      { "id": 11, "name": "Tier 1", "sortOrder": 1, "merchantGroupId": 3, "merchantGroupName": "Default" },
      { "id": 12, "name": "Tier 2", "sortOrder": 2, "merchantGroupId": 3, "merchantGroupName": "Default" }
    ],
    "totalCount": 2
  },
  "status": 200
}
```

| Field | Type | Description |
|---|---|---|
| `id` | `number` | **OURS.** This is what `POST /fiat/kyc/session` takes as `tierId` |
| `name` | `string` | Display name |
| `sortOrder` | `number \| null` | Display order |
| `merchantGroupId` | `number` | Owning group — so a client can group the list without a second call |
| `merchantGroupName` | `string` | Owning group's name |

> A tier **must belong to the merchant group the session is created under**.

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `Verification session not found` |
| `406` | `currency is required when view is REQUIREMENTS, MERCHANT_GROUPS or TIERS` |
| `406` | `sessionId is required when view is SESSION` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.2.2 Start a Verification Session

**`POST /fiat/kyc/session`**

Runs the whole provider onboarding sequence server-side: validates `merchantGroupId`, `tierId` and `countryId` (all **our** internal ids), resolves them to the provider's own references, loads the customer and KYC data we already store, creates the provider customer **or amends the existing one**, submits KYC against the resolved tier, persists every provider reference, and returns what the provider gave back.

> **Callers send only what changed.** Every identity field falls back to what we already hold, so a returning user re-sends nothing.

> ⚠️ **`redirectUrl` is returned exactly once and never persisted or re-served** — anyone holding it can complete KYC as this user. It can legitimately be absent: some providers document their KYC submission as a bare `202 Accepted`, in which case verification proceeds asynchronously and the client polls `view=SESSION` / `view=STATUS` instead.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20KYC/FiatKycController_createSession)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `IdempotencyKey` | Required (see §4.4) — starting verification is a button users double-tap on a slow connection, and two attempts means two customer writes at the provider |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars. Resolves the corridor and therefore the provider |
| `merchantGroupId` | `number` | ✅ | OUR id, from `view=MERCHANT_GROUPS`. Positive integer |
| `tierId` | `number` | ✅ | OUR id, from `view=TIERS`. Must belong to the group being used. Positive integer |
| `countryId` | `number` | ✅ | OUR `country.id`, **not an ISO code**. Converted server-side to the ISO-3166 alpha-3 code the provider requires |
| `state` | `string` | ✅ | State/province name, 1–100 chars |
| `firstName` | `string` | ✅ | Legal given name. Max **35** chars, restricted character set — it is also sent as the account-holder first name on a virtual account |
| `lastName` | `string` | ✅ | Legal family name. Max **35** chars, same restriction |
| `middleName` | `string` | ❌ | 1–255 chars |
| `email` | `string` | ✅ | Valid email, ≤255 chars. Providers commonly require it unique per customer |
| `phoneNumber` | `string` | ✅ | E.164 **including the leading plus** — `^\+[1-9][0-9]{1,14}$` |
| `dob` | `string` | ✅ | ISO-8601 date — `1990-04-17` |
| `nationality` | `string` | ❌ | ISO-3166 alpha-2, exactly 2 chars |
| `address` | `object` | ✅ | Residential address — see below |

> ⚠️ **Send every field marked ✅, even for a returning user.** `CreateKycSessionDTO` types these as optional and the service does fall back to stored values, but the DTO carries `@IsNotEmpty()` **without** `@IsOptional()` on each of them — so the global `ValidationPipe` rejects a payload that omits one with `400 Bad Request` before the service's fallback is ever reached. Only `middleName` and `nationality` are genuinely optional. Build the form from `GET /fiat/kyc?view=REQUIREMENTS`, but populate and send the full set.
>
> *(Backend note: the DTO's own doc comment describes these as provider-conditional and service-enforced. If that is the intent, the fields need `@IsOptional()` and `@ApiPropertyOptional` — until then this table is what the wire actually accepts.)*

> **Why `firstName` / `lastName` are capped at 35 characters and character-restricted:** they are not only KYC fields. They are sent verbatim as `accountHolderFirstname` / `accountHolderLastname` on a virtual account, where the bank rail enforces 35 characters and a restricted set — **and the adapter strips disallowed characters rather than refusing.** A name silently altered on the way to a bank is an account no deposit can reach.

###### `address` — `ResidentialAddressDTO`
| Field | Type | Required | Description |
|---|---|---|---|
| `line1` | `string` | ✅ | Street address. Max **35** chars. Sent to the bank **joined with `line2`** as a single 35-char line — the composed length is what is validated |
| `line2` | `string` | ✅ | Unit / level / second line. Max **35** chars |
| `city` | `string` | ✅ | City, town or suburb. Max **35** chars. Sent joined with `postcode` as a single 35-char line |
| `state` | `string` | ✅ | State / province / region. Max **100** chars. Held for our records and KYC — **deliberately not sent to the bank**, whose address line has room for a city and a postcode and nothing else |
| `postcode` | `string` | ✅ | Postal / ZIP code. Max **20** chars |

> An over-length composed line is rejected **here**, not days after verification with an error naming `addressLine1` — a field nobody typed.

##### Example Request
```jsonc
{
  "currency": "AUD",
  "merchantGroupId": 3,
  "tierId": 2,
  "countryId": 14,
  "state": "New South Wales",
  "firstName": "Jane",
  "lastName": "Citizen",
  "middleName": "A",
  "email": "jane.citizen@example.com",
  "phoneNumber": "+61412345678",
  "dob": "1990-04-17",
  "nationality": "AU",
  "address": {
    "line1": "12 Example St",
    "line2": "Level 4",
    "city": "Redfern",
    "state": "NSW",
    "postcode": "2016"
  }
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "sessionId": "35",
    "status": "AWAITING_USER",
    "customerAction": "UNCHANGED",
    "merchantGroupId": {
      "id": 3,
      "name": "Individual Customers",
      "providerGroupRef": "7c10dfda-d7c3-4bb5-8e27-216ca9503e8e"
    },
    "tierId": {
      "id": 2,
      "name": "Tier 2 - Basic Verification Passed",
      "providerTierRef": "3f429c1e-b2c6-4d8f-9cd1-8d3fee764014"
    },
    "redirectUrl": "https://in.sumsub.com/websdk/p/sbx_nvGNodL4XQA1fiS8",
    "expiresAt": "2026-09-01T05:41:38.317Z",
    "provider": {
      "customerId": "5d6561b6-8e65-4494-bb50-63a2560273a3",
      "kycStatus": "PENDING",
      "submittedAt": "2026-08-31T05:41:38.340+00:00",
      "verificationUrl": "https://in.sumsub.com/websdk/p/sbx_nvGNodL4XQA1fiS8"
    }
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `sessionId` | `string` | Poll it with `GET /fiat/kyc?view=SESSION&sessionId=…` |
| `status` | `KYC_SESSION_STATUS` | Attempt state |
| `attemptNo` | `number?` | Attempt counter. Absent on the *submit* response |
| `customerAction` | `'CREATED' \| 'ADOPTED' \| 'UPDATED' \| 'UNCHANGED'` | What this attempt did to the provider's customer record. **`ADOPTED`** = the provider already held a record for this email and we took it over rather than failing (an earlier attempt created it and we lost the response) |
| `documentsRequired` | `unknown[]?` | Documents the provider still wants, where it says so at submission time |
| `redirectUrl` | `string?` | **Bearer capability. Returned once, never re-served.** May legitimately be absent |
| `expiresAt` | `ISO date \| null` | Session expiry |
| `merchantGroupId` | `{id, name, providerGroupRef}?` | The group the attempt was submitted under |
| `tierId` | `{id, name, providerTierRef}?` | The tier the attempt was submitted under |
| `provider` | `object?` | Anything else the provider returned, **passed through untouched** — their body is undocumented, so this stops a field they do send from being dropped |

##### Error Responses
| HTTP | `message` |
|---|---|
| `406` | `FIAT_KYC_REQUIRED` |
| `409` | `IDEMPOTENCY_IN_PROGRESS` |
| `404` | `FIAT_MERCHANT_GROUP_NOT_FOUND` / `FIAT_MERCHANT_TIER_NOT_FOUND` / `FIAT_COUNTRY_NOT_FOUND` |
| `409` | `FIAT_CUSTOMER_EMAIL_IN_USE` |
| `422` | `FIAT_KYC_SUBMISSION_FAILED` / `FIAT_PROVIDER_VALIDATION_FAILED` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.2.3 Update the KYC Profile

**`PUT /fiat/kyc/profile`**

Amends the identity we hold and pushes it to the provider when a customer record already exists there.

> **Send only what changed** — every omitted field keeps its stored value. This matters because the provider update is a **full replace**, and the alternative would be retyping a whole identity to correct a postcode.

> Our database is written **before** the provider is called, so a provider outage never costs the user their correction.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20KYC/FiatKycController_updateProfile)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars — resolves the corridor |
| `firstName` | `string` | ❌ | 1–255 chars |
| `lastName` | `string` | ❌ | 1–255 chars |
| `middleName` | `string` | ❌ | 1–255 chars |
| `email` | `string` | ❌ | Valid email, ≤255 chars |
| `phoneNumber` | `string` | ❌ | E.164 with leading plus |
| `dob` | `string` | ❌ | ISO-8601 date |
| `nationality` | `string` | ❌ | ISO-3166 alpha-2 |
| `address` | `object` | ❌ | `ResidentialAddressDTO` (see 8.2.2) |
| `countryId` | `number` | ❌ | OUR `country.id` |
| `merchantGroupId` | `number` | ❌ | Move the customer to a different group (OUR id). **Clears their tier** |

##### Example Request
```jsonc
{
  "currency": "AUD",
  "address": {
    "line1": "44 New Street",
    "line2": "Unit 2",
    "city": "Newtown",
    "state": "NSW",
    "postcode": "2042"
  }
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "updatedLocally": true,
    "providerUpdated": true,
    "reverificationRequired": true
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `updatedLocally` | `boolean` | Always `true` on success — our record is written before the provider is called, so it survives a push failure |
| `providerUpdated` | `boolean` | Whether anything was actually pushed. `false` when no provider customer exists yet (**a legitimate pre-onboarding edit, not an error**) and when the submitted profile matched what the provider already had |
| `reverificationRequired` | `boolean` | `true` when the amendment touched a **KYC-sensitive field (name, date of birth, address)** — the provider resets the applicant and **discards submitted documents**. Tell the user they must verify again, and that it was their edit that caused it |

##### Error Responses
| HTTP | `message` |
|---|---|
| `409` | `FIAT_CUSTOMER_EMAIL_IN_USE` |
| `406` | `FIAT_CORRIDOR_UNAVAILABLE` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.2.4 Submit a Collected Profile

**`PUT /fiat/kyc/session`**

Submits the identity a session is waiting on. Updates the session named by `sessionId` in the payload.

> ⚠️ **`API_SUBMISSION` (and `HYBRID`) only.** Rejected where the provider runs its own hosted flow — under `HOSTED_REDIRECT` there is nothing for us to submit, and we deliberately hold no identity data at all.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20KYC/FiatKycController_submitProfile)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `sessionId` | `string` | ✅ | Numeric string — the session to advance |
| `dob` | `string` | ✅ | ISO-8601 date |
| `nationality` | `string` | ✅ | ISO-3166 alpha-2, exactly 2 chars |
| `address` | `object` | ✅ | `ResidentialAddressDTO` (see 8.2.2) |
| `documentType` | `string` | ✅ | From `schema.documentTypes` in `view=REQUIREMENTS` — e.g. `PASSPORT` |
| `documentNumber` | `string` | ❌ | Where the provider requires it up front |

##### Example Request
```jsonc
{
  "sessionId": "77120",
  "dob": "1990-04-17",
  "nationality": "AU",
  "address": {
    "line1": "12 Example St",
    "line2": "Level 4",
    "city": "Redfern",
    "state": "NSW",
    "postcode": "2016"
  },
  "documentType": "PASSPORT",
  "documentNumber": "PA1234567"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": { "sessionId": "77120", "status": "SUBMITTED", "attemptNo": 1 },
  "status": 200
}
```

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `Verification session not found` |
| `406` | `This provider collects identity itself; nothing to submit` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

### 8.3 Fiat Accounts — `FiatAccountController`

**Swagger tag:** `Fiat accounts` · **Controller prefix:** `fiat/accounts`

Virtual accounts and their deposit rails. One of three account-shaped controllers, split by **what they own**:

| Controller | Owns |
|---|---|
| `/fiat/accounts` | the virtual account we issue and hold a balance for |
| `/fiat/beneficiary` | a registered counterparty bank account, in either direction |
| `/fiat/withdrawal/account` | that counterparty's registration as a payout destination |

| # | Method | Path | Guard |
|---|---|---|---|
| 8.3.1 | `POST` | `/fiat/accounts` | `JwtSignatureAuth` — `fiat_account_open` |
| 8.3.2 | `GET` | `/fiat/accounts` | `JwtAuthGuard` |
| 8.3.3 | `PUT` | `/fiat/accounts` | `JwtSignatureAuth` — `fiat_account_policy` |
| 8.3.4 | `PUT` | `/fiat/accounts/close` | `JwtSignatureAuth` — `fiat_account_close` |

---

#### 8.3.1 Open a Virtual Account

**`POST /fiat/accounts`**

Issues the account money is deposited into, **and its rails**, in one call.

> **Identity is never sent by the client.** The verified legal name, the address and the account-holder fields the provider requires are already held against the user — re-sending verified identity is how two copies of it come to disagree.

> Gated on the **serving provider's** KYC verdict, not the platform's. Each provider re-adjudicates, and their answer decides whether they will hold this user's money.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20accounts/FiatAccountController_openAccount)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature over the auth message |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_account_open"` |
| `IdempotencyKey` | Required (see §4.4) — this route makes **two** provider calls; a lost response followed by a retry would otherwise leave one user with two provider accounts in the same currency |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars |
| `countryId` | `number` | ❌ | OUR internal id. Defaults to the country on your account. **Not cosmetic** — it decides the corridor, and is the source of the ISO 3166-1 alpha-2 code the provider validates on the account address |
| `nickname` | `string` | ❌ | Your own label, shown in the app. Max **35** chars, restricted bank character set. Distinct from the reference the provider stores it under |
| `accountHolderName` | `string` | ❌ | The name the account is held under, if it should differ from your verified legal name (a trading name, or your legal name spelled as your bank spells it). Max **35** chars. **Checked against your verified name and refused if it does not agree.** Defaults to your verified legal name |
| `depositRule` | `FIAT_COUNTERPARTY_RULE` | ❌ | Who may send money in. Stored as the **more restrictive** of this and the provider ceiling |
| `withdrawalRule` | `FIAT_COUNTERPARTY_RULE` | ❌ | Who may be paid out to, on the same terms |

> `accountHolderName` is the key a remitting bank is matched against: if it does not match the name on the sending account, the deposit will not clear.

##### Example Request
```jsonc
{
  "currency": "AUD",
  "countryId": 13,
  "nickname": "Everyday AUD",
  "accountHolderName": "Jane A Citizen",
  "depositRule": "REGISTERED_SELF",
  "withdrawalRule": "REGISTERED_SELF"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "accountRef": "acc_7Kd92mQx",
    "currency": "AUD",
    "status": "ACTIVE",
    "availableBalance": { "amount": "0", "currency": "AUD", "scale": 2, "decimalAmount": "0", "display": "A$0" },
    "depositRule": "REGISTERED_SELF",
    "withdrawalRule": "REGISTERED_SELF",
    "rails": [
      {
        "railId": "4021",
        "scheme": "AU_BSB",
        "identifiersMasked": { "bsb": "252-•••", "accountNumber": "••••4417" },
        "accountHolderName": "Jane Citizen",
        "bankName": "BANKING_CIRCLE",
        "isPrimary": true,
        "status": "ACTIVE"
      }
    ]
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `accountRef` | `string` | **The handle for every later call.** Never a provider identifier |
| `currency` | `string` | ISO-4217 |
| `status` | `FIAT_ACCOUNT_STATUS` | Usually `ACTIVE` or `PENDING` |
| `availableBalance` | `MoneyType` | Spendable balance |
| `pendingOut` | `MoneyType?` | This user's share of the clearing accounts — committed but not yet settled |
| `depositRule` | `FIAT_COUNTERPARTY_RULE?` | Effective inbound rule |
| `withdrawalRule` | `FIAT_COUNTERPARTY_RULE?` | Effective outbound rule |
| `primaryRailMasked` | `object \| null` | Masked identifiers of the primary rail (returned by `view=SUMMARY`) |
| `rails[]` | `array` | See below |

###### `rails[]` — `FiatDepositRailResType`
| Field | Type | Description |
|---|---|---|
| `railId` | `string` | Numeric string. Feeds `view=RAIL_INSTRUCTIONS` |
| `scheme` | `string` | Account scheme code — e.g. `AU_BSB` |
| `identifiersMasked` | `Record<string,string>` | **Masked** — never full identifiers on a list read |
| `accountHolderName` | `string` | Name the rail is held under |
| `bankName` | `string` | Partner bank |
| `isPrimary` | `boolean` | The default deposit target |
| `status` | `FIAT_DEPOSIT_RAIL_STATUS` | `ACTIVE` \| `INACTIVE` |

##### Error Responses
| HTTP | `message` |
|---|---|
| `406` | `FIAT_KYC_REQUIRED` |
| `409` | `IDEMPOTENCY_KEY_REUSED` |
| `406` | `FIAT_CORRIDOR_UNAVAILABLE` |
| `400` | `Invalid input data` |
| `401` | Missing/invalid signature or `messageKey`, or purpose mismatch |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.3.2 Read Accounts (3 views)

**`GET /fiat/accounts`**

One read with filters, replacing what were three routes.

> `pendingOut` is **derived, not stored**: it is this user's share of the clearing accounts. Withdrawals debit at request time, so an app showing only `availableBalance` makes committed money look like it vanished. **Render both.**

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20accounts/FiatAccountController_listAccounts)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `view` | `FIAT_ACCOUNT_VIEW` | ❌ | `SUMMARY` (default) \| `WITH_RAILS` \| `RAIL_INSTRUCTIONS` |
| `accountRef` | `string` | conditional | **Required** when `view=RAIL_INSTRUCTIONS`. 1–255 chars |
| `railId` | `string` | conditional | **Required** when `view=RAIL_INSTRUCTIONS`. Numeric string |
| `currency` | `string` | ❌ | Narrow to one currency. Exactly 3 chars |

---

##### View `SUMMARY` (default)

```jsonc
{
  "message": "Success",
  "data": {
    "accounts": [
      {
        "accountRef": "acc_7Kd92mQx",
        "currency": "AUD",
        "status": "ACTIVE",
        "availableBalance": { "amount": "125000", "currency": "AUD", "scale": 2, "decimalAmount": "1250", "display": "A$1,250" },
        "pendingOut":       { "amount": "5000",   "currency": "AUD", "scale": 2, "decimalAmount": "50",   "display": "A$50" },
        "primaryRailMasked": { "bsb": "252-•••", "accountNumber": "••••4417" }
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

---

##### View `WITH_RAILS`

Balances plus each account's masked rails, so a multi-currency home screen renders in **one call**.

```jsonc
{
  "message": "Success",
  "data": {
    "accounts": [
      {
        "accountRef": "acc_7Kd92mQx",
        "currency": "AUD",
        "status": "ACTIVE",
        "availableBalance": { "amount": "125000", "currency": "AUD", "scale": 2, "decimalAmount": "1250", "display": "A$1,250" },
        "depositRule": "REGISTERED_SELF",
        "withdrawalRule": "REGISTERED_SELF",
        "rails": [
          {
            "railId": "4021",
            "scheme": "AU_BSB",
            "identifiersMasked": { "bsb": "252-•••", "accountNumber": "••••4417" },
            "accountHolderName": "Jane Citizen",
            "bankName": "BANKING_CIRCLE",
            "isPrimary": true,
            "status": "ACTIVE"
          }
        ]
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

---

##### View `RAIL_INSTRUCTIONS` — unmasked, owner only

The **only** projection that decrypts, and served only to the owner.

> Masking protects the list, not the account holder — a user who cannot read their own account number cannot receive a deposit.

```jsonc
{
  "message": "Success",
  "data": {
    "railId": "4021",
    "scheme": "AU_BSB",
    "identifiers": { "bsb": "252000", "accountNumber": "10024417" },
    "accountHolderName": "Jane Citizen",
    "bankName": "BANKING_CIRCLE",
    "instructions": "Only transfers from a bank account registered in your own name will be accepted. Anything else is returned to the sender.",
    "shareText": "bsb 252000\naccountNumber 10024417\nName Jane Citizen"
  },
  "status": 200
}
```

> A single record — served directly under `data`, not wrapped in a list.

| Field | Type | Description |
|---|---|---|
| `identifiers` | `Record<string,string>` | **Decrypted** bank coordinates |
| `instructions` | `string` | **Generated from the account's effective deposit rule**, not a static string — a user on `REGISTERED_SELF` is warned before they hand the details to someone else. Render verbatim |
| `shareText` | `string` | Ready-to-share block for a share sheet / clipboard |

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `Fiat account not found` |
| `406` | `accountRef is required when view is RAIL_INSTRUCTIONS` |
| `406` | `railId is required when view is RAIL_INSTRUCTIONS` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.3.3 Update an Account

**`PUT /fiat/accounts`**

One update endpoint carrying every mutable attribute.

> **Send only what you are changing.** An empty payload is rejected rather than answered with a success that changed nothing.

> Returns `requested`, `effective` and `ceiling` **together**. The effective rule is the more restrictive of the provider's and the user's, so asking for `ANY` where the provider caps at `REGISTERED_ANY` succeeds while storing something else — showing the ceiling explains that in the response that caused it.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20accounts/FiatAccountController_updateAccount)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_account_policy"` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `accountRef` | `string` | ✅ | The account to update. 1–255 chars |
| `railId` | `string` | ❌ | Make this rail primary. Numeric string |
| `depositRule` | `FIAT_COUNTERPARTY_RULE` | ❌ | Who may send money in |
| `withdrawalRule` | `FIAT_COUNTERPARTY_RULE` | ❌ | Who may be paid out to |

> At least one of `railId`, `depositRule` or `withdrawalRule` must be present.

##### Example Request
```jsonc
{
  "accountRef": "acc_7Kd92mQx",
  "depositRule": "ANY"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "accountRef": "acc_7Kd92mQx",
    "requested": { "depositRule": "ANY" },
    "effective": { "depositRule": "REGISTERED_ANY", "withdrawalRule": "REGISTERED_SELF" },
    "ceiling":   { "depositRule": "REGISTERED_ANY", "withdrawalRule": "REGISTERED_SELF" },
    "primaryRailId": "4021"
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `accountRef` | `string` | The account |
| `requested` | `{depositRule?, withdrawalRule?}` | What the client asked for |
| `effective` | `{depositRule, withdrawalRule}` | **What was actually stored.** Compare against `requested` to explain a silent tightening |
| `ceiling` | `{depositRule, withdrawalRule}` | The provider's cap for this corridor |
| `primaryRailId` | `string?` | The primary rail after the update |

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `Fiat account or deposit rail not found` |
| `406` | `Send at least one of railId, depositRule or withdrawalRule` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.3.4 Close an Account

**`PUT /fiat/accounts/close`**

> Refused while anything is in flight or a balance remains — closing over an in-flight payout creates money with nowhere to land.

> Moves to **`CLOSING`, not `CLOSED`**, because rails have to come down at the provider first: a credit landing on a half-closed account goes straight to suspense.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20accounts/FiatAccountController_closeAccount)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_account_close"` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `accountRef` | `string` | ✅ | The account to close |
| `residualInstruction` | `object` | ❌ | What to do with any residual balance. Defaults to `BLOCK_UNTIL_ZERO` |
| `residualInstruction.action` | `FIAT_RESIDUAL_ACTION` | ✅ (within the object) | `PAYOUT_TO_BENEFICIARY` \| `BLOCK_UNTIL_ZERO` |
| `residualInstruction.beneficiaryRef` | `string` | conditional | **Required when `action` is `PAYOUT_TO_BENEFICIARY`.** Numeric string |

##### Example Request
```jsonc
{
  "accountRef": "acc_7Kd92mQx",
  "residualInstruction": {
    "action": "PAYOUT_TO_BENEFICIARY",
    "beneficiaryRef": "1183"
  }
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "accountRef": "acc_7Kd92mQx",
    "status": "CLOSING",
    "steps": ["RAILS_DEACTIVATING"],
    "residual": { "amount": "0", "currency": "AUD", "scale": 2, "decimalAmount": "0", "display": "A$0" }
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `accountRef` | `string` | The account |
| `status` | `FIAT_ACCOUNT_STATUS` | `CLOSING` on success |
| `steps` | `string[]` | What is still happening — e.g. `RAILS_DEACTIVATING`. Render as a progress list |
| `residual` | `MoneyType?` | Anything left on the account |

##### Error Responses
| HTTP | `message` |
|---|---|
| `409` | `FIAT_ACCOUNT_HAS_INFLIGHT \| FIAT_ACCOUNT_HAS_BALANCE` |
| `404` | `Fiat account not found` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

### 8.4 Fiat Beneficiary — `FiatBeneficiaryController`

**Swagger tag:** `Fiat beneficiary` · **Controller prefix:** `fiat/beneficiary`

This controller owns the **counterparty**: who it is, whether the holder name matches a verified one, and which directions it is permitted in.

> A **remitter** account is captured when money first arrives from it, so a refund can be routed back. A **withdrawal** account is one registered deliberately, linked to a virtual account, so money can be sent to it. They are the same bank account described from two directions — which is what `allowedDirection` has always said.

> ⚠️ **A counterparty nominated only as a deposit source (`CREDIT_SOURCE`) causes no provider call at all.** Nomination is *our* control on inbound money, not theirs.

| # | Method | Path | Guard |
|---|---|---|---|
| 8.4.1 | `POST` | `/fiat/beneficiary` | `JwtSignatureAuth` — `fiat_beneficiary` |
| 8.4.2 | `GET` | `/fiat/beneficiary` | `JwtAuthGuard` |
| 8.4.3 | `PUT` | `/fiat/beneficiary/account` | `JwtSignatureAuth` — `fiat_beneficiary` |
| 8.4.4 | `DELETE` | `/fiat/beneficiary` | `JwtSignatureAuth` — `fiat_beneficiary` |

---

#### 8.4.1 Register a Counterparty

**`POST /fiat/beneficiary`**

One call covers both directions.

- `allowedDirection: CREDIT_SOURCE` → nominates an account that may send deposits in. **Touches no provider.**
- `DEBIT_DEST` or `BOTH` → **also registers it with the provider** as a payout destination against `linkedAccountRef`, so a destination does not need a second call to become usable.

> Gated on the serving provider's KYC verdict **and** a verified legal name, the same as opening a virtual account: a counterparty registered for a user the provider has never verified is one that can never be paid.

> Identifiers are **encrypted at rest and never returned in full**. `holderName` is stored as a real column (not inside the encrypted blob) because `REGISTERED_SELF` matches it against the verified KYC name, and a value you have to decrypt to compare is one you cannot index.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20beneficiary/FiatBeneficiaryController_create)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_beneficiary"` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars |
| `countryId` | `number` | ✅ | Id of the **bank's** country, from `GET /countries` — not always the country of the user |
| `schemeCode` | `string` | ✅ | Account scheme code, from `GET /fiat/currencies` → `schemes[].code`. Max 50 chars — e.g. `AU_BSB` |
| `relationship` | `BENEFICIARY_RELATIONSHIP` | ✅ | `SELF_NOMINATED` \| `THIRD_PARTY` |
| `allowedDirection` | `BENEFICIARY_DIRECTION` | ❌ | `CREDIT_SOURCE` \| `DEBIT_DEST` \| `BOTH` |
| `identifiers` | `object` | ✅ | Routing coordinates — see below. **Which fields are required is decided by the scheme, not by this payload**, so a new corridor is a config row |
| `holderName` | `string` | ✅ | Account holder name **exactly as the bank holds it**. Max **35** chars, restricted bank character set |
| `nickname` | `string` | ❌ | User-facing label, 1–255 chars |
| `bankName` | `string` | ❌ | Bank name for display, 1–255 chars |
| `linkedAccountRef` | `string` | ❌ | The virtual account this destination withdraws from — **our** `accountRef`. Defaults to your account in this currency; name it explicitly once there is more than one |

###### `identifiers` — `BeneficiaryIdentifiersDTO`
Every field is optional at this layer; the **account scheme** decides what its corridor actually requires (validated server-side against `account_scheme.identifier_shape`).

| Field | Type | Format | Description |
|---|---|---|---|
| `bsb` | `string` | `^[0-9]{3}-[0-9]{3}$` | AU Bank-State-Branch. **Any separator is accepted on input; stored and sent on as `123-000`** |
| `accountNumber` | `string` | `^[0-9]{1,34}$` | Domestic account number. Digit-count validity is decided by the scheme |
| `iban` | `string` | `^[A-Z]{2}[0-9]{2}[A-Z0-9]{11,30}$` | For schemes that route on an IBAN |
| `bic` | `string` | `^[A-Z]{6}[A-Z0-9]{2}([A-Z0-9]{3})?$` | BIC/SWIFT, where the scheme needs the institution named |
| `sortCode` | `string` | `^[0-9]{2}-?[0-9]{2}-?[0-9]{2}$` | UK sort code |
| `routingNumber` | `string` | `^[0-9]{9}$` | US ABA routing number |
| `alias` | `string` | 1–255 chars | Alias-routed schemes (PayID, UPI, PIX) |
| `aliasType` | `string` | 1–32 chars | What kind of alias — e.g. `EMAIL` |

##### Example Request
```jsonc
{
  "currency": "AUD",
  "countryId": 14,
  "schemeCode": "AU_BSB",
  "relationship": "SELF_NOMINATED",
  "allowedDirection": "BOTH",
  "identifiers": {
    "bsb": "062-000",
    "accountNumber": "12345678"
  },
  "holderName": "Jane Citizen",
  "nickname": "My Westpac",
  "bankName": "Westpac",
  "linkedAccountRef": "acc_7Kd92mQx"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "beneficiaryRef": "1183",
    "currency": "AUD",
    "scheme": "AU_BSB",
    "relationship": "SELF",
    "allowedDirection": "BOTH",
    "identifiersMasked": "BSB 062-••• · ••••5678",
    "holderName": "Jane Citizen",
    "nickname": "My Westpac",
    "verificationStatus": "PENDING",
    "usableFrom": null,
    "nameMatch": { "result": "EXACT", "against": "Jane Citizen" }
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `beneficiaryRef` | `string` | Numeric string. Feeds `beneficiaryRef` on a payout |
| `currency` | `string` | ISO-4217 |
| `scheme` | `string` | Account scheme code |
| `relationship` | `string` | `SELF_NOMINATED` \| `THIRD_PARTY` (rendered short in examples) |
| `allowedDirection` | `BENEFICIARY_DIRECTION` | Permitted directions |
| `identifiersMasked` | `string` | Masked display string — **never full identifiers** |
| `holderName` | `string` | As the bank holds it |
| `nickname` | `string \| null` | User label |
| `verificationStatus` | `BENEFICIARY_VERIFICATION_STATUS` | Registration standing |
| `usableFrom` | `ISO date \| null` | **`null` until the provider approves it** — a registered destination is not yet a payable one |
| `nameMatch` | `{result, against}?` | Name-match outcome against the verified KYC name |

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_COUNTERPARTY_RULE_VIOLATION` |
| `406` | `FIAT_CORRIDOR_UNAVAILABLE` |
| `400` | `Invalid input data` (includes per-identifier format messages, e.g. `bsb must be six digits, e.g. 123-000`) |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.4.2 List Counterparties / Payout Destinations

**`GET /fiat/beneficiary`**

Masked by default. Three projections of the same underlying counterparty list — the default view answers `{ beneficiaries, totalCount }`, `asPayoutAccounts=true` answers `{ payoutAccounts, totalCount }`, and `view=DETAIL` answers **one counterparty record, unmasked**, not a list.

> `asPayoutAccounts=true` switches to the payout-destination view — registration status at the provider, the cool-down, and which virtual account each draws from, narrowed to **payable directions only**. `pageNum`, `pageSize` and `linkedAccountRef` apply **only** in that view.

> **`view=DETAIL` is the only projection that decrypts**, and it is served only to the owner. It requires `beneficiaryRef` (`400` without it, from request validation), returns that single record directly rather than wrapped in a one-element list, and adds the full `identifiers`, `bankName`, `linkedAccountRef`, `registered` and a ready-to-paste `shareText`. Use it for the account-detail screen: masking protects the list, not the account holder, and a user who can only see four digits cannot check the destination they are about to be paid at. Another user's `beneficiaryRef` is a `404`, never a decrypt.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20beneficiary/FiatBeneficiaryController_list)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `beneficiaryRef` | `string` | ⚠️ | Narrow to one row — no route of its own needed. **Required when `view=DETAIL`** |
| `view` | `SUMMARY \| DETAIL` | ❌ | Default `SUMMARY` (masked list). `DETAIL` returns one unmasked counterparty |
| `currency` | `string` | ❌ | Exactly 3 chars |
| `direction` | `BENEFICIARY_DIRECTION` | ❌ | Filter to those usable for a given movement |
| `asPayoutAccounts` | `boolean` | ❌ | `true` switches to the payout-destination view |
| `pageNum` | `number` | ❌ | Page number. Default `0`. **Only with `asPayoutAccounts`** |
| `pageSize` | `number` | ❌ | Page size. Default `10`, max `1000`. **Only with `asPayoutAccounts`** |
| `linkedAccountRef` | `string` | ❌ | Narrow to destinations drawing from one virtual account (our `accountRef`). **Only with `asPayoutAccounts`** |

---

##### Default view — counterparties

```jsonc
{
  "message": "Success",
  "data": {
    "beneficiaries": [
      {
        "beneficiaryRef": "1183",
        "currency": "AUD",
        "scheme": "AU_BSB",
        "relationship": "SELF",
        "allowedDirection": "BOTH",
        "identifiersMasked": "BSB 062-••• · ••••5678",
        "holderName": "Jane Citizen",
        "nickname": "My Westpac",
        "verificationStatus": "ACTIVE",
        "usableFrom": "2026-08-27T10:11:00.000Z"
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

---

##### `view=DETAIL` — one counterparty, unmasked

`GET /fiat/beneficiary?view=DETAIL&beneficiaryRef=ben_Kd92mQx7Lp3A`

```jsonc
{
  "message": "Success",
  "data": {
    "beneficiaryRef": "ben_Kd92mQx7Lp3A",
    "currency": "AUD",
    "scheme": "AU_BSB",
    "relationship": "SELF_NOMINATED",
    "allowedDirection": "BOTH",
    "identifiersMasked": "BSB 062-••• · ••••5678",
    "identifiers": { "bsb": "062000", "accountNumber": "12345678" },
    "holderName": "Jane Citizen",
    "nickname": "My Westpac",
    "bankName": "Westpac",
    "linkedAccountRef": "acc_7Kd92mQx",
    "registered": true,
    "verificationStatus": "VERIFIED",
    "usableFrom": "2026-08-27T10:11:00.000Z",
    "shareText": "bsb 062000\naccountNumber 12345678\nName Jane Citizen"
  },
  "status": 200
}
```

| Field | Type | Notes |
|---|---|---|
| `identifiers` | `object` | The full routing coordinates, in the terms the scheme uses. Present **only** in this view |
| `identifiersMasked` | `string` | Still returned, so one component can render either form |
| `bankName` | `string \| null` | Display only |
| `linkedAccountRef` | `string \| null` | The virtual account this destination withdraws from. `null` for a counterparty nominated only to send money in |
| `registered` | `boolean` | Whether the provider holds it as a payout destination |
| `shareText` | `string` | The same coordinates as one newline-separated block, for copy or share |

> Note the shape difference: `data` here is **the record itself**, not `{ beneficiaries: [...] }`. A client that always reads `data.beneficiaries` will find it `undefined` in this view.

---

##### `asPayoutAccounts=true` — payout destinations

```jsonc
{
  "message": "Success",
  "data": {
    "payoutAccounts": [
      {
        "beneficiaryRef": "1183",
        "currency": "AUD",
        "scheme": "AU_BSB",
        "identifiersMasked": "BSB 062-••• · ••••5678",
        "holderName": "Jane Citizen",
        "nickname": "My Westpac",
        "bankName": "Westpac",
        "linkedAccountRef": "acc_7Kd92mQx",
        "status": "VERIFIED",
        "usableFrom": "2026-08-29T09:15:00.000Z",
        "registered": true
      },
      {
        "beneficiaryRef": "1207",
        "currency": "AUD",
        "scheme": "AU_BSB",
        "identifiersMasked": "BSB 083-••• · ••••1122",
        "holderName": "Jane Citizen",
        "nickname": null,
        "bankName": "NAB",
        "linkedAccountRef": "acc_7Kd92mQx",
        "status": "PENDING",
        "usableFrom": null,
        "registered": false
      }
    ],
    "totalCount": 2
  },
  "status": 200
}
```

| Field | Type | Description |
|---|---|---|
| `linkedAccountRef` | `string \| null` | The virtual account this destination withdraws from — **the pair a payout names** |
| `status` | `string` | Registration standing (`BENEFICIARY_VERIFICATION_STATUS` vocabulary) |
| `usableFrom` | `ISO date \| null` | Cool-down end. `null` = not payable yet |
| `registered` | `boolean?` | Whether the provider holds it — without naming the provider |

> ⚠️ **All three of `registered: true`, `status: VERIFIED` and a future `usableFrom` can be true at once.** An app that shows only one of them will surprise somebody: render "registered, verified, payable from &lt;date&gt;".

##### Error Responses
| HTTP | `message` |
|---|---|
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.4.3 Correct a Payout Destination

**`PUT /fiat/beneficiary/account`**

Corrects a registered payout destination.

> The provider's update is a **full replace**, so the record is rebuilt from what we hold plus what you send and the whole thing is re-sent — sending only the changed field is what their validation rejects on.

> Without this route a mistyped account number would be permanent: the only remedy would be registering a second destination and abandoning the first, leaving a payable account at the provider that nothing on our side points at.

> Changing the identifiers **re-runs the duplicate check**. Changing the name on a self-nominated account **re-runs the name match**.

> **Changing where the money goes re-arms the controls that gate it.** Editing `identifiers` or `holderName` re-runs verification against the provider and restarts the cool-down, so the response comes back either `status: VERIFIED` with a **new `usableFrom` in the future** (they accepted the edited account) or `status: PENDING` with `usableFrom: null` (not adjudicated yet). Either way the destination is **not payable again until that time passes** — a payout attempted before then is refused with `FIAT_BENEFICIARY_IN_COOLDOWN`. Editing only `nickname` or `bankName` leaves `status` and `usableFrom` exactly as they were: a label is not a destination.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20beneficiary/FiatBeneficiaryController_updateAccount)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_beneficiary"` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `beneficiaryRef` | `string` | ✅ | The registered destination. Numeric string |
| `identifiers` | `object` | ❌ | New routing coordinates — same shape as 8.4.1 |
| `holderName` | `string` | ❌ | New account holder name. Max **35** chars. Becomes the creditor name on outgoing payments |
| `nickname` | `string` | ❌ | New label. Max **35** chars |
| `bankName` | `string` | ❌ | New bank name, display only. 1–255 chars |

> At least one of `identifiers`, `holderName`, `nickname` or `bankName` must be present.

##### Example Request
```jsonc
{
  "beneficiaryRef": "1183",
  "identifiers": { "bsb": "062-000", "accountNumber": "87654321" },
  "nickname": "Westpac Everyday"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "beneficiaryRef": "1183",
    "currency": "AUD",
    "scheme": "AU_BSB",
    "identifiersMasked": "BSB 062-••• · ••••5678",
    "holderName": "Jane Citizen",
    "nickname": "My Westpac",
    "bankName": "Westpac",
    "linkedAccountRef": "acc_7Kd92mQx",
    "status": "VERIFIED",
    "usableFrom": "2026-08-29T09:15:00.000Z",
    "registered": true
  },
  "status": 200
}
```

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_COUNTERPARTY_RULE_VIOLATION` |
| `409` | `You have already registered that account` |
| `404` | `Withdrawal account not found` |
| `406` | `Send at least one of identifiers, holderName, nickname or bankName` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.4.4 Remove a Counterparty

**`DELETE /fiat/beneficiary`**

Removes the counterparty entirely, **retiring it at the provider first** so it stops being payable — an account they still hold is one that can still be paid.

> Ours is a **soft delete**: a payout six months ago must still be able to say where it went, so the row stays and only stops being selectable.

> **Adding the same account back later works and returns the same `beneficiaryRef`.** The deleted row is re-used rather than a second one being created, so the handle a client cached still resolves and a payout made before the deletion still points at something. Treat the result as a fresh registration: it comes back `PENDING` with `usableFrom: null` until the destination is adjudicated, and the cool-down runs again before it is payable — re-adding is not a way to skip it.

> To stop paying a counterparty while **keeping it as a deposit source**, use `DELETE /fiat/withdrawal/account` instead.

> `beneficiaryRef` travels as a **query parameter**, not in the path — like every other route in this codebase.

> Requires the same `JwtSignatureAuth` (purpose `fiat_beneficiary`) as registering or updating a counterparty — removing one is as sensitive as adding or correcting it.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20beneficiary/FiatBeneficiaryController_remove)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_beneficiary"` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `beneficiaryRef` | `string` | ✅ | The beneficiary to remove — the numeric id (e.g. `1183`) or a `ben_...` handle. 1–255 chars |

##### Example Request
```
DELETE /fiat/beneficiary?beneficiaryRef=1183
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {},
  "status": 200
}
```

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `Beneficiary not found` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

### 8.5 Fiat Withdrawal — `FiatWithdrawalController`

**Swagger tag:** `Fiat withdrawal` · **Controller prefix:** `fiat/withdrawal`

Payouts, and registering where they may land. `preview` and `create` price and send a payout; `link` and `unlink` register and retire a counterparty's registration as a payout destination.

| # | Method | Path | Guard |
|---|---|---|---|
| 8.5.1 | `POST` | `/fiat/withdrawal/preview` | `JwtAuthGuard` |
| 8.5.2 | `POST` | `/fiat/withdrawal` | `JwtSignatureAuth` — `fiat_withdrawal` |
| 8.5.3 | `POST` | `/fiat/withdrawal/account` | `JwtSignatureAuth` — `fiat_beneficiary` |
| 8.5.4 | `DELETE` | `/fiat/withdrawal/account` | `JwtSignatureAuth` — `fiat_beneficiary` |

---

#### 8.5.1 Preview a Payout

**`POST /fiat/withdrawal/preview`**

> ⚠️ **Deliberately not a quote: nothing is locked and nothing is reserved.** Fees and the expected settlement date can both move between this call and the payout, so the response says what it *would* cost now rather than what it *will* cost.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20withdrawal/FiatWithdrawalController_preview)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `amount` | `string` | ✅ | Human-decimal, e.g. `"500.00"`. Never a JSON number |
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars |
| `beneficiaryRef` | `string` | ✅ | Registered payout destination, 1–255 chars — e.g. `"1183"` |

##### Example Request
```jsonc
{
  "amount": "500.00",
  "currency": "AUD",
  "beneficiaryRef": "1183"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "amount":           { "amount": "50000", "currency": "AUD", "scale": 2, "decimalAmount": "500", "display": "A$500" },
    "fee":              { "amount": "100",   "currency": "AUD", "scale": 2, "decimalAmount": "1",   "display": "A$1" },
    "totalDebit":       { "amount": "50100", "currency": "AUD", "scale": 2, "decimalAmount": "501", "display": "A$501" },
    "netToBeneficiary": { "amount": "50000", "currency": "AUD", "scale": 2, "decimalAmount": "500", "display": "A$500" },
    "expectedSettlement": "2026-08-27T00:00:00.000Z",
    "settlementNetwork": null,
    "reviewRequired": false,
    "limitAfter": {
      "remaining": { "amount": "824900", "currency": "AUD", "scale": 2, "decimalAmount": "8249", "display": "A$8,249" }
    },
    "beneficiary": {
      "beneficiaryRef": "1183",
      "holderName": "Jane Citizen",
      "identifiersMasked": "BSB 062-••• · ••••5678"
    }
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `amount` | `MoneyType` | What the user asked to send |
| `fee` | `MoneyType` | The fee |
| `totalDebit` | `MoneyType` | **Gross — what actually leaves the balance.** Withdrawal debits gross; without showing this a user who signed for A$500 sees A$501 leave |
| `netToBeneficiary` | `MoneyType` | What reaches the destination |
| `expectedSettlement` | `ISO date` | Expected arrival. **Indicative — it can move** |
| `settlementNetwork` | `string \| null` | Rail used, where known (e.g. `NPP`) |
| `reviewRequired` | `boolean` | `true` = the payout will be **held in the ops queue** after request. Tell the user up front |
| `limitAfter` | `{ remaining: MoneyType \| null }` | Headroom left after this payout |
| `beneficiary` | `{beneficiaryRef, holderName, identifiersMasked}` | Confirmation panel data |

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_INSUFFICIENT_BALANCE \| FIAT_LIMIT_EXCEEDED` |
| `404` | `Beneficiary not found` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.5.2 Request a Payout

**`POST /fiat/withdrawal`**

> **Debits at request time rather than at settlement** — which is why `pendingOut` exists on the account read. An app showing only `availableBalance` makes committed money look like it vanished.

> Requires an `IdempotencyKey` header: the provider's payout call carries no key of its own, so **a retried request is a second payment** unless we make it one.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20withdrawal/FiatWithdrawalController_create)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_withdrawal"` |
| `IdempotencyKey` | Required (see §4.4) |
| `Content-Type` | `application/json` |

##### Request Body
Identical to 8.5.1.

| Field | Type | Required | Description |
|---|---|---|---|
| `amount` | `string` | ✅ | Human-decimal |
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars |
| `beneficiaryRef` | `string` | ✅ | Registered payout destination |

##### Example Request
```jsonc
{
  "amount": "500.00",
  "currency": "AUD",
  "beneficiaryRef": "1183"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "transactionId": "90423",
    "status": "PROCESSING",
    "amount":           { "amount": "50000", "currency": "AUD", "scale": 2, "decimalAmount": "500", "display": "A$500" },
    "fee":              { "amount": "100",   "currency": "AUD", "scale": 2, "decimalAmount": "1",   "display": "A$1" },
    "totalDebit":       { "amount": "50100", "currency": "AUD", "scale": 2, "decimalAmount": "501", "display": "A$501" },
    "netToBeneficiary": { "amount": "50000", "currency": "AUD", "scale": 2, "decimalAmount": "500", "display": "A$500" },
    "beneficiaryRef": "1183",
    "expectedSettlement": "2026-08-27T00:00:00.000Z",
    "balanceAfter": { "amount": "74900", "currency": "AUD", "scale": 2, "decimalAmount": "749", "display": "A$749" }
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `transactionId` | `string` | Poll it with `GET /fiat/transactions?transactionId=…` |
| `status` | `FIAT_TRANSACTION_STATUS` | `PROCESSING`, or **`AWAITING_APPROVAL` when the payout is above the review threshold** |
| `amount` / `fee` / `totalDebit` / `netToBeneficiary` | `MoneyType` | As previewed |
| `beneficiaryRef` | `string?` | Destination |
| `expectedSettlement` | `ISO date \| null` | Expected arrival |
| `balanceAfter` | `MoneyType?` | Available balance after the debit |

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_INSUFFICIENT_BALANCE \| FIAT_LIMIT_EXCEEDED \| FIAT_BENEFICIARY_NOT_VERIFIED` |
| `409` | `FIAT_ACCOUNT_NOT_ACTIVE \| IDEMPOTENCY_KEY_REUSED` |
| `404` | `Beneficiary not found` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.5.3 Register a Payout Destination

**`POST /fiat/withdrawal/account`**

> Providers will **not pay out to bank details directly** — only to an account they hold under `subType: WITHDRAWAL`, linked to one of our virtual accounts.

> Adding a beneficiary in a payable direction already does this, so **this route is for the cases where that was not enough**: a counterparty first registered only to send deposits in, or a registration whose provider call never came back.

> Registering one already registered **returns what you hold** rather than creating a second account at the provider for one destination.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20withdrawal/FiatWithdrawalController_link)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_beneficiary"` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `beneficiaryRef` | `string` | ✅ | The counterparty to register. Numeric string |
| `linkedAccountRef` | `string` | ❌ | The virtual account the money leaves from — **our** `accountRef`. Defaults to your account in the beneficiary's currency. Name it explicitly once there is more than one, because the provider links the two at creation and a payout names the pair |

> The linked account must be **active and registered with the provider**; each of those failing is its own error rather than a destination that looks registered and can never be paid.

##### Example Request
```jsonc
{
  "beneficiaryRef": "1183",
  "linkedAccountRef": "acc_7Kd92mQx"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "beneficiaryRef": "1183",
    "currency": "AUD",
    "scheme": "AU_BSB",
    "identifiersMasked": "BSB 062-••• · ••••5678",
    "holderName": "Jane Citizen",
    "nickname": "My Westpac",
    "bankName": "Westpac",
    "linkedAccountRef": "acc_7Kd92mQx",
    "status": "VERIFIED",
    "usableFrom": "2026-08-29T09:15:00.000Z",
    "registered": true
  },
  "status": 200
}
```

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_COUNTERPARTY_RULE_VIOLATION` |
| `404` | `Withdrawal account not found` |
| `409` | `FIAT_ACCOUNT_NOT_ACTIVE` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.5.4 Retire a Payout Destination

**`DELETE /fiat/withdrawal/account`**

Retires the account at the provider so it stops being payable, and **narrows the beneficiary to incoming transfers only**.

> The counterparty record itself stays: it is a real bank account that may legitimately still send deposits in, and a payout made six months ago must still be able to say where it went. Removing the counterparty entirely is `DELETE /fiat/beneficiary`.

> The **provider call runs first** — the reverse order would leave a destination we had failed to retire looking retired.

> Requires the same `JwtSignatureAuth` (purpose `fiat_beneficiary`) as registering a payout destination — retiring one is as sensitive as creating it.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20withdrawal/FiatWithdrawalController_unlink)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_beneficiary"` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `beneficiaryRef` | `string` | ✅ | The registered destination to retire. Numeric string |

##### Example Request
```
DELETE /fiat/withdrawal/account?beneficiaryRef=1183
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {},
  "status": 200
}
```

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `Withdrawal account not found` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

### 8.6 Fiat Mint — `FiatMintController`

**Swagger tag:** `Fiat mint` · **Controller prefix:** `fiat/mint`

Fiat → token.

| # | Method | Path | Guard |
|---|---|---|---|
| 8.6.1 | `POST` | `/fiat/mint/quote` | `JwtAuthGuard` |
| 8.6.2 | `POST` | `/fiat/mint` | `JwtSignatureAuth` — `fiat_mint` |

---

#### 8.6.1 Mint Quote

**`POST /fiat/mint/quote`**

> Unlike the withdrawal preview **this is a real quote**: it locks a rate for a short window and is **bound to the requester**, so a favourable rate obtained by one account cannot be consumed by another.

> Fees are **itemised by who charges them**, because a user comparing us to minting direct is entitled to see which part is ours.

> `walletInfo` is required **here, not only on execute**: the destination wallet must already exist with the provider (registered, and past their security hold) before a rate is worth quoting. A wallet merely pending a security hold is synced on demand at this step rather than left for the user to discover only once they try to execute.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20mint/FiatMintController_quote)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `amount` | `string` | ✅ | Fiat, human-decimal — e.g. `"100.00"` |
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars |
| `tokenId` | `number` | ✅ | The token's `id` from `GET /fiat/conversion/assets`. **Resolves the token AND the chain** — the chain is never a separate input. Must be mintable for the currency, otherwise `406 FIAT_CORRIDOR_UNAVAILABLE` |
| `walletInfo` | `object` | ✅ | Your destination wallet. **Exactly one** of `evm` / `svm` |

##### Example Request
```jsonc
{
  "amount": "100.00",
  "currency": "AUD",
  "tokenId": 42,
  "walletInfo": { "evm": "0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489" }
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "quoteId": "5581",
    "type": "MINT",
    "input":  { "amount": "10000", "currency": "AUD", "scale": 2, "decimalAmount": "100", "display": "A$100" },
    "output": { "amount": "100000000", "decimals": 6, "symbol": "AUDD", "chain": "60", "decimalAmount": "100", "display": "100 AUDD" },
    "rate": "1",
    "fees": { "platform": "0", "provider": "0" },
    "expiresAt": "2026-08-26T10:26:00.000Z",
    "expiresInSeconds": 900
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `quoteId` | `string` | Feeds `POST /fiat/mint` |
| `type` | `FIAT_QUOTE_TYPE` | `MINT` |
| `input` | `MoneyType` | Fiat leaving |
| `output` | `TokenAmountType` | Tokens arriving |
| `rate` | `string` | Conversion rate, as a string |
| `fees` | `object` | **Itemised by who charges them** — e.g. `{ "platform": "0", "provider": "0" }` |
| `expiresAt` | `ISO date` | Hard expiry |
| `expiresInSeconds` | `number` | **Drive the countdown from this**, not from clock arithmetic on `expiresAt` |

##### Error Responses
| HTTP | `message` |
|---|---|
| `406` | `FIAT_CORRIDOR_UNAVAILABLE` |
| `404` | `No AUD account for this user` (the funding account in that currency) |
| `422` | `FIAT_ADDRESS_NOT_OWNED` / `FIAT_ADDRESS_REGISTRATION_PENDING` / `FIAT_ADDRESS_REGISTRATION_REJECTED` / `FIAT_TRUSTLINE_REQUIRED` / `FIAT_AMOUNT_TOO_PRECISE` / `FIAT_AMOUNT_BELOW_MINIMUM` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.6.2 Execute Mint

**`POST /fiat/mint`**

> ⚠️ **The destination must be an address already in this user's wallet** — minting to an arbitrary address turns a conversion into an unmonitored transfer channel out of a regulated account.

> Returns **both `status` and `orderStatus`**: no single value can say *"your tokens are in your wallet and the transaction is still open"*, which is a real state users will see.

> `confirmations` drives **display only** and never triggers a settlement posting.

> The chain is deliberately absent from this payload — it was resolved at quote time and the quote is what this consumes.

> A mint can land in `orderStatus: NEEDS_REVIEW` if the provider never gives any outcome for it at all — no reference back, and it cannot be looked up later by idempotency key either. This is distinct from burn's `NEEDS_REVIEW` (settlement drifted outside tolerance): there is no user-facing decision for a stuck mint, and `PUT /fiat/burn` does not apply to it. It shows up only via polling (`GET /fiat/transactions`) and is resolved only by an operator through the admin stuck-orders queue (§9.2.8–§9.2.10) — treat it the same as `FAILED` in UI terms (nothing more to do here) rather than prompting the user for a decision.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20mint/FiatMintController_execute)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_mint"` |
| `IdempotencyKey` | Required (see §4.4) |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `quoteId` | `string` | ✅ | The quote to consume. Must be `ACTIVE`, unexpired **and yours**. Numeric string |

##### Example Request
```jsonc
{ "quoteId": "5581" }
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "transactionId": "90412",
    "type": "MINT",
    "status": "PROCESSING",
    "orderStatus": "SUBMITTED",
    "fiatAmount":  { "amount": "10000", "currency": "AUD", "scale": 2, "decimalAmount": "100", "display": "A$100" },
    "tokenAmount": { "amount": "100000000", "decimals": 6, "symbol": "AUDD", "chain": "60", "decimalAmount": "100", "display": "100 AUDD" },
    "destinationAddress": "0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489",
    "txHash": null,
    "confirmations": 0,
    "balanceAfter": { "amount": "115000", "currency": "AUD", "scale": 2, "decimalAmount": "1150", "display": "A$1,150" },
    "createdAt": "2026-08-26T10:11:00.000Z"
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `transactionId` | `string` | Poll it with `GET /fiat/transactions?transactionId=…` |
| `type` | `FIAT_TRANSACTION_TYPE` | `MINT` |
| `status` | `FIAT_TRANSACTION_STATUS` | The **money lifecycle** |
| `orderStatus` | `FIAT_ORDER_STATUS` | The **operational sub-state** |
| `fiatAmount` | `MoneyType` | Fiat debited |
| `tokenAmount` | `TokenAmountType` | Tokens minted |
| `destinationAddress` | `string` | The resolved address that was matched, on the chain the quote named |
| `txHash` | `string \| null` | On-chain hash once broadcast |
| `confirmations` | `number` | **Display only.** Never advances the parent status, never triggers a posting |
| `balanceAfter` | `MoneyType` | Fiat balance after the debit |
| `createdAt` | `ISO date` | Creation time |

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_QUOTE_EXPIRED \| FIAT_ADDRESS_NOT_OWNED` |
| `409` | `FIAT_QUOTE_ALREADY_CONSUMED \| FIAT_ACCOUNT_NOT_ACTIVE` |
| `409` | `IDEMPOTENCY_KEY_REUSED` / `IDEMPOTENCY_IN_PROGRESS` |
| `404` | `Quote not found` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` / `FIAT_QUOTE_NOT_OWNED` |
| `500` | Server error |

---

### 8.7 Fiat Burn — `FiatBurnController`

**Swagger tag:** `Fiat burn` · **Controller prefix:** `fiat/burn`

Token → fiat. **Two calls, not three.** `quote` prices the burn *and* hands back the address in one response, since nothing about where the tokens go changes between pricing a burn and asking where to send. `execute` is what the user calls once they have broadcast the transfer, with the resulting hash.

> ⚠️ **A quote is a cache entry, not a row.** `quote` writes **nothing** to the database — it returns a `quoteId` backed by Redis, held for the provider's transfer window. The `fiat_quote`, `fiat_transaction` and `fiat_order` rows are created **together by `execute`**, against a transfer the user has actually made. Most quotes are never executed, and those cost one cache entry that times itself out rather than three rows the schema would carry forever.

| # | Method | Path | Guard |
|---|---|---|---|
| 8.7.1 | `POST` | `/fiat/burn/quote` | `JwtAuthGuard` |
| 8.7.2 | `POST` | `/fiat/burn/execute` | `JwtSignatureAuth` — `fiat_burn` |
| 8.7.3 | `PUT` | `/fiat/burn` | `JwtSignatureAuth` — `fiat_burn` |


---

#### 8.7.1 Burn Quote

**`POST /fiat/burn/quote`**

Returns the quote, the input/output amounts **and the address the tokens must be sent to**, all in one response.

> ⚠️ **The address is scoped to the asset rather than to this quote and carries no memo**, so attribution rests entirely on the transaction hash submitted to `execute` afterwards — which is why the on-chain check on that hash is the control rather than a nicety.

> **No account is sent.** A user holds one account per currency, so the proceeds settle into the user's account in `currency`.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20burn/FiatBurnController_quote)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `Content-Type` | `application/json` |

> **No wallet signature on this route.** Pricing a burn writes nothing to the database; the signature is required one step later, on `POST /fiat/burn/execute`.

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `tokenAmount` | `string` | ✅ | **Whole tokens**, human-decimal — e.g. `"100"` or `"10.5"`. Never base units. Validated against the asset's `decimals` |
| `tokenId` | `number` | ✅ | The token's `id` from `GET /fiat/conversion/assets`. Resolves the token **and** the chain. Must be burnable for the currency, otherwise `406 FIAT_CORRIDOR_UNAVAILABLE` |
| `currency` | `string` | ✅ | ISO-4217, exactly 3 chars — what the burn settles into |
| `walletInfo` | `object` | ✅ | The wallet the tokens will be sent **from**. Exactly one of `evm` / `svm` |

##### Example Request
```jsonc
{
  "tokenAmount": "100",
  "tokenId": 42,
  "currency": "AUD",
  "walletInfo": { "evm": "0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489" }
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "quoteId": "100000000000418",
    "type": "BURN",
    "status": "INITIATED",
    "orderStatus": "AWAITING_TRANSFER",
    "input":  { "amount": "100000000", "decimals": 6, "symbol": "AUDD", "chain": "60", "decimalAmount": "100", "display": "100 AUDD" },
    "output": { "amount": "10000", "currency": "AUD", "scale": 2, "decimalAmount": "100", "display": "A$100" },
    "rate": "1",
    "fees": { "platform": "0", "provider": "0" },
    "expiresAt": "2026-08-26T10:26:00.000Z",
    "expiresInSeconds": 900,
    "transfer": {
      "toAddress": "0x2fC18a41...",
      "memoReference": null,
      "chain": "60",
      "expiresAt": "2026-08-26T10:26:00.000Z"
    },
    "tolerance": { "underBps": 100, "overBps": 500 }
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `quoteId` | `string` | **The only id this response carries.** Feeds `POST /fiat/burn/execute`. There is no `orderId` yet — pricing a burn writes nothing |
| `type` | `FIAT_QUOTE_TYPE` | `BURN` |
| `status` | `FIAT_TRANSACTION_STATUS` | `INITIATED` |
| `orderStatus` | `FIAT_ORDER_STATUS` | `AWAITING_TRANSFER` |
| `input` | `TokenAmountType` | Tokens leaving |
| `output` | `MoneyType` | Fiat arriving |
| `rate` | `string` | Conversion rate |
| `fees` | `object` | Itemised by who charges them |
| `expiresAt` | `ISO date` | Quote expiry |
| `expiresInSeconds` | `number` | Drive the countdown from this |
| `transfer.toAddress` | `string` | **Send the tokens here** |
| `transfer.memoReference` | `string \| null` | `null` for AUDD — the address carries no memo |
| `transfer.chain` | `string \| number` | The chain to broadcast on |
| `transfer.expiresAt` | `ISO date` | Transfer window |
| `tolerance.underBps` | `number` | Basis points of shortfall tolerated before `NEEDS_REVIEW` |
| `tolerance.overBps` | `number` | Basis points of overage tolerated |

> `tolerance` is **published, not internal**: the user sends from their own wallet and needs the band up front.

##### Error Responses
| HTTP | `message` |
|---|---|
| `406` | `FIAT_CORRIDOR_UNAVAILABLE` |
| `404` | `No AUD account for this user` (the account the proceeds settle into) |
| `409` | `FIAT_ACCOUNT_NOT_ACTIVE` |
| `422` | `FIAT_ADDRESS_NOT_OWNED` / `FIAT_AMOUNT_TOO_PRECISE` / `FIAT_AMOUNT_BELOW_MINIMUM` |
| `400` | `Invalid input data` / `FIAT_CHAIN_NOT_SUPPORTED` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.7.2 Execute Burn

**`POST /fiat/burn/execute`**

Called once the user has broadcast the transfer to the address the quote returned.

> **This is where the burn becomes real**: the quote, the transaction and the order rows are all created here, in one database transaction, and the quote is consumed **exactly once** — a second call with the same `quoteId` is refused rather than opening a second burn.

> A quote that has expired or already been used is **not looked for in the database, because it was never written there**. Request a new quote instead.

> ⚠️ **The transfer is verified on-chain first — token, amount, destination and sender** — because the provider matches on the hash we give them and credits us for it, so an unverified submission would pay a user for tokens somebody else sent. Which blockchain to verify against comes from the quote; it is never asked for again here.

> ⚠️ **A hash submitted before its transaction is mined is not treated as a mismatch.** The call still returns `200` with the order at `orderStatus: TRANSFER_SEEN` — the same status as a normal in-flight burn — and the backend keeps re-checking it once a minute on its own (`FiatSchedulerService.retryPendingBurnReceipts`, every minute, calling into `FiatBurnService.retryPendingBurnReceipts`) until either the transfer is found and forwarded, or a per-order deadline passes (default 15 minutes, server-configured via `FIAT_BURN_RECEIPT_WAIT_MINUTES`; not returned in any response). If that deadline passes with nothing found, the order moves to `TRANSFER_MISMATCH` on its own and is picked up from there only through the admin stuck-orders queue (§9.2.8–§9.2.10) — the user gets no further error and cannot resubmit their way out of it. A pass **skips** any order somebody else is currently submitting (the user's own `execute` still running, or an admin retry): the provider's sell endpoint takes no idempotency key, so two concurrent submissions would be two sells against one on-chain transfer. Only a **genuine** mismatch — wrong sender, wrong destination, wrong amount, a reverted transaction, or an unsupported/misconfigured chain — still fails this call outright with `422 FIAT_BURN_TRANSFER_MISMATCH`.
>
> Practically: do not treat a `200`/`TRANSFER_SEEN` response as "submitted, wait for settlement" and stop polling. Keep polling the transaction (§8.8.1) until `orderStatus` becomes `COMPLETED`, `NEEDS_REVIEW`, or — in the rare timed-out case — `TRANSFER_MISMATCH`.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20burn/FiatBurnController_execute)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_burn"` |
| `Content-Type` | `application/json` |

> Unlike the quote step, this route **does** require a fresh signature — generate the auth message and sign it right before calling `execute`, after the on-chain transfer has broadcast.

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `quoteId` | `string` | ✅ | The quote returned by `POST /fiat/burn/quote`. **Not an order id** |
| `txHash` | `string` | ✅ | Hash of the broadcast transfer to the burn address. 1–255 chars. EVM: `^0x[A-Fa-f0-9]{64}$` · SVM: base58, 87–88 chars |

##### Example Request
```jsonc
{
  "quoteId": "100000000000418",
  "txHash": "0xabc1230000000000000000000000000000000000000000000000000000000000"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "transactionId": "90418",
    "orderId": "77401",
    "orderStatus": "TRANSFER_SEEN",
    "txHash": "0xabc123...",
    "confirmations": 3
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `transactionId` | `string` | The fiat transaction created here |
| `orderId` | `string?` | **The order this execution created** — the handle `PUT /fiat/burn` takes if the burn later settles outside tolerance. Absent on the *consent* response, which already names an order |
| `orderStatus` | `FIAT_ORDER_STATUS` | `TRANSFER_SEEN` → `CONFIRMED` → `SUBMITTED` → `COMPLETED`. `TRANSFER_SEEN` here covers **both** "verified and moving toward the provider" and "receipt not found yet, being auto-retried" — see the callout above |
| `txHash` | `string?` | The verified hash |
| `confirmations` | `number?` | Display only |
| `settledFiat` | `string?` | Present on a consent response |
| `difference` | `string?` | Present on a consent response |
| `reason` | `string?` | Present on a consent response |

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_BURN_TRANSFER_MISMATCH \| FIAT_QUOTE_EXPIRED` — a **genuine** mismatch only; a hash simply not yet on chain returns `200` instead, see above |
| `409` | `FIAT_QUOTE_ALREADY_CONSUMED \| FIAT_BURN_TX_ALREADY_USED` |
| `409` | `FIAT_BURN_ALREADY_SUBMITTED` — **never show a retry button**; show the order's current state |
| `400` | `FIAT_TX_HASH_INVALID_FORMAT` / `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 8.7.3 Answer a Re-quote

**`PUT /fiat/burn`**

The **only** way a burn order moves once it is `NEEDS_REVIEW`.

> `ACCEPT` settles at the re-quoted figure; `DECLINE` leaves the order for an operator. **There is no cancel** — the tokens have already left the user's custody, so this is a choice between remedies.

> Takes an `orderId` — unlike execute — because by this point the order is a real row. It is returned by `POST /fiat/burn/execute`.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20burn/FiatBurnController_consent)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |
| `signature` | Wallet signature |
| `messageKey` | From `POST /user/auth/message` with `purpose: "fiat_burn"` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `orderId` | `string` | ✅ | The burn order awaiting a decision. Numeric string |
| `decision` | `BURN_CONSENT_DECISION` | ✅ | `ACCEPT` \| `DECLINE` |
| `requoteId` | `string` | ❌ | The re-quote being accepted, where one was offered. The order settles against this quote while the original stays on the record as what was first agreed |

##### Example Request
```jsonc
{
  "orderId": "77401",
  "decision": "ACCEPT",
  "requoteId": "5612"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "transactionId": "90418",
    "orderStatus": "COMPLETED",
    "settledFiat": "9950",
    "difference": "-50",
    "reason": "Settled at re-quoted rate"
  },
  "status": 200
}
```

##### Error Responses
| HTTP | `message` |
|---|---|
| `409` | `This burn is not waiting for a decision` |
| `404` | `Burn order not found` |
| `400` | `Invalid input data` |
| `401` | Signature / `messageKey` problem |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

### 8.8 Fiat Transactions — `FiatTransactionController`

**Swagger tag:** `Fiat transactions` · **Controller prefix:** `fiat` · **Guard:** `JwtAuthGuard` (class-level)

| # | Method | Path |
|---|---|---|
| 8.8.1 | `GET` | `/fiat/transactions` |

---

#### 8.8.1 Read Transactions (3 views)

**`GET /fiat/transactions`**

One read with filters. **`view=LIST` answers `{ transactions, totalCount }`, `view=MERGED` answers `{ entries, totalCount }`, and `view=DETAIL` answers the transaction record directly, with no list wrapper.**

> Supplying `transactionId` selects `view=DETAIL` on its own — **the polling route**, which answers the whole question in one call. It carries both the money lifecycle *and* the operational sub-state, and a `timeline`, because `PROCESSING` for six hours is indistinguishable from broken.

> `view=MERGED` interleaves the on-chain legs this module created. It is **additive**: the existing `GET /transaction/history` keeps its behaviour and its consumers. `linkedTransactionId` ties the two legs of a mint together **without collapsing them into one row** — they settle at different times, so a user scrolling in between would otherwise see fiat leave with nothing arriving.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Fiat%20transactions/FiatTransactionController_list)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | `Bearer <accessToken>` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `view` | `FIAT_TRANSACTION_VIEW` | ❌ | `LIST` \| `DETAIL` \| `MERGED`. **Defaults to `DETAIL` when `transactionId` is supplied, `LIST` otherwise** |
| `transactionId` | `string` | conditional | **Required when `view=DETAIL`.** Numeric string. Supplying it implies `view=DETAIL` |
| `currency` | `string` | ❌ | Exactly 3 chars |
| `type` | `FIAT_TRANSACTION_TYPE` | ❌ | Filter to one operation type |
| `status` | `FIAT_TRANSACTION_STATUS` | ❌ | Filter to one lifecycle state |
| `pageNum` | `number` | ❌ | Page number. Default `0` |
| `pageSize` | `number` | ❌ | Page size. Default `10`, max `1000` |

---

##### View `LIST` (default)

```jsonc
{
  "message": "Success",
  "data": {
    "transactions": [
      {
        "transactionId": "90412",
        "reference": "MNT-2026-0826-90412",
        "type": "MINT",
        "status": "COMPLETED",
        "direction": "OUT",
        "amount": { "amount": "10000", "currency": "AUD", "scale": 2, "decimalAmount": "100", "display": "A$100" },
        "counterparty": null,
        "createdAt": "2026-08-26T10:11:00.000Z"
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

---

##### View `DETAIL` — implied by `transactionId`

No list wrapper — the transaction record is returned directly under `data`, carrying the sub-state and timeline.

```jsonc
{
  "message": "Success",
  "data": {
    "transactionId": "90412",
    "reference": "MNT-2026-0826-90412",
    "type": "MINT",
    "status": "COMPLETED",
    "direction": "OUT",
    "amount": { "amount": "10000", "currency": "AUD", "scale": 2, "decimalAmount": "100", "display": "A$100" },
    "counterparty": null,
    "createdAt": "2026-08-26T10:11:00.000Z",
    "orderStatus": "COMPLETED",
    "txHash": "0xabc123…",
    "confirmations": 32,
    "tokenAmount": { "amount": "100000000", "decimals": 6, "symbol": "AUDD", "chain": "60", "decimalAmount": "100", "display": "100 AUDD" },
    "failureReason": null,
    "timeline": [
      { "at": "2026-08-26T10:11:00.000Z", "state": "CREATED",   "label": "Transaction created" },
      { "at": "2026-08-26T10:13:02.000Z", "state": "COMPLETED", "label": "Tokens delivered" }
    ],
    "supportRef": "MNT-2026-0826-90412"
  },
  "status": 200
}
```

---

##### View `MERGED`

Fiat and on-chain legs interleaved, **linked rather than collapsed**.

```jsonc
{
  "message": "Success",
  "data": {
    "entries": [
      {
        "source": "FIAT",
        "transactionId": "90412",
        "reference": "MNT-2026-0826-90412",
        "type": "MINT",
        "status": "COMPLETED",
        "direction": "OUT",
        "amount": { "amount": "10000", "currency": "AUD", "scale": 2, "decimalAmount": "100", "display": "A$100" },
        "counterparty": null,
        "createdAt": "2026-08-26T10:11:00.000Z",
        "linkedTransactionId": null
      },
      {
        "source": "CHAIN",
        "transactionId": "0xabc123…",
        "reference": "0xabc123…",
        "type": "MINT",
        "status": "CONFIRMED",
        "direction": "IN",
        "counterparty": null,
        "createdAt": "2026-08-26T10:12:41.000Z",
        "linkedTransactionId": "90412"
      }
    ],
    "totalCount": 2
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Present in | Description |
|---|---|---|---|
| `transactionId` | `string` | all | Our id (or the chain hash on a `CHAIN` row under `MERGED`) |
| `reference` | `string` | all | Human reference, e.g. `MNT-2026-0826-90412` |
| `type` | `FIAT_TRANSACTION_TYPE` | all | Operation type |
| `status` | `FIAT_TRANSACTION_STATUS` | all | Money lifecycle |
| `direction` | `FIAT_TRANSACTION_DIRECTION` | all | `IN` \| `OUT`, as the user reads a statement |
| `amount` | `MoneyType` | all | The fiat amount |
| `counterparty` | `string \| null` | all | Display string for the other side |
| `createdAt` | `ISO date` | all | Creation time |
| `orderStatus` | `string \| null` | `DETAIL` | Mint/burn sub-state |
| `txHash` | `string \| null` | `DETAIL` | On-chain hash |
| `confirmations` | `number \| null` | `DETAIL` | Display only |
| `tokenAmount` | `TokenAmountType \| null` | `DETAIL` | Token leg |
| `failureReason` | `string \| null` | `DETAIL` | Why it failed. On a rejected withdrawal this is the operator's `reason` |
| `timeline` | `{at, state, label}[]` | `DETAIL` | `at` is nullable (a step not yet reached), `state` carries the transaction's status vocabulary, `label` is the human string to render |
| `supportRef` | `string` | `DETAIL` | Quote this to support |
| `source` | `'FIAT' \| 'CHAIN'` | `MERGED` | Which ledger the row came from |
| `linkedTransactionId` | `string \| null` | `MERGED` | The other leg of the same operation |

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `Transaction not found` |
| `400` | `transactionId is required when view is DETAIL` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

## 9. Admin APIs

Two surfaces, and **the split is the same one `ROLES` already draws**:

| Surface | Prefix | Role | Decides |
|---|---|---|---|
| Config | `/admin/fiat/config` | `FIAT-ADMIN` | What a corridor is **allowed** to do — currencies, capabilities, limit policies |
| Ops | `/admin/fiat/ops` | `FIAT-OPS` | Actioning **live customer money** — releasing a held withdrawal, refusing one, forcing a recovery pass |

> Configuring a corridor and moving a specific customer's funds are different jobs and should be different hands.

---

### 9.1 Admin Fiat Config — `AdminFiatConfigController`

**Swagger tag:** `Admin Fiat Config` · **Controller prefix:** `admin/fiat/config` · **Role:** `FIAT-ADMIN`

Admin CRUD for the fiat configuration registry — the rows a corridor cannot function without.

#### 9.1.0 Shared conventions for every resource in 9.1

| Aspect | Rule |
|---|---|
| **Verbs** | `GET` lists **and** retrieves one record — pass `id` as a query param to narrow. There is no `GET /:id`. There is **no `DELETE`** on any config resource |
| **`PUT` payload** | `id` is required; every other field is optional (partial update) — **except `reason`, which is required on both `POST` and `PUT`** |
| **`reason`** | **Required on every create and update.** 3–500 characters. Not stored on the config row itself: it goes to the `fiat_admin_action` audit row written in the same transaction as the change. `GET` never takes it |
| **List response** | Always `{ "<resource>": [...], "totalCount": n }` — the array named for the resource (`currencies`, `schemes`, `providers`, `licences`, `capabilities`, `tokenMappings`, `limitPolicies`) — even when `id` narrows it to one |
| **List filters** | Every creatable field is also an optional query filter, plus `id`, `pageNum`, `pageSize` |
| **Pagination** | `pageNum` (default `0`), `pageSize` (default `10`, max `1000`) |
| **Ordering** | `id ASC` |
| **Message** | Always `"Success"` |
| **Booleans in query** | Accepted as `true`/`false` strings and coerced |
| **Referential integrity** | Foreign keys must already exist. This surface **never creates** a `country`, a `supported_tokens` row, or anything else outside the fiat module |
| **Auditing** | Every create and update writes a `fiat_admin_action` row inside the **same transaction** as the change — so the two commit together or not at all. If the audit row cannot be written, the configuration change is rolled back and the call fails |

##### Common Request Headers
| Header | Value |
|---|---|
| `Authorization` | Admin token with role `FIAT-ADMIN` |
| `Content-Type` | `application/json` |

> ##### `reason` is required on all 14 write routes
>
> Every `POST` and `PUT` under `/admin/fiat/config` — currencies, account schemes, providers, provider licences, provider capabilities, token mappings, limit policies — takes a `reason` alongside its existing fields. A request without one is refused with `400`.
>
> ```jsonc
> // POST /admin/fiat/config/currencies
> {
>   "code": "AUD",
>   "name": "Australian Dollar",
>   "minorUnits": 2,
>   "reason": "Opening the AUD corridor for launch; ticket OPS-4821."   // <- new, required
> }
> ```
>
> These rows decide what a corridor is *allowed* to do — which currencies route, what a tier's daily cap is, whether a provider is live. "Who raised this limit, and why" is the same question as "who approved this withdrawal", asked of a rule instead of a payment, and until this revision the configuration surface recorded **nothing at all**. The audit row carries the operator's full record (§4.3.1), the `reason`, and a `before`/`after` of the row itself, with relations collapsed to their ids.

##### Common Error Responses
| HTTP | Description |
|---|---|
| `400` | `Invalid input data` — **includes a missing or too-short `reason`** |
| `403` | Missing/invalid admin token, or wrong role |
| `404` | A referenced row does not exist — message names it, e.g. `fiat_currency 1 not found` |
| `409` | Uniqueness violation — message names it, e.g. `fiat_currency with code AUD already exists` |
| `406` | A business rule refused it, e.g. `effectiveFrom must be in the future` |
| `500` | Server error |

---

#### 9.1.1 Currencies

An ISO-4217 currency this system can hold.

| Method | Path | Swagger |
|---|---|---|
| `GET` | `/admin/fiat/config/currencies` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_listCurrencies) |
| `POST` | `/admin/fiat/config/currencies` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_createCurrency) |
| `PUT` | `/admin/fiat/config/currencies` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_updateCurrency) |

##### `POST` / `PUT` Body
| Field | Type | Required (POST) | Description |
|---|---|---|---|
| `id` | `number` | ✅ **PUT only** | The row to update |
| `code` | `string` | ✅ | ISO-4217, `^[A-Z]{3}$`. Uppercased and trimmed on input |
| `name` | `string` | ✅ | Display name, 1–150 chars |
| `minorUnits` | `number` | ❌ | Decimal places every stored amount is an integer count of. `0`–`8`. Default `2`. `2` for AUD, `0` for JPY |
| `symbol` | `string` | ❌ | Display symbol, 1–10 chars — e.g. `A$` |
| `limitTimezone` | `string` | ❌ | IANA zone the daily/monthly limit windows reset in. Default `UTC` — e.g. `Australia/Sydney` |
| `isEnabled` | `boolean` | ❌ | Whether this currency is available to route on. Default `true` |

##### `GET` Query Parameters
`id`, `code`, `name`, `minorUnits`, `symbol`, `limitTimezone`, `isEnabled`, `pageNum`, `pageSize` — all optional.

##### Example `POST` Request
```jsonc
{
  "code": "AUD",
  "name": "Australian Dollar",
  "minorUnits": 2,
  "symbol": "A$",
  "limitTimezone": "Australia/Sydney",
  "isEnabled": true
}
```

##### `POST` / `PUT` Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "id": 1,
    "code": "AUD",
    "name": "Australian Dollar",
    "minorUnits": 2,
    "symbol": "A$",
    "limitTimezone": "Australia/Sydney",
    "isEnabled": true
  },
  "status": 200
}
```

##### `GET` Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "currencies": [
      {
        "id": 1,
        "code": "AUD",
        "name": "Australian Dollar",
        "minorUnits": 2,
        "symbol": "A$",
        "limitTimezone": "Australia/Sydney",
        "isEnabled": true
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

##### Resource-specific Errors
| HTTP | `message` |
|---|---|
| `409` | `fiat_currency with code AUD already exists` |
| `404` | `fiat_currency 1 not found` |

---

#### 9.1.2 Account Schemes

How a bank account is addressed in one corridor — `AU_BSB`, `AU_PAYID`, `IBAN`, `US_ACH`.

| Method | Path | Swagger |
|---|---|---|
| `GET` | `/admin/fiat/config/account/schemes` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_listAccountSchemes) |
| `POST` | `/admin/fiat/config/account/schemes` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_createAccountScheme) |
| `PUT` | `/admin/fiat/config/account/schemes` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_updateAccountScheme) |

##### `POST` / `PUT` Body
| Field | Type | Required (POST) | Description |
|---|---|---|---|
| `id` | `number` | ✅ **PUT only** | The row to update |
| `code` | `string` | ✅ | Unique scheme code, 1–50 chars. Uppercased and trimmed — e.g. `AU_BSB` |
| `name` | `string` | ✅ | Display name, 1–150 chars |
| `schemeType` | `ACCOUNT_SCHEME_TYPE` | ✅ | `ACCOUNT_NUMBER` \| `IBAN` \| `ALIAS` |
| `identifierShape` | `object` | ✅ | **JSON Schema** the identifiers are validated against before they reach a provider. This is the single source of truth for which beneficiary identifier fields a corridor requires |
| `normalizationRules` | `object` | ✅ | Normalization applied before hashing into a blind index — e.g. `{ "stripChars": ["-", " "] }` |
| `settlementNetworks` | `string[]` | ❌ | Settlement networks this scheme can move over — e.g. `["NPP"]`. Non-empty when supplied |
| `countryId` | `number` | ❌ | Existing `country` row this scheme is specific to. **Omit for a multi-country scheme (e.g. IBAN)** |
| `isEnabled` | `boolean` | ❌ | Whether this scheme can be routed on. Default `true` |

##### `GET` Query Parameters
`id`, `code`, `name`, `schemeType`, `countryId`, `isEnabled`, `pageNum`, `pageSize`.

##### Example `POST` Request
```jsonc
{
  "code": "AU_BSB",
  "name": "Australian BSB and account number",
  "schemeType": "ACCOUNT_NUMBER",
  "identifierShape": {
    "type": "object",
    "required": ["bsb", "accountNumber"],
    "properties": {
      "bsb": { "type": "string", "pattern": "^[0-9]{3}-[0-9]{3}$" },
      "accountNumber": { "type": "string", "minLength": 6, "maxLength": 10 }
    }
  },
  "normalizationRules": { "stripChars": ["-", " "] },
  "settlementNetworks": ["NPP"],
  "countryId": 13,
  "isEnabled": true
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "id": 1,
    "code": "AU_BSB",
    "name": "Australian BSB and account number",
    "schemeType": "ACCOUNT_NUMBER",
    "identifierShape": { "type": "object", "required": ["bsb", "accountNumber"] },
    "normalizationRules": { "stripChars": ["-", " "] },
    "settlementNetworks": ["NPP"],
    "isEnabled": true
  },
  "status": 200
}
```

> `GET` wraps the same object in `{ schemes, totalCount }` and includes the resolved `countryId` relation.

##### Resource-specific Errors
| HTTP | `message` |
|---|---|
| `404` | `country 13 not found` / `account_scheme 1 not found` |
| `409` | `account_scheme with code AU_BSB already exists` |

---

#### 9.1.3 Providers

Registers a fiat provider. **What it can actually do is declared separately as capability rows**, not here.

| Method | Path | Swagger |
|---|---|---|
| `GET` | `/admin/fiat/config/providers` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_listProviders) |
| `POST` | `/admin/fiat/config/providers` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_createProvider) |
| `PUT` | `/admin/fiat/config/providers` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_updateProvider) |

##### `POST` / `PUT` Body
| Field | Type | Required (POST) | Description |
|---|---|---|---|
| `id` | `number` | ✅ **PUT only** | The row to update |
| `providerKey` | `FIAT_PROVIDER_KEY` | ✅ | Registry key the adapter map is keyed by. **Must match a provider this deployment has code for.** Currently only `AUDD_DIGITAL` |
| `name` | `string` | ✅ | Display name, 1–150 chars |
| `status` | `FIAT_PROVIDER_STATUS` | ❌ | `ACTIVE` (default) \| `PAUSED` \| `RETIRED`. **`PAUSED` stops new routing; webhooks keep being processed** |
| `webhookSecretEnvKey` | `string` | ✅ | Name of the **env var** holding this provider's webhook secret — **never the secret itself**. 1–150 chars |
| `supportsBookTransfer` | `boolean` | ❌ | Whether an internal transfer must be mirrored at the provider. Default `true` |
| `kycMode` | `FIAT_KYC_MODE` | ✅ | `HOSTED_REDIRECT` \| `API_SUBMISSION` \| `HYBRID` |
| `config` | `object` | ❌ | Base URLs, timeouts, provider-specific knobs. **Never secrets** |

##### `GET` Query Parameters
`id`, `providerKey`, `name`, `status`, `kycMode`, `supportsBookTransfer`, `pageNum`, `pageSize`.

##### Example `POST` Request
```jsonc
{
  "providerKey": "AUDD_DIGITAL",
  "name": "audd.digital",
  "status": "ACTIVE",
  "webhookSecretEnvKey": "AUDD_WEBHOOK_SECRET",
  "supportsBookTransfer": true,
  "kycMode": "API_SUBMISSION",
  "config": { "environment": "sandbox" }
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "id": 1,
    "providerKey": "AUDD_DIGITAL",
    "name": "audd.digital",
    "status": "ACTIVE",
    "webhookSecretEnvKey": "AUDD_WEBHOOK_SECRET",
    "supportsBookTransfer": true,
    "kycMode": "API_SUBMISSION",
    "config": { "environment": "sandbox" }
  },
  "status": 200
}
```

##### Resource-specific Errors
| HTTP | `message` |
|---|---|
| `409` | `fiat_provider with that providerKey already exists` |
| `404` | `fiat_provider 1 not found` |

---

#### 9.1.4 Provider Licences

One row per country a provider is authorized in. **Licences are held per jurisdiction, not per provider.**

| Method | Path | Swagger |
|---|---|---|
| `GET` | `/admin/fiat/config/provider/licences` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_listProviderLicences) |
| `POST` | `/admin/fiat/config/provider/licences` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_createProviderLicence) |
| `PUT` | `/admin/fiat/config/provider/licences` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_updateProviderLicence) |

##### `POST` / `PUT` Body
| Field | Type | Required (POST) | Description |
|---|---|---|---|
| `id` | `number` | ✅ **PUT only** | The row to update |
| `providerId` | `number` | ✅ | Existing `fiat_provider` id |
| `countryId` | `number` | ✅ | Existing `country` id this licence authorizes |
| `licenceType` | `FIAT_LICENCE_TYPE` | ✅ | `BANK` \| `ADI` \| `EMI` \| `PI` \| `MSB` \| `ISSUER` \| `OTHER` |
| `regulator` | `string` | ✅ | Issuing regulator, 1–150 chars — e.g. `APRA` |
| `licenceRef` | `string` | ❌ | Public register reference, 1–150 chars — e.g. `AFSL-123456` |
| `validFrom` | `string` | ✅ | ISO-8601 date the licence took effect |
| `validTo` | `string` | ❌ | ISO-8601 expiry. Omit for no stated expiry |
| `isPrimary` | `boolean` | ❌ | Whether this is the provider's primary licence in this country. Default `true` |

##### `GET` Query Parameters
`id`, `providerId`, `countryId`, `licenceType`, `regulator`, `licenceRef`, `isPrimary`, `pageNum`, `pageSize`.

##### Example `POST` Request
```jsonc
{
  "providerId": 1,
  "countryId": 13,
  "licenceType": "ADI",
  "regulator": "APRA",
  "licenceRef": "AFSL-123456",
  "validFrom": "2024-01-01",
  "isPrimary": true
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "id": 1,
    "licenceType": "ADI",
    "regulator": "APRA",
    "licenceRef": "AFSL-123456",
    "validFrom": "2024-01-01",
    "validTo": null,
    "isPrimary": true
  },
  "status": 200
}
```

##### Resource-specific Errors
| HTTP | `message` |
|---|---|
| `404` | `fiat_provider 1 not found` / `country 13 not found` / `fiat_provider_licence 1 not found` |

---

#### 9.1.5 Provider Capabilities

**The routing table.** Given a currency, country, operation and scheme — which provider serves it.

| Method | Path | Swagger |
|---|---|---|
| `GET` | `/admin/fiat/config/provider/capabilities` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_listProviderCapabilities) |
| `POST` | `/admin/fiat/config/provider/capabilities` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_createProviderCapability) |
| `PUT` | `/admin/fiat/config/provider/capabilities` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_updateProviderCapability) |

##### `POST` / `PUT` Body
| Field | Type | Required (POST) | Description |
|---|---|---|---|
| `id` | `number` | ✅ **PUT only** | The row to update |
| `providerId` | `number` | ✅ | Existing `fiat_provider` id |
| `currencyId` | `number` | ✅ | Existing `fiat_currency` id |
| `countryId` | `number` | ❌ | Existing `country` id. **Omit for every country this provider is licensed in** |
| `accountSchemeId` | `number` | ❌ | Existing `account_scheme` id. **Omit on `TOKEN_ISSUANCE` — a mint has no bank scheme** |
| `product` | `FIAT_PRODUCT` | ✅ | `FIAT_COLLECTION` \| `TOKEN_ISSUANCE` |
| `operation` | `FIAT_OPERATION` | ✅ | `ACCOUNT_ISSUANCE` \| `DEPOSIT` \| `WITHDRAW` \| `TRANSFER` \| `MINT` \| `BURN` |
| `counterpartyRule` | `FIAT_COUNTERPARTY_RULE` | ✅ | **The provider's ceiling** for this operation. A user can tighten below it, never loosen past it |
| `priority` | `number` | ❌ | **Lower wins** when more than one provider can serve the corridor. Min `1`, default `1` |
| `minAmount` | `string` | ❌ | Minimum amount, **minor units**, as a numeric string |
| `maxAmount` | `string` | ❌ | Maximum amount, **minor units**, as a numeric string |
| `feeConfig` | `object` | ❌ | Fee schedule for this corridor, snapshotted onto the transaction — e.g. `{ "flat": "0", "bps": 0 }` |
| `isEnabled` | `boolean` | ❌ | Whether this corridor is routable. Default `true` |

##### `GET` Query Parameters
`id`, `providerId`, `currencyId`, `countryId`, `accountSchemeId`, `product`, `operation`, `counterpartyRule`, `priority`, `isEnabled`, `pageNum`, `pageSize`.

##### Example `POST` Request
```jsonc
{
  "providerId": 1,
  "currencyId": 1,
  "countryId": 13,
  "accountSchemeId": 1,
  "product": "FIAT_COLLECTION",
  "operation": "DEPOSIT",
  "counterpartyRule": "REGISTERED_SELF",
  "priority": 1,
  "minAmount": "100",
  "maxAmount": "5000000",
  "feeConfig": { "flat": "0", "bps": 0 },
  "isEnabled": true
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "id": 1,
    "product": "FIAT_COLLECTION",
    "operation": "DEPOSIT",
    "counterpartyRule": "REGISTERED_SELF",
    "priority": 1,
    "minAmount": "100",
    "maxAmount": "5000000",
    "isEnabled": true
  },
  "status": 200
}
```

##### Resource-specific Errors
| HTTP | `message` |
|---|---|
| `404` | `fiat_currency 1 not found` / `fiat_provider 1 not found` / `account_scheme 1 not found` / `fiat_provider_capability 1 not found` |

---

#### 9.1.6 Token Mappings

Which token a provider issues against which currency, on which chain.

> ⚠️ **There is no `blockChain` field.** `supported_tokens` already scopes a token to one chain, so the chain is read from `supportedTokenId.blockChain` rather than supplied a second time.

| Method | Path | Swagger |
|---|---|---|
| `GET` | `/admin/fiat/config/token/mappings` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_listTokenMappings) |
| `POST` | `/admin/fiat/config/token/mappings` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_createTokenMapping) |
| `PUT` | `/admin/fiat/config/token/mappings` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_updateTokenMapping) |

##### `POST` / `PUT` Body
| Field | Type | Required (POST) | Description |
|---|---|---|---|
| `id` | `number` | ✅ **PUT only** | The row to update |
| `providerId` | `number` | ✅ | Existing `fiat_provider` id |
| `currencyId` | `number` | ✅ | Existing `fiat_currency` id this token is issued against |
| `supportedTokenId` | `number` | ✅ | Existing `supported_tokens` id. **Its own chain applies here** |
| `providerAssetRef` | `string` | ❌ | The provider's own identifier for this asset on this chain, 1–150 chars — e.g. `audd-eth`. **Normally filled by `POST /admin/fiat/ops/providers/sync`, not by hand** |
| `providerNetwork` | `string` | ❌ | The provider's name for the network, 1–150 chars — e.g. `ETHEREUM_MAINNET` |
| `mintEnabled` | `boolean` | ❌ | Default `true` |
| `burnEnabled` | `boolean` | ❌ | Default `true` |

> ⚠️ **Every mint and burn is refused without `providerAssetRef`.** The same chain is a different network string in sandbox and production, and an asset id transcribed by hand is a corridor that fails at the moment a user's money is already committed — run the ops sync instead.

##### `GET` Query Parameters
`id`, `providerId`, `currencyId`, `supportedTokenId`, `providerAssetRef`, `providerNetwork`, `mintEnabled`, `burnEnabled`, `pageNum`, `pageSize`.

##### Example `POST` Request
```jsonc
{
  "providerId": 1,
  "currencyId": 1,
  "supportedTokenId": 42,
  "providerAssetRef": "audd-eth",
  "providerNetwork": "ETHEREUM_MAINNET",
  "mintEnabled": true,
  "burnEnabled": true
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "id": 1,
    "providerAssetRef": "audd-eth",
    "providerNetwork": "ETHEREUM_MAINNET",
    "mintEnabled": true,
    "burnEnabled": true
  },
  "status": 200
}
```

##### Resource-specific Errors
| HTTP | `message` |
|---|---|
| `404` | `supported_tokens 42 not found` / `fiat_token_mapping 1 not found` |
| `409` | `fiat_token_mapping already exists for provider 1, currency 1, token 42, chain 60` |

---

#### 9.1.7 Limit Policies

The rulebook a tier's caps are read from.

> ⚠️ **No `userAccountId` field.** Raising one user's limit without moving their tier is a per-user action against a real account, not fiat configuration — out of scope for this endpoint, which never touches user-specific data. Every row created here is a **tier default**, which is why `kycTier` is required.

| Method | Path | Swagger |
|---|---|---|
| `GET` | `/admin/fiat/config/limit/policies` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_listLimitPolicies) |
| `POST` | `/admin/fiat/config/limit/policies` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_createLimitPolicy) |
| `PUT` | `/admin/fiat/config/limit/policies` | [🔗](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Config/AdminFiatConfigController_updateLimitPolicy) |

##### `POST` / `PUT` Body
| Field | Type | Required (POST) | Description |
|---|---|---|---|
| `id` | `number` | ✅ **PUT only** | The row to update |
| `currencyId` | `number` | ✅ | Existing `fiat_currency` id |
| `kycTier` | `FIAT_KYC_TIER` | ✅ | `TIER_0` \| `TIER_1` \| `TIER_2` \| `TIER_3` |
| `operation` | `FIAT_LIMIT_OPERATION` | ✅ | `DEPOSIT` \| `WITHDRAW` \| `TRANSFER` \| `MINT` \| `BURN` \| `OUTFLOW` |
| `period` | `FIAT_LIMIT_PERIOD` | ✅ | `PER_TX` \| `DAILY` \| `MONTHLY` \| `YEARLY` |
| `maxAmount` | `string` | ❌ | Cap in **minor units**, as a numeric string. Omit for no amount cap |
| `maxCount` | `number` | ❌ | Cap on transaction count for the period. Omit for no count cap |
| `effectiveFrom` | `string` | ✅ | ISO-8601 timestamp. **Must be in the future on create** |
| `isEnabled` | `boolean` | ❌ | Whether this policy is applied. Default `true` |

> ⚠️ **On `PUT`:** `isEnabled` is safe at any time (it is a kill-switch). Changing `maxAmount`, `maxCount` or `effectiveFrom` on a policy **already in effect reaches back into a period that already governed real decisions** — prefer creating a new row with a future `effectiveFrom`. This is documented rather than technically blocked, so an admin makes that call deliberately.

##### `GET` Query Parameters
`id`, `currencyId`, `kycTier`, `operation`, `period`, `maxAmount`, `maxCount`, `effectiveFrom`, `isEnabled`, `pageNum`, `pageSize`.

##### Example `POST` Request
```jsonc
{
  "currencyId": 1,
  "kycTier": "TIER_1",
  "operation": "WITHDRAW",
  "period": "DAILY",
  "maxAmount": "500000",
  "maxCount": 10,
  "effectiveFrom": "2026-09-01T00:00:00Z",
  "isEnabled": true
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "id": 1,
    "kycTier": "TIER_1",
    "operation": "WITHDRAW",
    "period": "DAILY",
    "maxAmount": "500000",
    "maxCount": 10,
    "effectiveFrom": "2026-09-01T00:00:00Z",
    "isEnabled": true
  },
  "status": 200
}
```

##### Resource-specific Errors
| HTTP | `message` |
|---|---|
| `404` | `fiat_currency 1 not found` / `fiat_limit_policy 1 not found` |
| `406` | `effectiveFrom must be in the future` |

---

### 9.2 Admin Fiat Ops — `AdminFiatOpsController`

**Swagger tag:** `Admin Fiat Ops` · **Controller prefix:** `admin/fiat/ops` · **Role:** `FIAT-OPS` (§9.2.8–§9.2.10 also accept `FIAT-ADMIN` — see the callout there)

> **Every route here writes `fiat_admin_action` inside the same transaction as the change it describes, and every state-changing one requires a reason.** In a regulated money product the question is never whether an operator *can* do this — it is **who did, when, and why**.

> ⚠️ **Provider events are not actionable from here.** They are consumed and applied by `sahal-transactions-consumer`; this controller can only **read** the inbox. A movement the event path missed is recovered by reconciliation against the provider's API, not by replaying a payload.

##### Common Request Headers
| Header | Value |
|---|---|
| `Authorization` | Admin token with role `FIAT-OPS` (or `FIAT-ADMIN` for §9.2.8–§9.2.10) |
| `Content-Type` | `application/json` (on `POST`) |

| # | Method | Path |
|---|---|---|
| 9.2.1 | `GET` | `/admin/fiat/ops/withdrawals` |
| 9.2.2 | `POST` | `/admin/fiat/ops/withdrawals/approve` |
| 9.2.3 | `POST` | `/admin/fiat/ops/withdrawals/reject` |
| 9.2.4 | `POST` | `/admin/fiat/ops/providers/sync` |
| 9.2.5 | `GET` | `/admin/fiat/ops/events` |
| 9.2.6 | `POST` | `/admin/fiat/ops/sweep` |
| 9.2.7 | `POST` | `/admin/fiat/ops/reconcile` |
| 9.2.8 | `GET` | `/admin/fiat/ops/stuck/orders` |
| 9.2.9 | `POST` | `/admin/fiat/ops/stuck/orders/retry` |
| 9.2.10 | `POST` | `/admin/fiat/ops/stuck/orders/close` |

---

#### 9.2.1 Withdrawal Review Queue

**`GET /admin/fiat/ops/withdrawals`**

The queue, **oldest first**.

> A withdrawal above the corridor's review threshold is **debited from the customer at request time** and parked in `WITHDRAWAL_CLEARING` — the funds are already unspendable, so this queue is the only thing standing between the customer and their money.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_listReviews)

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `reviewStatus` | `FIAT_WITHDRAWAL_REVIEW_STATUS` | ❌ | **Defaults to `PENDING`** — the queue, rather than its history. Pass another value to read the history |
| `currency` | `string` | ❌ | ISO-4217, exactly 3 chars |
| `pageNum` | `number` | ❌ | Default `0` (see §3.8) |
| `pageSize` | `number` | ❌ | Page size. Default `10`, max `1000` |

> Paginated with `pageNum` / `pageSize`, like every other list endpoint on this surface (§3).

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "withdrawals": [
      {
        "transactionId": "4821",
        "reference": "WDL-7KD92MQX",
        "status": "AWAITING_APPROVAL",
        "reviewStatus": "PENDING",
        "amount":     { "amount": "500000", "currency": "AUD", "scale": 2, "decimalAmount": "5000",   "display": "A$5,000" },
        "fee":        { "amount": "250",    "currency": "AUD", "scale": 2, "decimalAmount": "2.5",    "display": "A$2.5" },
        "totalDebit": { "amount": "500250", "currency": "AUD", "scale": 2, "decimalAmount": "5002.5", "display": "A$5,002.5" },
        "beneficiary": {
          "id": "ben_GI9qsVZni6Qu",
          "nickname": "My Westpac",
          "holderName": "Jane Citizen",
          "identifiersMasked": "BSB 062-000 ••••5678"
        },
        "reviewedBy": null,
        "reviewedAt": null,
        "expectedSettlement": "2026-08-31T04:00:00.000Z",
        "createdAt": "2026-08-30T04:00:00.000Z"
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `transactionId` | `string` | **Our** transaction id — what approve/reject take. Never a provider reference |
| `reference` | `string` | Human reference |
| `status` | `FIAT_TRANSACTION_STATUS` | `AWAITING_APPROVAL` while held |
| `reviewStatus` | `FIAT_WITHDRAWAL_REVIEW_STATUS` | Queue state |
| `amount` | `MoneyType` | Net of fees — what reaches the beneficiary |
| `fee` | `MoneyType` | The fee |
| `totalDebit` | `MoneyType` | **Gross.** The figure already sitting in `WITHDRAWAL_CLEARING`, and the one an approval releases |
| `beneficiary` | `object` | `id`, `nickname`, `holderName`, `identifiersMasked` — **never in full; no ops decision requires seeing bank details** |
| `reviewedBy` | `string \| null` | Operator who actioned it |
| `reviewedAt` | `ISO date \| null` | When |
| `expectedSettlement` | `ISO date` | Expected arrival if released |
| `createdAt` | `ISO date` | When the customer requested it |

---

#### 9.2.2 Approve a Held Withdrawal

**`POST /admin/fiat/ops/withdrawals/approve`**

Approves the review **and sends the payout**.

> The customer was debited when they requested it, so approving **moves the money outward** rather than taking anything further from them.

> The decision is claimed **under a row lock**, so two operators approving at once produce one payout.

> ⚠️ **If the provider call does not come back, the approval still stands and the withdrawal stays `PROCESSING` for reconciliation — never reversed on a timeout**, because the payout may well have landed.

> ⚠️ **Refused outright, before anything changes, if the beneficiary this withdrawal was debited against is no longer payable** — deleted, or retired as a payout destination (`DELETE /fiat/withdrawal/account`), since it was submitted (§2858). That is known for certain rather than merely unanswered, so it is never left to look like the success above: the review stays `PENDING` and the transaction stays `AWAITING_APPROVAL`, exactly as they were. Reject the review to refund the customer, or approve again once the destination is fixed.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_approve)

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `transactionId` | `string` | ✅ | The held withdrawal, by **our** transaction id. Numeric string |
| `reason` | `string` | ✅ | Why. 3–500 chars. Recorded against the operator in `fiat_admin_action` |

##### Example Request
```jsonc
{
  "transactionId": "4821",
  "reason": "Source of funds confirmed against the customer's payroll deposits"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "transactionId": "4821",
    "reviewStatus": "APPROVED",
    "status": "PROCESSING",
    "dispatched": true
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `transactionId` | `string` | The withdrawal |
| `reviewStatus` | `FIAT_WITHDRAWAL_REVIEW_STATUS` | `APPROVED` |
| `status` | `FIAT_TRANSACTION_STATUS` | `PROCESSING` |
| `dispatched` | `boolean` | Whether the payout actually reached the provider. **`false` is not a failure to retry** — the approval stands and the money stays in clearing, because the call may well have landed and a payout the provider is processing must not be refunded on our side just because we did not hear back |

##### Error Responses
| HTTP | `message` |
|---|---|
| `422` | `FIAT_PAYOUT_DESTINATION_UNAVAILABLE` — the beneficiary no longer exists, is no longer registered for payouts, is unverified, or is back in cool-down. The review is untouched; reject it to refund, or retry once the destination is fixed |
| `409` | `FIAT_WITHDRAWAL_NOT_IN_REVIEW` |
| `404` | `No withdrawal with that transaction id` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 9.2.3 Reject a Held Withdrawal

**`POST /admin/fiat/ops/withdrawals/reject`**

Rejects the review and **reverses the debit through the same path a bounced payout takes**, so the books read identically either way.

> The customer's daily limit is **decremented back against the period the original was metered in** — a refusal they did not cause must not consume their allowance.

> `reason` is stored **and surfaced as the withdrawal's `failureReason`** on `GET /fiat/transactions?view=DETAIL`. Write it for the customer, not just for the audit log.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_reject)

##### Request Body
Identical to 9.2.2.

| Field | Type | Required | Description |
|---|---|---|---|
| `transactionId` | `string` | ✅ | The held withdrawal. Numeric string |
| `reason` | `string` | ✅ | 3–500 chars. **Surfaced to the customer as the failure reason** |

##### Example Request
```jsonc
{
  "transactionId": "4821",
  "reason": "Beneficiary name does not match the verified account holder"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "transactionId": "4821",
    "reviewStatus": "REJECTED",
    "status": "REVERSED",
    "refunded": true
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `reviewStatus` | `FIAT_WITHDRAWAL_REVIEW_STATUS` | `REJECTED` |
| `status` | `FIAT_TRANSACTION_STATUS` | `REVERSED` |
| `refunded` | `boolean` | Whether the debit was returned to the customer |

##### Error Responses
| HTTP | `message` |
|---|---|
| `409` | `FIAT_WITHDRAWAL_NOT_IN_REVIEW` |
| `404` | `No withdrawal with that transaction id` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 9.2.4 Sync Provider Catalogue

**`POST /admin/fiat/ops/providers/sync`**

Reads the provider's own catalogue and fills in the references our configuration **cannot invent**: `fiat_token_mapping.provider_asset_ref` (which every mint and burn is refused without) and the merchant groups and tiers the KYC flow resolves against.

> Provider integration guides are explicit that these must be **read rather than hard-coded** — the same chain is a different network string in sandbox and production, and an asset id transcribed by hand is a corridor that fails at the moment a user's money is already committed.

> ⚠️ **Never creates mappings.** Which currency and chain we support is decided in the config surface; this only supplies the provider's identifier for a mapping that already exists.

> ✅ **Safe to re-run.** The response names any mapping it could not resolve, and why.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_syncProviderCatalogue)

##### Request Body

> **Body is optional.** The route works with no body at all. It records a `fiat_admin_action` naming the operator who fired it, and accepts an optional `reason` to go on that row; when omitted, a fixed sentence naming the pass is recorded instead.

| Field | Type | Required | Description |
|---|---|---|---|
| `reason` | `string` | ❌ | Why this pass is being run now. 3–500 chars. Recorded against the operator either way |

```jsonc
{ "reason": "Customer waiting on a mint that timed out 20 minutes ago." }
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "catalogue": [
      {
        "provider": "AUDD_DIGITAL",
        "networks": 10,
        "assetsMatched": 12,
        "mappingsUpdated": 1,
        "unresolved": []
      }
    ],
    "merchantGroups": "synced"
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `catalogue[].provider` | `FIAT_PROVIDER_KEY` | Which provider was synced |
| `catalogue[].networks` | `number` | Networks read from the provider |
| `catalogue[].assetsMatched` | `number` | Assets matched to our mappings |
| `catalogue[].mappingsUpdated` | `number` | Mappings that gained a `providerAssetRef` |
| `catalogue[].unresolved` | `array` | **Named rather than counted** — an unresolved mapping is a corridor that will refuse every trade, and it fails at the moment a user's money is already committed, not here. **Surface this prominently in the admin UI** |
| `merchantGroups` | `string` | Merchant-group/tier sync outcome |

---

#### 9.2.5 Failed Provider Events

**`GET /admin/fiat/ops/events`**

The inbox's **dead letters**, as written by `sahal-transactions-consumer`.

> ⚠️ **Read-only from here.** This service does not process provider events and cannot replay one. Use it to see what has not landed, then recover it with `POST /admin/fiat/ops/reconcile`, which re-reads the provider's API rather than replaying a payload.

> The provider will not redeliver: our controller answered `200` the moment the row was written, which is what makes the inbox durable — and also what makes their retry budget irrelevant to us. Every retry after the first is ours to schedule, and after **8 attempts** the event stops rescheduling itself and waits for a human.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_listFailedEvents)

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `eventId` | `string` | ❌ | Narrow to one event. Numeric string |
| `status` | `FIAT_PROVIDER_EVENT_STATUS` | ❌ | **Defaults to `FAILED`** — the dead letters, not the whole log |
| `pageNum` | `number` | ❌ | Default `0` (see §3.8) |
| `pageSize` | `number` | ❌ | Page size. Default `10`, max `1000` |

> Paginated with `pageNum` / `pageSize`, like every other list endpoint on this surface (§3).

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "events": [
      {
        "eventId": "9182",
        "provider": "AUDD_DIGITAL",
        "providerEventId": "123456",
        "type": "DEPOSIT_RECEIVED",
        "rawType": "DEPOSIT.DONE",
        "status": "FAILED",
        "attempts": 8,
        "lastError": "deadlock detected",
        "nextAttemptAt": null,
        "correlatedTransaction": { "id": "5501", "reference": "TXN-20260830-5501" },
        "correlatedUserAccountId": 812,
        "createdAt": "2026-08-30T04:00:00.000Z"
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `eventId` | `string` | Our inbox id |
| `provider` | `FIAT_PROVIDER_KEY` | Source provider |
| `providerEventId` | `string` | The provider's own event id |
| `type` | `FIAT_PROVIDER_EVENT_TYPE` | Our canonical vocabulary. `UNMAPPED` = a payload the adapter has no mapping for, **stored rather than dropped** |
| `rawType` | `string` | The provider's own type string |
| `status` | `FIAT_PROVIDER_EVENT_STATUS` | Inbox state |
| `attempts` | `number` | Retry count. Max `8` |
| `lastError` | `string` | Why it failed |
| `nextAttemptAt` | `ISO date \| null` | **`null` once the retry budget is spent** — this event is waiting for a person, not for a clock |
| `correlatedTransaction` | `{ id: string, reference: string } \| null` | The transaction this event is about, once the consumer has resolved one — quote `reference` rather than `id` in the UI, it's the one already shown in support conversations. `null` for an event that never got that far, or (for `BANK_ACCOUNT_UPDATE`) one that has no transaction at all |
| `correlatedUserAccountId` | `number \| null` | The user this event is about — populated for transaction events and for KYC/account-status events alike |
| `createdAt` | `ISO date` | When it arrived |

---

#### 9.2.6 Run the Sweep

**`POST /admin/fiat/ops/sweep`**

Asks the provider what became of **every operation we started and never received an answer for**, and applies definitive outcomes.

> A mint or payout whose provider call timed out is **deliberately left in a clearing account rather than reversed**; this is what resolves it.

> Runs on a **ten-minute schedule** anyway — this is for when waiting is not acceptable.

> ✅ **Safe to call repeatedly:** every posting it causes is idempotent on `(transaction, posting_ref)`.

> The response reports what each leg (mints, withdrawals, burns) actually found and did, so a caller can tell "ran and found nothing to do" from "ran and fixed 3 things" from "one leg failed."

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_runSweep)

##### Request Body

> **Body is optional.** The route works with no body at all. It records a `fiat_admin_action` naming the operator who fired it, and accepts an optional `reason` to go on that row; when omitted, a fixed sentence naming the pass is recorded instead.

| Field | Type | Required | Description |
|---|---|---|---|
| `reason` | `string` | ❌ | Why this pass is being run now. 3–500 chars. Recorded against the operator either way |

```jsonc
{ "reason": "Customer waiting on a mint that timed out 20 minutes ago." }
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "mints": { "inspected": 3, "completed": 2, "reversed": 1, "stillPending": 0, "unresolvable": 0 },
    "withdrawals": { "inspected": 0, "completed": 0, "reversed": 0, "stillPending": 0, "unresolvable": 0 },
    "burns": { "inspected": 1, "completed": 0, "reversed": 0, "stillPending": 0, "unresolvable": 1 }
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `mints` / `withdrawals` / `burns` | `object \| { error: string }` | One result per leg. Each result carries `inspected`, `completed`, `reversed`, `stillPending`, `unresolvable` (all `number`) — or, if that one leg's pass itself threw, just `{ "error": "<message>" }`. One leg failing never fails the other two |
| `inspected` | `number` | Rows this leg examined |
| `completed` | `number` | Resolved to a successful outcome |
| `reversed` | `number` | Resolved to a definitive failure and reversed |
| `stillPending` | `number` | Asked the provider, no definitive answer yet — left alone, tried again next pass |
| `unresolvable` | `number` | Nothing usable to ask the provider with — surfaced for an operator (mint/burn: this is what feeds `NEEDS_REVIEW`/the stuck-orders queue rather than being silently retried forever) |

---

#### 9.2.7 Run Reconciliation

**`POST /admin/fiat/ops/reconcile`**

Re-reads the provider's own records and **repairs what the event path missed**.

> Settles operations we started that the provider now reports as concluded; **raises a reconciliation break for any movement that would credit an account we cannot attribute, rather than crediting it.**

> This is the recovery path for a dropped webhook. Runs every **thirty minutes** on a schedule.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_runReconciliation)

##### Request Body

> **Body is optional.** The route works with no body at all. It records a `fiat_admin_action` naming the operator who fired it, and accepts an optional `reason` to go on that row; when omitted, a fixed sentence naming the pass is recorded instead.

| Field | Type | Required | Description |
|---|---|---|---|
| `reason` | `string` | ❌ | Why this pass is being run now. 3–500 chars. Recorded against the operator either way |

```jsonc
{ "reason": "Customer waiting on a mint that timed out 20 minutes ago." }
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": { "inspected": 42, "correlated": 39, "applied": 2, "flagged": 1, "failed": 0 },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `inspected` | `number` | Provider records examined |
| `correlated` | `number` | **The ordinary outcome** — the event path had already landed the movement and this pass only recorded the link |
| `applied` | `number` | Operations this pass concluded because no event ever arrived |
| `flagged` | `number` | Discrepancies raised for a human. **This is the number worth alerting on** — a movement at the provider that we cannot attribute is never credited automatically |
| `failed` | `number` | Records the pass could not process |

---

#### 9.2.8 Stuck Orders — List & Detail

**`GET /admin/fiat/ops/stuck/orders`**

> Burn and mint together, one queue. A burn whose submitted transfer didn't match the order (wrong sender, destination or amount) is refused before it ever reaches the provider and parked at `TRANSFER_MISMATCH` — which now also covers a transfer that simply never appeared on chain within its auto-retry window (§8.7.2). A burn the provider settled at a different fiat amount than quoted, or a mint the provider never answered at all, both land at `NEEDS_REVIEW`. This is that combined queue.

> **Doubles as the detail view.** Pass `orderId` to narrow to exactly one order (any status — a closed or retried case's history is still readable) and the response for that one case includes its full `fiat_admin_action` journey. There is no separate detail route.

> ⚠️ **Role.** Unlike every other route on this controller, this one and the two below accept **either** `FIAT-OPS` or `FIAT-ADMIN` — a deliberate exception to the one-role-per-surface pattern described in §4.3, made because both teams need to see and act on stuck money.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_listStuckOrders)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | Admin token with role `FIAT-OPS` or `FIAT-ADMIN` |

##### Query Parameters
| Parameter | Type | Required | Description |
|---|---|---|---|
| `orderId` | `string` (numeric) | ❌ | A single order, by our own order id. When set, the response is that one case plus its journey and every other filter below is ignored |
| `type` | `FIAT_ORDER_TYPE` | ❌ | `MINT` or `BURN`. Defaults to both |
| `status` | `FIAT_ORDER_STATUS` | ❌ | Defaults to the open queue — `TRANSFER_MISMATCH` **and** `NEEDS_REVIEW` together. Pass a terminal status (`COMPLETED`, `FAILED`) to read the history of what was retried or closed instead |
| `pageNum` | `number` | ❌ | Default `0` (see §3.8) |
| `pageSize` | `number` | ❌ | Page size. Default `10`, max `1000` |

##### Example Request
```
GET /admin/fiat/ops/stuck/orders?type=BURN&pageNum=0&pageSize=10
```

##### Success Response `200 OK` — list
```jsonc
{
  "message": "Success",
  "data": {
    "cases": [
      {
        "orderId": "9931",
        "type": "BURN",
        "transactionId": "9931",
        "userAccountId": 512,
        "status": "TRANSFER_MISMATCH",
        "currency": "AUD",
        "tokenAmount": "150000000",
        "tokenSymbol": "AUDD",
        "agreedFiatAmount": "150000",
        "settledFiatAmount": null,
        "txHash": "0x8f2c...e91a",
        "expectedProviderWalletAddress": "0xburn...pool",
        "expectedFromAddress": "0xa1b2...c3d4",
        "resolutionReason": "sender 0x99aa...bbcc does not match the registered address for this order",
        "mismatchDetectedAt": "2026-09-10T02:14:00.000Z",
        "createdAt": "2026-09-10T02:10:00.000Z"
      },
      {
        "orderId": "10442",
        "type": "MINT",
        "transactionId": "10442",
        "userAccountId": 618,
        "status": "NEEDS_REVIEW",
        "currency": "AUD",
        "tokenAmount": "75000000",
        "tokenSymbol": "AUDD",
        "agreedFiatAmount": "75000",
        "settledFiatAmount": null,
        "txHash": null,
        "expectedProviderWalletAddress": null,
        "expectedFromAddress": null,
        "resolutionReason": "No provider reference and AUDD_DIGITAL cannot be queried by idempotency key",
        "mismatchDetectedAt": null,
        "createdAt": "2026-09-12T08:30:00.000Z"
      }
    ],
    "totalCount": 2
  },
  "status": 200
}
```

##### Success Response `200 OK` — detail (`?orderId=9931`)
```jsonc
{
  "message": "Success",
  "data": {
    "cases": [
      {
        "orderId": "9931",
        "type": "BURN",
        "status": "TRANSFER_MISMATCH",
        "...": "same fields as the list row above",
        "journey": [
          {
            "action": "RETRY_BURN",
            "reason": "Customer confirmed the corrected wallet is theirs; re-verifying against it.",
            "admin": {
              "id": 89,
              "name": "Zaigham",
              "email": "zaigham.javed@yopmail.com",
              "adminType": "SUB_ADMIN",
              "roles": ["SUPER"]
            },
            "before": { "status": "TRANSFER_MISMATCH", "supportedAddressId": 4021 },
            "after": { "status": "TRANSFER_SEEN", "supportedAddressId": 4099 },
            "createdAt": "2026-09-11T09:00:00.000Z"
          }
        ]
      }
    ],
    "totalCount": 1
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `orderId` | `string` | The order this case is about — the id `retry`/`close` below take |
| `type` | `FIAT_ORDER_TYPE` | `BURN` or `MINT` |
| `transactionId` | `string` | The parent `fiat_transaction` |
| `userAccountId` | `number` | Whose order this is |
| `status` | `FIAT_ORDER_STATUS` | `TRANSFER_MISMATCH` or `NEEDS_REVIEW` for an open case; `TRANSFER_SEEN`/`COMPLETED`/`FAILED` etc. once retried or closed |
| `currency` | `string` | Settlement currency code |
| `tokenAmount` | `TokenAmountType` | Base units |
| `tokenSymbol` | `string` | Display symbol |
| `agreedFiatAmount` | `string` | What was quoted |
| `settledFiatAmount` | `string \| null` | What the provider actually settled, where it differs (burn `NEEDS_REVIEW` only) |
| `txHash` | `string \| null` | The on-chain transfer, for a burn. `null` for a stuck mint |
| `expectedProviderWalletAddress` | `string \| null` | Burn only — the address the transfer should have gone to |
| `expectedFromAddress` | `string \| null` | Burn only — the registered sender address |
| `resolutionReason` | `string \| null` | Why it broke, verbatim from the on-chain check or the provider |
| `mismatchDetectedAt` | `ISO date \| null` | When the break was first recorded. Set once — a retry that fails again does not move it |
| `createdAt` | `ISO date` | Order creation time |
| `journey` | `array` | **Detail response only.** Every admin action taken on this case, oldest first, straight from the audit trail |
| `journey[].admin` | `object \| null` | The operator's whole record as the admin service described them at the time: `{ id, name, email, adminType, roles }`. `null` only when the admin service returned nothing usable. See §4.3.1 |
| `totalCount` | `number` | Total matching rows (list), or `1` (detail) |

##### Error Responses
| HTTP | `message` |
|---|---|
| `404` | `No order with that id` — only when `orderId` was supplied and matched nothing |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 9.2.9 Retry a Stuck Order

**`POST /admin/fiat/ops/stuck/orders/retry`**

> What "retry" does follows from the order's own type and status, not from anything the caller chooses:
> - A burn at `TRANSFER_MISMATCH` — wrong wallet, wrong amount, or a transfer that never appeared on chain in time — is **re-verified on-chain**, optionally against `correctedAddress` and/or `correctedAmount`, and forwarded to the provider on success.
> - A burn at `NEEDS_REVIEW` (provider settled a different fiat amount than quoted) is **settled at the provider's figure** — the same outcome the customer's own `ACCEPT` decision would produce via `PUT /fiat/burn`.
> - A mint at `NEEDS_REVIEW` (provider never answered, and can't be asked by idempotency key) is **asked again**, through the same lookup the scheduled sweep uses, and whatever it now says is applied.

> `correctedAddress` and `correctedAmount` only apply to the first case (a burn stuck on a wrong-wallet or wrong-amount transfer). Either, both or neither may be sent, depending on which part of the transfer was wrong; supplying either for a `NEEDS_REVIEW` case (burn or mint) is **refused with `409`**, not silently ignored. `correctedAddress` must already be registered to the **same user account** as the order — never a bare string.

> ##### ⚠️ How `correctedAmount` moves the money figures
>
> `correctedAmount` is **human-decimal whole tokens** (`"10.5"`), the same convention as `tokenAmount` on the original `POST /fiat/burn/quote` — never base units. It is the amount the customer *actually sent*, not a delta. Three things move together when it is accepted:
>
> | Column | Becomes |
> |---|---|
> | `fiat_order.token_amount` | `correctedAmount` in the order's own token base units |
> | `fiat_order.agreed_fiat_amount` | **Re-priced by the provider**, for the corrected token amount |
> | `fiat_transaction.gross_amount` / `net_amount` | The same re-priced figure, kept in lockstep |
>
> **`agreedFiatAmount` comes from the same source the burn API prices from.** It is produced by handing the corrected token amount back to the provider's own quote call — the one function `POST /fiat/burn/quote` gets `agreed_fiat_amount` from — so a corrected order carries **exactly the figure a fresh quote for the amount actually sent would have carried**. The order's `rate` and fee breakdown are re-snapshotted from the same quote, so the row cannot carry an output amount from one pricing beside a rate from another. Every one of these moves is recorded `before`/`after` in the order's `journey` (§9.2.8).
>
> Two refusals mirror the ones a fresh quote enforces: `FIAT_AMOUNT_TOO_PRECISE` (`422`) if `correctedAmount` carries more decimal places than the token supports — refused, never rounded — and `FIAT_AMOUNT_BELOW_MINIMUM` (`422`) if it prices to less than one cent of the settlement currency.

> **Retrying resets the wait, it doesn't inherit the expired one.** A case that reached `TRANSFER_MISMATCH` because its receipt window closed gets a **fresh** window on retry (`resolutionReason` and the internal `orderExpiresAt` are both cleared), so the chain has the full re-check period to answer instead of the order being re-escalated by the next minute's sweep.

> Claimed under a row lock, so two operators retrying the same order at once produce one attempt, not two. The retry also takes the order's **submission lease** for the duration of the provider call, so the every-minute receipt sweep cannot submit the same transfer alongside it — the provider's sell endpoint carries no idempotency key, so two concurrent submissions would be two sells against one transfer.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_retryStuckOrder)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | Admin token with role `FIAT-OPS` or `FIAT-ADMIN` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `orderId` | `string` (numeric) | ✅ | The stuck order, by our own order id |
| `reason` | `string` | ✅ | Why this is being retried now. 3–500 chars. Recorded against the operator in the audit trail |
| `correctedAddress` | `object` | ❌ | `{ "evm": "0x..." }` (or the SVM equivalent) — only meaningful for a burn stuck on a wrong-wallet transfer. Must already be registered to the same user account |
| `correctedAmount` | `string` | ❌ | Human-decimal whole tokens (`"10.5"`), same convention as `tokenAmount` on the original quote — **never base units**, and never a delta. Only meaningful for a burn stuck on a wrong-**amount** transfer. Re-prices `agreedFiatAmount` through the provider, as described above |

##### Example Request
```jsonc
{
  "orderId": "9931",
  "reason": "Customer confirmed the corrected wallet is theirs; re-verifying against it.",
  "correctedAddress": { "evm": "0x1234567890abcdef1234567890abcdef12345678" }
}
```

Correcting the amount instead — the customer sent 105.5 tokens, not the 100 the order was quoted for:

```jsonc
{
  "orderId": "9931",
  "reason": "Chain shows 105.5 AUDD from the registered wallet; the order was quoted at 100.",
  "correctedAmount": "105.5"
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": { "transactionId": "9931", "orderId": "9931", "orderStatus": "TRANSFER_SEEN", "txHash": "0x8f2c...e91a" },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `transactionId` | `string` | The parent transaction |
| `orderId` | `string` | The order retried |
| `orderStatus` | `FIAT_ORDER_STATUS` | Where it landed — `TRANSFER_SEEN` (forwarded, now in the normal burn pipeline), `SUBMITTED`/`COMPLETED` (settled/re-asked successfully), or back at `TRANSFER_MISMATCH`/`NEEDS_REVIEW` if the retry didn't resolve it |
| `txHash` | `string?` | Present for a burn retry |

##### Error Responses
| HTTP | `message` |
|---|---|
| `409` | `FIAT_STUCK_ORDER_NOT_OPEN` — actioned twice, or the order isn't currently `TRANSFER_MISMATCH`/`NEEDS_REVIEW` |
| `409` | `FIAT_BURN_NOT_IN_MISMATCH` — the burn left `TRANSFER_MISMATCH` between the queue read and this call, or it already carries a provider reference (submitted once already — that needs reconciliation, not a retry) |
| `409` | `correctedAddress`/`correctedAmount` supplied for a case they don't apply to (any `NEEDS_REVIEW` order, burn or mint) |
| `422` | `FIAT_AMOUNT_TOO_PRECISE` — `correctedAmount` has more decimal places than the token supports |
| `422` | `FIAT_AMOUNT_BELOW_MINIMUM` — `correctedAmount` prices to less than one cent of the settlement currency |
| `422` | `FIAT_BURN_TRANSFER_MISMATCH` — the retry re-verified on chain and **still** didn't match. The order goes back to `TRANSFER_MISMATCH` with the new reason; the original `mismatchDetectedAt` is preserved |
| `404` | `No order with that id` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

#### 9.2.10 Close a Stuck Order

**`POST /admin/fiat/ops/stuck/orders/close`**

> Ends the case. Terminal either way, with `reason` recorded against the order and in the audit trail — but **what it does to the money depends on the order type**, because a burn and a mint have not moved the same money by the time they get stuck.

> ##### A burn close and a mint close are not the same operation
>
> | Order type | What has already happened | What `close` does |
> |---|---|---|
> | `BURN` | Nothing is posted until the burn completes, so the ledger is untouched | Order and transaction → `FAILED`. No posting |
> | `MINT` | The customer was **debited when they executed the mint** — their fiat is sitting in the mint clearing account, waiting for the provider | The debit is **reversed**: the fiat is returned to the account it came from and the limit allowance the attempt consumed is given back. Order → `FAILED`, transaction → `REVERSED`, with a reversal transaction recorded against the original |
>
> The mint refund is not a discretionary credit — it is our own debit being undone, and it happens in the same transaction as the closure, so the two commit together or not at all. The customer sees the money back in the account they minted from.

> ⚠️ **There is no discretionary-credit path here by design.** Closing returns a mint's own debit and nothing more; it never issues a credit that was not already taken from the customer. If money is owed beyond that, it is a separate, deliberate decision outside this endpoint.

> ##### One `NEEDS_REVIEW` case cannot be closed
>
> `NEEDS_REVIEW` covers two different situations for a burn, and only one of them is safe to walk away from. (This table is about burns only — a mint at `NEEDS_REVIEW` is always closable, because closing it refunds the debit rather than walking away from it.)
>
> | The case | `settledFiatAmount` | Closable? |
> |---|---|---|
> | The provider **failed** the burn | `null` | ✅ Yes — nothing was released, nothing is owed |
> | The provider **settled** it outside the quoted tolerance | set | ❌ Refused with `409 FIAT_STUCK_ORDER_ALREADY_SETTLED` |
>
> "Nothing is posted at `NEEDS_REVIEW`, so there's no reversal to make" is true of the ledger and false of the world: an order held there by a settlement carries `settledFiatAmount` **because the provider already released the fiat**. Closing it `FAILED` would end the case with the customer's tokens gone, their money sitting in our settlement account, and an order that reads as a failure. Settle that one with `POST /admin/fiat/ops/stuck/orders/retry` (which posts the provider's own figure), or let the customer answer the re-quote with `PUT /fiat/burn`. The list already tells you which you have — `settledFiatAmount` is on every row (§9.2.8), so an admin UI can hide or disable **Close** on those cases rather than surfacing the refusal.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Fiat%20Ops/AdminFiatOpsController_closeStuckOrder)

##### Request Headers
| Header | Value |
|---|---|
| `Authorization` | Admin token with role `FIAT-OPS` or `FIAT-ADMIN` |
| `Content-Type` | `application/json` |

##### Request Body
| Field | Type | Required | Description |
|---|---|---|---|
| `orderId` | `string` (numeric) | ✅ | The stuck order, by our own order id |
| `reason` | `string` | ✅ | Why this case is being closed. 3–500 chars. Recorded against the operator in the audit trail, and surfaced as the order's `resolutionReason` |

##### Example Request
```jsonc
{
  "orderId": "9931",
  "reason": "Customer could not produce a wallet we can verify ownership of; advised to re-quote."
}
```

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "orderId": "9931",
    "orderStatus": "FAILED",
    "reason": "Customer could not produce a wallet we can verify ownership of; advised to re-quote."
  },
  "status": 200
}
```

##### Response Fields
| Field | Type | Description |
|---|---|---|
| `orderId` | `string` | The order closed |
| `orderStatus` | `FIAT_ORDER_STATUS` | Always `FAILED` |
| `reason` | `string` | Echoed back |

##### Error Responses
| HTTP | `message` |
|---|---|
| `409` | `FIAT_STUCK_ORDER_NOT_OPEN` — actioned twice, or the order isn't currently `TRANSFER_MISMATCH`/`NEEDS_REVIEW` |
| `409` | `FIAT_STUCK_ORDER_ALREADY_SETTLED` — a burn the provider already released fiat for. Retry it instead |
| `404` | `No order with that id` |
| `400` | `Invalid input data` |
| `403` | `Forbidden resource` |
| `500` | Server error |

---

## 10. Appendix A — Route Index

### 10.1 User routes

| # | Method | Path | Auth | IdempotencyKey |
|---|---|---|---|---|
| 8.1.1 | `GET` | `/fiat/currencies` | JWT | — |
| 8.1.2 | `GET` | `/fiat/limits` | JWT | — |
| 8.1.3 | `GET` | `/fiat/conversion/assets` | JWT | — |
| 8.1.4 | `GET` | `/fiat/provider/wallets` | JWT | — |
| 8.2.1 | `GET` | `/fiat/kyc` | JWT | — |
| 8.2.2 | `POST` | `/fiat/kyc/session` | JWT | Required |
| 8.2.3 | `PUT` | `/fiat/kyc/profile` | JWT | — |
| 8.2.4 | `PUT` | `/fiat/kyc/session` | JWT | — |
| 8.3.1 | `POST` | `/fiat/accounts` | JWT + sig (`fiat_account_open`) | Required |
| 8.3.2 | `GET` | `/fiat/accounts` | JWT | — |
| 8.3.3 | `PUT` | `/fiat/accounts` | JWT + sig (`fiat_account_policy`) | — |
| 8.3.4 | `PUT` | `/fiat/accounts/close` | JWT + sig (`fiat_account_close`) | — |
| 8.4.1 | `POST` | `/fiat/beneficiary` | JWT + sig (`fiat_beneficiary`) | — |
| 8.4.2 | `GET` | `/fiat/beneficiary` | JWT | — |
| 8.4.3 | `PUT` | `/fiat/beneficiary/account` | JWT + sig (`fiat_beneficiary`) | — |
| 8.4.4 | `DELETE` | `/fiat/beneficiary` | JWT + sig (`fiat_beneficiary`) | — |
| 8.5.1 | `POST` | `/fiat/withdrawal/preview` | JWT | — |
| 8.5.2 | `POST` | `/fiat/withdrawal` | JWT + sig (`fiat_withdrawal`) | Required |
| 8.5.3 | `POST` | `/fiat/withdrawal/account` | JWT + sig (`fiat_beneficiary`) | — |
| 8.5.4 | `DELETE` | `/fiat/withdrawal/account` | JWT + sig (`fiat_beneficiary`) | — |
| 8.6.1 | `POST` | `/fiat/mint/quote` | JWT | — |
| 8.6.2 | `POST` | `/fiat/mint` | JWT + sig (`fiat_mint`) | Required |
| 8.7.1 | `POST` | `/fiat/burn/quote` | JWT | — |
| 8.7.2 | `POST` | `/fiat/burn/execute` | JWT + sig (`fiat_burn`) | — |
| 8.7.3 | `PUT` | `/fiat/burn` | JWT + sig (`fiat_burn`) | — |
| 8.8.1 | `GET` | `/fiat/transactions` | JWT | — |

### 10.2 Admin routes

| # | Method | Path | Role |
|---|---|---|---|
| 9.1.1 | `GET` / `POST` / `PUT` | `/admin/fiat/config/currencies` | `FIAT-ADMIN` |
| 9.1.2 | `GET` / `POST` / `PUT` | `/admin/fiat/config/account/schemes` | `FIAT-ADMIN` |
| 9.1.3 | `GET` / `POST` / `PUT` | `/admin/fiat/config/providers` | `FIAT-ADMIN` |
| 9.1.4 | `GET` / `POST` / `PUT` | `/admin/fiat/config/provider/licences` | `FIAT-ADMIN` |
| 9.1.5 | `GET` / `POST` / `PUT` | `/admin/fiat/config/provider/capabilities` | `FIAT-ADMIN` |
| 9.1.6 | `GET` / `POST` / `PUT` | `/admin/fiat/config/token/mappings` | `FIAT-ADMIN` |
| 9.1.7 | `GET` / `POST` / `PUT` | `/admin/fiat/config/limit/policies` | `FIAT-ADMIN` |
| 9.2.1 | `GET` | `/admin/fiat/ops/withdrawals` | `FIAT-OPS` |
| 9.2.2 | `POST` | `/admin/fiat/ops/withdrawals/approve` | `FIAT-OPS` |
| 9.2.3 | `POST` | `/admin/fiat/ops/withdrawals/reject` | `FIAT-OPS` |
| 9.2.4 | `POST` | `/admin/fiat/ops/providers/sync` | `FIAT-OPS` |
| 9.2.5 | `GET` | `/admin/fiat/ops/events` | `FIAT-OPS` |
| 9.2.6 | `POST` | `/admin/fiat/ops/sweep` | `FIAT-OPS` |
| 9.2.7 | `POST` | `/admin/fiat/ops/reconcile` | `FIAT-OPS` |
| 9.2.8 | `GET` | `/admin/fiat/ops/stuck/orders` | `FIAT-OPS` or `FIAT-ADMIN` |
| 9.2.9 | `POST` | `/admin/fiat/ops/stuck/orders/retry` | `FIAT-OPS` or `FIAT-ADMIN` |
| 9.2.10 | `POST` | `/admin/fiat/ops/stuck/orders/close` | `FIAT-OPS` or `FIAT-ADMIN` |

---

## 11. Appendix B — Signature Message Flow

Sensitive money routes require a **single-use, backend-authored message signed by the user's authorization wallet**.

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as sahal_wallet_be
    participant W as User Wallet

    FE->>BE: POST /user/auth/message<br/>{ evm: "0x…", purpose: "fiat_withdrawal" }
    BE-->>FE: { message, messageKey, expiresIn, expiresAt }
    FE->>W: signMessage(message) — EXACT string, unmodified
    W-->>FE: signature
    FE->>BE: POST /fiat/withdrawal<br/>headers: signature, messageKey, IdempotencyKey<br/>body: { amount, currency, beneficiaryRef }
    BE->>BE: consume(messageKey) — single use
    BE->>BE: assert purpose === "fiat_withdrawal"
    BE->>BE: verify signature against the bound authorization wallet
    BE-->>FE: 200 { transactionId, status, … }
```

### Step 1 — Generate the message

**`POST /user/auth/message`**

| Field | Type | Required | Description |
|---|---|---|---|
| `evm` / `svm` / `btc` / `tvm` / `cosmos` | — | ✅ (one) | The wallet target, same shape as `walletInfo` |
| `purpose` | `AUTH_MESSAGE_PURPOSE` | ✅ | See the table in [§4.2](#42-layer-2--jwt--wallet-signature-jwtsignatureauth) |

##### Success Response `200 OK`
```jsonc
{
  "message": "Success",
  "data": {
    "message": "{\"type\":\"SAHAL_AUTH_MESSAGE\",\"domain\":\"sahalwallet.com\",\"purpose\":\"fiat_withdrawal\",\"address\":\"0x9b56f5ae39ac5677346ed03bf6f3cea44e7be489\",\"blockChain\":60,\"messageKey\":\"6f1c9d2a-9a0e-4f3b-9c1d-2f7a5b8e4c10\",\"issuedAt\":\"2026-08-11T09:15:00.000Z\",\"expiresAt\":\"2026-08-11T09:20:00.000Z\"}",
    "messageKey": "6f1c9d2a-9a0e-4f3b-9c1d-2f7a5b8e4c10",
    "expiresIn": 300,
    "expiresAt": 1786440000000
  },
  "status": 200
}
```

| Field | Type | Description |
|---|---|---|
| `message` | `string` | **Sign this exact string, unmodified.** Do not re-serialise the JSON, do not reformat it |
| `messageKey` | `string` | Send back in the `messageKey` header |
| `expiresIn` | `number` | TTL in seconds |
| `expiresAt` | `number` | Epoch milliseconds |

### Step 2 — Sign it

| Chain family | Signature encoding on the wire |
|---|---|
| EVM | hex string |
| SVM (Solana) | base58 string |
| Cosmos | JSON-encoded `{ "pub_key": …, "signature": … }` (StdSignature) |

### Step 3 — Send it

Put the signature in the `signature` header and the key in the `messageKey` header, alongside the normal `Authorization: Bearer …`.

### Rules worth designing around

| Rule | Consequence for the FE |
|---|---|
| **Single use** — the key is consumed on first use, success *or* failure | A retry needs a **fresh** `POST /user/auth/message`. Never cache a `messageKey` |
| **Purpose-bound** | A message generated for `fiat_withdrawal` is rejected by `/fiat/mint`. Generate per-flow |
| **Short TTL** (~300s) | Generate the message **immediately before** the signing prompt, not at screen load |
| **Wallet-bound** | The signature must come from an address belonging to the account's bound authorization wallet |
| **`IdempotencyKey` is separate** | On a retry: **new** `messageKey`, **same** `IdempotencyKey` |

##### Error Responses on a signed route
| HTTP | Cause |
|---|---|
| `400` | `signature` or `messageKey` header missing |
| `401` | Message not found or expired · purpose mismatch · address mismatch · invalid signature · authorization wallet not bound |

---

## Appendix C — Indexes worth adding by hand

"Everything admin 89 ever did" filters `admin_ref->>'id'` on `fiat_admin_action`, and Postgres will not use a plain index for a JSON expression. TypeORM does not generate expression indexes, so add this alongside the schema:

```sql
CREATE INDEX idx_fiat_admin_action_admin_id ON fiat_admin_action ((admin_ref->>'id'));
```

Also worth having if you query by operator over a window, which is the usual investigation shape:

```sql
CREATE INDEX idx_fiat_admin_action_admin_created
  ON fiat_admin_action ((admin_ref->>'id'), created_at DESC);
```

---

## Document Provenance

Generated from the `fiat` module of `sahal_wallet_be`:

| Source | Files |
|---|---|
| Controllers | `src/fiat/controllers/*.controller.ts` (10) |
| Request DTOs | `src/fiat/dtos/**/*.dto.ts` (21) |
| Response types | `src/fiat/response-types/fiat.type.ts`, `src/fiat/types/money.type.ts` |
| Response examples | `src/fiat/mock-responses/*.ts` (the Swagger contract) |
| Enums | `src/utils/enums/fiat/*.enum.ts` (17), `src/utils/enums/roles_enum.ts`, `src/wallet-auth/types/auth_message_purpose.enum.ts`, `src/utils/enums/blockchains.enum.ts` |
| Guards | `src/auth/jwt/jwt-auth.guard.ts`, `src/auth/signature-auth/jwt-signature-auth.guard.ts`, `src/auth/admin.auth.guard.ts` |
