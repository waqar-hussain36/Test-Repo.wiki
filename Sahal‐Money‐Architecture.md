# Sahal-Money — Architecture Plan

**Status:** Proposed. Provider-agnostic module design for Sahal-Money — deposits, withdrawals, and buy/sell of a fiat-backed stablecoin, routed across whichever integrated provider (AUDD first) can serve a given request. This document contains no AUDD-specific field, endpoint, or status name — only the provider-agnostic contracts every provider, including AUDD, implements.

## 0. Scope & goals

Sahal-Money is a new module (`src/sahal-money/`) providing a single, provider-agnostic API for four operations — **buy**, **sell**, **deposit**, **withdraw** — of a fiat-backed stablecoin, routed to whichever integrated provider (AUDD first) is capable of serving a given country/currency/asset combination. Design goals, in priority order:

1. **A simple, current-state ledger.** One row per money movement, holding whatever its current status is. History is rendered from this table; the app never re-derives an authoritative balance from its own rows, and never calls a provider to answer "what happened."
2. **A request is validated against provider capability before any provider-specific code runs.** Country, currency, asset, operation, account requirements, and KYC requirement are all checked in one place, up front.
3. **Temporary data lives in Redis, not Postgres.** Quotes, caches, locks, and dedup keys are Redis with a TTL; nothing gets a table just because it's "system state" if it doesn't need to survive past its own use.
4. **Adding a provider never requires touching this document's entities, enums, or endpoints** — only a new adapter folder, a capability declaration, and data rows.

---

## 1. Entities

Seven tables, all prefixed `money_`, plus one additive column on an existing table. Conventions match the repo's existing pattern (seen in `mrhb-store`, `supported-addresses`, `user`): `snake_case.entity.ts` file names, snake_case DB columns from camelCase TS properties, a numeric PK, `createdAt`/`updatedAt` via `@CreateDateColumn`/`@UpdateDateColumn`, and boolean `isEnabled`/`isActive` flags rather than soft-delete columns (matching `SupportedAddresses.isBlocked`, `country.isEnabled`). Shared enums live centrally under `src/utils/enums/sahal-money/`, matching the existing `utils/enums/` convention rather than living inside the module.

### 1.0 Entity-relationship diagram

`money_provider` is the hub. Entities in the dashed box are existing repo entities this module attaches to, not new tables.

```mermaid
erDiagram
    money_provider ||--o{ money_corridor : "offers"
    money_provider ||--o{ money_provider_asset : "lists"
    money_provider ||--o{ money_provider_wallet : "issues"
    money_provider ||--o{ money_bank_account : "issues"
    money_provider ||--o{ money_transaction : "processes"
    money_provider ||--o{ money_provider_customer : "verifies"

    Country ||--o{ money_corridor : "scopes"
    Country ||--o{ money_bank_account : "scopes"
    Country ||--o{ money_transaction : "scopes"

    SupportedTokens ||--o{ money_provider_asset : "backs"
    SupportedAddresses ||--o{ money_provider_wallet : "on-chain address"
    UserAccount ||--o{ money_provider_wallet : "owns"
    UserAccount ||--o{ money_bank_account : "owns"
    UserAccount ||--o{ money_transaction : "initiates"
    UserAccount ||--o{ money_provider_customer : "has KYC record with"

    money_bank_account ||--o{ money_bank_account : "withdrawal settles from (self-ref)"
    money_bank_account ||--o{ money_transaction : "source / destination"
    money_provider_asset ||--o{ money_transaction : "traded asset"
    money_provider_wallet ||--o{ money_transaction : "wallet used"

    money_provider {
        int id PK
        string code
        string name
        text description
        jsonb capabilities
        boolean is_enabled
    }
    money_corridor {
        int id PK
        int provider_id FK
        int country_id FK
        string fiat_currency
        jsonb operations
        int priority
    }
    money_provider_asset {
        int id PK
        int provider_id FK
        int supported_token_id FK
        string provider_asset_ref
        string fiat_currency
    }
    money_provider_wallet {
        int id PK
        int provider_id FK
        int supported_address_id FK
        int user_account_id FK
        string wallet_kind
    }
    money_bank_account {
        int id PK
        int provider_id FK
        int user_account_id FK
        int linked_virtual_account_id FK
        string kind
        string status
    }
    money_transaction {
        int id PK
        int provider_id FK
        int user_account_id FK
        int source_bank_account_id FK
        int destination_bank_account_id FK
        int provider_asset_id FK
        int provider_wallet_id FK
        string type
        string status
        string idempotency_key
    }
    money_provider_customer {
        int id PK
        int provider_id FK
        int user_account_id FK
        string kyc_status
    }
```

### 1.1 `money_provider`

