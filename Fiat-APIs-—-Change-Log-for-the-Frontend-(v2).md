# Fiat APIs — Change Log for the Frontend (v2)

> Only fiat APIs whose **request payload, response body, path or behaviour** changed are listed, plus the **new endpoints**. Any fiat route not listed here is unchanged since the previous change log. The complete, current reference for every endpoint is the **Fiat Rails — Frontend Integration Guide**.

**How to read the tables**

| Label | Meaning |
|---|---|
| **ADDED** | New field / value — was not there before |
| **CHANGED** | Same field, different type, format, rule or meaning |
| **DEPRECATED** | Still returned for now, will be removed — use the replacement |
| **NEW ENDPOINT** | Route that did not exist before |
| **BEHAVIOUR** | Same payload and response shape, but the API now behaves differently |
| ⚠️ **MANDATORY NEXT BUILD** | Accepted as **optional today** so the current app keeps working, but **required in the next backend build**. **Treat it as mandatory now** |

> **Nothing was removed or renamed** in this release — every change is additive or a rule change, so the current app keeps working. The only fields that *will* break an app that ignores them are the two marked ⚠️ below.

---

## ⚠️ Read first — fields that become mandatory in the next build

These fields are **optional in the current backend only so the existing app build does not break**. In the **next backend build they become required**, and a request without them will be rejected with `400 Bad Request`. Please integrate them **now, as if they were already mandatory**.

| API | Field | Today | Next build | What the FE must do now |
|---|---|---|---|---|
| `POST /fiat/accounts` | `defaultWalletInfo` | Optional | ✅ **Required** — missing → `400` | Collect the user's default wallet on the **Open account** screen and always send it |
| `POST /fiat/accounts` | `defaultTokenId` | Optional | ✅ **Required** — missing → `400` | Collect the AUDD token (chain) on the same screen and always send it |

Rules for the pair (already enforced today when they are sent):

- **Send both together.** One without the other → `422 FIAT_DEFAULT_WALLET_REQUIRED`.
- `defaultWalletInfo` is the same shape as `walletInfo` on mint/burn — exactly one of `evm` / `svm` — and must be **one of the user's own wallet addresses**.
- `defaultTokenId` is a token `id` from `GET /fiat/conversion/assets?currency=AUD&operation=MINT`.
- Wallet and token must be on the **same chain family** (EVM wallet + EVM token, Solana wallet + Solana token), else `422 FIAT_DEFAULT_ASSET_CHAIN_MISMATCH`.

```jsonc
// POST /fiat/accounts — send this from now on
{
  "currency": "AUD",
  "nickname": "Everyday AUD",
  "defaultWalletInfo": { "evm": "0x3a1b5c7d9e0f1a2b3c4d5e6f7a8b9c0d1e29f2c4" },   // ⚠️ mandatory next build
  "defaultTokenId": 42                                                          // ⚠️ mandatory next build
}
```

**Conditionally required — build it now as well:**

| API | Field | Required when | Today |
|---|---|---|---|
| `POST /fiat/burn/quote` | `withdrawalBeneficiaryRef` | The AUD holding rule is in `ENFORCE` **and** the user's account has **no default withdrawal account** — otherwise `422 FIAT_WITHDRAWAL_ACCOUNT_REQUIRED` | Ignored (the rule is seeded `OFF`). Send the user's choice on every burn quote so nothing breaks the day ops switch the rule on (§3.11) |

---

## Index

| # | API | Request changed | Response changed | FE action |
|---|---|---|---|---|
| **1** | **All fiat APIs** — new error codes, the AUD holding rule, new push notifications | — | ✔ | Must |
| **2** | **New endpoints** — `PUT /fiat/accounts/defaults` (user) · admin holding policies · admin stuck withdrawals · internal beneficiary status | NEW | NEW | Must (user) |
| 3.1 | `POST /fiat/kyc/session` | ✔ (`phoneNumber`, `dob` rules) | — | Must |
| 3.2 | `PUT /fiat/kyc/profile` | ✔ (same rules) | — | Must |
| 3.3 | `GET /fiat/currencies` | — | ✔ | Should |
| 3.4 | `POST /fiat/accounts` | ✔ ⚠️ **mandatory next build** | ✔ | **Must** |
| 3.5 | `GET /fiat/accounts` | — | ✔ | Must |
| 3.6 | `PUT /fiat/accounts/defaults` | **NEW ENDPOINT** | **NEW ENDPOINT** | Must |
| 3.7 | `DELETE /fiat/beneficiary` | — | ✔ (new error, behaviour) | Should |
| 3.8 | `DELETE /fiat/withdrawal/account` | — | ✔ (new error, behaviour) | Should |
| 3.9 | `POST /fiat/withdrawal/preview`, `POST /fiat/withdrawal` | — | — (behaviour) | Info |
| 3.10 | Deposits (no endpoint) | — | — (behaviour) | Info |
| 3.11 | `POST /fiat/burn/quote` | ✔ | ✔ | Must |
| 3.12 | `POST /fiat/burn` (execute) | — | ✔ | Should |
| 3.13 | `GET /fiat/transactions` | ✔ | ✔ | Should |
| 4 | Admin APIs — holding policies (new), stuck withdrawals (new), stuck orders (`/admin/fiat/ops/stuck/orders*`) | ✔ | ✔ | Admin FE |
| 5 | Enum values that can now appear in responses | — | ✔ | Must |
| 6 | Corrections to the previous change log | — | — | Info |

---

## 1. Changes that apply across the fiat APIs

### 1.1 New error codes

Same envelope as before — read the code with `message.split(':')[0]`.

