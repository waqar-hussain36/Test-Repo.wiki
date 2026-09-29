# Fiat APIs — Change Log for the Frontend

> Only fiat APIs whose **request payload, response body or path** changed, or that are now **deprecated**, are listed. Any fiat route not listed here is unchanged.

**How to read the tables**

| Label | Meaning |
|---|---|
| **ADDED** | New field / value — was not there before |
| **REMOVED** | Field no longer sent (request) or no longer returned (response). Unknown request fields are silently dropped, so sending a removed field does not error — it is simply ignored |
| **CHANGED** | Same field, different type, format, rule or meaning |
| **RENAMED** | Same data under a new name |
| **DEPRECATED** | Still returned for now, will be removed — switch to the replacement |

---

## Index

| # | API | Request changed | Response changed |
|---|---|---|---|
| **1** | **All fiat APIs** (error body, error codes, paging, ids, money/token objects) | ✔ | ✔ |
| **2** | **Path changes and deprecated endpoints** — `POST /fiat/burn/execute` → `POST /fiat/burn` · `PUT /fiat/kyc/session` disabled · `GET /fiat/provider/wallets` and `PUT /fiat/accounts/close` deprecated | ✔ | — |
| 3.1 | `GET /fiat/currencies` | — | ✔ |
| 3.2 | `GET /fiat/limits` | — | ✔ |
| 3.3 | `GET /fiat/conversion/assets` | — | ✔ (behaviour) |
| 3.4 | `GET /fiat/provider/wallets` — **deprecated** | — | ✔ (behaviour) |
| 3.5 | `GET /fiat/kyc` | — | ✔ |
| 3.6 | `POST /fiat/kyc/session` | ✔ | ✔ |
| 3.7 | `PUT /fiat/kyc/profile` | ✔ | — |
| 3.8 | `PUT /fiat/kyc/session` | disabled | disabled |
| 3.9 | `POST /fiat/accounts` | ✔ | ✔ |
| 3.10 | `GET /fiat/accounts` | ✔ | ✔ |
| 3.11 | `PUT /fiat/accounts` | ✔ | ✔ |
| 3.12 | `PUT /fiat/accounts/close` — **deprecated** | ✔ | ✔ |
| 3.13 | `POST /fiat/beneficiary` | ✔ | ✔ |
| 3.14 | `GET /fiat/beneficiary` | ✔ | ✔ |
| 3.15 | `PUT /fiat/beneficiary/account` | ✔ | ✔ |
| 3.16 | `DELETE /fiat/beneficiary` | ✔ | — (behaviour) |
| 3.17 | `POST /fiat/withdrawal/preview` | ✔ | ✔ |
| 3.18 | `POST /fiat/withdrawal` | ✔ | ✔ |
| 3.19 | `POST /fiat/withdrawal/account` | ✔ | ✔ |
| 3.20 | `DELETE /fiat/withdrawal/account` | ✔ | — (behaviour) |
| 3.21 | `POST /fiat/mint/quote` | — | ✔ |
| 3.22 | `POST /fiat/mint` | ✔ | ✔ |
| 3.23 | `POST /fiat/burn/quote` | — | ✔ |
| 3.24 | `POST /fiat/burn` (execute) | ✔ path | ✔ |
| 3.25 | `PUT /fiat/burn` | ✔ | ✔ |
| 3.26 | `GET /fiat/transactions` | ✔ | ✔ |
| 4 | Admin APIs (`/admin/fiat/config/*`, `/admin/fiat/ops/*`) | ✔ | ✔ |
| 5 | Enum values that can now appear in responses | — | ✔ |

---

## 1. Changes that apply to every fiat API

### 1.1 Error body — `message` format

| | Before | Now |
|---|---|---|
| Business error `message` | The bare code: `"FIAT_INSUFFICIENT_BALANCE"` | **`"<CODE>: <prose>"`** — e.g. `"FIAT_INSUFFICIENT_BALANCE: this account does not hold enough AUD to cover the amount plus fees"` |
| Validation error (`400`) `message` | A string, e.g. `"Invalid input data"` | **An array of strings**, one per failed rule, e.g. `["currency should not be empty", "amount must be a string"]` |
| Errors with no code | — | A few messages carry no code at all: `404 "Transaction <id> not found"`, `404 "Order <id> not found"`, `400 "Failed to normalize tx hash"`, `503 "Quotes are unavailable at the moment; please try again shortly"` — handle these by HTTP status |

> **Get the code with `message.split(':')[0]`** — never compare the whole string.

```jsonc
// Before
{ "statusCode": 422, "message": "FIAT_INSUFFICIENT_BALANCE", "error": "Unprocessable Entity" }

// Now
{ "statusCode": 422, "message": "FIAT_INSUFFICIENT_BALANCE: this account does not hold enough AUD to cover the amount plus fees", "error": "Unprocessable Entity" }
{ "statusCode": 400, "message": ["currency should not be empty", "amount must be a string"], "error": "Bad Request" }
```

### 1.2 Error codes — renamed, new, changed HTTP status, no longer returned

**Renamed (wire value changed):**

| Before | Now |
|---|---|
| `FIAT_ADDRESS_NOT_REGISTERED` | **`WALLET_ADDRESS_NOT_REGISTERED`** |
| `FIAT_ADDRESS_REGISTRATION_PENDING` | **`WALLET_ADDRESS_REGISTRATION_PENDING`** |
| `FIAT_ADDRESS_REGISTRATION_REJECTED` | **`WALLET_ADDRESS_REGISTRATION_REJECTED`** |
| `FIAT_TRUSTLINE_REQUIRED` | **`WALLET_TRUSTLINE_REQUIRED`** |

**New:**

| Code | HTTP | Meaning |
|---|---|---|
| `FIAT_PROVIDER_OUTCOME_UNKNOWN` | `502` | Provider returned no reference for a write — the backend reconciles it. **Do not retry**, poll the transaction |

**HTTP status changed:**