The provider registry — one row per integrated provider (AUDD first).

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `code` | string, unique | Short machine identifier for the provider, e.g. `AUDD`. Validated at the application layer against the `MONEY_PROVIDER` enum (§2), which is simply the closed list of values `code` is allowed to take. Keeping that list in code (not the database) means adding a provider is a one-line enum change, not a migration. |
| `name` | string | Display name, e.g. "AUDD Mint" |
| `description` | text, nullable | Short, human-readable description of the provider and what it offers, e.g. "AUD-pegged stablecoin distributor API — buy, sell, deposit, withdraw." Lets an operator understand a provider from the admin list without reading its adapter code. |
| `logo_url` | string, nullable | Display |
| `is_enabled` | boolean, default false | |
| `capabilities` | jsonb | `MoneyProviderCapabilitiesType` — the DB-side ceiling, see §4.2 |
| `provider_account_ref` | string, nullable | Provider-side tenant/company id (e.g. AUDD's `companyId`) |
| `display_sequence` | int, default 0 | |
| `created_at`, `updated_at` | | |

Index: `(code)`.

**Credentials are never stored on this row, or anywhere in the database.** API keys, passwords, client certificates, MFA secrets, and any other provider credential live only in environment variables / the secrets manager, named by convention from the provider's `code` — e.g. `AUDD_API_KEY`, `AUDD_USERNAME`, `AUDD_PASSWORD`, `AUDD_MFA_SECRET`, `AUDD_CLIENT_CERT_PATH`, `AUDD_CLIENT_KEY_PATH`. Each provider's adapter reads its own env vars directly at startup; `money_provider` holds no column that points at, derives, or partially stores a secret, so the table stays safe to read even for someone with database access but no secrets-manager access.

### 1.2 `money_corridor`

Routing table: which provider serves a country + currency + set of operations, and under what limits. This — together with `money_provider.capabilities` and `money_provider_asset` below — **is** the provider-compatibility model (§4).

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `provider_id` | FK → `money_provider` | |
| `country_id` | FK → `geo.Country` | |
| `fiat_currency` | string(3) | ISO-4217 |
| `operations` | jsonb, `MONEY_OPERATION[]` | Subset of `BUY, SELL, DEPOSIT, WITHDRAW` this corridor supports |
| `min_amount`, `max_amount` | numeric(38,8), nullable | |
| `fee_hint` | jsonb, nullable | **Display estimate only** — actual fee always comes from the live provider response, never assumed from this field |
| `payment_rails` | jsonb, nullable | `MONEY_PAYMENT_RAIL[]` |
| `settlement_timeout_hours` | int, default 72 | Feeds the reconciliation backoff ladder, §6.9 |
| `priority` | int, default 0 | Static tie-break, see §4.3 |
| `is_enabled` | boolean, default true | |
| `created_at`, `updated_at` | | |

Indexes: `(country_id, fiat_currency, is_enabled)`. Unique: `(provider_id, country_id, fiat_currency)`.

> A jsonb-containment index on `operations` is worth adding in the migration if corridor volume grows past a few hundred rows; a full scan is fine at launch scale.

### 1.3 `money_provider_asset`

Provider-specific facts about a supported stablecoin. The asset's name/symbol/decimals/chain live on the existing `SupportedTokens` entity — this table only holds what's specific to *this provider's* relationship to that token.

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `provider_id` | FK → `money_provider` | |
| `supported_token_id` | FK → `SupportedTokens` | |
| `provider_asset_ref` | string | Provider's id for this asset |
| `provider_network_ref` | string, nullable | |
| `requires_trustline` | boolean, default false | |
| `issuer_address` | string, nullable | |
| `fiat_currency` | string(3) | Currency this asset is pegged to |
| `is_enabled` | boolean, default true | Catalogue sync is upsert-only; a disappeared asset is disabled, never hard-deleted, to preserve the FK from historical `money_transaction` rows |
| `provider_meta` | jsonb, nullable | |
| `created_at`, `updated_at` | | |

Indexes: `(provider_id, is_enabled)`. Unique: `(provider_id, supported_token_id)`, `(provider_id, provider_asset_ref)`.

### 1.4 `money_provider_wallet`

A provider-issued wallet id for a user's registered on-chain address.

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `provider_id` | FK → `money_provider` | |
| `supported_address_id` | FK → `SupportedAddresses` | |
| `user_account_id` | FK → `UserAccount` | Part of the unique key — see below |
| `provider_wallet_ref` | string | |
| `wallet_kind` | `MONEY_WALLET_KIND`, default `CUSTOMER` | `CUSTOMER` (user signs) vs `PLATFORM` (provider custodies/signs) |
| `provider_network_ref` | string, nullable | |
| `trustline_status` | `MONEY_TRUSTLINE_STATUS`, default `NOT_REQUIRED` | |
| `nickname` | string, nullable | |
| `is_active` | boolean, default true | |
| `last_synced_at` | timestamp, nullable | |
| `provider_meta` | jsonb, nullable | |
| `created_at`, `updated_at` | | |

Index: `(provider_id, user_account_id)`. Unique: `(provider_id, supported_address_id, user_account_id)` — `user_account_id` must be part of the unique key because `SupportedAddresses` can already be shared across multiple users (its own `userAccountIds` jsonb array); without it, the first user to register an address would block every other holder of the same address.

### 1.5 `money_bank_account`

One table for VIRTUAL (deposit) accounts, WITHDRAWAL (payout) accounts, and system-created REMITTER rows (the sender on an unsolicited deposit), discriminated by `kind`. A single table because the frontend renders one list, a WITHDRAWAL row's `linked_virtual_account_id` is naturally a self-FK, and REMITTER rows need to reuse every column a real account has (bank code, account number, holder name) without a parallel schema.

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `reference` | string, unique | Public id |
| `kind` | `MONEY_BANK_ACCOUNT_KIND` | `VIRTUAL \| WITHDRAWAL \| REMITTER` |
| `provider_id` | FK → `money_provider` | |
| `user_account_id` | FK → `UserAccount` | On a REMITTER row: the owner of the VA paid into, **not** the payer |
| `country_id` | FK → `geo.Country`, nullable | |
| `provider_account_ref` | string, nullable | |
| `linked_virtual_account_id` | self-FK, nullable | WITHDRAWAL → the VIRTUAL account it settles from. Application-enforced only that VIRTUAL/REMITTER rows leave this null; add a DB check constraint in the migration rather than relying on service-layer discipline alone |
| `currency` | string(3) | |
| `nickname`, `bank_code`, `account_number`, `iban`, `swift`, `account_alias`, `bank_name` | nullable strings | |
| `account_holder_name`, `account_holder_first_name`, `account_holder_last_name` | nullable strings | Used for the deposit name-match check, §6.5 |
| `address_line_1/2/3` | nullable strings | |
| `status` | `MONEY_BANK_ACCOUNT_STATUS`, default `PENDING` | |
| `provider_status` | string, nullable | Raw provider status, unmapped |
| `provider_fee_schedule` | jsonb, nullable | Mirrored from the provider — the fee pre-check (§6.6) trusts this, never a hardcoded assumption |
| `available_balance` | numeric(38,8), nullable | **Cache only** — never the authority; paired with `balance_synced_at` and a short TTL throttle, §5 |
| `balance_synced_at` | timestamp, nullable | |
| `is_default`, `is_deleted` | boolean, default false | |
| `failed_reason` | text, nullable | |
| `provider_meta` | jsonb, nullable | |
| `created_at`, `updated_at` | | |

Indexes: `(user_account_id, kind, status)`, `(provider_id, provider_account_ref)`. Unique (partial, non-deleted rows only): `(provider_id, provider_account_ref)`. `GET /bank-accounts` excludes `kind=REMITTER` unless explicitly requested.

### 1.6 `money_transaction`

The single ledger for buy/sell/deposit/withdraw. One row per money movement, created once the movement actually starts, holding its **current** state only — see §6 for why this is one row, not a table plus a history table.

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `reference` | string, unique | `SM-{TYPE}-{YYYYMMDD}-{8 chars}`, e.g. `SM-BUY-20260812-7F3K9QXP` |
| `type` | `MONEY_TX_TYPE` | `BUY \| SELL \| DEPOSIT \| WITHDRAW` |
| `status` | `MONEY_TX_STATUS`, default `CREATED` | §6.1 |
| `sub_status` | `MONEY_TX_SUB_STATUS`, nullable | §6.1 |
| `idempotency_key` | string, nullable | Unique per user — see §5 for why this, not Redis, is the idempotency authority |
| `idempotency_hash` | string, nullable | SHA-256 of the canonicalised request body, to detect a reused key with a different payload |
| `provider_id` | FK → `money_provider` | |
| `user_account_id` | FK → `UserAccount` | |
| `source_bank_account_id`, `destination_bank_account_id` | FK → `money_bank_account`, nullable | Generic enough to express deposit, withdraw, buy-funding, and sell-settlement without type-specific columns |
| `provider_asset_id` | FK → `money_provider_asset`, nullable | |
| `provider_wallet_id` | FK → `money_provider_wallet`, nullable | |
| `country_id` | FK → `geo.Country`, nullable | |
| `provider_ref` | string, nullable | Provider's primary operation id |
| `provider_quote_ref`, `provider_tx_ref` | string, nullable | On-chain leg id, etc. |
| `provider_status` | string, nullable | Raw, unmapped |
| `fiat_currency` | string(3) | |
| `fiat_amount`, `asset_amount` | numeric(38,8), nullable | |
| `exchange_rate` | numeric(38,18), nullable | |
| `provider_fee`, `platform_fee` | numeric(38,8), default 0 | |
| `net_amount` | numeric(38,8), nullable | |
| `chain_tx_hash` | string, nullable | |
| `block_chain` | `BLOCKCHAINS` enum, nullable | Existing shared enum |
| `wallet_address` | string, nullable | |
| `submitted_at` | timestamp, nullable | Set before the provider call, never cleared — the "when did we actually try" milestone |
| `provider_event_at` | timestamp, nullable | Monotonic ordering guard, §6.1 |
| `failed_reason` | text, nullable | |
| `review_required` | boolean, default false | |
| `retry_count` | int, default 0 | |
| `completed_at` | timestamp, nullable | |
| `expires_at` | timestamp, nullable | TTL for unsettled operations (quote-backed orders, sell instructions) |
| `provider_meta` | jsonb, nullable | Overwritten on each update — last-known state for support/debug, not an archival log |
| `created_at`, `updated_at` | | |

Indexes: `(user_account_id, type, status, created_at)`, `(user_account_id, created_at)`, `(provider_id, provider_ref)`, and a partial index over non-terminal statuses ordered by `updated_at` for the reconciliation poller. Unique: `(provider_id, provider_ref)`, `(user_account_id, idempotency_key)`.

### 1.7 `money_provider_customer`

Maps a `UserAccount` to a provider's own customer/KYC record. Not every provider requires per-user KYC — the entity exists up front so one that does needs no schema change.

| Column | Type | Notes |
|---|---|---|
| `id` | PK | |
| `provider_id` | FK → `money_provider` | |
| `user_account_id` | FK → `UserAccount` | |
| `provider_customer_ref` | string, nullable | |
| `kyc_status` | `MONEY_KYC_STATUS`, default `NOT_REQUIRED` | §7.3 |
| `kyc_tier_id` | string, nullable | Provider's tier/group reference (AUDD Gateway's `tierId`) |
| `kyc_submitted_at`, `kyc_synced_at` | timestamp, nullable | |
| `kyc_rejection_reason` | text, nullable | |
| `provider_meta` | jsonb, nullable | |
| `created_at`, `updated_at` | | |