| Code | HTTP | Returned by | Meaning | FE remedy |
|---|---|---|---|---|
| `FIAT_DEFAULT_WALLET_REQUIRED` | `422` | `POST /fiat/accounts`, `PUT /fiat/accounts/defaults` | `defaultWalletInfo` sent without `defaultTokenId`, or the other way round | Send both together |
| `FIAT_DEFAULT_ASSET_CHAIN_MISMATCH` | `422` | `POST /fiat/accounts`, `PUT /fiat/accounts/defaults` | Default wallet and default token are on different chain families | Pick a wallet and token on the same chain |
| `FIAT_BENEFICIARY_NOT_SELF_NOMINATED` | `422` | `PUT /fiat/accounts/defaults`, `POST /fiat/burn/quote` | The bank account is not the user's own (`relationship` ≠ `SELF_NOMINATED`) | Offer only the user's own accounts |
| `FIAT_WITHDRAWAL_ACCOUNT_REQUIRED` | `422` | `POST /fiat/burn/quote` (rule `ENFORCE` only) | No `withdrawalBeneficiaryRef` sent and no default withdrawal account | Ask the user to pick a bank account |
| `FIAT_BENEFICIARY_IN_USE` | `409` | `DELETE /fiat/beneficiary`, `DELETE /fiat/withdrawal/account` | A burn payout to this bank account is still being processed | "Try again once the payout has been made" |
| `FIAT_PROVIDER_SUBMISSION_REFUSED` | `409` | Admin stuck orders / stuck withdrawals | Resend or refund refused because it could duplicate money | Admin only (§4) |
| `FIAT_HOLDING_POLICY_INVALID` | `400` | Admin holding policies | Policy row fails validation | Admin only (§4.1) |
| `FIAT_HOLDING_POLICY_EXISTS` | `409` | Admin holding policies | A policy already exists for this provider + currency | Admin only (§4.1) |

**Existing codes on the new paths:**

| Code | Note |
|---|---|
| `FIAT_BENEFICIARY_NOT_LINKED` | **`422`** on `PUT /fiat/accounts/defaults` and `POST /fiat/burn/quote` (it stays **`406`** on the withdrawal routes) |
| `FIAT_BENEFICIARY_NOT_VERIFIED` | Also on `PUT /fiat/accounts/defaults` and `POST /fiat/burn/quote` |
| `FIAT_BENEFICIARY_IN_COOLDOWN` | Also on `POST /fiat/burn/quote` — a burn payout needs an account usable **now** |
| `FIAT_COUNTERPARTY_RULE_VIOLATION` | Also on `PUT /fiat/accounts/defaults` / `POST /fiat/burn/quote` when the bank account is deposit-only (`CREDIT_SOURCE`) or in another currency |

### 1.2 New concept — the AUD holding rule

AUD is not meant to sit in the virtual account indefinitely. Ops now configure a **holding policy** per corridor (admin §4.1):

- A positive balance may stay for a **window** (seed: **12 hours**). The user is reminded before it ends (seed: 6 h, 1 h and 15 min before).
- At the end of the window the platform **converts the balance to AUDD in the user's default wallet** (a `MINT` with `initiator: AUTO_HOLDING`). If the default wallet is not set / not active, it **withdraws to the user's default bank account** instead (a `WITHDRAWAL` with `initiator: AUTO_HOLDING`). If neither works, the money **stays in the account, fully usable**, and the user is told to act. Nothing is ever frozen.
- While the rule is enforced, a **burn's AUD is paid straight out to a bank account** chosen on the burn quote (a `WITHDRAWAL` with `initiator: AUTO_BURN_PAYOUT`).

The policy's **`enforcementMode`** decides what the app sees:

| Mode | What the app sees |
|---|---|
| `OFF` (**seeded state today**) / `SHADOW` | Nothing — `holding: null` on accounts, no `settlement` on burns, no reminders |
| `NOTIFY_ONLY` | The `holding` block and `HOLDING_REMINDER` pushes. Nothing is moved automatically |
| `ENFORCE` | Everything: automatic conversion / fallback withdrawal, burn payout (`settlement`), and `withdrawalBeneficiaryRef` becomes required on the burn quote when there is no default |

> Because ops can switch the mode at any time, **build all of it now** — every new field below is additive and simply absent / `null` while the rule is off.

Where it shows up in the API:

| API | What is new |
|---|---|
| `POST /fiat/accounts` | `defaultWalletInfo` / `defaultTokenId` ⚠️ (§3.4) |
| `PUT /fiat/accounts/defaults` | New endpoint to change the defaults and set the default bank account (§3.6) |
| `GET /fiat/accounts`, `POST /fiat/accounts` | `defaults` and `holding` blocks (§3.4, §3.5) |
| `POST /fiat/burn/quote`, `POST /fiat/burn` | `withdrawalBeneficiaryRef` and `settlement` (§3.11, §3.12) |
| `GET /fiat/transactions` | `initiator` filter and field (§3.13) |
| Push / in-app notifications | New events (§1.3) |

### 1.3 New push / in-app notification events

Same delivery as before: an FCM push **and** an in-app notification row, each carrying only `title` and `content` (no data fields). On arrival, refresh `GET /fiat/accounts` / `GET /fiat/transactions`.