| Code | Before | Now |
|---|---|---|
| `FIAT_KYC_REQUIRED` | `406` | `403` (open account / add beneficiary — provider has not approved the user) · `422` (no verified legal name yet) · `406` (KYC session — provider needs a field we don't hold) |
| `FIAT_KYC_ALREADY_VERIFIED` | `406` | `409` |
| `FIAT_MERCHANT_GROUP_NOT_FOUND` | `404` | `406` |
| `FIAT_MERCHANT_TIER_NOT_FOUND` | `404` | `406` |
| `FIAT_COUNTRY_NOT_FOUND` | `404` | `406` |
| `FIAT_BENEFICIARY_NOT_LINKED` | `422` | `406` |
| `FIAT_ADDRESS_NOT_OWNED` | `422` | `422`, or `406` when the address family doesn't match the chain (e.g. a Solana address on an EVM token) |
| `FIAT_TX_HASH_INVALID_FORMAT` | `400` | `406` (a hash that cannot be parsed at all is now a `400 "Failed to normalize tx hash"` from request validation) |
| `FIAT_CORRIDOR_UNAVAILABLE` | `406` / `503` | `406` only |
| `IDEMPOTENCY_KEY_REUSED` | `409` | **`422`** (`409` only when it is the provider that reports it) |
| `FIAT_PROVIDER_REJECTED` | `422` | `422` / `409` / `404`. On `POST /fiat/withdrawal` and `POST /fiat/mint` it is always `422` and the transaction is already `REVERSED` (money returned) |
| `FIAT_PROVIDER_UNAVAILABLE` | `503` | `503`, or `429` when the provider rate-limits us |

**Defined but no longer returned by any API** (handle generically, don't build UI for them): `FIAT_KYC_TIER_TOO_LOW`, `FIAT_KYC_SUBMISSION_FAILED`, `FIAT_RECIPIENT_NOT_FOUND`, `FIAT_RECIPIENT_NO_ACCOUNT`, `FIAT_BURN_ALREADY_SUBMITTED`, `FIAT_LEDGER_UNBALANCED`.

### 1.3 `401` vs `403` on user routes

| | Before | Now |
|---|---|---|
| Missing / expired JWT on a user route | Documented as `403 Forbidden resource` | **`401 Unauthorized`** |
| `403` on user routes | Generic | Only for: `FIAT_KYC_REQUIRED` (open account / add beneficiary), `FIAT_QUOTE_NOT_OWNED` (mint/burn), `FIAT_PROVIDER_FORBIDDEN` |
| `403` on admin routes | `Forbidden resource` | `Forbidden resource` (unchanged) |

### 1.4 Pagination

| | Before | Now |
|---|---|---|
| `pageSize` maximum | `1000` | **`500`** (above → `400`) |
| Paginated routes | "every list endpoint" | Only: `GET /fiat/transactions` (`LIST`, `MERGED`), `GET /fiat/beneficiary?asPayoutAccounts=true`, all `GET /admin/fiat/config/*`, `GET /admin/fiat/ops/withdrawals`, `/events`, `/stuck/orders`. All other lists return everything and ignore `pageNum`/`pageSize` |

### 1.5 Identifier formats

| Id | Before | Now |
|---|---|---|
| `accountRef` | `"acc_7Kd92mQx"` | `acc_` + **12** chars — `"acc_7Kd92mQxAb3Z"` |
| `beneficiaryRef` | Numeric string `"1183"` (or `ben_…`) | **`ben_` + 12 chars** — `"ben_Kd92mQx7Lp3A"`. Always send back the `ben_…` handle (see 3.15 / 3.19 / 3.20 — some routes accept **only** the handle) |
| `quoteId` (mint & burn) | Short numeric `"5581"` | **15-digit** numeric string — `"100000000000417"` (a cache handle, not a DB row) |
| Transaction `reference` | `"MNT-2026-0826-90412"` | `"MNT-7K2Q9XW4BZHM3RTA"` (prefix `DEP` / `WDR` / `TRF` / `MNT` / `BRN` / `FEE` / `REV` / `ADJ` + random code), or `audd:…` / `audd-reversal:…` / `audd-return:…` for provider-event rows. Treat as an opaque string |

### 1.6 `MoneyType` (every fiat amount)

| Field | Before | Now |
|---|---|---|
| `display` | `"A$1,250"` | **CHANGED** — never padded to `scale`: `"A$3"`, `"A$3.5"`, `"A$1,250.5"` |
| `decimalAmount` | `"1250"` | **CHANGED** — no trailing zeros: `"1250.5"` |
| `usdValue` | — | **ADDED — only on balance figures**: `availableBalance`, `pendingOut`, `pendingIn` (account routes) and `balanceAfter` (withdrawal / mint). USD, 2 decimals, display only, `null` when no rate |

Wherever `usdValue` appears, the enclosing object also has **`fiatPrice`** (**ADDED**):

```jsonc
"fiatPrice": { "currency": "AUD", "base": "USD", "priceInUsd": "0.657894736842", "unitsPerUsd": "1.52",
               "updatedAt": "2026-08-26T10:00:00.000Z", "isStale": false }   // or null
```

### 1.7 `TokenAmountType` (every token amount — mint/burn quotes, mint execute, transactions)

```jsonc
// Before
{ "amount": "100000000", "decimals": 6, "symbol": "AUDD", "chain": "60", "decimalAmount": "100", "display": "100 AUDD" }

// Now
{ "amount": "100000000", "decimals": 6, "name": "AUDD", "symbol": "AUDD", "blockChain": 60, "chainId": "11155111",
  "address": "0x4cCb0BB02FCABA27e82a56646E81d8c5bC4119a5", "logoURI": "https://example.com/audd.png",
  "decimalAmount": "100", "display": "100 AUDD" }
```

| Field | Change |
|---|---|
| `chain` (string, e.g. `"60"`) | **REMOVED** → replaced by `blockChain` |
| `blockChain` | **ADDED** — `number` (`BLOCKCHAINS` value, e.g. `60`) |
| `name`, `chainId`, `address`, `logoURI` | **ADDED** — `string \| null` (`null` only when the token row cannot be resolved) |

---

## 2. Path changes and deprecated endpoints

| Before | Now | Action |
|---|---|---|
| `POST /fiat/burn/execute` | **`POST /fiat/burn`** | Change the URL. The old path returns `404`. Headers, body and signature purpose (`fiat_burn`) are the same |
| `PUT /fiat/kyc/session` (submit collected profile) | **Disabled** — returns `404` | Remove any call. The AUD provider runs its own hosted KYC flow, so there was nothing to submit; the route is commented out until a provider needs it. KYC is `POST /fiat/kyc/session` → open `redirectUrl` → poll `GET /fiat/kyc?view=SESSION` |

**Deprecated — still working, will be removed.** Do not build new screens on these, and move off them:

| Endpoint | Status | Notes |
|---|---|---|
| `GET /fiat/provider/wallets` | **DEPRECATED** | Mint and burn quotes already check the wallet's registration and refuse with a `WALLET_*` code (§1.2) |
| `PUT /fiat/accounts/close` | **DEPRECATED** | — |

---

## 3. User APIs

### 3.1 `GET /fiat/currencies`

**Request:** unchanged.

**Response — per currency (`data.currencies[]`):**

| Field | Before | Now |
|---|---|---|
| `code` | ISO-4217 code | **RENAMED → `currency`** |
| `minorUnits` | Decimal places | **RENAMED → `scale`** |
| `isEnabled` | — | **ADDED** `boolean` — `false` when the corridor is not routable for this user |
| `available` | — | **ADDED + DEPRECATED** — same value as `isEnabled`; use `isEnabled` |
| `unavailableReason` | `string \| null`, always present | **CHANGED** — only present on an unavailable corridor; value `"FIAT_CORRIDOR_UNAVAILABLE"` |
| `schemes[]` | `{ code, name }` | **CHANGED** → `{ id, code, name, schemeType, identifierShape, settlementNetworks, countryId, operations }`. `identifierShape` is a JSON Schema — build the beneficiary form from it. `countryId` is `{ id, name, currencySymbol, phoneCode, isoCode2, flagUrl }` |
| `tokens[]` | `{ supportedTokenId, symbol, chains: ["60","501"] }` — one entry per token | **CHANGED** → **one entry per token per chain**: `{ supportedTokenId, name, symbol, blockChain, chainId, chainType, decimals, address, logoURI, mintEnabled, burnEnabled }`. `chains` **REMOVED** |
| `ceilings` | `{ depositRule, withdrawalRule }` | **RENAMED → `counterpartyCeiling`** (same inner keys; read-only provider rules) |
| `depositInstructions` | — | **ADDED** `string \| null` — sentence to show before sharing deposit details |
| `userState.tier` | `FIAT_KYC_TIER` | **RENAMED → `userState.kycTier`** |
| `userState.hasAccount`, `userState.kycStatus` | ✔ | unchanged |
| `userState.accountRef`, `accountStatus` | — | **ADDED** |
| `userState.verifiedLegalName`, `firstName`, `middleName`, `lastName`, `verifiedBy` | — | **ADDED** |
| `userState.accountHolderName`, `accountHolderNameSource`, `accountHolderNameValid` | — | **ADDED** |
| `userState.canOpenAccount` | — | **ADDED** `boolean` — **gate the "Open account" button on this** |
| `userState.openAccountBlockers` | — | **ADDED** `FIAT_ACCOUNT_OPENING_BLOCKER[]` — why opening is blocked |

> Every enabled currency is returned. An unavailable corridor has `userState` but **no** `counterpartyCeiling`, `depositInstructions` or `tokens`.

### 3.2 `GET /fiat/limits`

**Request:** unchanged.

**Response:**

| Field | Before | Now |
|---|---|---|
| `limits` | Always populated | **CHANGED** — **`[]` while the provider has platform limits switched off (the current AUD setting)**. Treat `[]` as "no caps" and hide the headroom UI |
| `resetsAt` | `ISO date` | **CHANGED** → `ISO date \| null` (`null` when `limits` is empty) |
| `limits[].max` | `MoneyType` | **CHANGED** → `MoneyType \| null` |
| `limits[].remaining` | `MoneyType` | **CHANGED** → `MoneyType \| null` (`null` when `max` is `null`) |
| `limits[].maxCount` | `number` | **CHANGED** → `number \| null` |
| `limits[].period` | Any `FIAT_LIMIT_PERIOD` | Only `PER_TX`, `DAILY`, `MONTHLY` (`YEARLY` is never reported) |
| `limits[].contributors` | `string[]?` | Always `["WITHDRAW", "MINT"]` on `OUTFLOW` |

### 3.3 `GET /fiat/conversion/assets`

Payload and response shape unchanged. **Behaviour:** a known currency with no mint/burn corridor for the user's country now returns `assets: []`, `totalCount: 0` (not an error). Only an unknown/disabled currency returns `406 FIAT_CORRIDOR_UNAVAILABLE`.

### 3.4 `GET /fiat/provider/wallets` — deprecated

> **DEPRECATED** — will be removed (see §2).

Payload and response shape unchanged. **Behaviour:** only addresses **registered with the provider** are listed. An empty `wallets` array means "nothing registered yet", not an error.

### 3.5 `GET /fiat/kyc`

**Request:** unchanged. Missing `currency` / `sessionId` for a view that needs it is now **`400`** (was `406`).

**`view=STATUS` (default) — response replaced:**

```jsonc
// Before
{ "displayTier": "TIER_2",
  "providers": [ { "currency": "AUD", "status": "APPROVED", "tier": "TIER_2", "outcomeReason": null } ] }

// Now
{ "identity": { "status": "APPROVED", "verifiedLegalName": "Jane Anne Citizen", "firstName": "Jane", "middleName": "Anne",
                "lastName": "Citizen", "dob": "1990-06-15", "email": "jane.citizen@example.com", "phoneNumber": "+61412345678",
                "address": { "line1": "1 George Street", "line2": "Level 4", "city": "Sydney", "state": "New South Wales", "postcode": "2000" },
                "verifiedBy": "KYC Provider", "verifiedAt": "2026-09-20T08:30:00.000Z" },
  "corridors": [ { "providerKey": "AUDD_DIGITAL", "providerName": "audd.digital", "status": "APPROVED", "tier": "TIER_1",
                   "tierGrantedAt": "2026-09-20T08:30:00.000Z", "unblocks": ["ACCOUNT_ISSUANCE", "DEPOSIT", "WITHDRAW"],
                   "submittedAt": "2026-09-20T08:10:00.000Z", "lastSyncedAt": "2026-09-20T08:31:00.000Z", "activeSessionId": null } ] }
```

| Field | Before | Now |
|---|---|---|
| `displayTier` | `FIAT_KYC_TIER \| null` | **REMOVED** — use `corridors[].tier` |
| `providers[]` | `{ currency, status, tier, outcomeReason }` | **RENAMED → `corridors[]`**; `currency` **REMOVED**, `outcomeReason` **REMOVED** (the reason is now `rejectionReason` on `view=SESSION`) |
| `corridors[].providerKey`, `providerName`, `tierGrantedAt`, `unblocks`, `submittedAt`, `lastSyncedAt`, `activeSessionId` | — | **ADDED** |
| `identity` | — | **ADDED** `{ status (KYC_STATUS), verifiedLegalName, firstName, middleName, lastName, dob, email, phoneNumber, address, verifiedBy (KYC_VERIFIED_BY), verifiedAt }` |
| `identity.dob` / `email` / `phoneNumber` / `address` | — | **ADDED** — what we hold, for pre-filling the KYC form (`null` where not collected). `dob` is `YYYY-MM-DD`; `address` is `{ line1, line2, city, state, postcode }` — **`state` is inside the address in this response**, while the request sends it once at the top level (§3.6) |

**`view=REQUIREMENTS` — response replaced:**

```jsonc
// Before
{ "currency": "AUD", "kycMode": "HYBRID", "requiredTier": "TIER_2",
  "schema": { "required": [...], "address": { "required": [...] }, "documentTypes": ["PASSPORT", "DRIVERS_LICENCE"] } }

// Now
{ "currency": "AUD", "country": "AU", "kycMode": "HYBRID", "estimatedMinutes": 5,
  "fields": ["currency", "countryId", "state", "firstName", "lastName", "email", "phoneNumber", "dob",
             "address.line1", "address.line2", "address.city", "address.postcode"]
  "documents": [] }
```

| Field | Before | Now |
|---|---|---|
| `requiredTier` | ✔ | **REMOVED** |
| `schema.required` | `string[]` — identity fields only (`firstName`, …, `address`) | **RENAMED → `fields`** and **CHANGED** — now **every required attribute** of the `POST /fiat/kyc/session` body: `currency`, `countryId`, `state`, the identity fields, and the address sub-fields as `address.line1`, `address.line2`, `address.city`, `address.postcode` |
| `schema.address.required` | `string[]` | **REMOVED** — folded into `fields` as `address.<field>` |
| `schema.documentTypes` | `string[]` | **RENAMED → `documents`** |
| `country`, `estimatedMinutes` | — | **ADDED** |

**`view=SESSION`:**

| Field | Before | Now |
|---|---|---|
| `attemptNo` | `number` | **RENAMED → `attemptNumber`** |
| `expiresAt` | `ISO date \| null` | **REMOVED** |
| `rejectionReason` | — | **ADDED** `string \| null` — provider's wording, verbatim |
| `createdAt`, `completedAt` | — | **ADDED** |

**`view=TIERS`:** each item **ADDED** `tier` (`FIAT_KYC_TIER \| null`).
**`view=MERCHANT_GROUPS`:** shape unchanged — now informational only (nothing takes the id except `view=TIERS`).

### 3.6 `POST /fiat/kyc/session`

**Request:**

| Field | Before | Now |
|---|---|---|
| `merchantGroupId` | ✅ required | **REMOVED** — the server always uses the provider's default group |
| `tierId` | ✅ required | **REMOVED** — the provider assigns the tier |
| `countryId` | Our `country.id` | **CHANGED** — must be an **enabled** country |
| `firstName` / `lastName` | Max 35 | **CHANGED** — 1–35 chars, bank character set: letters, digits, spaces and `/ - ? : ( ) . ' +`, starting with a letter or digit |
| `phoneNumber` | E.164 regex `^\+[1-9][0-9]{1,14}$` | **CHANGED** — any valid international number with leading `+` |
| `dob` | ISO-8601 date | **CHANGED** — strictly **`YYYY-MM-DD`**, after `1950-12-31`, before today |
| `state` | Required at the top level **and** again as `address.state` | **CHANGED** — sent **once**, at the top level only. We store it inside the address on our side |
| `address.state` | Required | **REMOVED** — send the top-level `state` instead (an `address.state` still sent is silently ignored) |
| `address.line1` | Max 35 | **CHANGED** — max 35, bank character set |
| `address.line2` | Max 35 | **CHANGED** — required and non-empty |

```jsonc
// Before
{ "currency": "AUD", "state": "New South Wales", …,
  "address": { "line1": "12 Example St", "line2": "Level 4", "city": "Redfern", "state": "NSW", "postcode": "2016" } }

// Now
{ "currency": "AUD", "state": "New South Wales", …,
  "address": { "line1": "12 Example St", "line2": "Level 4", "city": "Redfern", "postcode": "2016" } }
```

**Response:**

| Field | Before | Now |
|---|---|---|
| `tierId` | `{ id, name, providerTierRef }` | **ADDED** `tierId.tier` (`FIAT_KYC_TIER \| null`). It is now the tier the provider put the customer on |
| `attemptNo` | `number?` | **REMOVED** |
| `documentsRequired` | `unknown[]?` | **REMOVED** |
| `status` | `KYC_SESSION_STATUS` | Values now: `AWAITING_USER` (a `redirectUrl` came back) or `SUBMITTED` (none) |

### 3.7 `PUT /fiat/kyc/profile`

**Request:**

| Field | Before | Now |
|---|---|---|
| `merchantGroupId` | Optional — moved the customer to another group | **REMOVED** |
| `firstName` / `lastName` | 1–255 chars | **CHANGED** — 1–35 chars, bank character set |
| `dob` | ISO-8601 | **CHANGED** — `YYYY-MM-DD`, after `1950-12-31`, before today |
| `state` | Not accepted at the top level (only as `address.state`) | **ADDED** — optional top-level `state`. Sent alone, it updates just the stored state; a new `address` without `state` keeps the stored state |
| `address.state` | Required inside `address` | **REMOVED** — use the top-level `state` |
| `address` | Optional | **CHANGED** — if sent, the **whole** address object (`line1`, `line2`, `city`, `postcode`) is validated |

**Response:** unchanged. New error: `409 FIAT_KYC_ALREADY_VERIFIED`.

### 3.8 `PUT /fiat/kyc/session` — disabled

The route is commented out and returns **`404`**. See §2.

### 3.9 `POST /fiat/accounts` (open account)

**Request:**

| Field | Before | Now |
|---|---|---|
| `depositRule` | Optional | **REMOVED** — counterparty rules are the provider's, not the user's |
| `withdrawalRule` | Optional | **REMOVED** |
| `nickname`, `accountHolderName` | Max 35 | **CHANGED** — 1–35 chars, bank character set |

**Response:**

| Field | Before | Now |
|---|---|---|
| `availableBalance` | `MoneyType` | **ADDED** `usdValue` |
| `counterpartyRules` | — | **ADDED** `{ deposit, withdrawal }` — read-only provider rules |
| `depositRule` / `withdrawalRule` | Effective rule | **DEPRECATED** — mirror `counterpartyRules.deposit` / `.withdrawal` |
| `rails[].identifiersMasked` | Object `{ "bsb": "252-•••", "accountNumber": "••••4417" }` | **CHANGED → string** `"252000 ••••4417"` |
| `rails[].bankName` | `string` | **CHANGED** → `string \| null` |
| `fiatPrice` | — | **ADDED** (see §1.6) |
| `pendingOut` | Listed in the fields table, not in the example | Returned — `MoneyType` with `usdValue`, same as `GET /fiat/accounts` |
| `pendingIn` | — | **ADDED** `MoneyType` with `usdValue` — same as `GET /fiat/accounts` |
| `primaryRailMasked` | Listed in the fields table (object) | Returned — **CHANGED → string** `"252000 ••••4417"`, same as `GET /fiat/accounts` |

```jsonc
// Now — the same money fields as GET /fiat/accounts, then the account detail
{ "accountRef": "acc_7Kd92mQxAb3Z", "currency": "AUD", "status": "ACTIVE",
  "availableBalance": { …, "usdValue": "0.00" }, "pendingOut": { …, "usdValue": "0.00" }, "pendingIn": { …, "usdValue": "0.00" },
  "primaryRailMasked": "252000 ••••4417",
  "counterpartyRules": { "deposit": "ANY", "withdrawal": "REGISTERED_SELF" }, "depositRule": "ANY", "withdrawalRule": "REGISTERED_SELF",
  "rails": [ { "railId": "4021", "scheme": "AU_BSB", "identifiersMasked": "252000 ••••4417", … } ],
  "fiatPrice": { … } }
```

> If the user already has an `ACTIVE` account in the currency, that account is returned as-is.

### 3.10 `GET /fiat/accounts`

**Request:** `accountRef` now also narrows the `SUMMARY` / `WITH_RAILS` list to one account (before: only used by `RAIL_INSTRUCTIONS`). Missing `accountRef`/`railId` on `RAIL_INSTRUCTIONS` is now **`400`** (was `406`).

**`view=SUMMARY` (default):**

| Field | Before | Now |
|---|---|---|
| `accounts[].availableBalance`, `pendingOut` | `MoneyType` | **ADDED** `usdValue` |
| `accounts[].pendingIn` | — | **ADDED** `MoneyType` — in-flight deposits and burn settlements (not yet in `availableBalance`) |
| `accounts[].primaryRailMasked` | Object `{ bsb, accountNumber }` | **CHANGED → string** `"252000 ••••4417"` |
| `accounts[].fiatPrice` | — | **ADDED** |
| `totalWorthInUsd`, `totalPendingInUsd`, `totalPendingOutUsd` | — | **ADDED** `string \| null` (top level, next to `totalCount`) |

**`view=WITH_RAILS`:**

| Field | Before | Now |
|---|---|---|
| `pendingOut`, `pendingIn`, `primaryRailMasked`, `fiatPrice` | — | **ADDED** (everything `SUMMARY` returns is now included) |
| `availableBalance` | `MoneyType` | **ADDED** `usdValue` |
| `counterpartyRules` | — | **ADDED** |
| `depositRule` / `withdrawalRule` | ✔ | **DEPRECATED** |
| `rails[].identifiersMasked` | Object | **CHANGED → string** |
| `totalWorthInUsd`, `totalPendingInUsd`, `totalPendingOutUsd` | — | **ADDED** |

**`view=RAIL_INSTRUCTIONS`:**

| Field | Before | Now |
|---|---|---|
| `shareText` | `"bsb 252000\naccountNumber 10024417\nName Jane Citizen"` | **CHANGED** → `"BSB: 252000\nACCOUNT NO: 10024417\nACCOUNT NAME: Jane Citizen"` |
| `depositInstructions` | — | **ADDED** — the deposit sentence, worded from the provider's deposit rule (AUD today: `"Transfers from any account are accepted."`). Same sentence as `depositInstructions` on `GET /fiat/currencies` |
| `instructions` | Worded from the user's effective rule | **DEPRECATED** — same value as `depositInstructions`; will be removed once the FE has switched. **CHANGED** wording: from the provider's deposit rule |

### 3.11 `PUT /fiat/accounts` (update account)

**Request:**

| Field | Before | Now |
|---|---|---|
| `railId` | Optional | **CHANGED → required** — the only thing this route updates is the primary rail |
| `depositRule` | Optional | **REMOVED** |
| `withdrawalRule` | Optional | **REMOVED** |

```jsonc
// Before
{ "accountRef": "acc_7Kd92mQx", "depositRule": "ANY" }
// Now
{ "accountRef": "acc_7Kd92mQxAb3Z", "railId": "4021" }
```

**Response:**

| Field | Before | Now |
|---|---|---|
| `primaryRailId` | `string?` | **CHANGED** → always present |
| `requested` | What the client sent | **DEPRECATED** — now just the provider's rules |
| `effective` / `ceiling` | Stored rule / provider cap | **DEPRECATED** — all three objects are identical (the provider's rules). Read `counterpartyRules` from `GET /fiat/accounts?view=WITH_RAILS` |

Error `406 "Send at least one of railId, depositRule or withdrawalRule"` **REMOVED** — a missing `railId` is now `400`.

### 3.12 `PUT /fiat/accounts/close` — deprecated

> **DEPRECATED** — will be removed (see §2).

**Request:** `residualInstruction` is still accepted but **no longer acted on** — any non-zero balance is refused with `409 FIAT_ACCOUNT_HAS_BALANCE`. Send `{ "accountRef": "…" }` only, after emptying the account.

**Response:**

| Field | Before | Now |
|---|---|---|
| `steps` | e.g. `["RAILS_DEACTIVATING"]` | **CHANGED** — always `[]` |
| `residual` | `MoneyType?` | **CHANGED** — always zero on success; absent on a repeat call |
| `status` | `CLOSING` | `CLOSING`, or the existing `CLOSING` / `CLOSED` on a repeat call (no error) |

### 3.13 `POST /fiat/beneficiary`

**Request:**

| Field | Before | Now |
|---|---|---|
| `allowedDirection` | Optional, no default stated | **CHANGED** — defaults to **`BOTH`** |
| `countryId` | Bank's country | **CHANGED** — must be an enabled country |
| `holderName` | Max 35 | **CHANGED** — 1–35 chars, bank character set. With `SELF_NOMINATED` it must match the verified name |
| `schemeCode` | Max 50 | 1–50 chars |
| `linkedAccountRef` | Optional | Ignored for `CREDIT_SOURCE` |

**Response:**

| Field | Before | Now |
|---|---|---|
| `beneficiaryRef` | `"1183"` | **CHANGED** → `"ben_Kd92mQx7Lp3A"` |
| `relationship` | `"SELF"` in the example | **CHANGED** → the real enum value `"SELF_NOMINATED"` / `"THIRD_PARTY"` |
| `identifiersMasked` | `"BSB 062-••• · ••••5678"` | **CHANGED** → `"062-000 ••••5678"` (BSB in full, account number last 4) |
| `verificationStatus` | `"PENDING"` | `"VERIFIED"` once the provider accepted it, else `"PENDING"` (always `PENDING` for `CREDIT_SOURCE`) |
| `usableFrom` | `null` | End of the payout cool-down (default **24 h** after acceptance); `null` until accepted |
| `nameMatch.result` | `"EXACT"` | **CHANGED** → `"MATCHED"` \| `"NOT_MATCHED"` |
| `nameMatch.against` | The name, e.g. `"Jane Citizen"` | **CHANGED** → always the literal `"verifiedLegalName"` |
| `nameMatch` | Always | Absent when an existing identical counterparty is returned |

### 3.14 `GET /fiat/beneficiary`

**Request:**

| Param | Before | Now |
|---|---|---|
| `pageSize` | Max 1000 | **Max 500** (only with `asPayoutAccounts=true`) |
| `beneficiaryRef` | Id or handle | In the list views only the **`ben_…` handle** matches |
| `direction` | Filter | Default view only; rows with `BOTH` always match |
| `view` | `SUMMARY` \| `DETAIL` | Same values (now enum `BENEFICIARY_VIEW`); ignored with `asPayoutAccounts=true` |

**Default view (`SUMMARY`):**

| Field | Before | Now |
|---|---|---|
| `beneficiaries[].beneficiaryRef` | `"1183"` | **CHANGED** → `ben_…` |
| `beneficiaries[].identifiersMasked` | `"BSB 062-••• · ••••5678"` | **CHANGED** → `"062-000 ••••5678"` |
| `beneficiaries[].relationship` | `"SELF"` | **CHANGED** → `"SELF_NOMINATED"` |
| `beneficiaries[].verificationStatus` | `"ACTIVE"` in the example | **CHANGED** → `"VERIFIED"` (`ACTIVE` was never a valid value) |

Removed counterparties never appear. Not paginated.

**`asPayoutAccounts=true`:**

| Field | Before | Now |
|---|---|---|
| `payoutAccounts[].registered` | `boolean?` | **REMOVED** — treat `status: VERIFIED` + `usableFrom` in the past as "payable" |
| `payoutAccounts[].beneficiaryRef`, `identifiersMasked` | Old formats | **CHANGED** (as above) |
| `payoutAccounts[].status` | `string` | Typed as `BENEFICIARY_VERIFICATION_STATUS` |
| `totalCount` | — | Total across all pages |

**`view=DETAIL`:**

| Field | Before | Now |
|---|---|---|
| `identifiers` | `{ "bsb": "062000", … }` | **CHANGED** — stored normalised form: `{ "bsb": "062-000", … }` |
| `shareText` | `"bsb 062000\n…"` | `"bsb 062-000\naccountNumber 12345678\nName Jane Citizen"` (same layout, normalised values) |
| `linkedAccountRef` | `null` for deposit-only | Also `null` after `DELETE /fiat/withdrawal/account` |

### 3.15 `PUT /fiat/beneficiary/account` (correct a counterparty)

**Request:**

| Field | Before | Now |
|---|---|---|
| `beneficiaryRef` | Numeric string | **CHANGED → `ben_…` handle only** (numeric id no longer accepted here) |
| `holderName`, `nickname` | Max 35 | 1–35 chars, bank character set |

**Response:** `beneficiaryRef` / `identifiersMasked` / `relationship` in the new formats (§3.13). `registered` (`boolean`) is returned.

### 3.16 `DELETE /fiat/beneficiary`

**Request:** `?beneficiaryRef=ben_…` (numeric id still accepted for older rows). **Response:** unchanged (`data: {}`).
**Behaviour:** soft delete only — the destination is **no longer retired at the provider** by this call.

### 3.17 `POST /fiat/withdrawal/preview`

**Request:** `beneficiaryRef` is the `ben_…` handle (numeric example removed).

**Response:**

| Field | Before | Now |
|---|---|---|
| `beneficiary` | `{ beneficiaryRef, holderName, identifiersMasked }` | **CHANGED** → `{ id, nickname, identifiersMasked }` |
| `beneficiary.beneficiaryRef` | ✔ | **REMOVED** |
| `beneficiary.holderName` | ✔ | **REMOVED** |
| `beneficiary.id` | — | **ADDED** — internal row id (numeric string), **not** the `ben_…` handle |
| `beneficiary.nickname` | — | **ADDED** |
| `beneficiary.identifiersMasked` | `"BSB 062-••• · ••••5678"` | **CHANGED** → `"062-000 ••••5678"` |
| `limitAfter.remaining` | `MoneyType` | **CHANGED** → `null` while platform limits are off |
| `settlementNetwork` | `string \| null` | Always `null` |
| `fee` | e.g. `A$1` | Currently `0` for AUD |
| `reviewRequired` | Above threshold | `true` when `totalDebit` ≥ the provider's review threshold (currently **A$10.00**) |

### 3.18 `POST /fiat/withdrawal`

**Request:** body unchanged (`amount`, `currency`, `beneficiaryRef`) — send the `ben_…` handle.

**Response:**

```jsonc
// Before
{ "transactionId": "90423", "status": "PROCESSING",
  "amount": {…}, "fee": {…}, "totalDebit": {…}, "netToBeneficiary": {…},
  "beneficiaryRef": "1183", "expectedSettlement": "…", "balanceAfter": {…} }

// Now
{ "transactionId": "90423", "type": "WITHDRAWAL", "status": "PROCESSING", "reviewStatus": "NOT_REQUIRED",
  "amount": {…}, "fee": {…},
  "beneficiary": { "id": "1183", "nickname": "My Westpac", "identifiersMasked": "062-000 ••••5678" },
  "expectedSettlement": "…", "balanceAfter": { …, "usdValue": "493.42" },
  "createdAt": "2026-08-26T09:14:02.118Z", "fiatPrice": {…} }
  // held for review: "status": "AWAITING_APPROVAL", "reviewStatus": "PENDING", "reviewMessage": "…"
```

| Field | Before | Now |
|---|---|---|
| `totalDebit` | `MoneyType` | **REMOVED** (= `amount + fee`; still on preview) |
| `netToBeneficiary` | `MoneyType` | **REMOVED** (still on preview) |
| `beneficiaryRef` | `string` | **REMOVED** → replaced by `beneficiary` |
| `beneficiary` | — | **ADDED** `{ id, nickname, identifiersMasked }` |
| `type` | — | **ADDED** — always `WITHDRAWAL` |
| `reviewStatus` | — | **ADDED** — `NOT_REQUIRED` \| `PENDING` |
| `reviewMessage` | — | **ADDED** — only when held for review |
| `createdAt` | — | **ADDED** |
| `balanceAfter` | `MoneyType` | **ADDED** `usdValue` |
| `fiatPrice` | — | **ADDED** |

> A definite provider refusal now returns **`422 FIAT_PROVIDER_REJECTED: … Status REVERSED — …`**; the debit is already returned. A `200` with `PROCESSING` means "being resolved", not "accepted by the provider".

### 3.19 `POST /fiat/withdrawal/account` (register payout destination)

**Request:**

| Field | Before | Now |
|---|---|---|
| `beneficiaryRef` | Numeric string | **CHANGED → `ben_…` handle only** |

**Response:** new `beneficiaryRef` / `identifiersMasked` formats; `registered` returned. A `CREDIT_SOURCE` counterparty is now refused (`422 FIAT_COUNTERPARTY_RULE_VIOLATION`).

### 3.20 `DELETE /fiat/withdrawal/account` (unlink payout destination)

**Request:**

| Param | Before | Now |
|---|---|---|
| `beneficiaryRef` | Numeric string | **CHANGED → `ben_…` handle only** |

**Response:** unchanged (`data: {}`).
**Behaviour:** now only **unlinks** the destination from its virtual account (payouts to it fail with `406 FIAT_BENEFICIARY_NOT_LINKED`). No provider call, and `allowedDirection` is **not** changed to `CREDIT_SOURCE` any more. Re-link with `POST /fiat/withdrawal/account`.

### 3.21 `POST /fiat/mint/quote`

**Request:** unchanged.

**Response:**

| Field | Before | Now |
|---|---|---|
| `quoteId` | `"5581"` | **CHANGED** → 15-digit string `"100000000000417"` |
| `output` | `TokenAmountType` with `chain` | **CHANGED** — new token shape (§1.7) |
| `fees` | `{ "platform": "0", "provider": "0" }` | **CHANGED** → provider pass-through; for AUDD `{ "synthetic": true, "note": "…" }` (no fee). Don't assume fixed keys |

New errors: `409 FIAT_ACCOUNT_NOT_ACTIVE`, `422 FIAT_INSUFFICIENT_BALANCE` (checked at quote time now), `406 FIAT_CHAIN_NOT_SUPPORTED`, `503` quote cache unavailable. Wallet errors use the `WALLET_*` names (§1.2).

### 3.22 `POST /fiat/mint` (execute)

**Request:** `quoteId` is the 15-digit string. No other change.

**Response:**

| Field | Before | Now |
|---|---|---|
| `tokenAmount` | `TokenAmountType` with `chain` | **CHANGED** — new token shape (§1.7) |
| `balanceAfter` | `MoneyType` | **ADDED** `usdValue` |
| `fiatPrice` | — | **ADDED** |
| `orderStatus` | e.g. `SUBMITTED` | `SUBMITTED` (provider accepted) or `PENDING` (outcome not known yet) |

> No `orderId` is returned for a mint — poll by `transactionId`. A definite provider refusal returns `422 FIAT_PROVIDER_REJECTED … Status REVERSED` (money already returned).

### 3.23 `POST /fiat/burn/quote`

**Request:** unchanged.

**Response:**

| Field | Before | Now |
|---|---|---|
| `quoteId` | Short numeric | **CHANGED** → 15-digit string |
| `input` | `TokenAmountType` with `chain` | **CHANGED** — new token shape (§1.7) |
| `fees` | `{ "platform": "0", "provider": "0" }` | **CHANGED** → `{ "synthetic": true, "note": "…" }` for AUDD |
| `transfer.chain` | `"60"` (string) | **CHANGED** → `60` (number) |

### 3.24 `POST /fiat/burn` (execute) — **was `POST /fiat/burn/execute`**

**Request:** body unchanged (`quoteId`, `txHash`), headers unchanged. **Only the path changed.** `txHash` is now validated in the request: a hash that cannot be parsed returns `400 "Failed to normalize tx hash: …"`.

**Response:**

| Field | Before | Now |
|---|---|---|
| `orderId` | `string?` | **CHANGED** → always present |
| `orderStatus` | `TRANSFER_SEEN` → `CONFIRMED` → … | Always **`TRANSFER_SEEN`** on this response — poll for progress |
| `txHash` | The hash as sent | The normalised hash (EVM lower-cased) |
| `confirmations` | e.g. `3` | Always `0` |
| `settledFiat`, `difference`, `reason` | Listed as optional | **REMOVED** from this response (they belong to `PUT /fiat/burn`) |

Errors: `FIAT_TX_HASH_INVALID_FORMAT` is now `406`; `FIAT_BURN_ALREADY_SUBMITTED` is no longer returned.

### 3.25 `PUT /fiat/burn` (answer a re-quote)

**Request:**

| Field | Before | Now |
|---|---|---|
| `requoteId` | Optional — the re-quote to settle against | **Accepted but ignored** — `ACCEPT` always settles at the provider's settled amount. Stop sending it |

**Response:**

| Field | Before | Now |
|---|---|---|
| `reason` | `"Settled at re-quoted rate"` | **CHANGED** → `"USER_ACCEPTED_REQUOTE"` (accept) / `"USER_DECLINED_REQUOTE"` (decline) |
| `DECLINE` response | Not documented | `{ "transactionId": "90418", "orderStatus": "NEEDS_REVIEW", "reason": "USER_DECLINED_REQUOTE" }` — no `settledFiat` / `difference` |

### 3.26 `GET /fiat/transactions`

**Request:**

| Param | Before | Now |
|---|---|---|
| `pageSize` | Default 10, max 1000 | Max **500**; `view=MERGED` defaults to **20** |
| `currency`, `type`, `status` | All views | **`LIST` only** — ignored by `MERGED` |

**`view=LIST`:**

| Field | Before | Now |
|---|---|---|
| `fee` | — | **ADDED** `MoneyType` (the fee included in `amount`) |
| `reference` | `"MNT-2026-0826-90412"` | **CHANGED** format (§1.5) |

**`view=DETAIL`:**

| Field | Before | Now |
|---|---|---|
| `fee` | — | **ADDED** |
| `tokenAmount` | Token shape with `chain` | **CHANGED** — new token shape (§1.7), now **fully populated**: `name`, `chainId`, `address`, `logoURI` come from the token row (they were `null` on this view until this release) |
| `orderStatus` | Mint/burn sub-state | For a **withdrawal** it now carries the review status (`NOT_REQUIRED` / `PENDING` / `APPROVED` / `REJECTED`); other non-mint/burn types `null` |
| `timeline` | Per-step entries | `CREATED`, then the sub-state (only when it differs from the status), then the current status — a completed burn is now `CREATED` → `COMPLETED`, not `COMPLETED` twice. Labels such as `Sent to provider`, `Under review`, `Waiting for the network`, `Completed` |
| `supportRef` | ✔ | Same value as `reference` (new format) |

**`view=MERGED` — row shape now depends on `source`:**

```jsonc
// Before (both kinds had the same shape)
{ "source": "FIAT",  "transactionId": "90412", "reference": "…", "type": "MINT", "status": "COMPLETED", "direction": "OUT",
  "amount": {…}, "counterparty": null, "createdAt": "…", "linkedTransactionId": null }
{ "source": "CHAIN", "transactionId": "0xabc…", "reference": "0xabc…", "type": "MINT", "status": "CONFIRMED", "direction": "IN",
  "counterparty": null, "createdAt": "…", "linkedTransactionId": "90412" }

// Now
{ "source": "FIAT",  "transactionId": "90412", "type": "MINT", "status": "COMPLETED", "amount": {…}, "occurredAt": "…" }
{ "source": "CHAIN", "hash": "0xabc…", "type": "MINT", "blockChain": 60, "tokenAmount": {…}, "occurredAt": "…",
  "linkedTransactionId": "90412" }
```

| Row | Field | Change |
|---|---|---|
| both | `createdAt` | **RENAMED → `occurredAt`** |
| `FIAT` | `reference`, `direction`, `counterparty`, `linkedTransactionId` | **REMOVED** |
| `CHAIN` | `transactionId`, `reference` (held the hash) | **REMOVED** → use **`hash`** (**ADDED**) |
| `CHAIN` | `status`, `direction`, `counterparty` | **REMOVED** |
| `CHAIN` | `blockChain`, `tokenAmount` | **ADDED** |

`totalCount` on `MERGED` is the number of rows in the assembled window, not an overall total.

---

## 4. Admin APIs

**All admin routes:** `pageSize` max **500**.

### 4.1 `/admin/fiat/config/*` (currencies, account schemes, providers, licences, capabilities, token mappings, limit policies)

| Change | Before | Now |
|---|---|---|
| `POST` / `PUT` response | The row | The saved row including `createdAt` / `updatedAt`; relations are `{ "id": n }` stubs (the `GET` loads them in full) |
| `GET /admin/fiat/config/limit/policies` ordering | `id ASC` | `effectiveFrom DESC` |
| Capabilities `feeConfig` (request + response) | `{ "flat": "0", "bps": 0 }` | **CHANGED** → `{ "fixed": "0", "percentBps": 0, "settlementHours": 24 }` |
| Limit policies `effectiveFrom` | Must be in the future on create | Must be in the future on create **and on update** when sent |
| Limit policies `period: YEARLY` | Enforced | Accepted but **not enforced** |
| Limit policies (all) | Always applied | Only applied while the provider has `platformLimitsEnabled: true` (currently off for AUD) |
| Providers `409` message | `fiat_provider with that providerKey already exists` | `fiat_provider with providerKey <KEY> already exists` |
| Token mappings `409` message | `… token 42, chain 60` | `… token 42` (no chain) |

### 4.2 `GET /admin/fiat/ops/withdrawals`

| Field | Before | Now |
|---|---|---|
| `reference` | `"WDL-7KD92MQX"` | `"WDR-9PQ2M4ZX7KD3HNB5"` (§1.5) |
| `beneficiary.id` | `"ben_GI9qsVZni6Qu"` | **CHANGED** → internal **row id** (numeric string), not the `ben_…` handle |
| `beneficiary.identifiersMasked` | `"BSB 062-000 ••••5678"` | `"062-000 ••••5678"` |

Soft-deleted beneficiaries are still shown.

### 4.3 `POST /admin/fiat/ops/withdrawals/approve`

**Response:** two new shapes besides the normal `{ transactionId, reviewStatus: "APPROVED", status: "PROCESSING" }`:

```jsonc
// Provider unreachable / unclear — approval stands, payout resolved in the background
{ "transactionId": "4821", "reviewStatus": "APPROVED", "status": "PROCESSING", "dispatched": false,
  "message": "Approved. The payout could not be sent yet and will be resolved against the provider." }

// Provider refused — debit already returned to the customer
{ "transactionId": "4821", "reviewStatus": "APPROVED", "status": "REVERSED", "dispatched": false,
  "failureCode": "PROVIDER_REJECTED_422", "message": "Approved, but the provider refused the payout (…). The amount was returned to the user." }
```

| Field | Change |
|---|---|
| `status` | Can now be `REVERSED` |
| `failureCode` | **ADDED** (refused shape only) |
| `message` | **ADDED** (not-dispatched and refused shapes) |

Errors: `FIAT_PAYOUT_DESTINATION_UNAVAILABLE` is `404` (beneficiary deleted) or `422` (unlinked / unverified / cool-down) — was `422` only. `404` message is now `No withdrawal with transaction id <id>`.

### 4.4 `POST /admin/fiat/ops/withdrawals/reject`

`404` message is now `No withdrawal with transaction id <id>`. Body unchanged.

### 4.5 `GET /admin/fiat/ops/stuck/orders`

| Field / param | Before | Now |
|---|---|---|
| `orderId` param | Ignores every other filter | Ignores `status` and paging; **`type` still applies** |
| `tokenAmount` | `TokenAmountType` | **CHANGED** → raw base-units **string** |
| `agreedFiatAmount`, `settledFiatAmount` | `string` | Minor units (clarified) |
| `404` message | `No order with that id` | `Order <orderId> not found` |

### 4.6 `POST /admin/fiat/ops/stuck/orders/retry`

Response now depends on the case:

```jsonc
// Burn at TRANSFER_MISMATCH (unchanged shape)
{ "transactionId": "9931", "orderId": "9931", "orderStatus": "TRANSFER_SEEN", "txHash": "0x8f2c...e91a" }
// Burn at NEEDS_REVIEW — ADDED
{ "transactionId": "9931", "orderId": "9931", "orderStatus": "COMPLETED", "settledFiat": "149250" }
// Mint at NEEDS_REVIEW — ADDED
{ "orderId": "10442", "inspected": 1, "completed": 1, "reversed": 0, "stillPending": 0, "unresolvable": 0 }
```

| Field | Change |
|---|---|
| `settledFiat` | **ADDED** (burn `NEEDS_REVIEW` only) |
| `inspected`, `completed`, `reversed`, `stillPending`, `unresolvable` | **ADDED** (mint only) |
| `txHash` | Burn `TRANSFER_MISMATCH` only |

> ⚠️ **Known backend issue:** the request currently requires one of `correctedAddress` / `correctedAmount` (a body with neither → `400 correctedAddress should not be empty`), while a `NEEDS_REVIEW` retry refuses both with `409`. `NEEDS_REVIEW` retries therefore cannot be sent until the backend fix lands.

`404` message is now `Order <orderId> not found` (burn paths: `Burn order <orderId> not found`).

### 4.7 `POST /admin/fiat/ops/stuck/orders/close`

`404` message is now `Order <orderId> not found` (burn paths: `Burn order <orderId> not found`). Body unchanged.

---

## 5. Enum values that can now appear in responses

| Enum | Field | Change |
|---|---|---|
| `FIAT_ACCOUNT_STATUS` | `status` on accounts | **ADDED** `SUSPENDED`, `BLACKLISTED`, `FAILED`. Only `ACTIVE` allows money movement |
| `KYC_STATUS_AT_PROVIDER` | `kycStatus`, `corridors[].status` | **ADDED** `SUSPENDED` |
| `FIAT_ACCOUNT_OPENING_BLOCKER` | `userState.openAccountBlockers[]` | **NEW enum**: `CORRIDOR_UNAVAILABLE`, `ACCOUNT_ALREADY_OPEN`, `KYC_REQUIRED`, `LEGAL_NAME_NOT_VERIFIED`, `ACCOUNT_HOLDER_NAME_INVALID` |
| `FIAT_ACCOUNT_HOLDER_NAME_SOURCE` | `userState.accountHolderNameSource` | **NEW enum**: `ACCOUNT`, `VERIFIED_LEGAL_NAME` |
| `KYC_STATUS` | `identity.status` (`GET /fiat/kyc`) | **NEW enum**: `PENDING`, `APPROVED`, `REJECTED` |
| `KYC_VERIFIED_BY` | `verifiedBy` | **NEW enum**: `Admin`, `System`, `KYC Provider` (note the capital letters and the space) |
| `BENEFICIARY_VIEW` | `GET /fiat/beneficiary?view=` | **NEW enum**: `SUMMARY`, `DETAIL` |
| `BENEFICIARY_VERIFICATION_STATUS` | `verificationStatus` | `NAME_MATCHED` and `REJECTED` are **no longer set** by any flow; a provider refusal shows as `PENDING` with `usableFrom: null` |
| `FIAT_LIMIT_PERIOD` | limit `period` | `YEARLY` never reported / enforced |
| `FIAT_ADMIN_ACTION` | stuck-order `journey[].action` | **ADDED** `RETRY_BURN`, `RESOLVE_MINT`, `RETRY_MINT`, `RUN_SWEEP`, `RUN_RECONCILIATION`, `SYNC_PROVIDER_CATALOGUE`, `CREATE_CONFIG`, `UPDATE_CONFIG` |
| `FIAT_ADMIN_SUBJECT_TYPE` | audit subject | **ADDED** `MINT`, `CURRENCY`, `ACCOUNT_SCHEME`, `PROVIDER_LICENCE`, `PROVIDER_CAPABILITY`, `TOKEN_MAPPING`, `SYSTEM` |