Unique: `(provider_id, user_account_id)`. Reads from the existing `UserKyc` entity rather than duplicating it — see §7 for exactly how the two relate.

### 1.8 Additive change to an existing table

`geo.Country` gets one nullable column, `currency_code` (ISO-4217), backfilled for served countries in the same migration as the seven tables above — needed because the existing `currencySymbol` is nullable and not guaranteed to be an ISO-4217 code, and corridor resolution (§4.1) needs a reliable currency to resolve against. Counted here explicitly, separate from the "seven tables," so it isn't missed during migration planning.

---

## 2. Enums

All under `src/utils/enums/sahal-money/`.

| Enum | Values | Field |
|---|---|---|
| `MONEY_PROVIDER` | *(empty at launch; one value per real integration)* | `money_provider.code` |
| `MONEY_OPERATION` | `BUY, SELL, DEPOSIT, WITHDRAW` | `money_corridor.operations` |
| `MONEY_TX_TYPE` | `BUY, SELL, DEPOSIT, WITHDRAW` | `money_transaction.type` |
| `MONEY_TX_STATUS` | `CREATED, PENDING, IN_PROGRESS, IN_REVIEW, COMPLETED, FAILED, CANCELLED, REFUNDED, EXPIRED` | `money_transaction.status` |
| `MONEY_TX_TERMINAL_STATUSES` | `COMPLETED, FAILED, CANCELLED, REFUNDED, EXPIRED` | (subset, used by pollers) |
| `MONEY_TX_SUB_STATUS` | `AWAITING_DEPOSIT, AWAITING_ON_CHAIN_TRANSFER, AWAITING_CHAIN_CONFIRMATION, AWAITING_PROVIDER_SETTLEMENT, AWAITING_PROVIDER_ACK, NAME_MISMATCH, LIMIT_EXCEEDED, INSUFFICIENT_BALANCE, TRUSTLINE_MISSING, PROVIDER_ERROR` | `money_transaction.sub_status` |
| `MONEY_BANK_ACCOUNT_KIND` | `VIRTUAL, WITHDRAWAL, REMITTER` | `money_bank_account.kind` |
| `MONEY_BANK_ACCOUNT_STATUS` | `PENDING, ACTIVE, SUSPENDED, BLACKLISTED, REJECTED, DELETED` | `money_bank_account.status` |
| `MONEY_WALLET_KIND` | `CUSTOMER, PLATFORM` | `money_provider_wallet.wallet_kind` |
| `MONEY_TRUSTLINE_STATUS` | `NOT_REQUIRED, REQUIRED, PENDING, ACTIVE, FAILED` | `money_provider_wallet.trustline_status` |
| `MONEY_KYC_STATUS` | `NOT_REQUIRED, NOT_STARTED, PENDING, APPROVED, REJECTED` | `money_provider_customer.kyc_status` |
| `MONEY_WEBHOOK_EVENT` | `DEPOSIT, WITHDRAWAL, BANK_ACCOUNT_UPDATE, TRADE_UPDATE, UNKNOWN` | Webhook parsing only, not persisted |
| `MONEY_PAYMENT_RAIL` | `INSTANT, STANDARD, RTGS, SWIFT` | `money_corridor.payment_rails` |
| `MONEY_PROVIDER_ERROR` | `UNAVAILABLE, AUTH, FORBIDDEN, RATE_LIMITED, VALIDATION, LIMIT_EXCEEDED, INSUFFICIENT_BALANCE, NOT_FOUND, CONFLICT, INDETERMINATE, UNKNOWN` | Thrown by adapters |
| `MONEY_FEE_DIRECTION` | `DEDUCTED, ADDED_ON_TOP` | `money_bank_account.provider_fee_schedule` entries |