| Event | Example titles | When |
|---|---|---|
| `HOLDING_REMINDER` | "Your AUD will be converted soon" · "Action needed before your AUD is moved" | At each reminder offset before the automatic conversion |
| `HOLDING_ACTION_NEEDED` | "Action needed" · "Add a default wallet" · "Your wallet is not active" · "We couldn't convert your AUD" · "Balance too small to convert" | The platform cannot convert the held balance by itself. Urgent |
| `ACCOUNT_DEFAULTS_CHANGED` | "Automatic conversion settings changed" · "Default bank account removed" | Default wallet / token / bank account saved or cleared (also when the default bank account is deleted or unlinked) |
| `VIRTUAL_ACCOUNT_STATUS_CHANGED` | "AUD account active" · "… unavailable" · "… locked" · "… suspended" · "… blocked" · "… not set up" · "… closed" | The virtual account's status changed |
| `WITHDRAWAL_ACCOUNT_STATUS_CHANGED` | "Bank account verified" · "Bank account unavailable" · "Bank account not verified" | A bank account was verified at the provider, or stopped being usable |

**CHANGED — wording of existing events for automatic transactions.** When the platform starts a transaction (`initiator` `AUTO_HOLDING` / `AUTO_BURN_PAYOUT`), the existing `MINT_*` / `WITHDRAWAL_*` / `BURN_COMPLETED` events are sent with their own titles, e.g. "Automatic conversion started / completed / unsuccessful", "Automatic withdrawal completed", "Payout under review / completed / unsuccessful / returned". Same event names, same payload.

**BEHAVIOUR —** `DEPOSIT_SENDER_NOT_ALLOWED` is **no longer sent** while the deposit counterparty rule is switched off (§3.10).

---

## 2. New endpoints

| Endpoint | Who | Purpose | Details |
|---|---|---|---|
| `PUT /fiat/accounts/defaults` | **User app** | Set / change the default wallet + token and the default bank account | §3.6 |
| `GET` / `POST` / `PUT /admin/fiat/config/holding/policies` | Admin (`FIAT-ADMIN`) | Configure the AUD holding rule | §4.1 |
| `GET /admin/fiat/ops/stuck/withdrawals` | Admin (`FIAT-OPS` or `FIAT-ADMIN`) | Withdrawals that never got a provider payout reference | §4.2 |
| `POST /admin/fiat/ops/stuck/withdrawals/retry` | Admin (`FIAT-OPS` or `FIAT-ADMIN`) | Resend a stuck payout to the provider | §4.2 |
| `POST /admin/fiat/ops/stuck/withdrawals/close` | Admin (`FIAT-OPS` or `FIAT-ADMIN`) | Refund a stuck payout | §4.2 |
| `GET /fiat/internal/provider/beneficiary-status` | **Not for the FE** — server-to-server (`sahal-transactions-consumer`) | A withdrawal account's live status at the provider | Guide §10.3 |

No path was renamed or removed, and nothing new was deprecated.

---

## 3. User APIs

### 3.1 `POST /fiat/kyc/session`

**Request:**

| Field | Before | Now |
|---|---|---|
| `phoneNumber` | Any valid international number with leading `+`; stored as sent | **CHANGED** — a number **with its international country prefix, any country**. Spaces, hyphens, dots and brackets are **accepted and stripped**, and the number is **normalised to E.164** before it is stored and sent to the provider (`+61 412 345 678` → `+61412345678`). Validated against the rules of the country the prefix names |
| `dob` | `YYYY-MM-DD`, **after `1950-12-31`** and before today | **CHANGED** — `YYYY-MM-DD`, must be a **real calendar date** (`1990-02-30` is refused), and the applicant must be **18 to 110 years old** today. The 1950 floor is **gone** (older users are now accepted) and **under-18s are now refused** |

**Validation messages (`400`, inside the `message` array):**

| Field | Before | Now |
|---|---|---|
| `phoneNumber` | `phoneNumber must be a valid phone number` | `phoneNumber must be a valid phone number with country code` |
| `dob` | `dob must be a valid date in YYYY-MM-DD format` · `dob must be after 1950-12-31` · `dob must be before today` | `dob must be a valid date in YYYY-MM-DD format, for example 1990-06-15` · `dob 1990-02-30 is not a real calendar date. …` · `dob 2027-01-01 is in the future. Accepted dates of birth are from <from> to <to> (inclusive).` · `dob 2010-05-01 makes you 16 years old. You must be at least 18 years old to complete verification. Accepted dates of birth are from <from> to <to> (inclusive).` · `dob 1900-01-01 makes you 126 years old, which is above the maximum of 110 years. Please check the year. …` |

> **FE action:** set the date picker to **max = today − 18 years** and **min = today − 111 years + 1 day**, drop the 1950 limit, and show the server's `dob` message as-is (it names the accepted range). Phone input can keep the user's formatting.

**Response:** unchanged. `GET /fiat/kyc?view=STATUS` → `identity.phoneNumber` will now come back in E.164 for numbers saved from this release on.

### 3.2 `PUT /fiat/kyc/profile`

**Request:** `phoneNumber` and `dob`, when sent, follow **exactly the same new rules** as §3.1. Nothing else changed. **Response:** unchanged.

### 3.3 `GET /fiat/currencies`

**Request:** unchanged.

**Response:**

| Field | Before | Now |
|---|---|---|
| `userState.accountHolderNameValid` | `boolean` | **CHANGED** → `boolean \| null`. **`null`** when there is no verified legal name yet (nothing to check — neither valid nor invalid). Do not treat `null` as `false` |
| `schemes[].identifierShape` (`AU_BSB`) | `bsb` pattern `^[0-9]{3}-[0-9]{3}$` | **CHANGED** (seed configuration) → `^[0-9]{3}-?[0-9]{3}$` — the hyphen is optional, so `062000` and `062-000` both pass a form built from the schema. The server stores `062-000` either way |
| `depositInstructions` | — | **BEHAVIOUR** — same text, but the rule it describes is not enforced any more (§3.10) |

### 3.4 `POST /fiat/accounts` (open account)

**Request:**

