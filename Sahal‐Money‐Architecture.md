# Sahal Money — Provider-Agnostic Fiat ⇄ Stablecoin Module

## Architecture specification

Status: **Proposed — not implemented.**
Scope: `sahal_wallet_be` (NestJS + TypeORM + Postgres + Redis).

This document defines the architecture for `sahal-money`: a buy/sell (mint/burn) and
deposit/withdraw module that moves users between fiat and stablecoins. The design is
provider-agnostic by construction — onboarding a new country or a new financial provider is a
configuration and data change, not a rewrite of the API, the entities, or the client applications
that consume them.

**This document contains no reference to any specific financial provider.** Anyone reading it
should be able to design a new provider integration from it without knowing which provider will be
used first. Provider-specific integration details are documented separately, one document per
provider.

**Database migrations are written and executed manually** and are deliberately out of scope here;
§4 describes the resulting schema, not how to apply it.

---

## Document map

| Document | Owns | Never contains |
|---|---|---|
| **`SAHAL-MONEY-ARCHITECTURE.md`** (this document) | Module design, data model, provider abstraction, generic API contract, routing, webhook/event architecture, state machines, security, observability, testing, and the checklist for adding a provider | Any provider name, endpoint, payload shape, credential, or quirk |
| **`SAHAL-MONEY-ARCHITECTURE-PLAN.md`** | The AUDD Mint provider implementation: AUDD endpoints, field mapping, status mapping, AUDD auth, AUDD configuration, sandbox findings, phased delivery plan, open questions for AUDD | Anything generic — it never redefines an entity, an enum, a public endpoint, or a cron job |

Rule of thumb for future edits: **if a statement would still be true after we replace every
provider we have, it belongs here. If it names a provider, it belongs in that provider's document.**
Neither document restates the other; each cross-references by section number.

---

## Table of contents