`RESPONSE_MESSAGES` gets a `SAHAL_MONEY_`-prefixed block covering every 4xx/error case named in §3, including `SAHAL_MONEY_NO_PROVIDER_FOR_CORRIDOR`, `SAHAL_MONEY_KYC_REQUIRED`, `SAHAL_MONEY_KYC_PENDING`, `SAHAL_MONEY_OPERATION_NOT_SUPPORTED`, `SAHAL_MONEY_OPERATION_IN_DOUBT`.

---

## 3. API surface

Base path `/sahal-money` (no hardcoded version prefix — the repo's existing convention is per-route `@Version()`, not a path-baked version, and most current routes are unversioned; add `@Version('2')` on individual routes later if needed rather than committing the whole module to `/v1/` up front). Guard: `JwtAuthGuard`, same envelope as the rest of the app — `{ message, data, status }`.

Two rules shape every route below:

- **Only four HTTP methods are used: GET, POST, PUT, DELETE.** No `PATCH`, no custom verbs.
- **One GET per purpose, not one GET per purpose-and-target.** A resource gets a single `GET` — a list — and that same endpoint takes the specific identifier (`reference`, `code`, `id`, etc.) as a **query parameter** to return just that one record. There is no separate `GET /resource/{id}` path. The same rule extends to `PUT` and `DELETE`: the record being changed or removed is named in the query string, not carved into the path. This keeps one path per *purpose* (list, create, update, delete, plus any genuinely distinct action like "sync" or "statement") instead of a path per resource instance.

### Public surface

| Method | Path | Purpose |
|---|---|---|
| GET | `/config` | Resolved provider for the caller's country, effective capabilities, corridor limits/rails/fee hint, assets. Query: `countryId?` |
| GET | `/assets` | Query: `countryId?`, `fiatCurrency?`, `blockChain?`, `assetId?` (supply `assetId` to fetch a single asset) |
| POST | `/bank-accounts` | Create a VIRTUAL or WITHDRAWAL account (`kind` in the body; REMITTER is system-only, rejected here) |
| GET | `/bank-accounts` | List. Query: `reference?` (supply to fetch one, with a throttled live balance refresh), `kind?`, `status?`, `currency?`. Excludes REMITTER unless `kind=REMITTER` is explicitly requested |
| PUT | `/bank-accounts?reference={reference}` | Update nickname/isDefault/holder name/address |
| DELETE | `/bank-accounts?reference={reference}` | Soft-delete then provider delete; 409 if a non-terminal transaction references it |
| GET | `/bank-accounts/statement` | Paginated balance-movement records, read live. Query: `reference` (required — which account) |
| GET | `/deposit-instructions` | Account name, bank code, alias, rails, compliance notes. Query: `reference?` (which VA, if the user has more than one) |
| POST | `/wallets` | Register a user address with the provider; idempotent on (provider, address, user) |
| GET | `/wallets` | List, with `trustlineStatus`. Query: `reference?` (supply to fetch one) |
| POST | `/wallets/sync?reference={reference}` | Re-read the provider's view of one wallet |
| POST | `/wallets/trustline?reference={reference}` | Branches on `walletKind` — CUSTOMER = we sign, PLATFORM = provider signs |
| POST | `/quotes` | Price a buy/sell; Redis-backed, never a DB row |
| POST | `/orders` | Create an order. Body includes `type: BUY \| SELL`. For `BUY`: optional `quoteReference`, full precondition list in §6.2. For `SELL`: this call *is* the non-custodial instructions step (§6.3) — it returns a burn address/instructions, with no `chainTxHash` yet |
| PUT | `/orders?reference={reference}` | Completes a `SELL` order by attaching `chainTxHash` (required when the provider's `nonCustodialBurn` capability is true) — moves it out of `AWAITING_ON_CHAIN_TRANSFER`. Not used for `BUY` |
| GET | `/orders` | List. Query: `reference?` (supply to fetch one), `type?`, `status?` |
| DELETE | `/orders?reference={reference}` | Cancel — a soft state change to `CANCELLED`, only while `status ∈ {CREATED, PENDING}` and the provider's `cancellation` capability is true |
| POST | `/transfers` | Withdraw. Fee-direction-aware pre-check, row-locked, §6.6 |
| GET | `/transfers` | List. Query: `reference?` (supply to fetch one), `status?` |
| GET | `/transactions` | Unified BUY/SELL/DEPOSIT/WITHDRAW history. Query: `reference?` (supply to fetch one), `type?` (repeatable), `status?`, `currency?`, `assetId?`, `bankAccountReference?`, `fromDate?`, `toDate?`, `pageNum`, `pageSize` — returns a `summary` block alongside the list |
| POST | `/webhooks/{providerCode}` | Provider callbacks. The one deliberate exception to the query-param rule: a provider is configured, on its own side, with one fixed callback URL — there's no way to ask it to append a query string — so the provider code stays in the path. Unguarded route, token-verified inside the handler |

### Admin surface — `/admin/sahal-money`, `AdminAuthGuard`

| Method | Path | Purpose |
|---|---|---|
| GET | `/providers` | List. Query: `code?` (supply to fetch one) |
| PUT | `/providers?code={code}` | Enable/disable; narrow capabilities only, never widen |
| GET | `/corridors` | List. Query: `id?`, `providerCode?`, `countryId?`, `currency?` |
| POST | `/corridors` | Create a corridor row |
| PUT | `/corridors?id={id}` | Update; writes invalidate the corridor cache |
| DELETE | `/corridors?id={id}` | Remove a corridor row |
| POST | `/providers/assets/sync?code={code}` | Pull one provider's asset catalogue, upsert |
| GET | `/transactions` | All users/statuses, `providerMeta` redacted. Query: `reference?` (supply to fetch one), plus the same filters as the public endpoint |
| POST | `/transactions/resync?reference={reference}` | Force a fresh status poll |
| PUT | `/transactions?reference={reference}` | Manual status override; body `{ status, reason }` (`reason` required); logged with `source: ADMIN` |
| GET | `/bank-accounts` | All users' accounts (support). Query: `reference?`, `userAccountId?`, `kind?`, `status?` |
| GET | `/health` | Per-provider health/circuit-breaker state. Query: `providerCode?` (supply to fetch one) |
| POST | `/providers/circuit-breaker/close?code={code}` | Force-close a breaker |

---

## 4. Provider capability & compatibility

This is the "equivalent model" to a single dedicated compatibility entity, deliberately built from three narrow, already-defined pieces rather than one wide table, because a request's eligibility genuinely has three independent dimensions (what the provider *can* do at all, where/in what currency/at what volume, and which specific asset) that would otherwise all fan out against each other inside one row:

- **`money_provider.capabilities`** — what the provider's adapter has implemented at all (buy/sell/deposit/withdraw/quotes/cancellation/webhooks/trustlines/`requiresKyc`/etc.), narrowed (never widened) by this same jsonb column on the DB row.
- **`money_corridor`** — where (country), in what currency, for which operations, at what limits, via which rails.
- **`money_provider_asset`** — which specific stablecoin/token, pegged to which currency.
- **`money_provider_customer.kyc_status`** — whether *this user* has cleared this provider's own KYC requirement, when `capabilities.requiresKyc` is true.

If a team prefers a single wide table instead, the alternative is one `money_provider_compatibility` row per `(provider, country, currency, asset, operation)` tuple carrying `min_amount`/`max_amount`/`requires_kyc`/`account_requirements` directly. The tradeoff: one table is simpler to read in isolation, but the tuple count grows multiplicatively with providers × countries × currencies × assets, and every asset-catalogue sync would need to fan out writes across every existing corridor row for that provider instead of touching one `money_provider_asset` row. The three-table split is the recommended default; the wide-table alternative is a reasonable choice if the team anticipates few enough combinations that the fan-out cost never matters.

### 4.1 `ProviderCapabilityService.assertCapability()`

Before any provider-specific code runs, every buy/sell/deposit/withdraw (and account-linking) request passes through one function that answers a single question: **"which provider, if any, is actually allowed to handle this request, right now, for this user?"** It always runs in the same order, narrowing from every provider down to exactly one, or to a clear rejection:

1. **Work out the country.** Use the country given in the request; if none was given, fall back to the user's own country on file. If neither is available, reject.
2. **Work out the currency.** Use the currency given in the request, or fall back to that country's currency. If neither is available, reject.
3. **Shortlist providers that operate there.** Look up `money_corridor` rows for that country + currency where the requested operation (buy/sell/deposit/withdraw) is listed, the provider is enabled, and the provider's capability flag for that operation is on.
4. **Drop any provider that's currently unhealthy.** Skip a provider whose circuit breaker is open (§5) — it has been failing repeatedly and shouldn't receive new requests until it recovers.
5. **Pick the best remaining provider.** Rank what's left by configured priority first (an admin-set ranking on `money_corridor.priority`), then live health, then lowest currently known fee. Priority always wins outright; health and fee only decide between providers that share the same priority.
6. **If a specific asset was requested, confirm the chosen provider actually supports it** — an enabled `money_provider_asset` row for that provider and asset, pegged to the resolved currency.
7. **If the chosen provider requires KYC, confirm this user has already passed it.** `money_provider_customer.kyc_status` must be `APPROVED` for this user against this provider. If it isn't, reject immediately — before the provider is ever contacted — with a specific reason: KYC not started, KYC pending, or KYC rejected (§7 has the full state machine).
8. **If nothing survives steps 3–7, reject** with a clear "this isn't supported" error.
9. **Otherwise, return the chosen provider, its corridor, and the resolved asset** to the endpoint, which then continues with its own operation-specific checks (funding account active, wallet linked, balance available — §6.2/§6.6).

In short: **narrow to providers that can operate here → drop unhealthy ones → pick the best of what's left → double-check asset and KYC on that one choice → proceed or reject.**

```mermaid
flowchart TD
    A["Request: operation + country/currency/asset"] --> B{"Country & currency resolved?"}
    B -- No --> R1["Reject (400)"]
    B -- Yes --> C["Find enabled corridors for this\ncountry + currency + operation"]
    C --> D{"Any provider found?"}
    D -- No --> R2["Reject: NO_PROVIDER_FOR_CORRIDOR"]
    D -- Yes --> E["Drop providers with an\nopen circuit breaker"]
    E --> F{"Any provider left?"}
    F -- No --> R3["Reject: PROVIDER_UNAVAILABLE"]
    F -- Yes --> G["Rank by priority, then health, then fee"]
    G --> H["Pick top-ranked provider"]
    H --> I{"Asset requested?"}
    I -- Yes --> J{"Provider supports this asset?"}
    J -- No --> R4["Reject: OPERATION_NOT_SUPPORTED"]
    I -- No --> K
    J -- Yes --> K{"Provider requires KYC?"}
    K -- Yes --> L{"User's KYC status = APPROVED?"}
    L -- No --> R5["Reject: KYC_REQUIRED / KYC_PENDING / KYC_REJECTED"]
    L -- Yes --> M["Return provider + corridor + asset"]
    K -- No --> M
```

Every write endpoint in §3 (bank-account creation, wallet link, quote, buy, sell, withdraw) calls this first. Account-level requirements specific to the operation (funding VA is ACTIVE and owned by the caller; wallet linked, with trustline ACTIVE if the asset requires one; available balance covers the amount net of in-flight exposure) are checked immediately after, inside the endpoint's own precondition list (§6.2/§6.6) — those are operation-specific in a way `assertCapability()` deliberately isn't, to keep this function reusable across every operation type.

### 4.2 Capability interfaces

A small mandatory core (`code`, `capabilities`, `healthCheck()`, `listAssets()`, `listNetworks()`, `getOperationStatus()`) plus composable optional interfaces, each gated by the matching capability flag: `BankAccountCapableProviderType`, `WalletCapableProviderType`, `TrustlineCapableProviderType`, `QuoteCapableProviderType`, `BuyCapableProviderType`, `SellCapableProviderType`, `WithdrawCapableProviderType`, `CancelCapableProviderType`, `WebhookCapableProviderType`, `KycCapableProviderType`. Every adapter returns its own `ProviderOperationType` shape (amounts always decimal strings in major units; `status: null` means "unrecognised provider status," never guessed). A `MoneyProviderRegistryService`, using NestJS `DiscoveryService` and a `@MoneyProviderAdapter()` marker decorator, auto-collects adapters at boot; duplicate `code` registration throws at boot; a DB row claiming a capability the adapter doesn't implement also throws at boot. `require()` is the only sanctioned access path — it resolves, narrows to the requested capability type, and asserts the capability in one call.

### 4.3 Adding a provider

New folder implementing the relevant capability interfaces → register the module → declare the `MONEY_PROVIDER` enum value → run the shared conformance suite (`describeMoneyProviderContract()` — asserts capability↔method consistency, `healthCheck()` never throws, own types only, `parseWebhook` total, `verifyWebhook` never throws, `getOperationStatus` idempotent) → insert `money_provider` + `money_corridor` rows → seed `money_provider_asset` via the sync job → add env vars. No change to any entity, enum, or endpoint in this document. A provider with `quotes: false`, `nonCustodialBurn: false`, no virtual accounts, or `requiresKyc: true` needs zero special-casing anywhere in this list — every one of those is a data-driven branch already built into the design above.

---

## 5. Redis — what's temporary and why

The simple rule: **if data is only useful for a short window and nothing breaks when it disappears, it goes in Redis with an expiry (a "TTL") — not in a permanent database table.** Nine things in this module fit that rule. All are stored under keys starting with `sahal-money:`.

| What's being cached | Why it doesn't need a table | How long it lives |
|---|---|---|
| A buy/sell price quote | Only useful until the user confirms it or it goes stale | 15 minutes |
| "Which provider serves this country + currency" | Just a faster lookup — `money_corridor` in the database is still the real answer | 5 minutes, or cleared instantly when an admin changes a corridor |
| "Is this provider healthy right now" (circuit breaker) | Changes minute to minute; nobody needs last week's answer | Rolling, updated continuously |
| Outbound request rate limit per provider | Only meaningful for the current time window | Rolling |
| A provider's login/auth token | The provider itself expires it (e.g. an AUDD token lasts about 5 minutes) | Provider's own token lifetime |
| "A login is already in progress" lock | Only matters for the few seconds that one login call takes | Length of that one request |
| "Have we already handled this webhook" flag | First, fast check against duplicate webhook delivery — a permanent database check (§6.8) backs it up after this expires | 24 hours |
| "Is this scheduled job already running" lock | Stops two servers from running the same job at the same time | Length of that job run |
| "Is this account's cached balance still fresh" flag | Throttles how often we bother re-checking the live balance with the provider | 30 seconds |

**One thing that looks like it belongs here but doesn't: idempotency.** "Has this request already been processed" is answered by the database, not Redis — specifically, a uniqueness rule on `money_transaction` (one user can't reuse the same idempotency key twice). A financial transaction has to be provable forever, which a TTL-based cache can't do. Redis can still add a short-lived lock on top, purely to make two near-simultaneous duplicate clicks fail fast — but that lock is a convenience, never the actual record of what happened.

**One more thing that isn't a table or Redis: the transaction status history.** Every time a transaction's status changes, that change is written as a single log line (§6.1) — not a new database row, not a Redis key. It's cheap, it's timestamped, and it can be searched like any other application log. If a stricter audit requirement ever needs a queryable database table instead, that's a small addition later, not a redesign.

---

## 6. Money-history / transaction lifecycle

**One row per movement in `money_transaction`, created once the movement actually starts, updated in place as status changes. No per-status-change row is ever created.**

### 6.1 How a status update happens

A status update is one conditional SQL update carrying two guards simultaneously:

- **Ordering guard**: the incoming `providerEventAt` must be newer than the row's current one, so a stale, out-of-order webhook or poll result can never overwrite a more recent state.
- **Legality guard**: the transition must be present in a defined `(from, to)` matrix — no code path can move a row through an undefined transition, accidentally or otherwise.

Whatever the row's status was a moment ago is overwritten, not archived as a new row. What replaces a history table, at effectively zero storage cost: every applied transition emits one structured log line (`event: money_tx_transition`, `reference`, `providerCode`, `type`, `from`, `to`, `subStatus`, `providerStatus`, `source`, `providerEventAt`). That gives a complete, time-ordered trail in the existing log stack without a table, without migration weight, and without every transaction paying for a capability most product features never read. An admin's manual status override (`PUT /admin/sahal-money/transactions?reference={ref}`) goes through the identical path with `source: ADMIN` and a required `reason` — it is a transition like any other, not a special case.

Key lifecycle timestamps stay as columns on the row itself precisely so "when did this actually happen" doesn't require parsing logs: `submittedAt` (set once, before the provider call, never cleared), `providerEventAt` (the ordering guard), `completedAt`.

### 6.2 BUY

`POST /orders` with `type: BUY`, optional `quoteReference` in the body. If present: read the Redis quote, validate not expired and belongs to the caller, use its locked amounts, `GETDEL` it atomically once consumed. Preconditions, checked after `assertCapability()` (§4.1): funding VA is ACTIVE and owned by the caller; wallet linked, with trustline ACTIVE if the asset requires one; amount within corridor limits; available balance covers amount + fees net of in-flight exposure (§6.6's formula, applied symmetrically). State: `CREATED → PENDING (provider ack) → IN_PROGRESS (chain confirmed) → COMPLETED`, with a branch to `IN_REVIEW` (compliance hold) → `COMPLETED | FAILED`, and `CANCELLED` reachable from `CREATED`/`PENDING` while the provider's `cancellation` capability allows it. The row is created only once the order is actually submitted, never earlier.

### 6.3 SELL (non-custodial)

Two-step by necessity: `POST /orders` with `type: SELL` creates a row up front (`CREATED`, `subStatus: AWAITING_ON_CHAIN_TRANSFER`, `expiresAt` set) — this is the one place a row is deliberately created *before* the movement itself, because without it a user who sends tokens on-chain but never calls back has no recoverable trail at all; the alternative (a pure read-only instructions endpoint) makes that failure mode unrecoverable. For custodial providers the same contract returns `transferRequired: false` with no real burn address. `PUT /orders?reference={reference}` with `{ chainTxHash? }` follows — required when the provider's `nonCustodialBurn` capability is true, rejected otherwise. State: `CREATED[AWAITING_ON_CHAIN_TRANSFER] → (hash submitted) → PENDING → IN_PROGRESS[AWAITING_PROVIDER_SETTLEMENT] → COMPLETED`, or → `IN_REVIEW → COMPLETED|FAILED`.

### 6.4 DEPOSIT (unsolicited, webhook-originated)

Provider webhook `DEPOSIT` event → resolve the VA by `providerAccountRef` → upsert a REMITTER `money_bank_account` from the sender details in the payload → create `money_transaction {type: DEPOSIT, status: mapped, source: VA, destination: remitter, providerFee}` → refresh VA balance cache → emit a domain event. State: `(webhook-created) PENDING → COMPLETED`, or `→ IN_REVIEW → COMPLETED | REFUNDED | FAILED`.

### 6.5 Compliance hold (`IN_REVIEW` / `NAME_MISMATCH`)

A deposit whose sender name doesn't sufficiently match the VA's registered account-holder name, or whose reference/description trips a provider-side screen, lands `IN_REVIEW` rather than `COMPLETED` or `FAILED` — funds are visible but unavailable while the provider resolves it, on the provider's own timeline. This is **not** identity KYC; it's per-payment/per-account fraud screening, and it already has a home in the `IN_REVIEW`/`NAME_MISMATCH` status pair — no new status or entity is needed for it.

### 6.6 WITHDRAW

`POST /transfers`. Fee-direction-aware pre-check against the account's own mirrored `provider_fee_schedule` (never an assumed direction): `amount + fee ≤ available` if `ADDED_ON_TOP`, else `amount ≤ available`. Computed as `effectiveAvailable = availableBalance − Σ(non-terminal WITHDRAW amount+fee) − Σ(non-terminal BUY amount+fee funded by this account)`, inside one DB transaction holding a row-level lock on the bank account. Failure → 400, `subStatus: INSUFFICIENT_BALANCE`. State: `CREATED → IN_PROGRESS → COMPLETED | FAILED`, or → `IN_REVIEW → COMPLETED | FAILED`.

### 6.7 Submit-once protocol (BUY / SELL / WITHDRAW)

1. In one DB transaction, committed *before* calling the provider: for BUY/WITHDRAW, row-lock the funding account and re-check in-flight balance (skipped for SELL — no funding account); create the row `status: CREATED, subStatus: AWAITING_PROVIDER_ACK, submittedAt: now`.
2. Call the provider — never inside the DB transaction.
3. **Success** → persist `providerRef` + mapped status, clear `subStatus`. **Validation/limit/etc. rejection** → `FAILED` with `failedReason` (safe: the provider rejected before acting). **Timeout/5xx/unknown** → leave the row exactly as `CREATED + AWAITING_PROVIDER_ACK`, respond `202 SAHAL_MONEY_OPERATION_IN_DOUBT`, never resubmit inline.
4. A reconciliation cron resolves case 3's timeout branch by searching the provider for our `reference` (which must be echoed into whatever client-reference field the provider exposes): found → adopt `providerRef` + status; not found after the corridor's `settlementTimeoutHours` → `FAILED, reviewRequired: true`, alert.

**Rule that makes this safe: reads may auto-retry; writes may not.**

### 6.8 Webhook handling

Resolve provider by `providerCode`, require `isWebhookCapable` → `verifyWebhook()` (constant-time) → fail closed on a bad signature → `parseWebhook()` into a normalised shape → dedup via the short Redis window (§5), with the DB unique constraint as backstop beyond it → match to a `money_transaction` by `providerRef`, or create one for an unsolicited DEPOSIT → apply the transition via the same conditional-update-with-guards as §6.1 → emit a domain event → return `200` only after the row is committed (process-before-ack, not ack-then-process — durability matters more here than shaving webhook latency, and this avoids needing a durable queue to make an ack-first design safe). Unparseable, unverifiable, or unmatched webhooks are logged with full context and alerted, never written as a DB row.

### 6.9 Reconciliation & polling crons

| Job | Cadence | Scope |
|---|---|---|
| `pollPendingTransactions` | 60s | Non-terminal rows past backoff, batch-capped |
| `reconcileInDoubtTransactions` | 60s | Rows with `submittedAt` set, `providerRef` null, `AWAITING_PROVIDER_ACK` |
| `syncBankAccountBalances` | 5 min | ACTIVE VIRTUAL accounts active in the last 24h |
| `syncProviderAssets` | daily | Upsert catalogue, disable-not-delete |
| `expireStaleTransactions` | 15 min | `CREATED`/`PENDING` past `expiresAt` → `EXPIRED` |
| `providerHealthCheck` | 60s | Drives the circuit breaker |
| `pollPendingKyc` | 5 min | `money_provider_customer` rows with `kyc_status: PENDING`, see §7 |

Backoff ladder: 30s → 1m → 5m → 15m → 1h, then hourly until the corridor's `settlementTimeoutHours` elapses → `FAILED, reviewRequired: true` + alert. Every job is Redis-locked (`sahal-money:cron:{jobName}`).

---

## 7. KYC

This section defines the provider-agnostic shape every provider's KYC integration, if it has one, plugs into.

### 7.1 What this module assumes about KYC, generically

Not every provider requires per-end-user KYC — the AUDD product being integrated first (Mint) does not, and its own compliance control (§6.5) is a different, per-payment mechanism, not identity verification. A future provider, or a future AUDD product (Gateway), might. The design below exists so that day requires no schema change — and so the requirement is actually *enforced* at request time, not just modeled in the schema and left unused.

### 7.2 Relationship to Sahal's own KYC

`money_provider_customer` (§1.7) is deliberately **not** a duplicate of the existing `UserKyc` entity (`src/user/entities/user_kyc.entity.ts`). The two answer different questions: `UserKyc` is Sahal's own domestic KYC verdict, a platform-wide gate that may apply regardless of which money provider is involved; `money_provider_customer.kycStatus` is a *specific provider's own* verdict on the same user, which can legitimately differ from ours (a provider might require its own KYC even for a user Sahal has already verified, or vice versa). Where a provider's KYC process needs to reference identity data Sahal already collected, the adapter reads from `UserKyc` rather than this module holding a second copy of the same PII.

### 7.3 State machine and where it plugs in

`MONEY_KYC_STATUS`: `NOT_REQUIRED → NOT_STARTED → PENDING → APPROVED | REJECTED`. `NOT_REQUIRED` is the default and correct value for any provider whose `capabilities.requiresKyc` is false — nothing else in this state machine is ever reached for such a provider.

For a provider where `requiresKyc` is true:

1. `NOT_STARTED` — no `money_provider_customer` row yet, or one exists with no `providerCustomerRef`.
2. A KYC submission (through `KycCapableProviderType.submitKyc()`) moves the row to `PENDING` and stamps `kycSubmittedAt`. **Must not assume a synchronous verdict** — a provider may accept the submission and process it asynchronously. The row stays `PENDING` until a poll or webhook resolves it.
3. `pollPendingKyc` (§6.9) and, if the provider documents one, a KYC webhook event both resolve `PENDING` to `APPROVED` or `REJECTED`, via the same conditional-update pattern as §6.1 (ordering + legality guards), stamping `kycSynced At` and, on rejection, `kycRejectionReason`.
4. `ProviderCapabilityService.assertCapability()` (§4.1, step 7) is the single enforcement point: any buy/sell/deposit/withdraw request against a `requiresKyc: true` provider is rejected before any provider call, with a status-specific error (`SAHAL_MONEY_KYC_REQUIRED` if `NOT_STARTED`, `SAHAL_MONEY_KYC_PENDING` if `PENDING`, `SAHAL_MONEY_KYC_REJECTED` if `REJECTED`).

### 7.4 Persisted vs. temporary vs. provider-only

| Data | Where | Why |
|---|---|---|
| `providerCustomerRef`, `kycTierId`, `kycStatus`, `kycSubmittedAt`, `kycSyncedAt`, `kycRejectionReason` | `money_provider_customer` (Postgres, durable) | A compliance verdict must be auditable indefinitely — this is durable business data, not a cache value, so it belongs in a database entity, not Redis |
| A KYC submission's idempotency correlation, while in flight | Redis, request/submission-lifetime TTL | Purely a duplicate-submission guard during the async window; has no meaning once resolved |
| Raw KYC input (name/DOB/address/documents) for Sahal's own domestic KYC | Existing `UserKyc` entity | Already persisted there; never copied into a second table |
| Raw KYC input/documents specific to a provider's own process | **Nowhere in our database** | The provider is the system of record for its own KYC documents; we store only the reference and verdict, exactly as `money_provider_customer` already does for the provider's customer id |
| `pollPendingKyc` cron lock | Redis, job-duration TTL | Standard cron-overlap guard, same pattern as every other job in §6.9 |

No KYC-specific endpoint is required in the AUDD Mint v1 build (§0 scope) since `requiresKyc: false` for that provider — but the capability, entity, and enforcement point above are real and load-bearing the moment a `requiresKyc: true` provider is added, not aspirational scaffolding.