| Field | Before | Now |
|---|---|---|
| `defaultWalletInfo` | — | **ADDED** — ⚠️ **MANDATORY NEXT BUILD** (optional today). The wallet held AUD is converted to. `{ "evm": "…" }` or `{ "svm": "…" }`; must be one of the user's own addresses |
| `defaultTokenId` | — | **ADDED** — ⚠️ **MANDATORY NEXT BUILD** (optional today). The AUDD token id (`GET /fiat/conversion/assets?operation=MINT`). Same chain family as `defaultWalletInfo` |

> Validated **before** anything is created at the provider. If the user already has an `ACTIVE` account, defaults sent with the request are saved **only if that account has none yet** — use `PUT /fiat/accounts/defaults` (§3.6) to change them.

**Response:**

| Field | Before | Now |
|---|---|---|
| `status` | `ACTIVE`, or `PENDING` | **CHANGED** — follows the provider's status: `ACTIVE`, `PENDING`, **or** `FROZEN` / `SUSPENDED` / `BLACKLISTED` / `FAILED` when the provider refused the account |
| `rails` | Always issued | **CHANGED** — **`[]`** for a `FROZEN` / `SUSPENDED` / `BLACKLISTED` / `FAILED` account (the provider will not issue a BSB), and possibly for a `PENDING` one |
| `rails[].identifiers` | — | **ADDED** — decrypted bank coordinates, e.g. `{ "bsb": "252000", "accountNumber": "10024417" }` (owner only — same value as `view=RAIL_INSTRUCTIONS`) |
| `rails[].depositInstructions` | — | **ADDED** — the deposit sentence |
| `rails[].shareText` | — | **ADDED** — `"BSB: 252000\nACCOUNT NO: 10024417\nACCOUNT NAME: Jane Citizen"` |
| `rails[].instructions` | — | **ADDED + DEPRECATED** — mirror of `depositInstructions`; do not use |
| `defaults` | — | **ADDED** — the default wallet, token and bank account, with readiness (shape below) |
| `holding` | — | **ADDED** — the AUD holding clock; **`null` while the rule is `OFF`/`SHADOW`** (shape below) |

```jsonc
// Before
{ "accountRef": "acc_7Kd92mQxAb3Z", "currency": "AUD", "status": "ACTIVE", "availableBalance": {…}, …,
  "rails": [ { "railId": "4021", "scheme": "AU_BSB", "identifiersMasked": "252000 ••••4417", "accountHolderName": "Jane Citizen",
               "bankName": "BANKING_CIRCLE", "isPrimary": true, "status": "ACTIVE" } ],
  "fiatPrice": {…} }

// Now
{ "accountRef": "acc_7Kd92mQxAb3Z", "currency": "AUD", "status": "ACTIVE", "availableBalance": {…}, …,
  "rails": [ { "railId": "4021", "scheme": "AU_BSB", "identifiersMasked": "252000 ••••4417", "accountHolderName": "Jane Citizen",
               "bankName": "BANKING_CIRCLE", "isPrimary": true, "status": "ACTIVE",
               "identifiers": { "bsb": "252000", "accountNumber": "10024417" },                       // ADDED
               "depositInstructions": "Transfers from any account are accepted.",                    // ADDED
               "shareText": "BSB: 252000\nACCOUNT NO: 10024417\nACCOUNT NAME: Jane Citizen" } ],     // ADDED
  "fiatPrice": {…},
  "defaults": {                                                                                     // ADDED
    "status": "PENDING_PROVIDER",
    "wallet": { "maskedAddress": "0x3a1...9f2c4", "chainName": "Polygon", "address": "0x3a1b…f2c4", "blockChain": 966,
                "chainId": "137", "chainType": "EVM", "status": "PENDING_PROVIDER" },
    "token":  { "tokenId": 42, "name": "AUDD", "symbol": "AUDD", "chainName": "Polygon", "blockChain": 966, "chainId": "137",
                "chainType": "EVM", "decimals": 6, "address": "0x4cce…6d7e", "logoURI": "https://…/audd.png" },
    "withdrawalAccount": null,
    "updatedAt": "2026-10-06T02:15:00.000Z" },
  "holding": null }                                                                                 // ADDED
```

**`defaults` block (ADDED)**

| Field | Type | Meaning |
|---|---|---|
| `status` | `FIAT_DEFAULT_STATUS` | Can the default **wallet + token** be converted to right now: `NOT_SET` · `PENDING_PROVIDER` · `ACTIVE` · `NEEDS_ATTENTION` |
| `wallet` | `object \| null` | `{ maskedAddress, chainName, address, blockChain, chainId, chainType, status }` — `null` until set |
| `token` | `object \| null` | `{ tokenId, name, symbol, chainName, blockChain, chainId, chainType, decimals, address, logoURI }` — `null` until set |
| `withdrawalAccount` | `object \| null` | `{ status, verificationStatus, beneficiaryRef, holderName, identifiersMasked, bankName, usableFrom }` — the default bank account, `null` until set with §3.6 |
| `updatedAt` | `ISO date \| null` | Last change |

**`holding` block (ADDED — `null` unless the rule is `NOTIFY_ONLY` or `ENFORCE`)**

```jsonc
"holding": { "mode": "ENFORCE", "state": "RUNNING", "windowSeconds": 43200, "windowLabel": "12 hours",
             "since": "2026-10-08T22:00:00.000Z", "deadlineAt": "2026-10-09T10:00:00.000Z", "autoActionAt": "2026-10-09T10:00:00.000Z",
             "secondsLeft": 25200, "timeLeftLabel": "7 hours",
             "reminders": [ { "offsetSeconds": 21600, "label": "6 hours before", "at": "2026-10-09T04:00:00.000Z" } ],
             "belowMinimum": false,
             "destination": { "maskedAddress": "0x3a1...9f2c4", "chainName": "Polygon", "tokenName": "AUDD", "tokenSymbol": "AUDD" } }
```