1. [Overview, goals, and non-goals](#1-overview-goals-and-non-goals)
2. [Naming principles and reused patterns](#2-naming-principles-and-reused-patterns)
3. [Module architecture and SOLID conformance](#3-module-architecture-and-solid-conformance)
4. [Data model — common entities and relationships](#4-data-model--common-entities-and-relationships)
5. [Enums](#5-enums)
6. [Provider abstraction and separation](#6-provider-abstraction-and-separation)
7. [Dynamic routing — how a provider is chosen](#7-dynamic-routing--how-a-provider-is-chosen)
8. [Dynamic APIs — public surface](#8-dynamic-apis--public-surface)
9. [Admin API surface](#9-admin-api-surface)
10. [Webhook / event handling architecture](#10-webhook--event-handling-architecture)
11. [Transaction flow — state machines and the submit-once protocol](#11-transaction-flow--state-machines-and-the-submit-once-protocol)
12. [Provider integration flow — end-to-end](#12-provider-integration-flow--end-to-end)
13. [Module structure and file layout](#13-module-structure-and-file-layout)
14. [Configuration structure](#14-configuration-structure)
15. [Security considerations](#15-security-considerations)
16. [Observability and operations](#16-observability-and-operations)
17. [Testing strategy](#17-testing-strategy)
18. [How future providers are added](#18-how-future-providers-are-added)
19. [Other reusable components](#19-other-reusable-components)
20. [Open follow-ups](#20-open-follow-ups)

---

## 1. Overview, goals, and non-goals

### 1.1 The problem

We want users to move between fiat and stablecoins inside Sahal. No single financial provider covers
every country or currency corridor — different regions require different providers, each with its
own concepts, identifier formats, and operational flows.

If any one provider is integrated directly into controllers and entities, every additional provider
becomes a rewrite, and every consumer of the API (our own frontend, and any third-party platform we
expose these endpoints to) breaks each time a provider is added or replaced.

### 1.2 Goals

1. **One stable contract.** `sahal-money` endpoints, request field names, response field names, and
   status enums are ours — not any provider's. Adding a new provider changes zero bytes on the wire.
2. **Provider detail lives in one place.** All provider-specific identifiers, payload shapes and
   quirks are confined to a single adapter folder per provider, and to explicitly-named `provider*`
   columns.
3. **Country/currency-driven routing.** The existing `geo` module (`Country`, `Region`) is the
   source of truth for location and currency; a corridor table maps
   `(country, currency, operation)` → provider.
4. **A simple, current-state ledger.** Buy/sell and deposit/withdraw are persisted as a single row
   per movement, holding whatever its current status is. The app renders history from this table
   without ever calling a provider.
5. **Bank accounts are first-class and user-owned.** Both **virtual** (deposit) and **withdrawal**
   (payout) accounts, each related to a `UserAccount`, each carrying the provider-issued identifier
   that must be echoed back in later requests.
6. **Externally consumable.** The same endpoints serve our frontend and third-party platforms; the
   only difference is the authentication guard applied.
7. **Safe by default under failure.** Every money-moving call is idempotent end to end, every
   in-flight operation converges to a terminal status without human intervention, and no failure
   mode results in a double-spend or a silently lost transaction.

### 1.3 Non-goals

Stating these explicitly stops them being re-litigated in review:

- **We are not an accounting ledger.** Balances are read from the provider and cached with a
  timestamp; we never derive an authoritative balance from our own rows (§15.6). Double-entry
  bookkeeping, if ever needed, is a separate system consuming our events.
- **We do not custody user assets.** The wallet layer already in this codebase owns keys and
  signing. `sahal-money` only registers addresses with a provider and records what happened.
- **We do not price FX ourselves.** A quote either comes from the provider or is a trivial 1:1
  (§8.6). We never build a rate engine here.
- **We do not proxy the provider's API.** No endpoint in this module is a thin passthrough; every
  one of them is expressed in our own domain language.

### 1.4 Relationship to existing modules

`sahal-money` is a **new, API-native** fiat ⇄ stablecoin module. It does not replace and does not
depend on the existing modules it sits closest to:

| Existing module | What it does | Relationship |
|---|---|---|
| `on-off-ramp` | Hosted third-party widget/redirect ramps. We hand the user off; a third party owns the flow, the KYC, and the UI. We hold no bank accounts and no per-step status. | **Disjoint.** `sahal-money` is the server-to-server case where *we* hold the corridor relationship, issue virtual accounts, and own the transaction lifecycle. Both can be live at once; `GET /sahal-money/config` returning no corridor is the frontend's signal to fall back to a widget ramp. |
| `geo` (`Country`, `Region`) | Country/region reference data, including `currencySymbol` | **Consumed.** Single source of truth for routing (§7). |
| `supported-tokens` (`SupportedTokens`) | Stablecoin-on-a-chain catalogue | **Consumed.** `MoneyProviderAsset` adds only the provider's facts about a token (§4.4). |
| `supported-addresses` (`SupportedAddresses`) | User wallet addresses | **Consumed.** `MoneyProviderWallet` maps an address to a provider's wallet id (§4.5). |
| `notifications` | Push/in-app notification delivery | **Consumed via domain events**, never called directly from a money service (§10.3). |
| `revenue` | Platform fee accounting | **Future consumer** of `platformFee` via domain events (§20.1). |
| `user` (`UserAccount`, `UserKyc`) | Identity and KYC | **Consumed.** `MoneyProviderCustomer` references `UserAccount` and, when a provider needs KYC, reads from `UserKyc` rather than duplicating it (§4.8). |

### 1.5 Design summary — where each kind of data lives

The module uses a small, purpose-fit set of storage choices rather than one style of storage for
everything. Each kind of data lives wherever its own lifetime and access pattern fit best:

| Concept | Modeled as | Why |
|---|---|---|
| A completed or in-flight money movement | One row in `MoneyTransaction`, holding its **current** status | This is the permanent, user-facing record — it needs to be queryable, indexed, and durable |
| A price quote issued before an order is placed | A short-lived entry in Redis, not a database row (§8.6) | A quote is disposable — it's either consumed within minutes or it expires and is forgotten; it never needs to be queried or reported on |
| Inbound provider event idempotency | A uniqueness constraint on `MoneyTransaction` plus a short-lived Redis lock (§10.1) | Duplicate delivery detection only matters for a brief retry window, not forever |
| Provider health / circuit-breaker state | Redis counters and a state key (§7.3) | Operational state, worthless after a restart window, must be shared across instances |
| A transition-by-transition audit trail | Structured application logs, not a table (§4.7.1) | Support and incident review need it; no product feature queries it |

The result is a small number of durable tables, with Redis handling everything that's naturally
temporary. Nothing is stored "just in case" — every piece of data has one clear owner and one clear
reason to exist.

---

## 2. Naming principles and reused patterns

### 2.1 Naming principles

These are the rules that let the module absorb new providers without rework:

| Rule | Example |
|---|---|
| Never name a field after a specific provider | `providerAccountRef`, **not** a provider-branded field name |
| Provider-issued identifiers always carry the `provider` prefix | `providerRef`, `providerAssetRef`, `providerWalletRef`, `providerStatus` |
| Our canonical values are our enums; the provider's raw value is kept alongside for support | `status: MONEY_TX_STATUS` + `providerStatus: string` |
| Domain words, not provider words | a provider's own terminology is translated at the boundary; we always speak in **buy/sell/deposit/withdraw** |
| Every provider-specific blob goes to a single `jsonb` column | `providerMeta` |
| Money is stored as `numeric` strings, never floats | `amount: '100.00'` |
| Column names snake_case, TS properties camelCase | `provider_account_ref` ↔ `providerAccountRef` |
| Provider-specific env vars are prefixed with the provider code | `<PROVIDER_CODE>_BASE_URL`; generic ones are `SAHAL_MONEY_*` |

### 2.2 Reuse of existing patterns

The module deliberately follows conventions already established elsewhere in this codebase:

| Pattern | Where it exists today | Use in `sahal-money` |
|---|---|---|
| Provider factory + capability switch | existing store-provider factory (`ProviderFactoryService`) | `MoneyProviderRegistryService` — same intent, registry instead of a `switch` (§6.3) |
| Provider enum per domain | existing per-domain provider enums | `utils/enums/sahal-money/*.enum.ts` |
| `jsonb` provider-info on a shared row | existing provider-info pattern on `Region` | `MoneyProviderAsset`, `MoneyProviderWallet` |
| `ApiResponseType<T>` envelope + shared response helper | used across existing modules | every service method |
| `RESPONSE_MESSAGES` enum for all strings | existing shared enum | new `SAHAL_MONEY_*` entries |
| Swagger mock-response decorators | used across existing controllers | every endpoint |
| `PaginationDTO` (`pageNum`, `pageSize`) | shared DTO | all list endpoints |
| Relation-to-`UserAccount` on domain rows | existing pattern on other order-like entities | `MoneyBankAccount`, `MoneyTransaction` |
| Shared exception/response service | used across existing modules | every catch block |
| `@nestjs/schedule` crons with a Redis lock | used across existing modules | reconciliation jobs (§10.2) |

---

## 3. Module architecture and SOLID conformance

### 3.1 Layers

At the top level, `sahal-money` is three concentric layers:

```
┌───────────────────────────────────────────────────────────────────┐
│ Controllers / DTOs / response-types           — OUR contract only  │
│   never see a provider payload; never import a provider adapter    │
├───────────────────────────────────────────────────────────────────┤
│ Services                                       — orchestration     │
│   routing, preconditions, state transitions, persistence           │
├───────────────────────────────────────────────────────────────────┤
│ Providers  (interface implementations)         — provider detail   │
│   one folder per provider; the only place a provider's shapes exist│
└───────────────────────────────────────────────────────────────────┘
```

### 3.2 The dependency rule

A provider's wire types are imported **only** inside that provider's own folder. Nothing in
`services/`, `controllers/`, `dtos/`, or `response-types/` may import from a provider folder
directly — they only ever see the shared provider interfaces and their return types. The same
applies to `entities/`, `events/`, and `types/`; in practice the rule is "everything under
`src/sahal-money/` except `providers/<provider-code>/` itself".

### 3.3 SOLID conformance

The abstraction is only worth its complexity if it actually holds. This table is the checklist a
reviewer should hold each PR against.

| Principle | How this design satisfies it | Where |
|---|---|---|
| **S** — Single responsibility | One service per bounded concern: routing, config, bank accounts, wallets, quotes, orders, transfers, transactions, webhooks, reconciliation. A provider adapter is split further into auth / http / mapper / provider so credential handling, transport, translation and orchestration never share a class. | §13 |
| **O** — Open/closed | A new provider is a new folder plus data rows. The registry (§6.3) discovers adapters from DI metadata, so **no shared logic is edited** — no `switch` to extend, no factory, service, controller, DTO, entity or migration to touch. The only edits outside the new folder are one enum value and one module import, both of which are declarations rather than behaviour. | §6.3, §18 |
| **L** — Liskov substitution | Every adapter is interchangeable behind the interfaces because (a) all return types are ours, never the provider's; (b) capabilities are declared by the adapter and only ever *narrowed* by data (§6.4); (c) a shared conformance test suite runs against every adapter (§17.2). | §6.1, §6.4, §17.2 |
| **I** — Interface segregation | `IMoneyProvider` is deliberately **not** one fat interface. It is a small mandatory core plus optional capability interfaces; a provider that cannot issue virtual accounts does not implement — and is never asked for — bank-account methods. | §6.1 |
| **D** — Dependency inversion | Services depend on `IMoneyProvider*` interfaces and injection tokens, never on a concrete adapter class. Adapters depend on the interface too, not on any service. The interface and its types are the only shared surface. | §6.1, §6.3 |

---

## 4. Data model — common entities and relationships

Seven tables, all prefixed `money_`. Every one follows the repo's conventions: numeric PK,
snake_case columns, `created_at`/`updated_at`, `constructor(obj?)`.

### 4.1 Entity map

```
                        ┌───────────────────────┐
                        │   MoneyProvider       │  one row per integrated provider
                        └───────────┬───────────┘
                                    │
        ┌───────────────┬───────────┼───────────────┬────────────────┐
        │               │           │               │                │
┌───────▼────────┐ ┌────▼────────┐ ┌▼─────────────┐ ┌▼─────────────┐
│ MoneyCorridor  │ │ MoneyProvi- │ │ MoneyProvi-  │ │ MoneyProvi-  │
│ (country/ccy   │ │ derAsset    │ │ derWallet    │ │ derCustomer  │
│  → provider)   │ │             │ │              │ │              │
└───────┬────────┘ └────┬────────┘ └────┬─────────┘ └────┬─────────┘
        │               │               │                │
  ┌─────▼─────┐   ┌─────▼──────────┐ ┌──▼───────────────┐│
  │ Country   │   │ SupportedTokens│ │SupportedAddresses││
  │ (geo)     │   │                │ │                  ││
  └───────────┘   └────────────────┘ └──────────────────┘│
                                                          │
        ┌──────────────────────┐          ┌───────────────▼──────┐
        │  MoneyBankAccount    │◄─────────┤     UserAccount      │
        │  VIRTUAL/WITHDRAWAL/ │          └───────────▲──────────┘
        │  REMITTER            │                      │
        └──────────┬───────────┘                      │
                   │                                  │
        ┌──────────▼──────────────────────────────────┴───────┐
        │              MoneyTransaction                       │
        │  BUY | SELL | DEPOSIT | WITHDRAW — current status    │
        └─────────────────────────────────────────────────────┘

        (price quotes are not modeled here — they live briefly in
         Redis and are described in §8.6, not in the database schema)
```

Everything the module needs — routing, catalogue, wallets, bank accounts, and the transaction ledger
— is represented by these seven tables. No table exists solely to copy data into another table, and
nothing that is naturally temporary (like a quote) is forced into permanent storage.

### 4.2 `MoneyProvider` — `money_provider`

The registry. One row per integrated provider; capabilities decide what the router may ask of it.

```ts
@Entity('money_provider')
@Index(['code'])
export class MoneyProvider {
	@PrimaryGeneratedColumn()
	id: number

	@Column({ type: 'enum', enum: MONEY_PROVIDER, unique: true })
	code: MONEY_PROVIDER

	@Column()
	name: string

	@Column({ nullable: true })
	logoUrl: string

	@Column({ name: 'is_enabled', default: false })
	isEnabled: boolean

	/**
	 * Which operations this provider may perform *in this deployment*. Read at runtime as
	 * `adapter.capabilities AND this column` — data can only ever DISABLE a capability the
	 * adapter declares, never enable one it does not implement (§6.4).
	 */
	@Column({ type: 'jsonb' })
	capabilities: MoneyProviderCapabilitiesType

	/** Provider-side account/tenant identifier for our organization. */
	@Column({ name: 'provider_account_ref', nullable: true })
	providerAccountRef: string

	/** Env-var key prefix used to resolve credentials at runtime. Never the credentials. */
	@Column({ name: 'credentials_key', nullable: true })
	credentialsKey: string

	@Column({ name: 'display_sequence', default: 0 })
	displaySequence: number

	@CreateDateColumn({ name: 'created_at' })
	createdAt: Date

	@UpdateDateColumn({ name: 'updated_at' })
	updatedAt: Date
}
```

```ts
/** types/money_fee.type.ts — display estimate on a corridor, and the provider's real schedule. */
export enum MONEY_FEE_DIRECTION {
	DEDUCTED = 'DEDUCTED',       // fee comes out of the requested amount
	ADDED_ON_TOP = 'ADDED_ON_TOP', // fee is charged in addition to the requested amount
}

export type MoneyFeeType = {
	direction: MONEY_FEE_DIRECTION
	percentage?: string          // decimal string, e.g. '0.1' for 0.1%
	flatAmount?: string
	minAmount?: string
	maxAmount?: string
}

/** Corridor-level, display only, explicitly an estimate (§15.6). */
export type MoneyFeeHintType = Partial<Record<MONEY_OPERATION, MoneyFeeType>>

/** Account-level, as reported by the provider. Drives pre-checks (§8.8), never the final figure. */
export type MoneyFeeScheduleType = {
	deposit?: MoneyFeeType
	withdraw?: MoneyFeeType
	syncedAt: string             // ISO-8601; a stale schedule is worse than none
}
```

```ts
export type MoneyProviderCapabilitiesType = {
	buy: boolean               // fiat -> stablecoin (mint)
	sell: boolean              // stablecoin -> fiat (burn)
	deposit: boolean           // fiat in, via virtual account
	withdraw: boolean          // fiat out, to external bank account
	quotes: boolean            // returns a priced quote before the order is placed
	virtualAccounts: boolean   // issues per-user virtual accounts
	withdrawalAccounts: boolean
	trustlines: boolean        // provider can submit a trustline for wallets IT custodies
	webhooks: boolean
	nonCustodialBurn: boolean  // user must send on-chain BEFORE the sell request
	cancellation: boolean      // an in-flight operation can be cancelled at the provider
	requiresKyc: boolean
}
```

> **What the flags actually change.** `quotes` decides whether `POST /quotes` (§8.6) returns a real,
> provider-priced quote or a trivial 1:1 one. `nonCustodialBurn` decides whether the sell flow
> requires an on-chain transfer before the sell request is submitted. `cancellation` decides whether
> `POST /orders/{ref}/cancel` is offered at all. In every case **the endpoint contract is identical**
> — only the adapter's internal implementation and the `capabilities` block in `GET /config` differ,
> so the frontend renders from data rather than from a hardcoded provider name.

### 4.3 `MoneyCorridor` — `money_corridor`

The routing table: which provider serves which country + currency + operation. Uses the existing
`geo.Country`.

```ts
@Entity('money_corridor')
@Index(['countryId', 'fiatCurrency', 'isEnabled'])
@Unique('money_corridor_provider_country_ccy', ['providerId', 'countryId', 'fiatCurrency'])
export class MoneyCorridor {
	@PrimaryGeneratedColumn()
	id: number

	@Column({ name: 'fiat_currency', length: 3 })
	fiatCurrency: string // ISO-4217

	/** Subset of the provider's capabilities that is live for THIS corridor. */
	@Column({ type: 'jsonb' })
	operations: MONEY_OPERATION[]

	@Column({ name: 'min_amount', type: 'numeric', precision: 38, scale: 8, nullable: true })
	minAmount: string

	@Column({ name: 'max_amount', type: 'numeric', precision: 38, scale: 8, nullable: true })
	maxAmount: string

	/** Informational only — real fees come back on the provider response. */
	@Column({ name: 'fee_hint', type: 'jsonb', nullable: true })
	feeHint: MoneyFeeHintType

	@Column({ name: 'payment_rails', type: 'jsonb', nullable: true })
	paymentRails: MONEY_PAYMENT_RAIL[]

	/**
	 * Per-corridor reconciliation window. Some rails legitimately settle in minutes and some in
	 * business days; a single global timeout would either give up too early or hide a stuck
	 * transaction for days. Drives the poller's terminal cut-off (§10.2).
	 */
	@Column({ name: 'settlement_timeout_hours', default: 72 })
	settlementTimeoutHours: number

	@Column({ name: 'priority', default: 0 })
	priority: number // higher wins when two providers cover the same corridor

	@Column({ name: 'is_enabled', default: true })
	isEnabled: boolean

	@CreateDateColumn({ name: 'created_at' })
	createdAt: Date

	@UpdateDateColumn({ name: 'updated_at' })
	updatedAt: Date

	@ManyToOne(() => MoneyProvider, (p) => p.id)
	@JoinColumn({ name: 'provider_id' })
	providerId: MoneyProvider

	@ManyToOne(() => Country, (c) => c.id)
	@JoinColumn({ name: 'country_id' })
	countryId: Country
}
```
### 4.4 `MoneyProviderAsset` — `money_provider_asset`

Stores *only* the provider-specific facts about a supported stablecoin; name, symbol, decimals,
logo, and chain all come from the existing `SupportedTokens` relation.

```ts
@Entity('money_provider_asset')
@Index(['providerId', 'isEnabled'])
@Unique('money_provider_asset_provider_token', ['providerId', 'supportedTokenId'])
@Unique('money_provider_asset_provider_ref', ['providerId', 'providerAssetRef'])
export class MoneyProviderAsset {
	@PrimaryGeneratedColumn()
	id: number

	/** The provider's own asset identifier. Echoed back in buy/sell payloads. */
	@Column({ name: 'provider_asset_ref' })
	providerAssetRef: string

	/** Provider's own network label for this asset. */
	@Column({ name: 'provider_network_ref', nullable: true })
	providerNetworkRef: string

	@Column({ name: 'requires_trustline', default: false })
	requiresTrustline: boolean

	@Column({ name: 'issuer_address', nullable: true })
	issuerAddress: string

	@Column({ name: 'fiat_currency', length: 3 })
	fiatCurrency: string // the fiat this asset is pegged to

	@Column({ name: 'is_enabled', default: true })
	isEnabled: boolean

	/** Raw provider asset payload, for support and for fields we have not modelled. */
	@Column({ name: 'provider_meta', type: 'jsonb', nullable: true })
	providerMeta: Record<string, any>

	@CreateDateColumn({ name: 'created_at' })
	createdAt: Date

	@UpdateDateColumn({ name: 'updated_at' })
	updatedAt: Date

	@ManyToOne(() => MoneyProvider, (p) => p.id)
	@JoinColumn({ name: 'provider_id' })
	providerId: MoneyProvider

	/** Everything non-provider — name, symbol, decimals, blockChain, address, logo. */
	@ManyToOne(() => SupportedTokens, (t) => t.id)
	@JoinColumn({ name: 'supported_token_id' })
	supportedTokenId: SupportedTokens
}
```

> **Note on the relation target.** A "provider asset" is a stablecoin-on-a-chain, which is what
> `SupportedTokens` models (`name`, `symbol`, `decimals`, `address`, `blockChain`, `chainId`).
> `SupportedAddresses` holds *user wallet addresses* instead, which is why the wallet mapping (§4.5)
> — the other provider-issued identifier a provider hands us — relates to `SupportedAddresses`, not
> this entity.

> **Catalogue sync is upsert-only, never delete.** `syncProviderAssets` (§10.2) sets
> `isEnabled = false` for assets that disappear from the provider's catalogue. Hard-deleting would
> break the FK from historical `MoneyTransaction` rows.

### 4.5 `MoneyProviderWallet` — `money_provider_wallet`

The provider-issued **wallet identifier** for a user address we registered. Relates to
`SupportedAddresses`.

```ts
@Entity('money_provider_wallet')
@Index(['providerId', 'userAccountId'])
@Unique('money_provider_wallet_provider_address_user', [
	'providerId',
	'supportedAddressId',
	'userAccountId',
])
export class MoneyProviderWallet {
	@PrimaryGeneratedColumn()
	id: number

	/** Provider's wallet identifier, required by buy/sell/burn calls. */
	@Column({ name: 'provider_wallet_ref' })
	providerWalletRef: string

	@Column({ name: 'wallet_kind', type: 'enum', enum: MONEY_WALLET_KIND, default: MONEY_WALLET_KIND.CUSTOMER })
	walletKind: MONEY_WALLET_KIND // CUSTOMER | PLATFORM

	@Column({ name: 'provider_network_ref', nullable: true })
	providerNetworkRef: string

	@Column({ name: 'trustline_status', type: 'enum', enum: MONEY_TRUSTLINE_STATUS, default: MONEY_TRUSTLINE_STATUS.NOT_REQUIRED })
	trustlineStatus: MONEY_TRUSTLINE_STATUS

	@Column({ name: 'nickname', nullable: true })
	nickname: string

	@Column({ name: 'is_active', default: true })
	isActive: boolean

	@Column({ name: 'last_synced_at', type: 'timestamp', nullable: true })
	lastSyncedAt: Date

	@Column({ name: 'provider_meta', type: 'jsonb', nullable: true })
	providerMeta: Record<string, any>

	@CreateDateColumn({ name: 'created_at' })
	createdAt: Date

	@UpdateDateColumn({ name: 'updated_at' })
	updatedAt: Date

	@ManyToOne(() => MoneyProvider, (p) => p.id)
	@JoinColumn({ name: 'provider_id' })
	providerId: MoneyProvider

	@ManyToOne(() => SupportedAddresses, (a) => a.id)
	@JoinColumn({ name: 'supported_address_id' })
	supportedAddressId: SupportedAddresses

	@ManyToOne(() => UserAccount, (u) => u.id)
	@JoinColumn({ name: 'user_account_id' })
	userAccountId: UserAccount
}
```

> **Why `userAccountId` is part of the unique key.** `SupportedAddresses` is unique on
> `(address, blockChain)` **globally**, and tracks its owners in a `userAccountIds` jsonb array — one
> row can therefore be shared by several users who imported the same address. A unique key of
> `(providerId, supportedAddressId)` alone would let the first user register an address and silently
> block every subsequent one. Ownership is asserted against `SupportedAddresses.userAccountIds` (and
> `userWalletId`) before `registerWallet()` is called.

### 4.6 `MoneyBankAccount` — `money_bank_account`

**Both virtual and withdrawal accounts, related to `UserAccount`.** One table, discriminated by
`kind`, because they share the majority of their columns and the frontend renders one list.

```ts
@Entity('money_bank_account')
@Index(['userAccountId', 'kind', 'status'])
@Index(['providerId', 'providerAccountRef'])
export class MoneyBankAccount {
	@PrimaryGeneratedColumn()
	id: number

	/** Our public id, returned to clients. Never expose the numeric PK or the provider's ref. */
	@Column({ name: 'reference', unique: true })
	reference: string

	@Column({ type: 'enum', enum: MONEY_BANK_ACCOUNT_KIND })
	kind: MONEY_BANK_ACCOUNT_KIND // VIRTUAL | WITHDRAWAL | REMITTER

	/** The provider-issued id we must echo back in withdrawal / buy / sell payloads. */
	@Column({ name: 'provider_account_ref', nullable: true })
	providerAccountRef: string

	/**
	 * For WITHDRAWAL accounts: the VIRTUAL account they settle from. Self-referencing FK.
	 */
	@ManyToOne(() => MoneyBankAccount, { nullable: true })
	@JoinColumn({ name: 'linked_virtual_account_id' })
	linkedVirtualAccountId: MoneyBankAccount

	@Column({ length: 3 })
	currency: string

	@Column({ nullable: true })
	nickname: string

	// ── Account identifiers. Deliberately generic so any country's rails fit. ─────
	/** The bank routing key — e.g. a sort code, routing number, or local equivalent. */
	@Column({ name: 'bank_code', nullable: true })
	bankCode: string

	@Column({ name: 'account_number', nullable: true })
	accountNumber: string

	@Column({ nullable: true })
	iban: string

	@Column({ nullable: true })
	swift: string

	/** Any alias-based payment identifier used in place of an account number. */
	@Column({ name: 'account_alias', nullable: true })
	accountAlias: string

	@Column({ name: 'bank_name', nullable: true })
	bankName: string

	// ── Account holder. Both the single-name and split-name forms are modelled because
	//    different rails require different ones, and name matching on inbound payments is a
	//    common compliance requirement. Which fields are mandatory is per-provider (§8.3).
	@Column({ name: 'account_holder_name', nullable: true })
	accountHolderName: string

	@Column({ name: 'account_holder_first_name', nullable: true })
	accountHolderFirstName: string

	@Column({ name: 'account_holder_last_name', nullable: true })
	accountHolderLastName: string

	@Column({ name: 'address_line1', nullable: true })
	addressLine1: string

	@Column({ name: 'address_line2', nullable: true })
	addressLine2: string

	/**
	 * Three address lines rather than a structured address, because the banking rails these
	 * accounts sit behind universally take free-form lines with per-provider length and charset
	 * limits. What each line must contain (street / city+postcode / country code, and which are
	 * mandatory) is the resolved provider's rule, validated per §8.3 — never hardcoded here.
	 */
	@Column({ name: 'address_line3', nullable: true })
	addressLine3: string

	@Column({ type: 'enum', enum: MONEY_BANK_ACCOUNT_STATUS, default: MONEY_BANK_ACCOUNT_STATUS.PENDING })
	status: MONEY_BANK_ACCOUNT_STATUS

	@Column({ name: 'provider_status', nullable: true })
	providerStatus: string // raw provider status, for support

	/**
	 * Fee rates the provider has configured for THIS account, as reported by the provider.
	 * Read-only mirror used for pre-checks and display; the authoritative fee is always the one
	 * on the operation's own response (§15.6).
	 */
	@Column({ name: 'provider_fee_schedule', type: 'jsonb', nullable: true })
	providerFeeSchedule: MoneyFeeScheduleType

	/** Last known balance, refreshed on read/webhook. Never authoritative for accounting. */
	@Column({ name: 'available_balance', type: 'numeric', precision: 38, scale: 8, nullable: true })
	availableBalance: string

	@Column({ name: 'balance_synced_at', type: 'timestamp', nullable: true })
	balanceSyncedAt: Date

	@Column({ name: 'is_default', default: false })
	isDefault: boolean

	@Column({ name: 'is_deleted', default: false })
	isDeleted: boolean

	@Column({ name: 'failed_reason', type: 'text', nullable: true })
	failedReason: string

	@Column({ name: 'provider_meta', type: 'jsonb', nullable: true })
	providerMeta: Record<string, any>

	@CreateDateColumn({ name: 'created_at' })
	createdAt: Date

	@UpdateDateColumn({ name: 'updated_at' })
	updatedAt: Date

	@ManyToOne(() => MoneyProvider, (p) => p.id)
	@JoinColumn({ name: 'provider_id' })
	providerId: MoneyProvider

	@ManyToOne(() => UserAccount, (u) => u.id)
	@JoinColumn({ name: 'user_account_id' })
	userAccountId: UserAccount

	@ManyToOne(() => Country, (c) => c.id, { nullable: true })
	@JoinColumn({ name: 'country_id' })
	countryId: Country
}
```

Uniqueness of `providerAccountRef` is a **partial** unique index, not a table constraint, so that a
soft-deleted row never blocks re-creating the same account:

Why one table and not two:

- The frontend renders one "my accounts" list; a single `kind` filter is simpler than a union query.
- `WITHDRAWAL → VIRTUAL` is a self-referencing foreign key, which keeps a provider's linked-account
  relationship explicit and queryable.
- `REMITTER` rows (who paid into our virtual account) arrive from webhooks and are never
  user-created; they get the same shape for free, which is what makes refunds and compliance
  lookups easy. A `REMITTER` row's `userAccountId` is the **owner of the virtual account that was
  paid into**, not the payer — the payer has no account with us. `isDefault` and the withdrawal
  fields are always false/null on these rows, and they are excluded from `GET /bank-accounts`
  unless `kind=REMITTER` is passed explicitly.

### 4.7 `MoneyTransaction` — `money_transaction`

**The single ledger for buy/sell and deposit/withdraw.** One row per user-visible money movement,
created once the movement actually happens — never earlier. It always reflects the current state of
that movement.

```ts
@Entity('money_transaction')
@Index(['userAccountId', 'type', 'status', 'createdAt'])
@Index(['userAccountId', 'createdAt'])
@Index(['providerId', 'providerRef'])
@Unique('money_transaction_provider_ref', ['providerId', 'providerRef'])
@Unique('money_transaction_idempotency', ['userAccountId', 'idempotencyKey'])
export class MoneyTransaction {
	@PrimaryGeneratedColumn()
	id: number

	/** Our public id, returned to clients. Never expose the numeric PK. */
	@Column({ name: 'reference', unique: true })
	reference: string // e.g. 'SM-BUY-20260812-7F3K9QXP'

	@Column({ type: 'enum', enum: MONEY_TX_TYPE })
	type: MONEY_TX_TYPE // BUY | SELL | DEPOSIT | WITHDRAW

	@Column({ type: 'enum', enum: MONEY_TX_STATUS, default: MONEY_TX_STATUS.CREATED })
	status: MONEY_TX_STATUS

	@Column({ name: 'sub_status', type: 'enum', enum: MONEY_TX_SUB_STATUS, nullable: true })
	subStatus: MONEY_TX_SUB_STATUS

	/** Client-supplied idempotency key. Replays return the original row. Unique PER USER (§15.3). */
	@Column({ name: 'idempotency_key', nullable: true })
	idempotencyKey: string

	/** SHA-256 of the canonicalised request body, so a replay of the same key with a DIFFERENT
	 *  body can be rejected rather than silently returning someone else's result (§15.3). */
	@Column({ name: 'idempotency_hash', nullable: true })
	idempotencyHash: string

	// ── Provider identifiers ─────────────────────────────────────────────────────
	/** Provider's primary id for this operation once submitted (trade id / withdrawal id). This
	 *  column, combined with providerId, is also the uniqueness guard described in §10.1 — a
	 *  provider cannot create two transaction rows for the same underlying operation. */
	@Column({ name: 'provider_ref', nullable: true })
	providerRef: string

	/**
	 * The provider's own quote id, copied over from the Redis-held quote (§8.6) when this row is
	 * created from one. Passed back to the provider on submission so it honors the locked-in rate.
	 * Only ever set for providers with capabilities.quotes = true.
	 */
	@Column({ name: 'provider_quote_ref', nullable: true })
	providerQuoteRef: string

	/** Provider's transaction id (the on-chain leg), when different from providerRef. */
	@Column({ name: 'provider_tx_ref', nullable: true })
	providerTxRef: string

	/** Raw current status string from the provider, kept alongside our normalised `status`. */
	@Column({ name: 'provider_status', nullable: true })
	providerStatus: string

	// ── Amounts. Always numeric strings, never floats. ────────────────────────────
	@Column({ name: 'fiat_currency', length: 3 })
	fiatCurrency: string

	@Column({ name: 'fiat_amount', type: 'numeric', precision: 38, scale: 8, nullable: true })
	fiatAmount: string

	@Column({ name: 'asset_amount', type: 'numeric', precision: 38, scale: 8, nullable: true })
	assetAmount: string

	@Column({ name: 'exchange_rate', type: 'numeric', precision: 38, scale: 18, nullable: true })
	exchangeRate: string // 1 for a 1:1 provider; real for an FX provider

	/** Provider fee as returned by the provider. Never computed locally. */
	@Column({ name: 'provider_fee', type: 'numeric', precision: 38, scale: 8, default: 0 })
	providerFee: string

	@Column({ name: 'platform_fee', type: 'numeric', precision: 38, scale: 8, default: 0 })
	platformFee: string

	@Column({ name: 'net_amount', type: 'numeric', precision: 38, scale: 8, nullable: true })
	netAmount: string // what the user actually receives

	// ── On-chain leg ─────────────────────────────────────────────────────────────
	@Column({ name: 'chain_tx_hash', nullable: true })
	chainTxHash: string

	@Column({ name: 'block_chain', type: 'enum', enum: BLOCKCHAINS, nullable: true })
	blockChain: BLOCKCHAINS

	@Column({ name: 'wallet_address', nullable: true })
	walletAddress: string

	// ── Ops ──────────────────────────────────────────────────────────────────────
	/** Populated (and overwritten) whenever status moves to FAILED. Reflects the latest failure only. */
	@Column({ name: 'failed_reason', type: 'text', nullable: true })
	failedReason: string

	@Column({ name: 'review_required', default: false })
	reviewRequired: boolean

	@Column({ name: 'retry_count', default: 0 })
	retryCount: number

	@Column({ name: 'completed_at', type: 'timestamp', nullable: true })
	completedAt: Date

	/** TTL for a not-yet-settled operation (e.g. a sell awaiting the user's on-chain transfer). */
	@Column({ name: 'expires_at', type: 'timestamp', nullable: true })
	expiresAt: Date

	/** Latest raw provider payload for this operation. Overwritten on every update — not an archive. */
	@Column({ name: 'provider_meta', type: 'jsonb', nullable: true })
	providerMeta: Record<string, any>

	@CreateDateColumn({ name: 'created_at' })
	createdAt: Date

	/** Updated on every status change. Combined with `status`, this is the full picture — see §4.7.1. */
	@UpdateDateColumn({ name: 'updated_at' })
	updatedAt: Date

	// ── Relations ────────────────────────────────────────────────────────────────
	@ManyToOne(() => MoneyProvider, (p) => p.id)
	@JoinColumn({ name: 'provider_id' })
	providerId: MoneyProvider

	@ManyToOne(() => UserAccount, (u) => u.id)
	@JoinColumn({ name: 'user_account_id' })
	userAccountId: UserAccount

	/** BUY: funding VA. SELL: settlement VA. DEPOSIT: destination VA. WITHDRAW: source VA. */
	@ManyToOne(() => MoneyBankAccount, { nullable: true })
	@JoinColumn({ name: 'source_bank_account_id' })
	sourceBankAccountId: MoneyBankAccount

	/** WITHDRAW: destination external account. DEPOSIT: remitter account. */
	@ManyToOne(() => MoneyBankAccount, { nullable: true })
	@JoinColumn({ name: 'destination_bank_account_id' })
	destinationBankAccountId: MoneyBankAccount

	@ManyToOne(() => MoneyProviderAsset, { nullable: true })
	@JoinColumn({ name: 'provider_asset_id' })
	providerAssetId: MoneyProviderAsset

	@ManyToOne(() => MoneyProviderWallet, { nullable: true })
	@JoinColumn({ name: 'provider_wallet_id' })
	providerWalletId: MoneyProviderWallet

	@ManyToOne(() => Country, (c) => c.id, { nullable: true })
	@JoinColumn({ name: 'country_id' })
	countryId: Country
}
```

**Why one table instead of separate trade / transfer tables:** the frontend and any external
consumer want a single chronological history endpoint with one response shape. Splitting the table
forces a UNION on every read and a second response type on every client. The cost is that a handful
of columns are null for any given `type`, which Postgres stores cheaply. The composite index
`(userAccountId, type, status, createdAt)` covers the type-filtered history query that the frontend
actually issues, so per-type reads stay fast without a separate table.

**The hottest query in the module is the poller's**, and it is highly selective — non-terminal rows
are a tiny fraction of the table. Give it a partial index rather than making it scan the `status`
index as the table grows:

**`reference` generation.** `SM-{TYPE}-{YYYYMMDD}-{8 chars}` where the suffix comes from a
crypto-random, unambiguous alphabet (no `0/O/1/I`). Generated in the service, inserted inside the
same transaction as the row; a unique-violation retries once with a new suffix. It is opaque by
contract — clients must never parse it.

#### 4.7.1 Current state only — no status history table

A status update is a plain, in-place write:

```sql
UPDATE money_transaction
SET status = $1, sub_status = $2, provider_status = $3, failed_reason = $4,
    provider_event_at = $5, updated_at = now()
WHERE id = $6
  -- ordering guard: never apply an event older than the one already applied
  AND (provider_event_at IS NULL OR provider_event_at <= $5)
  -- legality guard: the caller passes the set of statuses this transition may start from,
  -- taken from the §11.4 matrix, so legality and ordering are decided in ONE atomic statement
  AND status = ANY($7);
```

A zero-row result is not an error: it means another worker already applied a newer state, or the
transition was illegal. Both are logged at `warn` and acknowledged (§10.1 step 6).

Whatever the row's status was a moment ago is simply overwritten — the module does not keep an
append-only database log of every transition. `status`, `subStatus`, `providerStatus`,
`failedReason`, `providerEventAt` and `updatedAt` together describe *where things stand right now*,
which is what every part of the product actually needs: the frontend shows the user their order is
`IN_PROGRESS`, support looks up whether it's stuck, and the admin panel can override it if needed.

This keeps `MoneyTransaction` a plain, easy-to-reason-about row: one write path, no jsonb parsing,
no unbounded row growth, and one less thing to keep in sync during a status change.

**What replaces the table, at effectively zero cost:** every applied transition emits one structured
log line, which is what support and incident review actually consume:

```ts
this.logger.log(
  {
    event: 'money_tx_transition',
    reference, providerCode, type,
    from, to, subStatus, providerStatus,
    source, // WEBHOOK | POLL | API | ADMIN
    providerEventAt,
  },
  MoneyTransactionService.name,
)
```

That gives a queryable, time-ordered trail in the existing log stack without a table, without
migration weight, and without every transaction paying for a capability no product feature reads.
If a future compliance requirement needs a first-class, queryable audit trail, adding it is a
scoped, additive change (§20.5) — a dedicated log table written alongside the existing update, not a
redesign of `MoneyTransaction`.

### 4.8 `MoneyProviderCustomer` — `money_provider_customer`

Maps our `UserAccount` to a provider's own customer/user record, and caches that provider's KYC
verdict. Not every provider requires per-user KYC, but the entity is modeled up front so a provider
that does require it doesn't need a schema change to support it.

```ts
@Entity('money_provider_customer')
@Unique('money_provider_customer_provider_account', ['providerId', 'userAccountId'])
export class MoneyProviderCustomer {
	@PrimaryGeneratedColumn()
	id: number

	@Column({ name: 'provider_customer_ref', nullable: true })
	providerCustomerRef: string

	@Column({ name: 'kyc_status', type: 'enum', enum: MONEY_KYC_STATUS, default: MONEY_KYC_STATUS.NOT_REQUIRED })
	kycStatus: MONEY_KYC_STATUS

	@Column({ name: 'kyc_synced_at', type: 'timestamp', nullable: true })
	kycSyncedAt: Date

	@Column({ name: 'provider_meta', type: 'jsonb', nullable: true })
	providerMeta: Record<string, any>

	@CreateDateColumn({ name: 'created_at' })
	createdAt: Date

	@UpdateDateColumn({ name: 'updated_at' })
	updatedAt: Date

	@ManyToOne(() => MoneyProvider, (p) => p.id)
	@JoinColumn({ name: 'provider_id' })
	providerId: MoneyProvider

	@ManyToOne(() => UserAccount, (u) => u.id)
	@JoinColumn({ name: 'user_account_id' })
	userAccountId: UserAccount
}
```

When a provider requires per-user KYC, this reads from the existing `UserKyc` entity rather than
duplicating it (§20.2). `kycStatus` here is the **provider's** verdict on that user, which can
legitimately differ from ours.

---

## 5. Enums

All under `src/utils/enums/sahal-money/`, matching how other per-domain enum folders are organised
today.

```ts
// provider.enum.ts
export enum MONEY_PROVIDER {
	// one value per integrated provider, added as each provider is onboarded
}

// operation.enum.ts
export enum MONEY_OPERATION {
	BUY = 'BUY',
	SELL = 'SELL',
	DEPOSIT = 'DEPOSIT',
	WITHDRAW = 'WITHDRAW',
}

// transaction.enum.ts
export enum MONEY_TX_TYPE {
	BUY = 'BUY',           // fiat -> stablecoin (mint)
	SELL = 'SELL',         // stablecoin -> fiat (burn)
	DEPOSIT = 'DEPOSIT',   // fiat into the virtual account
	WITHDRAW = 'WITHDRAW', // fiat out to an external bank account
}

export enum MONEY_TX_STATUS {
	CREATED = 'CREATED',           // our row exists, provider not yet called (or call in doubt)
	PENDING = 'PENDING',           // provider accepted, awaiting action/hold
	IN_PROGRESS = 'IN_PROGRESS',   // provider or chain is processing
	IN_REVIEW = 'IN_REVIEW',       // compliance hold
	COMPLETED = 'COMPLETED',
	FAILED = 'FAILED',
	CANCELLED = 'CANCELLED',
	REFUNDED = 'REFUNDED',
	EXPIRED = 'EXPIRED',
}

/** The single definition of "done". Referenced by the poller (§10.2), the delete guard (§8.3),
 *  the in-flight balance rule (§8.8), and the transition matrix (§11.4). */
export const MONEY_TX_TERMINAL_STATUSES: readonly MONEY_TX_STATUS[] = [
	MONEY_TX_STATUS.COMPLETED,
	MONEY_TX_STATUS.FAILED,
	MONEY_TX_STATUS.CANCELLED,
	MONEY_TX_STATUS.REFUNDED,
	MONEY_TX_STATUS.EXPIRED,
] as const

export enum MONEY_TX_SUB_STATUS {
	AWAITING_DEPOSIT = 'AWAITING_DEPOSIT',
	AWAITING_ON_CHAIN_TRANSFER = 'AWAITING_ON_CHAIN_TRANSFER', // non-custodial burn
	AWAITING_CHAIN_CONFIRMATION = 'AWAITING_CHAIN_CONFIRMATION',
	AWAITING_PROVIDER_SETTLEMENT = 'AWAITING_PROVIDER_SETTLEMENT',
	AWAITING_PROVIDER_ACK = 'AWAITING_PROVIDER_ACK', // submitted, outcome not yet known (§11.5)
	NAME_MISMATCH = 'NAME_MISMATCH',
	LIMIT_EXCEEDED = 'LIMIT_EXCEEDED',
	INSUFFICIENT_BALANCE = 'INSUFFICIENT_BALANCE',
	TRUSTLINE_MISSING = 'TRUSTLINE_MISSING',
	PROVIDER_ERROR = 'PROVIDER_ERROR',
}

// bank_account.enum.ts
export enum MONEY_BANK_ACCOUNT_KIND {
	VIRTUAL = 'VIRTUAL',       // receives fiat
	WITHDRAWAL = 'WITHDRAWAL', // receives payouts
	REMITTER = 'REMITTER',     // read-only, discovered from deposits
}

export enum MONEY_BANK_ACCOUNT_STATUS {
	PENDING = 'PENDING',
	ACTIVE = 'ACTIVE',
	SUSPENDED = 'SUSPENDED',
	BLACKLISTED = 'BLACKLISTED',
	REJECTED = 'REJECTED',
	DELETED = 'DELETED',
}

// wallet.enum.ts
export enum MONEY_WALLET_KIND {
	CUSTOMER = 'CUSTOMER', // a user's own wallet — WE sign for it, not the provider
	PLATFORM = 'PLATFORM', // a wallet the platform itself controls (e.g. for settlement)
}

export enum MONEY_TRUSTLINE_STATUS {
	NOT_REQUIRED = 'NOT_REQUIRED',
	REQUIRED = 'REQUIRED',
	PENDING = 'PENDING',
	ACTIVE = 'ACTIVE',
	FAILED = 'FAILED',
}

// kyc.enum.ts
export enum MONEY_KYC_STATUS {
	NOT_REQUIRED = 'NOT_REQUIRED',
	NOT_STARTED = 'NOT_STARTED',
	PENDING = 'PENDING',
	APPROVED = 'APPROVED',
	REJECTED = 'REJECTED',
}

// webhook.enum.ts — the kind of inbound event, used only while parsing a webhook (§10)
export enum MONEY_WEBHOOK_EVENT {
	DEPOSIT = 'DEPOSIT',
	WITHDRAWAL = 'WITHDRAWAL',
	BANK_ACCOUNT_UPDATE = 'BANK_ACCOUNT_UPDATE',
	TRADE_UPDATE = 'TRADE_UPDATE',
	UNKNOWN = 'UNKNOWN', // parsed successfully but not a type we act on — ack and log
}

// payment_rail.enum.ts — extend as new corridors are added
export enum MONEY_PAYMENT_RAIL {
	INSTANT = 'INSTANT',       // same-provider instant-payments rail
	STANDARD = 'STANDARD',     // standard clearing / batch rail
	RTGS = 'RTGS',
	SWIFT = 'SWIFT',
}

// provider_error.enum.ts — the canonical failure taxonomy every adapter maps onto (§6.5)
export enum MONEY_PROVIDER_ERROR {
	UNAVAILABLE = 'UNAVAILABLE',           // connectivity, TLS, DNS, provider 5xx
	AUTH = 'AUTH',                         // credential / token / clock problem
	FORBIDDEN = 'FORBIDDEN',               // allowlist, cert, or account not permitted
	RATE_LIMITED = 'RATE_LIMITED',
	VALIDATION = 'VALIDATION',             // field-level rejection, user-fixable
	LIMIT_EXCEEDED = 'LIMIT_EXCEEDED',
	INSUFFICIENT_BALANCE = 'INSUFFICIENT_BALANCE',
	NOT_FOUND = 'NOT_FOUND',
	CONFLICT = 'CONFLICT',                 // duplicate / already-processed at the provider
	INDETERMINATE = 'INDETERMINATE',       // timeout on a mutating call — outcome unknown (§11.5)
	UNKNOWN = 'UNKNOWN',
}
```

New `RESPONSE_MESSAGES` entries (in the existing enum file, `SAHAL_MONEY_`-prefixed):

```ts
SAHAL_MONEY_PROVIDERS = 'Money providers fetched successfully',
SAHAL_MONEY_CONFIG = 'Money configuration fetched successfully',
SAHAL_MONEY_ASSETS = 'Money assets fetched successfully',
SAHAL_MONEY_BANK_ACCOUNT_CREATED = 'Bank account created successfully',
SAHAL_MONEY_BANK_ACCOUNTS = 'Bank accounts fetched successfully',
SAHAL_MONEY_BANK_ACCOUNT_UPDATED = 'Bank account updated successfully',
SAHAL_MONEY_BANK_ACCOUNT_DELETED = 'Bank account deleted successfully',
SAHAL_MONEY_WALLET_LINKED = 'Wallet linked successfully',
SAHAL_MONEY_ORDER_CREATED = 'Order created successfully',
SAHAL_MONEY_ORDERS = 'Orders fetched successfully',
SAHAL_MONEY_TRANSACTIONS = 'Transactions fetched successfully',
SAHAL_MONEY_SELL_INSTRUCTIONS = 'Sell instructions fetched successfully',
SAHAL_MONEY_WITHDRAWAL_CREATED = 'Withdrawal request created successfully',
SAHAL_MONEY_NO_PROVIDER_FOR_CORRIDOR = 'No provider available for this country and currency',
SAHAL_MONEY_OPERATION_NOT_SUPPORTED = 'This operation is not supported by the selected provider',
SAHAL_MONEY_BANK_ACCOUNT_NOT_FOUND = 'Bank account not found',
SAHAL_MONEY_BANK_ACCOUNT_NOT_ACTIVE = 'Bank account is not active',
SAHAL_MONEY_TRUSTLINE_REQUIRED = 'A trustline is required before this asset can be received',
SAHAL_MONEY_LIMIT_EXCEEDED = 'Amount exceeds the allowed transaction limit',
SAHAL_MONEY_INSUFFICIENT_BALANCE = 'Insufficient available balance for this amount and its fees',
SAHAL_MONEY_PROVIDER_UNAVAILABLE = 'Provider is temporarily unavailable, please try again',
SAHAL_MONEY_QUOTE_CREATED = 'Quote created successfully',
SAHAL_MONEY_QUOTE_NOT_FOUND = 'Quote not found or already used',
SAHAL_MONEY_QUOTE_EXPIRED = 'Quote has expired, please request a new one',
SAHAL_MONEY_IDEMPOTENCY_CONFLICT = 'This idempotency key was already used with a different request',
SAHAL_MONEY_OPERATION_IN_DOUBT = 'This request is being confirmed with the provider, please check back shortly',
```

---

## 6. Provider abstraction and separation

### 6.1 Segregated interfaces

A single 25-method interface would force every adapter to stub methods it cannot support, and every
service to trust a method that might throw `NotImplemented`. Instead the contract is a **small
mandatory core plus optional capability interfaces**, each one matching a flag on
`MoneyProviderCapabilitiesType`.

```ts
// src/sahal-money/providers/money_provider.interface.ts

/** Implemented by every provider, without exception. */
export interface IMoneyProvider {
	readonly code: MONEY_PROVIDER

	/** What this adapter is actually able to do. Source of truth; data may narrow it (§6.4). */
	readonly capabilities: MoneyProviderCapabilitiesType

	/**
	 * Cheap liveness probe. Must not mutate anything and must never throw (§17.2).
	 * It reports transport and credential health SEPARATELY, because they fail for different
	 * reasons and need different responses:
	 *   { transport: 'UP' | 'DOWN', auth: 'UP' | 'DOWN' | 'UNKNOWN', latencyMs, checkedAt }
	 * `transport` answers "can we reach them at all" (TLS, DNS, allowlist); `auth` answers
	 * "would a real call succeed". The circuit breaker's HALF_OPEN probe (§7.3) requires BOTH
	 * to be UP — otherwise a revoked credential would trip the breaker and a transport-only
	 * probe would immediately close it again.
	 */
	healthCheck(): Promise<MoneyHealthType>

	/** Pull the provider's catalogue so MoneyProviderAsset rows can be synced. */
	listAssets(): Promise<ProviderAssetType[]>
	listNetworks(): Promise<ProviderNetworkType[]>

	/** Read the current state of any operation we submitted. The backbone of reconciliation. */
	getOperationStatus(ref: string): Promise<ProviderOperationType>
}

/** capabilities.virtualAccounts || capabilities.withdrawalAccounts */
export interface IBankAccountCapableProvider extends IMoneyProvider {
	createBankAccount(input: CreateProviderBankAccountInput): Promise<ProviderBankAccountType>
	updateBankAccount(ref: string, input: UpdateProviderBankAccountInput): Promise<ProviderBankAccountType>
	deleteBankAccount(ref: string): Promise<void>
	getBankAccount(ref: string): Promise<ProviderBankAccountType>
	getBankAccountBalance(ref: string): Promise<ProviderBalanceType>
	getBankAccountStatement(ref: string, input: StatementQueryInput): Promise<ProviderStatementEntryType[]>
	/** Static rendering data for "where do I send my money" screens. */
	getDepositInstructions(input: DepositInstructionsInput): Promise<ProviderDepositInstructionsType>
}

/** capabilities.buy || capabilities.sell */
export interface IWalletCapableProvider extends IMoneyProvider {
	registerWallet(input: RegisterProviderWalletInput): Promise<ProviderWalletType>
	syncWallet(ref: string): Promise<ProviderWalletType>
}

/** capabilities.trustlines — only for wallets the PROVIDER custodies (§6.7) */
export interface ITrustlineCapableProvider extends IMoneyProvider {
	createTrustline(input: CreateTrustlineInput): Promise<ProviderTrustlineType>
	getTrustlineStatus(input: TrustlineQueryInput): Promise<ProviderTrustlineType>
}

/** capabilities.quotes */
export interface IQuoteCapableProvider extends IMoneyProvider {
	getQuote(input: QuoteInput): Promise<ProviderQuoteType>
}

/** capabilities.buy */
export interface IBuyCapableProvider extends IMoneyProvider {
	submitBuy(input: SubmitBuyInput): Promise<ProviderOperationType>
}

/** capabilities.sell */
export interface ISellCapableProvider extends IMoneyProvider {
	/**
	 * For nonCustodialBurn providers, returns the address the user must send to, plus a
	 * memo/tag where the chain needs one. For custodial providers, returns
	 * `depositAddress: null` and `transferRequired: false`. Called before submitSell().
	 */
	getSellInstructions(input: SellInstructionsInput): Promise<ProviderSellInstructionsType>
	submitSell(input: SubmitSellInput): Promise<ProviderOperationType>
}

/** capabilities.withdraw */
export interface IWithdrawCapableProvider extends IMoneyProvider {
	submitWithdrawal(input: SubmitWithdrawalInput): Promise<ProviderOperationType>
}

/** capabilities.cancellation */
export interface ICancelCapableProvider extends IMoneyProvider {
	cancelOperation(ref: string): Promise<ProviderOperationType>
}

/** capabilities.webhooks */
export interface IWebhookCapableProvider extends IMoneyProvider {
	/** Constant-time verification against the configured secret. Never throws. */
	verifyWebhook(headers: Record<string, string>, rawBody: Buffer): boolean
	parseWebhook(payload: Record<string, any>): NormalisedWebhookType
}

/** capabilities.requiresKyc */
export interface IKycCapableProvider extends IMoneyProvider {
	upsertCustomer(input: UpsertProviderCustomerInput): Promise<ProviderCustomerType>
	getCustomerKycStatus(ref: string): Promise<ProviderCustomerType>
}
```

**Capability-to-interface map** — the table the conformance suite (§17.2) asserts against:

| Capability flag | Interface it gates |
|---|---|
| `virtualAccounts` \|\| `withdrawalAccounts` \|\| `deposit` | `IBankAccountCapableProvider` |
| `buy` \|\| `sell` | `IWalletCapableProvider` |
| `trustlines` | `ITrustlineCapableProvider` |
| `quotes` | `IQuoteCapableProvider` |
| `buy` | `IBuyCapableProvider` |
| `sell` | `ISellCapableProvider` |
| `withdraw` | `IWithdrawCapableProvider` |
| `cancellation` | `ICancelCapableProvider` |
| `webhooks` | `IWebhookCapableProvider` |
| `requiresKyc` | `IKycCapableProvider` |
| `nonCustodialBurn` | **none** — it changes behaviour *inside* `ISellCapableProvider`, not which interface is implemented |

Services obtain a *narrowed* adapter, so the capability check and the type check are the same
operation and neither can be forgotten:

```ts
// providers/money_provider.guards.ts
export const isBuyCapable = (p: IMoneyProvider): p is IBuyCapableProvider =>
	p.capabilities.buy && typeof (p as IBuyCapableProvider).submitBuy === 'function'
// …one guard per capability interface
```

```ts
// in a service — the only sanctioned way to reach a capability method
const provider = this.registry.require(providerRow.code, isBuyCapable, MONEY_OPERATION.BUY)
const result = await provider.submitBuy(input) // fully typed, capability already asserted
```

### 6.2 Our return types, never theirs

The key discipline: **every return type is ours**. `ProviderOperationType` is:

```ts
export type ProviderOperationType = {
	providerRef: string
	providerTxRef?: string
	/**
	 * Already normalised by the adapter. `null` means "the provider reported a status this
	 * adapter does not recognise" — the service leaves `status` untouched, records
	 * `providerStatus`, logs at `warn` and alerts. An adapter must never guess.
	 */
	status: MONEY_TX_STATUS | null
	subStatus?: MONEY_TX_SUB_STATUS
	providerStatus: string        // raw, kept for support
	fiatAmount?: string
	assetAmount?: string
	exchangeRate?: string
	providerFee?: string
	netAmount?: string
	chainTxHash?: string
	failedReason?: string
	/** The provider's own timestamp for this state. Drives the monotonic guard (§10.1). */
	occurredAt?: Date
	raw: Record<string, any>      // stored to providerMeta, after redaction (§15.4)
}
```

Amount fields are **decimal strings in major units** on every provider type, regardless of what the
provider's own wire format uses. Minor-unit conversion, float parsing, and rounding are the
adapter's job, done once at the boundary, so no service ever has to ask what units it is holding.

### 6.3 The registry — open for extension, closed for modification

The existing store-provider factory uses a `switch`, which means every new provider edits a shared
file. That is the one place the previous design still violated OCP, and it is avoidable: NestJS can
collect implementations for us.

NestJS has no Angular-style `multi: true` provider, so adapters are collected with
`DiscoveryService` and a marker decorator instead. Each adapter marks itself; the registry finds
them at boot.

```ts
// providers/money_provider.decorator.ts
export const MONEY_PROVIDER_ADAPTER = 'MONEY_PROVIDER_ADAPTER'
export const MoneyProviderAdapter = (): ClassDecorator =>
	SetMetadata(MONEY_PROVIDER_ADAPTER, true)
```

```ts
// each adapter marks itself and is provided by its own module — nothing central changes
@Injectable()
@MoneyProviderAdapter()
export class SomeProvider implements IMoneyProvider, IBuyCapableProvider { /* … */ }
```

```ts
@Injectable()
export class MoneyProviderRegistryService implements OnModuleInit {
	private readonly logger = new Logger(MoneyProviderRegistryService.name)
	private readonly adapters = new Map<MONEY_PROVIDER, IMoneyProvider>()

	constructor(
		private readonly discoveryService: DiscoveryService,
		private readonly reflector: Reflector,
		private readonly exceptionService: ExceptionService
	) {}

	onModuleInit(): void {
		const discovered = this.discoveryService
			.getProviders()
			.filter((w) => w.metatype && this.reflector.get(MONEY_PROVIDER_ADAPTER, w.metatype))
			.map((w) => w.instance as IMoneyProvider)

		for (const adapter of discovered) {
			if (this.adapters.has(adapter.code)) {
				throw new Error(`Duplicate money provider adapter for code: ${adapter.code}`)
			}
			this.adapters.set(adapter.code, adapter)
		}
		this.logger.log(`Registered money providers: ${[...this.adapters.keys()].join(', ')}`)
	}

	get(code: MONEY_PROVIDER): IMoneyProvider {
		const adapter = this.adapters.get(code)
		if (!adapter) {
			// sendBadRequestException is declared `: never` so TypeScript narrows past this point
			this.exceptionService.sendBadRequestException(`${RESPONSE_MESSAGES.INVALID_PROVIDER}: ${code}`)
		}
		return adapter
	}

	/** Resolve + narrow + assert capability in one call. The only sanctioned access path. */
	require<T extends IMoneyProvider>(
		code: MONEY_PROVIDER,
		guard: (p: IMoneyProvider) => p is T,
		operation: MONEY_OPERATION
	): T {
		const adapter = this.get(code)
		if (!guard(adapter)) {
			this.exceptionService.sendBadRequestException(
				`${RESPONSE_MESSAGES.SAHAL_MONEY_OPERATION_NOT_SUPPORTED}: ${operation}`
			)
		}
		return adapter
	}
}
```

Adding a provider means adding a folder, one `MONEY_PROVIDER` enum value, and one module import.
**No branching logic anywhere is edited** — there is no `switch` to extend and no shared service,
controller, DTO, entity, or migration to touch. That is the practical meaning of open/closed here;
a declaration that a module exists is not the same as a behavioural change to a shared file.

Capability *policy* (is this operation live for this corridor, is the provider healthy) belongs to
the router (§7), not to the registry; the registry only resolves and narrows.

### 6.4 Capabilities: declared by code, narrowed by data

The adapter's `capabilities` is the truth about what the code can do. `money_provider.capabilities`
in the database is an **operational mask**: it may turn a capability off for a deployment, but it
can never turn one on.

```ts
const effective = intersectCapabilities(adapter.capabilities, providerRow.capabilities)
```

At boot, the module asserts that no database row claims a capability its adapter does not declare,
and refuses to start if one does. Without this, an admin toggling a checkbox could route real money
into a method that does not exist — an LSP violation introduced by data rather than by code.

### 6.5 Provider error taxonomy

Adapters do not throw HTTP exceptions and services do not read HTTP status codes. Adapters throw one
typed error; the service layer maps it once, in one place.

```ts
export class MoneyProviderError extends Error {
	constructor(
		readonly code: MONEY_PROVIDER_ERROR,
		readonly providerCode: MONEY_PROVIDER,
		/** Safe for a client to see. Never the provider's raw text (§15.4). */
		readonly publicMessage: string,
		/** Full provider detail — logged, never serialised to a client. */
		readonly detail?: Record<string, any>,
		readonly retryable = false
	) {
		super(publicMessage)
	}
}
```

| `MONEY_PROVIDER_ERROR` | Our HTTP response | Retry? | Ops action |
|---|---|---|---|
| `UNAVAILABLE` | `503 SAHAL_MONEY_PROVIDER_UNAVAILABLE` | yes, with backoff | infra or provider-side — page on-call if sustained |
| `AUTH` | `503` + alert | once, after a forced re-auth | credentials, token lifecycle, or clock skew |
| `FORBIDDEN` | `503` + alert | no | allowlist / certificate / account not permitted |
| `RATE_LIMITED` | `503` | yes, backoff + circuit-break | shape traffic; stop retrying |
| `VALIDATION` | `400` with the offending field named | no | user-facing |
| `LIMIT_EXCEEDED` | `400 SAHAL_MONEY_LIMIT_EXCEEDED` | no | user-facing |
| `INSUFFICIENT_BALANCE` | `400` + `subStatus: INSUFFICIENT_BALANCE` | no | user-facing |
| `NOT_FOUND` | `404` | no | usually a stale reference |
| `CONFLICT` | `409` | no | already processed — reconcile, do not resubmit |
| `INDETERMINATE` | `202 SAHAL_MONEY_OPERATION_IN_DOUBT` | **never automatically** | reconcile via `getOperationStatus` (§11.5) |
| `UNKNOWN` | `503` + alert | no | adapter mapping gap — fix the mapper |

**Never** surface a provider's raw error string to a client. Log it with the transaction reference;
return one of ours.

### 6.6 Provider-owned authentication

Every provider owns its authentication strategy entirely behind its adapter. A provider's credential
model — API keys, OAuth, mutual TLS, short-lived tokens, or any combination — never appears outside
its own folder, and no service, controller, or entity has an opinion about it.

Where a provider issues short-lived tokens, the pattern is:

- cache the token in Redis under `sahal-money:{providerCode}:token:{env}` — provider code
  lowercased, as in every `sahal-money:*` key — with a TTL derived from
  the provider's own stated expiry minus a safety margin — never a separately-configured constant
  that can drift from reality;
- guard the refresh with a distributed lock (`…:token:lock`) so N concurrent requests trigger one
  refresh rather than N, which is also what keeps us under a provider's auth rate limit;
- on an auth failure, ladder: refresh → full re-login → `MoneyProviderError(AUTH)` + alert;
- **never automatically retry a mutating call on an auth failure** without first reading the
  operation's status back (§11.5). Reads may retry freely.

### 6.7 Trustlines and who signs

A trustline is an on-chain authorisation that must be signed by the **holder of the wallet**. That
makes it a wallet-layer concern, not automatically a provider one:

| Wallet kind | Who submits the trustline | Provider interface involved |
|---|---|---|
| `PLATFORM` (provider- or platform-custodied) | The provider, via `ITrustlineCapableProvider.createTrustline()` | yes |
| `CUSTOMER` (the user's own, non-custodial address) | **We do**, through the existing wallet signing flow — the provider cannot sign for a key it does not hold | no; the provider is only read for `requiresTrustline` and, where available, `getTrustlineStatus()` |

`POST /sahal-money/wallets/{reference}/trustline` (§8.5) therefore branches on `walletKind`, not on
the provider. This distinction is easy to miss because a provider's API usually *exposes* a
trustline endpoint — but that endpoint only works for wallets it custodies. Getting it wrong is a
guaranteed integration bug: the call appears to succeed at the provider and the user's mint then
fails on-chain.

---

## 7. Dynamic routing — how a provider is chosen

### 7.1 Resolution

```
request (userAccount, operation, currency?, assetId?)
        │
        ├─ 1. resolve country: explicit countryId → else UserAccount.countryId → else 400
        ├─ 2. resolve currency: explicit → else Country currency → else 400
        ├─ 3. money_corridor WHERE countryId, fiatCurrency, isEnabled
        │      AND operations @> '["<OPERATION>"]'::jsonb
        │      ORDER BY priority DESC, id ASC
        ├─ 4. filter by provider.isEnabled AND effectiveCapabilities[CAPABILITY_BY_OPERATION[operation]]
        ├─ 5. filter by health (Redis circuit-breaker state, §7.3)
        ├─ 6. if assetId given → require an enabled money_provider_asset for that provider
        │      AND asset.fiatCurrency == corridor.fiatCurrency   (peg guard, §8.6)
        └─ 7. none left → 400 SAHAL_MONEY_NO_PROVIDER_FOR_CORRIDOR
```

`ORDER BY priority DESC, id ASC` — the tiebreak matters, otherwise two equal-priority corridors
route non-deterministically and a support ticket becomes unreproducible.

`MONEY_OPERATION` values are uppercase and `MoneyProviderCapabilitiesType` keys are lowercase, so
step 4 goes through one explicit map rather than an ad-hoc case conversion — the two enums are
allowed to diverge, and a missing entry must be a compile error, not a silently-undefined lookup:

```ts
export const CAPABILITY_BY_OPERATION: Record<MONEY_OPERATION, keyof MoneyProviderCapabilitiesType> = {
	[MONEY_OPERATION.BUY]: 'buy',
	[MONEY_OPERATION.SELL]: 'sell',
	[MONEY_OPERATION.DEPOSIT]: 'deposit',
	[MONEY_OPERATION.WITHDRAW]: 'withdraw',
}
```

### 7.2 Notes

- **The geo hook is `Country`.** `country.currencySymbol` already exists and is populated, but it is
  nullable and is not guaranteed to hold an ISO-4217 code. Add a nullable `currency_code` column to
  `country` in the same manual migration and backfill it for the countries we serve — cheaper than a
  lookup table, and it keeps `geo` as the single source of truth. Routing reads `currency_code` and
  falls back to nothing: an unpopulated corridor country is a configuration error, not a guess.
- **A resolved provider is pinned onto the transaction row at creation.** Later status polls,
  webhooks and retries use `MoneyTransaction.providerId` and never re-resolve. Otherwise a corridor
  edit mid-flight would orphan an in-flight transaction. A quote (§8.6) pins its provider the same
  way inside its Redis payload.
- **Corridor changes are data.** Enabling a country is a row plus a cache invalidation, not a deploy.
- **Caching.** Corridor lookups are cached in Redis under
  `sahal-money:corridor:{countryId}:{currency}` for `SAHAL_MONEY_CORRIDOR_CACHE_TTL_SECONDS`,
  invalidated explicitly by the admin write endpoints (§9). The cache holds the resolved corridor
  plus provider row, not the health state — health is always read live.

### 7.3 Circuit breaker

Referenced by step 5 above and by the reconciliation jobs; specified here so both use the same one.

State lives in Redis, per provider, so every instance sees the same verdict:

| Key | Meaning |
|---|---|
| `sahal-money:cb:{providerCode}:state` | `CLOSED` \| `OPEN` \| `HALF_OPEN` |
| `sahal-money:cb:{providerCode}:failures` | rolling failure count, windowed |
| `sahal-money:cb:{providerCode}:opened_at` | when it tripped |

Rules:

- Count only `UNAVAILABLE`, `RATE_LIMITED`, and `AUTH` errors as failures. A `VALIDATION` error is
  the user's problem, not the provider's, and must never trip the breaker.
- `CLOSED → OPEN` at `SAHAL_MONEY_CB_FAILURE_THRESHOLD` failures within
  `SAHAL_MONEY_CB_WINDOW_SECONDS`.
- `OPEN` for `SAHAL_MONEY_CB_OPEN_SECONDS`, then `HALF_OPEN`: a single probe (the health check) is
  allowed through. It closes the breaker only if **both** `transport` and `auth` report `UP` (§6.1) —
  a probe that only proves the connection is reachable would close a breaker that an expired
  credential opened, and flap forever.
- While `OPEN`, the router skips the provider, user-facing calls fail fast with
  `SAHAL_MONEY_PROVIDER_UNAVAILABLE`, and the poller **still runs** — reconciliation reads must not
  be starved by a breaker that exists to protect writes.
- Admins can force-close a breaker (§9) after fixing the underlying cause.

### 7.4 Outbound rate limiting

Distinct from the breaker, which reacts to failure. A shared Redis token bucket per provider
(`sahal-money:rate:{providerCode}`) caps outbound requests at
`<PROVIDER_CODE>_MAX_REQUESTS_PER_SECOND` across all instances, so a batch job and live user traffic
cannot together exceed a provider's published limit. Requests that cannot get a token wait briefly,
then fail as `RATE_LIMITED` rather than queueing without bound.

---

## 8. Dynamic APIs — public surface

Base path: `/sahal-money`. Guard: `JwtAuthGuard` (same as the rest of the app; it accepts JWT and the
existing legacy session mechanism). External platforms get the identical paths behind the existing
partner guard.

Every response uses the repo-standard envelope:

```json
{ "message": "…", "data": { }, "status": 200 }
```

Conventions across all endpoints: `pageNum`/`pageSize` from `PaginationDTO`; amounts as **strings**;
timestamps ISO-8601 UTC; our `reference` is the public id, never the numeric PK, and never a
provider's id.

### 8.1 `GET /sahal-money/config`

What this user can do, in their country. The frontend calls this first and renders from it — no
hardcoded provider knowledge on the client.

Query: `countryId?` (defaults to the user's country)

Returns: resolved country, `fiatCurrency`, live `operations`, the resolved `provider` (code, name,
logo), its **effective** `capabilities` (§6.4), corridor `limits`, `paymentRails`, `feeHint`, and the
`assets[]` catalogue for that corridor. `400 SAHAL_MONEY_NO_PROVIDER_FOR_CORRIDOR` when the country
has no live corridor — which is also the frontend's cue to offer a widget ramp instead (§1.4).

### 8.2 `GET /sahal-money/assets`

Query: `countryId?`, `fiatCurrency?`, `blockChain?`. Same `assets[]` shape as `/config`, split out so
the buy screen can refresh the asset list without re-reading everything.

### 8.3 Bank accounts

`POST /sahal-money/bank-accounts` creates **either** kind — `kind` is the discriminator, the rest of
the body validated conditionally against the *resolved provider's* rules, never against a constant:

| Condition | Rule |
|---|---|
| `kind=VIRTUAL` and the corridor's provider requires full banking details | name/address fields required per the resolved provider's own rules |
| any name/address field | length and charset constraints validated per the resolved provider's own rules |
| `kind=WITHDRAWAL` | `linkedVirtualAccountReference` required and must resolve to the caller's own `VIRTUAL` account |
| `kind=REMITTER` | rejected — system-created only |

`providerAccountRef` is **never** returned to clients (§15.2). Withdrawal account numbers are masked
on list; full value only on the detail endpoint.

- `GET /sahal-money/bank-accounts` — list, filterable by `kind?`, `status?`, `currency?`. Excludes
  `REMITTER` unless explicitly requested.
- `GET /sahal-money/bank-accounts/{reference}` — detail + a live balance refresh for `VIRTUAL`
  accounts (cached for `SAHAL_MONEY_BALANCE_CACHE_TTL_SECONDS` to avoid excess provider calls).
- `PATCH /sahal-money/bank-accounts/{reference}` — `nickname`, `isDefault`, holder name/address. The
  service decides which provider call each field maps to — some providers route identity changes
  through a different verb or a reason-coded change request than cosmetic ones. **Clients never see
  that distinction.**
- `DELETE /sahal-money/bank-accounts/{reference}` — soft-delete locally (`isDeleted = true` **and**
  `status = DELETED`, always together — `isDeleted` is what the partial unique index and every query
  filter on, `status` is what the client sees), then delete at the provider.
  Rejected with `409` if any `MoneyTransaction` referencing it is in a non-terminal status, or if a
  `WITHDRAWAL` account still links to it.
- `GET /sahal-money/bank-accounts/{reference}/statement` — normalised balance-movement records,
  paginated, read live from the provider.

### 8.4 `GET /sahal-money/deposit-instructions`

Pure rendering data: account name, `bankCode` + a `bankCodeLabel` that lets one component render the
correct local label for the routing key (a sort code, a routing number, or any other local
equivalent) depending on the corridor without a client-side switch, `accountAlias` where the corridor
supports one, available `rails[]` with estimated settlement times, and compliance notes (e.g.
name-matching requirements). Every string is data, so a new corridor needs no frontend release.

### 8.5 Wallets

- `POST /sahal-money/wallets/link` — registers one of the user's existing addresses with the
  provider so it can receive minted assets. Resolves/creates the `SupportedAddresses` row, asserts
  the caller is among its owners, calls `registerWallet()`, persists `MoneyProviderWallet`.
  Idempotent on `(provider, supportedAddress, userAccount)` (§4.5).
- `GET /sahal-money/wallets` — list, with `trustlineStatus` per wallet.
- `POST /sahal-money/wallets/{reference}/sync` — re-read the provider's view of the wallet.
- `POST /sahal-money/wallets/{reference}/trustline` — branches on `walletKind` per §6.7: a
  `CUSTOMER` wallet's trustline is built and signed by our own wallet layer; a `PLATFORM` wallet's is
  delegated to the provider. The frontend shows this endpoint based on the **asset's**
  `requiresTrustline`, not on `capabilities.trustlines` — a customer wallet needs a trustline
  whether or not the provider can submit one, because we submit it. `capabilities.trustlines`
  describes only whether the *provider* can sign for wallets it custodies.

### 8.6 `POST /sahal-money/quotes` — priced in Redis, not in the database

A quote answers "what will I get if I confirm right now" and locks that answer for a short window.
It is deliberately **not** a database row: a quote is either consumed within minutes or it expires
and is discarded, and nothing in the product ever needs to list, search, or report on quotes that
were never acted on.

```json
{ "type": "BUY", "assetId": 1, "fiatCurrency": "AUD", "fiatAmount": "500.00" }
```

What the service does:

1. Resolves the provider for this corridor (§7) and, if the effective `capabilities.quotes` is true,
   asks it for a price; otherwise builds a trivial 1:1 quote locally.
2. Generates a `reference`, and writes the full quote payload — type, amounts, `exchangeRate`, fees,
   the resolved `providerId`, the caller's `userAccountId`, and the provider's own quote id if it
   returned one — to Redis under `sahal-money:quote:{reference}`, with a TTL of
   `SAHAL_MONEY_QUOTE_TTL_SECONDS` (§14).
3. Returns that same payload to the client, including `expiresAt`.

Redis's own TTL is the expiry mechanism — there is no cron job sweeping expired quotes, because an
expired quote simply isn't in Redis anymore.

```json
{
	"message": "Quote created successfully",
	"data": {
		"reference": "SM-QT-3R7T5Y",
		"type": "BUY",
		"fiatCurrency": "AUD",
		"fiatAmount": "500.00",
		"assetAmount": "500.000000",
		"exchangeRate": "1",
		"providerFee": "0.00",
		"platformFee": "0.00",
		"netAmount": "500.000000",
		"expiresAt": "2026-08-12T09:45:00.000Z"
	},
	"status": 200
}
```

### 8.7 Orders (buy / sell)

`POST /sahal-money/orders/buy` accepts an optional `quoteReference`. If present, the service reads
that key back from Redis, checks it hasn't expired and belongs to the caller, and uses its locked-in
amounts, `exchangeRate`, fees and `providerQuoteRef` to create a **new** `MoneyTransaction` row
straight into `CREATED` — then deletes the Redis key (atomically, via `GETDEL`) so the same quote
cannot be consumed twice. If `quoteReference` is absent, the row is created directly from the
request body instead — the normal path for a provider with `capabilities.quotes = false`.

Preconditions, all checked before the provider is called:

1. corridor supports `BUY` and the provider is healthy (§7);
2. the funding bank account is `ACTIVE`, `VIRTUAL`, and owned by the caller;
3. the wallet is linked and, if the asset requires one, has an `ACTIVE` trustline;
4. the amount is within corridor limits;
5. **available balance covers the amount plus fees, net of everything already in flight** (§8.8).

`POST /sahal-money/orders/sell/instructions` is the non-custodial step, called **before** the sell
order when the effective `capabilities.nonCustodialBurn` is true. It is a `POST` rather than a `GET`
**because it writes**: it creates the transaction row that the user's on-chain transfer will be
matched against. It accepts an `idempotencyKey` for the same reason the order endpoints do, so a
retried request returns the existing row instead of stranding a second one; for a custodial provider it returns
`depositAddress: null`, `transferRequired: false`, and an instruction saying no transfer is needed —
the endpoint contract stays identical either way. The row it creates is `CREATED` with `subStatus:
AWAITING_ON_CHAIN_TRANSFER` and `expiresAt = now + SAHAL_MONEY_SELL_INSTRUCTION_TTL_SECONDS`
(§14), so a user who sends tokens but never returns leaves a record to recover from rather than
nothing at all.

`POST /sahal-money/orders/sell` requires `chainTxHash` when `capabilities.nonCustodialBurn` is true
and rejects it when false — the DTO validates against the **resolved provider**, not a constant.

`GET /sahal-money/orders` · `GET /sahal-money/orders/{reference}` · `POST
/sahal-money/orders/{reference}/cancel` — cancel is offered only while `status ∈ {CREATED, PENDING}`
**and** the effective `capabilities.cancellation` is true; otherwise `409`.

### 8.8 Withdrawals and the in-flight balance rule

`POST /sahal-money/transfers/withdraw`.

**Fee direction matters and must be shown before confirming.** Some providers deduct the withdrawal
fee from the requested amount; others add it on top, so a $10,000 withdrawal needs $10,010 of
balance. The pre-check must use the resolved provider's actual fee direction (from its own fee
schedule, mirrored on the account per §4.6), not an assumption. Where the direction is
`MONEY_FEE_DIRECTION.ADDED_ON_TOP`, the check is `amount + fee ≤ available`; where it is
`DEDUCTED`, it is `amount ≤ available`.

**Available balance is not the cached balance.** The provider's balance does not decrease until it
processes an operation, so two withdrawals submitted seconds apart can each individually "pass" a
naive check and together overdraw the account. Every balance pre-check therefore computes:

```
effectiveAvailable = availableBalance
                   − Σ (amount + fee-if-ADDED_ON_TOP) of non-terminal WITHDRAW rows on this account
                   − Σ (amount + fee-if-ADDED_ON_TOP) of non-terminal BUY rows funded by this account
```

and the whole check-and-insert runs inside one database transaction that takes a row lock on the
bank account (`SELECT … FOR UPDATE`), so concurrent requests serialise on that account rather than
racing. Failing this check returns `400` with `subStatus: INSUFFICIENT_BALANCE` rather than letting
the provider reject it minutes later.

The authoritative `providerFee` is always taken from the provider response and written back on the
row; the pre-check figure is only ever an estimate (§15.6).

`GET /sahal-money/transfers` · `GET /sahal-money/transfers/{reference}`

### 8.9 `GET /sahal-money/transactions` — unified history

Buy/sell **and** deposit/withdraw in one place, one response shape for all four types (type-specific
fields present-but-null rather than absent, so the frontend can bind one model). `DEPOSIT` rows are
created by the webhook handler; the user never posts a deposit directly. Quotes never appear here —
by the time an order exists in this table it has already moved past the quote stage entirely (§8.6).

Query: `type?` (repeatable), `status?`, `currency?`, `assetId?`, `bankAccountReference?`, `fromDate?`,
`toDate?`, `pageNum`, `pageSize`. Response includes a `summary` block (totals per operation) plus the
`transactions[]` list.

### 8.10 Endpoint summary

| Method | Path | Purpose |
|---|---|---|
| GET | `/sahal-money/config` | Capabilities, limits, assets for the user's corridor |
| GET | `/sahal-money/assets` | Asset catalogue |
| POST | `/sahal-money/bank-accounts` | Create virtual or withdrawal account |
| GET | `/sahal-money/bank-accounts` | List |
| GET | `/sahal-money/bank-accounts/{ref}` | Detail + balance |
| PATCH | `/sahal-money/bank-accounts/{ref}` | Update |
| DELETE | `/sahal-money/bank-accounts/{ref}` | Soft delete |
| GET | `/sahal-money/bank-accounts/{ref}/statement` | Balance movements |
| GET | `/sahal-money/deposit-instructions` | Where to send fiat |
| POST | `/sahal-money/wallets/link` | Register an address with the provider |
| GET | `/sahal-money/wallets` | List linked wallets |
| POST | `/sahal-money/wallets/{ref}/sync` | Re-sync provider wallet state |
| POST | `/sahal-money/wallets/{ref}/trustline` | Create trustline (§6.7) |
| POST | `/sahal-money/quotes` | Price a buy/sell (Redis-backed, §8.6) |
| POST | `/sahal-money/orders/buy` | Buy (mint) |
| POST | `/sahal-money/orders/sell/instructions` | Burn address for non-custodial sell (writes — §8.7) |
| POST | `/sahal-money/orders/sell` | Sell (burn) |
| GET | `/sahal-money/orders` | List orders |
| GET | `/sahal-money/orders/{ref}` | Order detail |
| POST | `/sahal-money/orders/{ref}/cancel` | Cancel |
| POST | `/sahal-money/transfers/withdraw` | Withdraw fiat |
| GET | `/sahal-money/transfers` | List fiat transfers |
| GET | `/sahal-money/transfers/{ref}` | Transfer detail |
| GET | `/sahal-money/transactions` | **Unified history** |
| POST | `/sahal-money/webhooks/{providerCode}` | Provider callbacks (unguarded route, token-verified) |

---

## 9. Admin API surface

Base path: `/admin/sahal-money`, guarded by the existing `AdminAuthGuard`.

| Method | Path | Purpose |
|---|---|---|
| GET / PATCH | `/providers`, `/providers/{code}` | Enable/disable, narrow capabilities (§6.4 — never widen) |
| GET / POST / PATCH / DELETE | `/corridors` | Country × currency × operation routing; writes invalidate the corridor cache (§7.2) |
| POST | `/providers/{code}/assets/sync` | Pull the provider's asset list and upsert `money_provider_asset` |
| GET | `/transactions` | All users, all statuses, with the redacted `providerMeta` |
| POST | `/transactions/{ref}/resync` | Force a fresh `getOperationStatus` poll for one transaction |
| PATCH | `/transactions/{ref}/status` | Manual override. Requires a `reason`; logged as a transition with `source: ADMIN` and the operator's id (§4.7.1). Restricted to a support role, not every admin |
| GET | `/bank-accounts` | All users' accounts, for support |
| GET | `/health` | Per-provider health and circuit-breaker state |
| POST | `/providers/{code}/circuit-breaker/close` | Force-close a breaker after the cause is fixed (§7.3) |

---

## 10. Webhook / event handling architecture

### 10.1 Inbound

A provider's team typically configures webhooks from a URL, event list, and auth token we supply.
Auth arrives as a header (`Authorization` or a custom key header, provider-dependent). Providers
retry failed deliveries with backoff — **idempotency is mandatory, not optional** — but that
idempotency is achieved without a dedicated inbox table, by relying on `MoneyTransaction` itself as
the single source of truth.

`POST /sahal-money/webhooks/{providerCode}`

Handler contract:

1. Resolve the provider by `providerCode` and narrow it with `isWebhookCapable`; unknown or
   not-webhook-capable → `404` (and log — it may be a probe).
2. `verifyWebhook(headers, rawBody)` — constant-time compare against the configured secret. Fail →
   `401`, logged with the source IP, never with the presented token.
3. `parseWebhook()` → `NormalisedWebhookType`, carrying the provider's own event identifier and its
   `occurredAt`.
4. **Deduplicate without persisting a raw copy.** A short-lived Redis key
   (`sahal-money:webhook:{providerCode}:{providerEventId}`), set with `NX` and a TTL comfortably
   longer than the provider's documented retry window, absorbs back-to-back retries cheaply. Beyond
   that window, correctness falls back to `MoneyTransaction` itself: the unique constraint on
   `(providerId, providerRef)` means a second delivery that tries to *create* a transaction for an
   operation that already exists is rejected at the database level and is instead applied as a
   status update to the existing row — so even a very late duplicate can only ever move a
   transaction to a status it already recognises, never create a second row for the same operation.
5. Match the event to a `MoneyTransaction` by `providerRef`, or create one for an unsolicited
   `DEPOSIT` event.
6. Apply the transition through the state machine (§11.4) with a direct, latest-state update, guarded
   by two conditions in the same statement (§4.7.1): the transition must be **legal**, and the
   event's `occurredAt` must not be **older** than the row's `providerEventAt`. A late-arriving
   `IN_PROGRESS` after a `COMPLETED` is therefore dropped by construction rather than by luck.
7. Emit the corresponding domain event (§10.3).
8. **Return `200` once the transaction row has been updated.** A provider's retry budget is not a
   queue; processing the event before acknowledging it means a dropped connection simply results in
   a legitimate retry, which step 4 already handles safely. If processing routinely exceeds the
   provider's delivery timeout, that is a signal to move step 6 onto a queue — not a reason to ack
   early and risk losing the event.

Raw-body capture: `verifyWebhook`'s signature takes a `Buffer`, so the route needs the raw body
preserved — register a scoped raw-body parser for this path only, since the global JSON body-parser
setup would otherwise consume it.

Unsolicited `DEPOSIT` handling — this is how money first appears:

```
DEPOSIT webhook
  → find VA by providerAccountRef → gives us the UserAccount
  → upsert a REMITTER MoneyBankAccount from the sender details in the payload
  → create MoneyTransaction { type: DEPOSIT, status: mapped, sourceBankAccountId: VA,
                              destinationBankAccountId: remitter, providerFee from payload }
  → refresh VA balance
  → emit MoneyDepositReceivedEvent  → notification, analytics (§10.3)
```

If a webhook fails to parse, fails verification, or cannot be matched to any transaction and isn't a
valid unsolicited deposit, it is logged with full context and raised as an alert rather than written
to a database row — these are integration-health signals to act on immediately, not records to keep
querying later. The provider-level webhook error-rate metric (§16) is the monitoring surface, not an
admin "browse failed webhooks" screen.

Normalised shape produced by every provider's `parseWebhook`:

```ts
export type NormalisedWebhookType = {
	eventType: MONEY_WEBHOOK_EVENT
	/** The provider's own id for THIS delivery — the dedupe key. Falls back to a hash of the
	 *  raw body when a provider does not supply one. */
	providerEventId: string
	providerRef?: string
	providerAccountRef?: string
	status: MONEY_TX_STATUS | null   // null = unrecognised; leave our status unchanged
	providerStatus: string
	amount?: string
	currency?: string
	fee?: string
	paymentRail?: MONEY_PAYMENT_RAIL
	remitter?: { accountHolderName?: string; bankCode?: string; accountNumber?: string }
	/** The provider's timestamp for the event — the monotonic guard in step 6. */
	occurredAt: Date
	raw: Record<string, any>
}
```

### 10.2 Polling — the safety net

Webhooks are configured manually by a third party and can be misconfigured, delayed, or silently
dropped. Polling is not optional, and the system must be able to reach every terminal status with
webhooks switched off entirely.

| Job | Cadence | Scope |
|---|---|---|
| `pollPendingTransactions` | every 60s | non-terminal `MoneyTransaction` rows whose `nextPollAt` has passed, capped at `SAHAL_MONEY_POLL_BATCH_SIZE`, oldest-first |
| `reconcileInDoubtTransactions` | every 60s | rows with `submittedAt` set, `providerRef` null, `subStatus = AWAITING_PROVIDER_ACK`, and a non-terminal status (§11.5) — searched at the provider, never resubmitted |
| `syncBankAccountBalances` | every 5 min | `ACTIVE` `VIRTUAL` accounts with activity in the last 24h |
| `syncProviderAssets` | daily | upsert `money_provider_asset` from the provider's catalogue; disable, never delete (§4.4) |
| `expireStaleTransactions` | every 15 min | `CREATED`/`PENDING` past `expiresAt` → `EXPIRED` |
| `providerHealthCheck` | every 60s | provider health probe; drives the circuit breaker (§7.3) |

Backoff for an individual transaction is written to `nextPollAt` on each attempt:
30s → 1m → 5m → 15m → 1h, then hourly until the corridor's `settlementTimeoutHours` (§4.3) elapses,
at which point the row goes `FAILED` with `reviewRequired: true` and an alert. The window is
per-corridor because some rails legitimately settle in minutes and others in business days.

Unconsumed quotes need no equivalent job — they are never written to Postgres in the first place, so
Redis's own key expiry is the entire cleanup mechanism (§8.6).

All jobs use `@nestjs/schedule` (already wired in `app.module.ts`) and take a Redis lock
(`sahal-money:cron:{jobName}`) so multiple application instances don't double-poll. Every job runs
inside the shared `runSafe`-style wrapper so one provider's outage cannot kill the scheduler.

### 10.3 Outbound domain events

Notifications, analytics, and revenue must not be called directly from a money service — that would
make `sahal_money_order.service.ts` depend on three modules it has no business knowing about, and
every new consumer would edit it. Instead each state change emits a domain event on the Nest
`EventEmitter`, and consumers subscribe:

```ts
export class MoneyTransactionStatusChangedEvent {
	constructor(
		readonly reference: string,
		readonly userAccountId: number,
		readonly type: MONEY_TX_TYPE,
		readonly from: MONEY_TX_STATUS,
		readonly to: MONEY_TX_STATUS,
		readonly source: 'WEBHOOK' | 'POLL' | 'API' | 'ADMIN',
		readonly occurredAt: Date
	) {}
}
```

| Event | Emitted when | Known consumers |
|---|---|---|
| `MoneyTransactionCreatedEvent` | any row is created | analytics |
| `MoneyTransactionStatusChangedEvent` | any applied transition | notifications, analytics |
| `MoneyDepositReceivedEvent` | unsolicited deposit matched to a VA | notifications |
| `MoneyQuoteIssuedEvent` / `MoneyQuoteConsumedEvent` | §8.6 | analytics — this is what makes quote-conversion reporting possible without persisting quotes (§20.6) |
| `MoneyProviderDegradedEvent` | circuit breaker opens | alerting |

Handlers are asynchronous and must never fail the originating request: a notification outage cannot
be allowed to roll back a settled transaction.

---

## 11. Transaction flow — state machines and the submit-once protocol

### 11.1 BUY

```
CREATED ──submit──► PENDING ──provider ack──► IN_PROGRESS ──chain confirmed──► COMPLETED
   │                   │                          │
   │                   ├──compliance──► IN_REVIEW ─┴──► COMPLETED | FAILED
   │                   ├──cancel──► CANCELLED
   └──provider reject──► FAILED
```

A row only starts to exist once an order is actually submitted (whether or not it was priced via a
quote first, §8.6) — there is no earlier database state to represent.

### 11.2 SELL (non-custodial)

```
CREATED
  └─ subStatus: AWAITING_ON_CHAIN_TRANSFER   (instructions issued, waiting for the user)
        └─ chainTxHash submitted ──► PENDING ──► IN_PROGRESS (AWAITING_PROVIDER_SETTLEMENT)
                                                   └──► COMPLETED (fiat credited to the VA)
                                                   └──► IN_REVIEW ──► COMPLETED | FAILED
```

If the user never submits a hash, the row expires; the tokens were never sent, so nothing is at risk.
If the user *does* send tokens but never calls the API, the funds sit at the provider's burn address
— that is a manual-recovery path and the reason `getSellInstructions` persists a `CREATED` row up
front rather than being a pure read.

For a custodial provider the same two endpoints are called in the same order; `getSellInstructions`
simply returns `transferRequired: false` and the row moves `CREATED → PENDING` on the sell call.

### 11.3 DEPOSIT / WITHDRAW

```
DEPOSIT:   (webhook-created) PENDING ──► COMPLETED | IN_REVIEW ──► COMPLETED | REFUNDED | FAILED
WITHDRAW:  CREATED ──► IN_PROGRESS ──► COMPLETED | FAILED (funds returned to balance)
                          └──► IN_REVIEW ──► COMPLETED | FAILED
```

### 11.4 The transition matrix

§15.6 claims an out-of-order update cannot move a transaction backwards. This is the table that makes
that claim enforceable — one shared validator, applied identically by the API, the webhook handler,
the poller, and the admin override:

| From \ To | PENDING | IN_PROGRESS | IN_REVIEW | COMPLETED | FAILED | CANCELLED | REFUNDED | EXPIRED |
|---|---|---|---|---|---|---|---|---|
| **CREATED** | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | — | ✔ |
| **PENDING** | — | ✔ | ✔ | ✔ | ✔ | ✔ | — | ✔ |
| **IN_PROGRESS** | — | — | ✔ | ✔ | ✔ | ✔ | — | — |
| **IN_REVIEW** | — | ✔ | — | ✔ | ✔ | ✔ | ✔ | — |
| **COMPLETED** | — | — | — | — | — | — | ✔ | — |
| **FAILED** | — | — | — | — | — | — | ✔ | — |
| **CANCELLED / REFUNDED / EXPIRED** | — | — | — | — | — | — | — | — |

Notes: `COMPLETED → REFUNDED` and `FAILED → REFUNDED` are the only post-terminal moves, because a
compliance-driven refund genuinely can arrive after settlement. Everything else terminal is
absorbing. A rejected transition is **not** an error the provider sees — it is logged at `warn` with
both statuses and acknowledged with `200`, because the provider is only telling us something we
already know. The admin override (§9) is the single sanctioned way to move a row against this
matrix, and is logged as such.

### 11.5 The submit-once protocol

The dangerous moment in the whole module is the instant between "we sent a mint request" and "we
know its id". A timeout there is ambiguous: the operation may have succeeded. Retrying blindly
double-mints; giving up strands the user's money.

The protocol, applied identically by buy, sell, and withdraw:

```
1. BEGIN                                    (single DB transaction)
     BUY / WITHDRAW only: lock the funding bank account row (FOR UPDATE, §8.8)
                          and re-check the in-flight balance rule.
     SELL has no funding account — the asset leaves the user's own wallet, so there is
     nothing of ours to reserve and this step is skipped.
     INSERT MoneyTransaction (status=CREATED, submitted_at=now(),
                              sub_status=AWAITING_PROVIDER_ACK)
   COMMIT
2. call the provider  (never inside the DB transaction — a provider call must never hold a lock)
3a. success       → persist providerRef + mapped status. subStatus cleared.
3b. VALIDATION /
    LIMIT / etc.  → FAILED with failedReason. Safe: the provider rejected before acting.
3c. timeout or
    5xx / unknown → leave the row CREATED + AWAITING_PROVIDER_ACK.
                    Respond 202 SAHAL_MONEY_OPERATION_IN_DOUBT.
                    NEVER resubmit inside the request.
4. reconcileInDoubtTransactions (§10.2) resolves 3c by SEARCHING the provider for an operation
   matching our reference — which is why our `reference` is passed to the provider in whatever
   client-reference or memo field it exposes. Found → adopt its providerRef and status.
   Not found after the corridor's grace period → FAILED, reviewRequired: true, alert.
```

Two rules follow from this and are worth stating plainly, because they are the ones most likely to
be broken by a well-meaning retry helper:

- **Reads may be retried automatically; writes may not.** A generic HTTP retry interceptor must be
  scoped to `GET` only.
- **Our `reference` must be echoed into the provider's own client-reference field** on every
  mutating call. Without it, step 4 has nothing to search on and every timeout becomes a manual
  investigation. If a provider offers no such field, that is a first-class integration risk to raise
  before build, not a detail to discover in production.

### 11.6 Provider-error mapping

See §6.5 — one taxonomy, one mapping table, owned by the service layer. Adapters translate their
provider's failures into `MoneyProviderError`; nothing downstream knows what an HTTP status code
from a provider looks like.

---

## 12. Provider integration flow — end-to-end

The end-to-end sequence is the same shape for every provider; only the calls inside each stage
differ, entirely inside that provider's own adapter.

```
1. Onboarding    Frontend → GET /config → POST /bank-accounts (VIRTUAL) → POST /wallets/link
                 → [trustline, if required — §6.7] → POST /bank-accounts (WITHDRAWAL)
                 → GET /deposit-instructions

2. Deposit → buy user sends fiat → provider → webhook DEPOSIT → REMITTER account + MoneyTransaction(DEPOSIT)
                 Frontend: [optional] POST /quotes → POST /orders/buy → preconditions
                 → submit-once (§11.5) → poll/webhook → COMPLETED

3. Sell → withdraw
                 Frontend: POST /orders/sell/instructions → user sends on-chain (if required)
                 Frontend: POST /orders/sell {chainTxHash?} → IN_PROGRESS → COMPLETED
                 Frontend: POST /transfers/withdraw → IN_PROGRESS → webhook WITHDRAWAL → COMPLETED
```

---

## 13. Module structure and file layout

```
src/sahal-money/
├── sahal_money.module.ts
├── controllers/
│   ├── sahal_money_config.controller.ts        GET /config, /assets
│   ├── sahal_money_bank_account.controller.ts  /bank-accounts/*, /deposit-instructions
│   ├── sahal_money_wallet.controller.ts        /wallets/*
│   ├── sahal_money_order.controller.ts         /quotes, /orders/*
│   ├── sahal_money_transfer.controller.ts      /transfers/*
│   ├── sahal_money_transaction.controller.ts   /transactions/*
│   ├── sahal_money_webhook.controller.ts       /webhooks/{providerCode}
│   └── admin_sahal_money.controller.ts         /admin/sahal-money/*
├── services/
│   ├── sahal_money_config.service.ts
│   ├── sahal_money_router.service.ts           corridor resolution + circuit breaker (§7)
│   ├── sahal_money_bank_account.service.ts
│   ├── sahal_money_wallet.service.ts
│   ├── sahal_money_quote.service.ts            Redis-backed quotes (§8.6)
│   ├── sahal_money_order.service.ts            buy/sell orders
│   ├── sahal_money_transfer.service.ts
│   ├── sahal_money_transaction.service.ts      unified history + the transition writer (§11.4)
│   ├── sahal_money_balance.service.ts          in-flight balance rule + locking (§8.8)
│   ├── sahal_money_webhook.service.ts
│   ├── sahal_money_reconciliation.service.ts   cron entry points (§10.2)
│   └── admin_sahal_money.service.ts
├── providers/
│   ├── money_provider.interface.ts             core + capability interfaces (§6.1)
│   ├── money_provider.guards.ts                type guards, one per capability
│   ├── money_provider.registry.service.ts      DI-collected registry (§6.3)
│   ├── money_provider.tokens.ts                MONEY_PROVIDERS injection token
│   ├── money_provider.error.ts                 MoneyProviderError (§6.5)
│   ├── money_provider.types.ts                 all Provider*Type / *Input types
│   └── <provider-code>/                        one folder per onboarded provider
│       ├── <provider-code>.module.ts           registers into MONEY_PROVIDERS
│       ├── <provider-code>.provider.ts         implements the interfaces it supports
│       ├── <provider-code>_auth.service.ts     that provider's own auth strategy
│       ├── <provider-code>_http.client.ts      http client + error mapping to MoneyProviderError
│       ├── <provider-code>.mapper.ts           field + status mapping, both directions
│       └── <provider-code>.types.ts            raw wire types — imported nowhere else
├── entities/
│   ├── money_provider.entity.ts
│   ├── money_corridor.entity.ts
│   ├── money_provider_asset.entity.ts
│   ├── money_provider_wallet.entity.ts
│   ├── money_provider_customer.entity.ts
│   ├── money_bank_account.entity.ts
│   └── money_transaction.entity.ts             current-state ledger, no history table (§4.7.1)
├── events/
│   └── money_transaction.events.ts             domain events (§10.3)
├── dtos/
│   ├── create_bank_account.dto.ts
│   ├── update_bank_account.dto.ts
│   ├── list_bank_accounts.dto.ts
│   ├── link_wallet.dto.ts
│   ├── create_quote.dto.ts
│   ├── create_buy_order.dto.ts
│   ├── sell_instructions.dto.ts
│   ├── create_sell_order.dto.ts
│   ├── create_withdrawal.dto.ts
│   ├── list_transactions.dto.ts
│   └── admin/…
├── response-types/
│   ├── money_config.type.ts
│   ├── money_bank_account.type.ts
│   ├── money_wallet.type.ts
│   ├── money_quote.type.ts
│   └── money_transaction.type.ts               covers orders and transfers
├── mock-responses/
│   ├── mock_sahal_money.responses.ts
│   └── mock_sahal_money_admin.responses.ts
├── types/
│   ├── money_capabilities.type.ts
│   └── money_webhook.type.ts
└── testing/
    └── money_provider.contract.spec-factory.ts conformance suite every adapter runs (§17.2)
```

`sahal_money.module.ts` imports `SharedModule`, `AuthModule`, `GeoModule`,
`SupportedAddressesModule`, `SupportedTokensModule`, `NotificationsModule`, `EventEmitterModule`, and
each provider's own module; it registers all seven entities via `TypeOrmModule.forFeature`.
`SahalMoneyModule` is added to `app.module.ts`'s import list.

**Enforced boundary:** each provider's wire types are imported only inside its own
`providers/<provider-code>/` folder, enforced by the ESLint rule in §3.2.

---

## 14. Configuration structure

```bash
# ── Sahal Money (generic — applies to every provider) ────────────────────────────
SAHAL_MONEY_ENABLED=true
SAHAL_MONEY_DEFAULT_CURRENCY=            # ISO-4217, used only when geo yields nothing
SAHAL_MONEY_QUOTE_TTL_SECONDS=900
SAHAL_MONEY_SELL_INSTRUCTION_TTL_SECONDS=1800
SAHAL_MONEY_POLL_BATCH_SIZE=200
SAHAL_MONEY_CORRIDOR_CACHE_TTL_SECONDS=300
SAHAL_MONEY_BALANCE_CACHE_TTL_SECONDS=30
SAHAL_MONEY_WEBHOOK_DEDUPE_TTL_SECONDS=86400
SAHAL_MONEY_CB_FAILURE_THRESHOLD=5
SAHAL_MONEY_CB_WINDOW_SECONDS=60
SAHAL_MONEY_CB_OPEN_SECONDS=120
```

`SAHAL_MONEY_ENABLED=false` is the module-level kill switch: the routes stay registered but every
one returns `503`, and the cron jobs (§10.2) do not run. It exists so the module can be dark-launched
and so an incident can be contained without a rollback.
`SAHAL_MONEY_QUOTE_TTL_SECONDS` is the Redis TTL applied to every quote (§8.6) — the single place
that controls how long a price is honored for. `SAHAL_MONEY_SELL_INSTRUCTION_TTL_SECONDS` is the
`expiresAt` window written onto a sell row when instructions are issued (§8.7), and therefore how
long a burn address stays valid for the user. `SAHAL_MONEY_WEBHOOK_DEDUPE_TTL_SECONDS` must exceed
the longest retry window of any provider we integrate (§10.1 step 4).

Each provider then gets its own `<PROVIDER_CODE>_*` block for its base URL, credentials reference,
rate limit, and any provider-specific tuning. **The naming convention, not the values, is what
belongs in this document**; provider-specific configuration is documented alongside that provider's
own implementation notes.

Two rules that generalise to every provider:

- Any credential, certificate, or key material is a **secret-manager reference or an environment
  variable, never a value committed anywhere**, including documentation, tickets, and chat.
  Certificates are mounted from the secret manager at boot and held in memory — never baked into an
  image or read from a repository path.
- **Configuration is validated at boot.** `sahal_money.module.ts` validates its own environment
  block with the same schema mechanism the app already uses, and refuses to start on a missing or
  malformed value. A money module that boots with a blank base URL and discovers it on the first
  user request is strictly worse than one that fails to deploy.

---

## 15. Security considerations

### 15.1 Authorisation

Every read and write is scoped by `userAccountId` **in the query**, never by trusting a
client-supplied reference. `GET /bank-accounts/{ref}` resolves as
`WHERE reference = :ref AND user_account_id = :me` — a wrong reference is a 404, never someone else's
account. Same for orders, transfers, wallets, and transactions. Quotes carry `userAccountId` inside
their Redis payload and are checked the same way when consumed — a quote reference from another user
is rejected with `SAHAL_MONEY_QUOTE_NOT_FOUND`, not honored.

Wallet linking additionally asserts address ownership against `SupportedAddresses.userAccountIds`
before registering anything with a provider (§4.5) — otherwise a user could have assets minted to an
address they do not control.

### 15.2 Provider id opacity

`providerAccountRef`, `providerAssetRef`, `providerWalletRef`, `providerRef`, `providerQuoteRef` are
never serialised to clients. Clients use our `reference` values. This prevents id-space leakage,
keeps the contract provider-neutral, and means a provider migration doesn't invalidate every id the
frontend has cached. The serialisation layer omits them by default, so exposing one requires a
deliberate act rather than an oversight.

### 15.3 Idempotency

`POST /orders/buy`, `POST /orders/sell`, `POST /orders/sell/instructions`, and
`POST /transfers/withdraw` accept `idempotencyKey`,
unique on **`(user_account_id, idempotency_key)`** — not globally. A globally-unique key would let
one user's key collide with another's, turning a private client-generated value into a cross-tenant
error oracle and a denial-of-service vector.

A replay with the same key returns the original row and `200`; a replay with the same key and a
*different* request body returns `409 SAHAL_MONEY_IDEMPOTENCY_CONFLICT`, compared against
`MoneyTransaction.idempotencyHash` (§4.7). Without this, a mobile client retrying on a flaky
connection can double-spend. A consumed quote is deleted from Redis atomically (§8.6), which gives
the same one-time-use guarantee for quote replay.

Idempotency at the client boundary is only half the problem; §11.5 covers the other half, between us
and the provider.

### 15.4 PII and logging

Account numbers are masked in list responses and in every log line. Webhook headers are never logged
with authentication values intact. `providerMeta` is passed through a redactor before it is written,
stripping holder names, addresses, and any field matching the credential patterns — it is a support
aid, not an archive of personal data. Credentials must never reach `log` level, in any environment.

### 15.5 Webhook endpoint

Unauthenticated by route (the provider can't hold our JWT), so: constant-time token comparison, IP
allowlisting at the edge where a provider publishes source ranges, request-size caps, rate limiting,
and deduplication (§10.1) before any processing. A duplicate delivery still returns `200`, which is
the correct response to a retry. The route is excluded from any global body-mutating middleware and
from CSRF handling, both deliberately and in one clearly-commented place.

### 15.6 Financial correctness

- Money is `numeric(38,8)` in Postgres and **strings** in TS. No `float`, no `parseFloat`, no
  `number` arithmetic on amounts — use a decimal library for any computation, including inside
  adapters when converting a provider's float or minor-unit representation (§6.2).
- **Round at the boundary, to the currency's own precision.** Fiat amounts are rounded to the
  currency's minor units before being sent to a provider or displayed; asset amounts to the token's
  `decimals` from `SupportedTokens`. Rounding is half-up for display and truncating in the user's
  favour for any amount we send, so we never submit an amount a fraction above what was authorised.
- Fees come from the provider response, never recomputed. `feeHint` on the corridor and
  `providerFeeSchedule` on the account are for display and pre-checks only, and are labelled as
  estimates in the response.
- Status transitions are validated against §11.4 and guarded by `providerEventAt`; an out-of-order
  webhook cannot move `COMPLETED` back to `PENDING`.
- Balance is read from the provider, never derived from our own ledger. Our `availableBalance` is a
  cache with a timestamp, the UI shows the timestamp, and every pre-check subtracts in-flight
  amounts under a row lock (§8.8).
- No provider call is ever made inside an open database transaction (§11.5).

---

## 16. Observability and operations

A money module that cannot be watched cannot be operated. The minimum viable surface:

**Metrics** (whatever the app already exports to):

| Metric | Labels | Why |
|---|---|---|
| `sahal_money_operation_total` | provider, type, status | Volume and failure ratio per provider |
| `sahal_money_provider_request_duration` | provider, method, outcome | Latency and error rate at the boundary |
| `sahal_money_provider_error_total` | provider, `MONEY_PROVIDER_ERROR` code | Which failure mode, not just "errors" |
| `sahal_money_circuit_breaker_state` | provider | Gauge: 0 closed / 1 half-open / 2 open |
| `sahal_money_webhook_total` | provider, event, outcome (`applied`/`duplicate`/`rejected`/`unmatched`) | Detects a silently-broken webhook config |
| `sahal_money_transaction_age_seconds` | type, status | Histogram of non-terminal age — the earliest signal of a stuck rail |
| `sahal_money_in_doubt_total` | provider | Should be ~0; anything sustained is a §11.5 incident |

**Alerts that must exist before go-live:**

1. Circuit breaker open for more than one window.
2. Any transaction non-terminal beyond its corridor's `settlementTimeoutHours`.
3. Any row in doubt (§11.5) for more than a few minutes.
4. Webhook applied-rate dropping to zero while transactions are being created — the classic
   silent misconfiguration.
5. Auth failures against any provider (credential expiry, clock skew).
6. Reconciliation divergence, once §20.4 exists.

**Correlation.** Every log line and every outbound provider request carries the transaction
`reference` and the provider code, so one identifier follows a movement from the client request
through the adapter to the webhook that closes it.

**Health.** `GET /admin/sahal-money/health` reports, per provider: adapter registered, effective
capabilities, last successful `healthCheck`, breaker state, and the count of non-terminal
transactions by age bucket.

---

## 17. Testing strategy

### 17.1 Layers

| Layer | What is tested | How |
|---|---|---|
| Adapter mappers | Field and status translation, both directions, including every documented provider status and every error shape | Pure unit tests over recorded provider payloads. No network. |
| Adapter clients | Auth ladder, retry policy, error classification | Mocked HTTP; assert that a mutating call is never auto-retried (§11.5) |
| Services | Preconditions, transition matrix, in-flight balance rule, idempotency replay, quote consumption | Unit tests with an in-memory fake adapter |
| Webhooks | Signature verification, dedupe, out-of-order rejection, unsolicited deposit creation | Replay fixtures, including the same event ten times |
| End-to-end | Full corridor flow against the provider's sandbox | Per-provider, documented in that provider's own plan |

### 17.2 The conformance suite

LSP is only real if it is tested. `testing/money_provider.contract.spec-factory.ts` exports a suite
that **every adapter must run against its own sandbox or a recorded fixture set**:

```ts
describeMoneyProviderContract({
	adapter: () => moduleRef.get(SomeProvider),
	fixtures: someProviderFixtures,
})
```

The suite asserts the invariants the service layer depends on, independently of which provider is
behind it:

1. `capabilities` is internally consistent with the interfaces the adapter implements: for every
   flag listed in the capability-to-interface table in §6.1, a `true` flag means the corresponding
   methods are present and a `false` flag means they are absent. Flags that gate *behaviour within*
   an interface rather than the interface itself — `nonCustodialBurn`, `quotes`, `requiresKyc` — are
   exempt, and are asserted separately (a `nonCustodialBurn: false` adapter must still implement
   `ISellCapableProvider` and must return `transferRequired: false`).
2. `healthCheck()` never throws; it returns a health object even when the provider is down.
3. Every method returns **our** types, with amounts as decimal strings in major units.
4. Every mapped status is a member of `MONEY_TX_STATUS`, or explicitly `null` for an unrecognised
   provider status; no adapter can leak a raw provider string into `status` or guess at a mapping.
5. Every error thrown is a `MoneyProviderError` with a code in `MONEY_PROVIDER_ERROR` — never a raw
   HTTP or transport error.
6. `parseWebhook()` is total: it returns `UNKNOWN` for an unrecognised event rather than throwing.
7. `verifyWebhook()` returns `false` — never throws — for a malformed or absent signature.
8. `getOperationStatus()` is safe to call repeatedly and is free of side effects.

A new adapter that passes this suite is substitutable by construction; one that cannot is telling you
the abstraction does not fit that provider, which is exactly what you want to learn before build, not
after.

### 17.3 Failure-mode rehearsal

Before any provider goes live, these are executed against its sandbox and recorded in that provider's
plan document:

- Kill the webhook receiver mid-flow — every transaction still reaches a terminal status by polling.
- Replay the same webhook ten times — exactly one transaction, exactly one notification.
- Revoke the credential — `503` plus an alert, no `500`, no stuck row.
- Force a timeout on a submit — the row lands in doubt and the reconciler resolves it (§11.5).
- Submit two withdrawals concurrently that individually fit the balance but together do not — one
  succeeds, one is rejected with `INSUFFICIENT_BALANCE` (§8.8).

---

## 18. How future providers are added

This is the test of whether the design works — adding a provider should touch **one new folder,
some data rows, and two one-line declarations, and nothing else**:

1. Add the enum value to `MONEY_PROVIDER`.
2. Create `providers/<provider-code>/`, implementing `IMoneyProvider` plus whichever capability
   interfaces the provider actually supports (§6.1).
3. Register the adapter module into the `MONEY_PROVIDERS` token and import it in
   `sahal_money.module.ts` (§6.3).
4. Run the conformance suite (§17.2) — it must pass before anything else proceeds.
5. Insert one `money_provider` row + its `money_corridor` rows (data, not code).
6. Seed `money_provider_asset` rows via the catalogue sync job.
7. Add the provider's own `<PROVIDER_CODE>_*` environment variables and its secrets.
8. Write that provider's implementation document, following the split in the document map.

**No controller, DTO, response type, entity, migration, or existing service changes; no `switch`
statement anywhere.** The only edits outside the new folder are the enum value in step 1 and the
module import in step 3 — both declarations, neither behaviour. If a step outside this list is
needed, the abstraction has leaked and should be fixed before the provider ships. In particular:

- a provider with `capabilities.quotes = false` needs zero special-casing — `POST /quotes` returns a
  trivial 1:1 price (§8.6);
- a custodial provider (`nonCustodialBurn: false`) needs zero special-casing on the sell endpoints —
  `getSellInstructions` returns `transferRequired: false` (§8.7);
- a provider that cannot issue virtual accounts simply does not implement
  `IBankAccountCapableProvider`, and the router never selects it for `DEPOSIT` (§6.1, §7);
- a provider with heavier per-user KYC implements `IKycCapableProvider` and plugs into
  `MoneyProviderCustomer` (§4.8), which already exists for exactly this case.

---

## 19. Other reusable components

- **`ApiResponseType<T>` + shared response helper** — every `sahal-money` service method returns
  through this, matching the rest of the codebase.
- **`RESPONSE_MESSAGES`** — all user-facing strings, `SAHAL_MONEY_`-prefixed (§5), never inlined in a
  controller.
- **`PaginationDTO`** — `pageNum`/`pageSize` on every list endpoint.
- **Shared exception/response service** — the only way an error leaves a service method.
- **Swagger mock-response decorators** — examples on every endpoint, matching existing controller
  conventions.
- **ESLint `no-restricted-imports`** — enforces the provider-folder boundary (§3.2); ship it in the
  first implementation phase.
- **Nest `EventEmitter`** — the one-way door between money services and everything that reacts to
  them (§10.3).
- **Redis** — one piece of infrastructure, several unrelated short-lived-data use cases: corridor
  caching (§7.2), circuit breaker (§7.3), outbound rate limiting (§7.4), webhook deduplication
  (§10.1), cron locking (§10.2), quote storage (§8.6), and each provider's own token caching (§6.6).
  Every key is namespaced `sahal-money:*` and every key has a TTL.

---

## 20. Open follow-ups

These apply to the module regardless of which provider is live. Each is deliberately *not* built
today, with the reason recorded so the decision can be revisited on evidence rather than re-argued.

1. **Revenue/platform fee.** `platformFee` exists on `MoneyTransaction` but no platform fee is
   charged in the initial release. Wiring it to the existing `revenue` module is a follow-up, and
   `MoneyTransactionStatusChangedEvent` (§10.3) is the intended integration point.
2. **KYC.** `MoneyProviderCustomer.kycStatus` and `IKycCapableProvider` are modelled but unused until
   a provider requires per-user KYC, at which point they read from the existing `UserKyc` entity
   rather than duplicating it.
3. **Refunds.** `REFUNDED` is in the status enum and in the transition matrix, but there is no
   user-initiated refund endpoint — refunds are compliance-driven and arrive via webhook only.
4. **Reconciliation reporting.** A daily job comparing our `money_transaction` totals against each
   provider's own statement records would catch silent divergence. The alert in §16 depends on it.
   Worth adding once volume justifies it; the statement endpoint it needs already exists in
   `IBankAccountCapableProvider`.
5. **Full transition audit table.** §4.7.1 keeps current state in the database and the transition
   trail in structured logs. If a compliance requirement needs a queryable, retained audit trail, the
   addition is scoped and additive — a dedicated log table written alongside the existing update, not
   a redesign of `MoneyTransaction`.
6. **Quote-to-order conversion metrics.** Quotes live only in Redis, so conversion reporting comes
   from `MoneyQuoteIssuedEvent` / `MoneyQuoteConsumedEvent` (§10.3) rather than from
   `MoneyTransaction`.
7. **Multi-currency corridors.** `money_corridor` is already keyed on `(provider, country,
   currency)`, so a provider serving two currencies in one country is two rows. What is *not* yet
   designed is a virtual account that holds more than one currency; that would make `currency` on
   `MoneyBankAccount` a set rather than a scalar, and should be designed only against a real
   provider that offers it.
8. **Multi-provider failover mid-transaction.** The router picks a provider per operation and pins
   it (§7.2). Automatic re-routing of an *in-flight* transaction to a second provider is explicitly
   out of scope — the correct behaviour on a provider outage is to fail fast and let the user retry
   into a healthy corridor.