| Field | Meaning |
|---|---|
| `mode` | `NOTIFY_ONLY` (reminders only) \| `ENFORCE` |
| `state` | `NONE` · `RUNNING` · `IN_PROGRESS` · `ACTION_NEEDED` — show a call to action on `ACTION_NEEDED` |
| `windowSeconds` / `windowLabel` | How long AUD may stay |
| `since` / `deadlineAt` / `autoActionAt` | Clock start / end of window / when the platform acts (`null` when `state` is `NONE`) |
| `secondsLeft` / `timeLeftLabel` | Time to `autoActionAt` — label rounded down (`"7 hours"`, `"25 minutes"`) |
| `reminders[]` | `{ offsetSeconds, label, at }` per reminder |
| `belowMinimum` | `true` = too small to convert automatically; no clock runs |
| `destination` | Where it will be converted to, or `null` when no default wallet + token |

**BEHAVIOUR:**
- An account the provider has not finished (provider error, or not activated yet) is now **completed by a background job** — rails appear and the status moves without the user tapping again, and the user gets a `VIRTUAL_ACCOUNT_STATUS_CHANGED` push. A `503 FIAT_PROVIDER_UNAVAILABLE` no longer means "nothing was created": re-read `GET /fiat/accounts` and show "Opening account" while `PENDING`.
- The open response already carries the decoded account details, so the follow-up `GET /fiat/accounts?view=RAIL_INSTRUCTIONS` call after opening is **no longer needed**.

**New errors:** `422 FIAT_DEFAULT_WALLET_REQUIRED` · `422 FIAT_DEFAULT_ASSET_CHAIN_MISMATCH` · `422 FIAT_ADDRESS_NOT_OWNED` (`defaultWalletInfo` is not the user's address) · `406 FIAT_CORRIDOR_UNAVAILABLE: no mintable token <id> for AUD` · `406 FIAT_CHAIN_NOT_SUPPORTED`.

### 3.5 `GET /fiat/accounts`

**Request:** unchanged.

**`view=SUMMARY` (default):**

| Field | Before | Now |
|---|---|---|
| `accounts[].defaults` | — | **ADDED** — same block as §3.4 |
| `accounts[].holding` | — | **ADDED** — same block as §3.4 (`null` while the rule is off) |

**`view=WITH_RAILS`:**

| Field | Before | Now |
|---|---|---|
| `accounts[].defaults`, `accounts[].holding` | — | **ADDED** (as `SUMMARY`) |
| `accounts[].rails[].identifiers` | — | **ADDED** — decrypted, owner only |
| `accounts[].rails[].depositInstructions` | — | **ADDED** |
| `accounts[].rails[].shareText` | — | **ADDED** |
| `accounts[].rails[].instructions` | — | **ADDED + DEPRECATED** — mirror of `depositInstructions` |

> **FE action:** the "Your account details" screen can read BSB / account number / `shareText` straight from `WITH_RAILS` — no extra `RAIL_INSTRUCTIONS` call per rail. A rail that cannot be decrypted is returned masked only (as before), so keep the `RAIL_INSTRUCTIONS` fallback.

**`view=RAIL_INSTRUCTIONS`:** unchanged.

### 3.6 `PUT /fiat/accounts/defaults` — NEW ENDPOINT

Sets the holding rule's destinations for one account: the **wallet + AUDD token** a held balance is converted to, and the **default bank account** burn proceeds (and the holding fallback) are paid out to.

**Headers:** `Authorization` · `signature` + `messageKey` from `POST /user/auth/message` with **`purpose: "fiat_account_policy"`** (the same purpose as `PUT /fiat/accounts`). No `IdempotencyKey`.

**Request:**

| Field | Type | Required | Description |
|---|---|---|---|
| `accountRef` | `string` | ✅ | `acc_…`; the account must be `ACTIVE` |
| `defaultWalletInfo` | `object` | ❌ | User's own wallet, `{ "evm": "…" }` / `{ "svm": "…" }` |
| `defaultTokenId` | `number` | ❌ | AUDD token id (mint-enabled) |
| `defaultBeneficiaryRef` | `string \| null` | ❌ | `ben_…` handle **only** (numeric ids refused). `null` **clears** it |

- **Partial update** — a field left out keeps its value; at least one of the three must be sent (`400 Nothing to update…`).
- Wallet and token are validated **as a pair against what is stored** — sending only `defaultTokenId` re-checks the stored wallet.
- The bank account must be the user's **own** (`SELF_NOMINATED`), `VERIFIED`, payable, **linked to this account** (`POST /fiat/withdrawal/account`) and in the same currency. A cool-down is allowed here.
- A real change sends the user an `ACCOUNT_DEFAULTS_CHANGED` push and starts registering a new wallet with the provider (so `wallet.status` is usually `PENDING_PROVIDER` at first).

```jsonc
// Request
{ "accountRef": "acc_7Kd92mQxAb3Z",
  "defaultWalletInfo": { "evm": "0x3a1b5c7d9e0f1a2b3c4d5e6f7a8b9c0d1e29f2c4" }, "defaultTokenId": 42,
  "defaultBeneficiaryRef": "ben_Q4m8ZtP2WxLc" }

// Response 200
{ "message": "Success",
  "data": { "accountRef": "acc_7Kd92mQxAb3Z",
            "defaults": { "status": "PENDING_PROVIDER", "wallet": {…}, "token": {…},
                          "withdrawalAccount": { "status": "ACTIVE", "verificationStatus": "VERIFIED", "beneficiaryRef": "ben_Q4m8ZtP2WxLc",
                                                 "holderName": "Jane Citizen", "identifiersMasked": "062-000 ••••5678",
                                                 "bankName": "Commonwealth Bank", "usableFrom": null },
                          "updatedAt": "2026-10-06T02:15:00.000Z" } },
  "status": 200 }
```

**Errors:** `400` (nothing to update, bad `defaultBeneficiaryRef` format, wallet shape) · `401` signature · `404 Fiat account <ref> not found` / `Beneficiary <ref> not found` · `406 FIAT_CORRIDOR_UNAVAILABLE` / `FIAT_CHAIN_NOT_SUPPORTED` · `409 FIAT_ACCOUNT_NOT_ACTIVE` · `422 FIAT_DEFAULT_WALLET_REQUIRED` / `FIAT_DEFAULT_ASSET_CHAIN_MISMATCH` / `FIAT_ADDRESS_NOT_OWNED` / `FIAT_BENEFICIARY_NOT_SELF_NOMINATED` / `FIAT_BENEFICIARY_NOT_VERIFIED` / `FIAT_BENEFICIARY_NOT_LINKED` / `FIAT_COUNTERPARTY_RULE_VIOLATION`.

### 3.7 `DELETE /fiat/beneficiary`

**Request:** unchanged. **Response:** unchanged (`data: {}`).

| | Before | Now |
|---|---|---|
| New error | — | **ADDED** `409 FIAT_BENEFICIARY_IN_USE` — a burn payout to this bank account is still pending |
| Default bank account | — | **BEHAVIOUR** — if the deleted account was a virtual account's default withdrawal account, that default is **cleared** and the user gets an `ACCOUNT_DEFAULTS_CHANGED` push ("Default bank account removed"). Refresh `GET /fiat/accounts` |

### 3.8 `DELETE /fiat/withdrawal/account`

**Request:** unchanged. **Response:** unchanged (`data: {}`). Same two changes as §3.7: **ADDED** `409 FIAT_BENEFICIARY_IN_USE`, and unlinking the default withdrawal account **clears** the default (+ push).

### 3.9 `POST /fiat/withdrawal/preview` · `POST /fiat/withdrawal`

Payload and response shapes unchanged.

| | Before | Now |
|---|---|---|
| `reviewRequired` / review hold | Seed threshold `AUD: "1000"` = **A$10.00** | **BEHAVIOUR** — the seed threshold is now `AUD: "100000000"` = **A$1,000,000.00**, so normal payouts are not held for review. It is ops configuration: **branch on `reviewRequired` / `status: AWAITING_APPROVAL`, never on an amount** |

> Automatic withdrawals made by the platform (`initiator` `AUTO_HOLDING` / `AUTO_BURN_PAYOUT`) are ordinary `WITHDRAWAL` transactions and show up in `GET /fiat/transactions` and in `pendingOut` like any other.

### 3.10 Deposits (no endpoint) — BEHAVIOUR

| | Before | Now |
|---|---|---|
| Deposit counterparty rule | Under `REGISTERED_SELF`, a deposit from an unregistered / differently-named account was held and returned | **Switched off** — deposits from **any** sending account are credited |
| `DEPOSIT_SENDER_NOT_ALLOWED` push | Sent for a refused sender | Not sent while the rule is off |
| `depositInstructions` text | "Only transfers from a bank account registered in your own name will be accepted. Anything else is returned to the sender." | **Unchanged text** — still worded from the configured AUD rule (`REGISTERED_SELF`). Render it as returned; the backend will change the wording when the rule is switched back on |

### 3.11 `POST /fiat/burn/quote`

**Request:**

| Field | Before | Now |
|---|---|---|
| `withdrawalBeneficiaryRef` | — | **ADDED** `string` (`ben_…`), optional. The bank account the AUD is paid out to once the burn settles; overrides the account's default for this burn. **Required while the holding rule is `ENFORCE` and the account has no default withdrawal account.** Ignored in every other mode |

**Response:**

| Field | Before | Now |
|---|---|---|
| `settlement` | — | **ADDED** — **only while the holding rule is `ENFORCE`**: `{ "mode": "AUTO_WITHDRAWAL", "withdrawalAccount": { beneficiaryRef, holderName, identifiersMasked, bankName, source } }`. `source` = `REQUEST` (named on this quote) \| `DEFAULT` (the account's default) |

```jsonc
// Now — added at the end of the quote (ENFORCE only)
"settlement": { "mode": "AUTO_WITHDRAWAL",
                "withdrawalAccount": { "beneficiaryRef": "ben_Q4m8ZtP2WxLc", "holderName": "Jane Citizen",
                                       "identifiersMasked": "062-000 ••••5678", "bankName": "Commonwealth Bank", "source": "REQUEST" } }
```

**New errors (`ENFORCE` only):** `422 FIAT_WITHDRAWAL_ACCOUNT_REQUIRED` · `422 FIAT_BENEFICIARY_NOT_SELF_NOMINATED` · `422 FIAT_BENEFICIARY_NOT_VERIFIED` · `422 FIAT_BENEFICIARY_NOT_LINKED` · `422 FIAT_BENEFICIARY_IN_COOLDOWN` (the account must be usable **now**) · `422 FIAT_COUNTERPARTY_RULE_VIOLATION` · `404 Beneficiary <ref> not found`.

> **FE action:** add a "Pay out to" picker on the burn screen (the user's own, verified, linked accounts from `GET /fiat/beneficiary?asPayoutAccounts=true`, pre-selected with `defaults.withdrawalAccount`), send it on every quote, and show `settlement.withdrawalAccount` on the confirmation when present.

### 3.12 `POST /fiat/burn` (execute)

**Request:** unchanged.

**Response:**

| Field | Before | Now |
|---|---|---|
| `settlement` | — | **ADDED** — same shape as on the quote, present only when the quote carried one. The bank account is **frozen onto the order** here; changing the default later does not redirect this burn. When the burn completes, the payout appears as a separate `WITHDRAWAL` with `initiator: AUTO_BURN_PAYOUT` |

### 3.13 `GET /fiat/transactions`

**Request:**

| Param | Before | Now |
|---|---|---|
| `initiator` | — | **ADDED** `FIAT_TRANSACTION_INITIATOR`, optional, **`view=LIST` only** — `USER` \| `AUTO_HOLDING` \| `AUTO_BURN_PAYOUT`. Ignored by `MERGED` |

**Response:**

| Field | View | Before | Now |
|---|---|---|---|
| `initiator` | `LIST` rows, `DETAIL` | — | **ADDED** — who started it: `USER` (default; every older row) · `AUTO_HOLDING` (automatic conversion of a held balance, or its fallback withdrawal) · `AUTO_BURN_PAYOUT` (automatic payout of a burn). Not on `MERGED` rows |

> **FE action:** label automatic rows in the history ("Automatic conversion", "Burn payout") so users understand money they did not move themselves.

---

## 4. Admin APIs

### 4.1 `/admin/fiat/config/holding/policies` — NEW ENDPOINTS (`FIAT-ADMIN`)

`GET` (list / one by `id`) · `POST` (create) · `PUT` (update). **One policy per provider + currency.**

| Field | `POST` | `PUT` | Notes |
|---|---|---|---|
| `id` | — | ✅ | |
| `reason` | ✅ | ✅ | 3–500 chars, audited |
| `providerId`, `currencyId` | ✅ | — | |
| `holdingWindowSeconds` | ✅ | ❌ | 120 s – 30 days |
| `autoActionLeadSeconds`, `reminderOffsetsSeconds[]`, `reminderBufferSeconds`, `minAutoAmount`, `maxAutoAttempts`, `retryBackoffSeconds`, `noticeAfterChangeSeconds`, `fallbackDelaySeconds`, `overdueReportAfterSeconds`, `enforcementMode`, `isEnabled` | ❌ | ❌ | Defaults: lead `0`, reminders `[]`, buffer `300`, min `null`, attempts `5`, backoff `300`, notice `3600`, fallback `3600`, overdue `3600`, mode **`OFF`**, enabled `true` |
| `dryRun` | — | ❌ | Preview without saving |

- **Write response** is `{ policy, adjustments, dryRun }` (not the bare row like other config resources). `policy` carries read-only `windowLabel`, `actionDelayLabel`, `reminderLabels`. `adjustments[]` = `{ field, from, to, reason }` for stored fields changed on your behalf.
- `GET` → `{ holdingPolicies: [...], totalCount }`; filters `id`, `providerId`, `currencyId`, `enforcementMode`, `isEnabled`, paging.
- Errors: `400 FIAT_HOLDING_POLICY_INVALID: …` · `404 fiat_provider / fiat_currency / fiat_holding_policy <id> not found` · `409 FIAT_HOLDING_POLICY_EXISTS: …`.
- ⚠️ Moving `enforcementMode` away from `ENFORCE` marks waiting burn payouts as skipped (that AUD stays in the users' accounts).

### 4.2 `/admin/fiat/ops/stuck/withdrawals` — NEW ENDPOINTS (`FIAT-OPS` or `FIAT-ADMIN`)

Withdrawals that were debited, are still `PROCESSING`, and **never got a provider payout reference**, which the sweeper escalated (its at-most-two automatic resends are spent, or a resend could not be proven safe).

| Route | Body / query | Response |
|---|---|---|
| `GET /admin/fiat/ops/stuck/withdrawals` | `transactionId?`, `pageNum`, `pageSize` | `{ cases: [ { transactionId, reference, status, reviewStatus, userAccountId, currency, grossAmount, netAmount, providerPayoutRef, submission, createdAt, updatedAt } ], totalCount }` |
| `POST /admin/fiat/ops/stuck/withdrawals/retry` | `{ transactionId, reason, confirmNotAtProvider? }` | `{ transactionId, outcome, reason? }` — `outcome`: `ACCEPTED` · `NOT_SENT` · `OUTCOME_UNKNOWN` · `REVERSED` (refunded) · `REFUSED` · `PRECONDITION_FAILED` |
| `POST /admin/fiat/ops/stuck/withdrawals/close` | `{ transactionId, reason, confirmNotAtProvider? }` | `{ transactionId, status: "REVERSED", refunded: true }` |

Errors: `409 FIAT_PROVIDER_SUBMISSION_REFUSED` · `409 FIAT_STUCK_ORDER_NOT_OPEN` · `404 No withdrawal with transaction id <id>`.

> **`confirmNotAtProvider`** is the operator's statement — after checking the provider's own records — that the previous attempt did **not** reach the provider. Required whenever the last attempt's outcome is unknown; resending or refunding without that check can pay the customer twice.

### 4.3 `GET /admin/fiat/ops/stuck/orders`

| Field | Before | Now |
|---|---|---|
| `cases[].submission` | — | **ADDED** — the provider-submission journal: `{ operation, state, idempotencyKey, attempts, autoRetries, adminRetries, version, lastTrigger, lastAttemptAt, lastOutcomeAt, lastError, providerRefs?, escalated, escalationReason, escalatedAt }`, or `null` for an order recorded before the journal existed. Read `state` before retrying or closing (`OUTCOME_UNKNOWN` ⇒ check the provider and send `confirmNotAtProvider`) |

### 4.4 `POST /admin/fiat/ops/stuck/orders/retry`

**Request:**

| Field | Before | Now |
|---|---|---|
| `correctedAddress` / `correctedAmount` | One of the two **required** by validation (body with neither → `400 correctedAddress should not be empty`) — the "known backend issue" in the previous change log | **CHANGED — fixed.** Both optional. `NEEDS_REVIEW` retries (burn settle, mint re-ask) can now be sent |
| `processOnProvider` | — | **ADDED** `boolean`, default `false`. **Mint at `NEEDS_REVIEW` only:** resend the mint to the provider with its stored idempotency key instead of only re-asking it. Refused on a burn at `NEEDS_REVIEW` (`409`) |
| `confirmNotAtProvider` | — | **ADDED** `boolean`, default `false`. Required to resend a mint or burn whose last attempt may have reached the provider (including a burn the sweeper escalated to `TRANSFER_MISMATCH` because its sell's outcome is unknown) |

**Response:** **ADDED** shape for `processOnProvider`: `{ "orderId": "10442", "processOnProvider": true, "outcome": "ACCEPTED" | "NOT_SENT" | "OUTCOME_UNKNOWN" | "REVERSED" | "REFUSED" | "PRECONDITION_FAILED", "reason"?: "…" }`. When nothing could be sent (`REFUSED` / `PRECONDITION_FAILED`) the order goes back to `NEEDS_REVIEW`. Other shapes unchanged.

**New errors:** `409 FIAT_PROVIDER_SUBMISSION_REFUSED: <why>` · `409 processOnProvider does not apply to a burn settlement review — the provider already holds this burn`.

### 4.5 `POST /admin/fiat/ops/stuck/orders/close`

| Field | Before | Now |
|---|---|---|
| `confirmNotAtProvider` | — | **ADDED** `boolean`, default `false`. **Mint with no provider reference only** — required when its last attempt's outcome is unknown (closing refunds the customer) |

**BEHAVIOUR:** close now consults the submission journal — nothing is closed while a submission is in flight, and a mint the provider already **accepted** is never refunded (retry it without `processOnProvider` to record the reference). **New error:** `409 FIAT_PROVIDER_SUBMISSION_REFUSED`. Response unchanged.

---

## 5. Enum values that can now appear in responses

| Enum | Field | Change |
|---|---|---|
| `FIAT_TRANSACTION_INITIATOR` | `initiator` (`GET /fiat/transactions`) | **NEW enum**: `USER`, `AUTO_HOLDING`, `AUTO_BURN_PAYOUT` |
| `FIAT_HOLDING_ENFORCEMENT_MODE` | `holding.mode`; admin `enforcementMode` | **NEW enum**: `OFF`, `SHADOW`, `NOTIFY_ONLY`, `ENFORCE` (the app only ever sees `NOTIFY_ONLY` / `ENFORCE` — otherwise `holding` is `null`) |
| `FIAT_HOLDING_STATE` | `holding.state` | **NEW enum**: `NONE`, `RUNNING`, `IN_PROGRESS`, `ACTION_NEEDED` |
| `FIAT_DEFAULT_STATUS` | `defaults.status`, `defaults.wallet.status`, `defaults.withdrawalAccount.status` | **NEW enum**: `NOT_SET`, `PENDING_PROVIDER`, `ACTIVE`, `NEEDS_ATTENTION` |
| `settlement.mode` / `settlement.withdrawalAccount.source` | burn quote / execute | **NEW values**: `AUTO_WITHDRAWAL` / `REQUEST`, `DEFAULT` |
| `FIAT_ACCOUNT_STATUS` | `status` on `POST /fiat/accounts` | `FROZEN`, `SUSPENDED`, `BLACKLISTED`, `FAILED` can now come back **from account opening itself** (not only later, by webhook) |
| `FIAT_NOTIFICATION_EVENT` | push / in-app | **ADDED** `HOLDING_REMINDER`, `HOLDING_ACTION_NEEDED`, `ACCOUNT_DEFAULTS_CHANGED`, `VIRTUAL_ACCOUNT_STATUS_CHANGED`, `WITHDRAWAL_ACCOUNT_STATUS_CHANGED` |
| `FIAT_ERROR_CODE` | error `message` | **ADDED** 8 codes — see §1.1 |
| `PROVIDER_SUBMISSION_OPERATION` / `_STATE` / `_TRIGGER` | admin `submission.*` | **NEW**: `MINT`, `PAYOUT`, `BURN` / `PENDING`, `IN_FLIGHT`, `NOT_SENT`, `OUTCOME_UNKNOWN`, `ACCEPTED`, `REJECTED` / `INITIAL`, `AUTO_RETRY`, `ADMIN_RETRY` |
| `RECONCILIATION_BREAK_TYPE` | admin | **ADDED** `HOLDING_OVERDUE`, `HOLDING_CLOCK_MISMATCH`, `SUSPENSE_AGED` |
| `FIAT_ADMIN_SUBJECT_TYPE` | audit trail | **ADDED** `HOLDING_POLICY` |

---

## 6. Corrections to the previous change log

| Previous change log said | Correct |
|---|---|
| §2 / §3.8 — `PUT /fiat/kyc/session` is "disabled — returns `404`" | The route is still deployed, marked **deprecated**. For AUD every call is refused: `404 Verification session not found`, or `406 This provider collects KYC in its own hosted flow; there is nothing to submit here`. **No FE change** — keep not calling it |
| §3.17 — review threshold "currently **A$10.00**" | The seed threshold is now **A$1,000,000.00** and is ops configuration (§3.9). Branch on `reviewRequired`, not on an amount |
| §4.6 — "Known backend issue: `NEEDS_REVIEW` retries cannot be sent" | **Fixed** (§4.4) |
