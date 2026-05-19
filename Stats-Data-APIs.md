# Sahal Wallet — Stats & Analytics APIs          

This document describes backend APIs used for **revenue tracking**, **referral/ambassador analytics**, **user activity stats**, **holdings/wallet overview**, and **sub-organisation dashboards**. It maps product requirements to implemented endpoints and notes gaps.

**Base URL:** `{HOST}` (no global API prefix)  
**Staging Swagger:** [https://api-sahal-v2-staging.mrhb.network/api](https://api-sahal-v2-staging.mrhb.network/api) (basic-auth protected)  
**Auth header:** `Authorization` (API key / JWT depending on guard)


## Product scope mapping

| Product area | Backend status | Primary APIs |
|---|---|---|
| MRHB Store revenue | Implemented | Recorded via `revenue` module `MRHB STORE`; admin list/stats/graph |
| Swaps revenue | Implemented | `SWAP` module; LiFi, Skip Go, ChangeNOW, Ston.fi providers |
| Solana outgoing tx fee | Implemented | `SOLANA TX FIXED FEE` module |
| HalalScreener | Implemented | `POST /revenue/halal/screener`, `HALAL SCREENER` module |
| Coinformance | Implemented | `COINFORMANCE` module |
| TijarX | Implemented | `TIJARX` module |
| Zakat Calculator | Implemented | `ZAKAT CALCULATOR` module |
| Sahal Give | Implemented | `SAHAL GIVE` module |
| Sahal Ramp / UniRamp / The Life DAO | Frontend / 3rd party | Not tracked per-user in BE yet |
| Referral codes & earnings | Implemented | User + admin + revenue endpoints |
| Ambassador program | Implemented | User submit + admin approve/reject |
| Referral leaderboard | Implemented | `GET /revenue/leaderboard` |
| Admin wallet revenue overview | Implemented | `admin/revenue/*` |
| Wallet value buckets ($0, $1–100, …) | **Not implemented** | Use holdings summary + custom aggregation (future) |
| Weekly/monthly tx by category | Implemented | `admin/tx/stats/weekly`, `admin/tx/stats/monthly` |
| Geo & org-level analytics | Implemented | Country filters on revenue/user APIs

---

## Authentication

| Guard | Used by |
|---|---|
| `AdminAuthGuard` | `/admin/*`, `/admin/revenue/*`, `/admin/holdings/*`, `/sahal/config/*` |
| `UserAuthGuard` | `/user/*` (referral, ambassador, earning history) |
| `OrgUserAuthGuard` | `/sub/orgs/*` |

All documented stats endpoints require a valid `Authorization` header unless noted otherwise.

---

## Revenue tracking modules

Revenue is stored in the `revenue` table with module enum `REVENUE_MODULE`:

| Module | Enum value | How revenue is recorded |
|---|---|---|
| MRHB Store | `MRHB STORE` | Store payment confirmation flows |
| Swaps | `SWAP` | Swap providers on successful tx (LiFi, Skip Go, ChangeNOW, Ston.fi) |
| Solana tx fee | `SOLANA TX FIXED FEE` | Platform fee on Solana outgoing txs |
| HalalScreener | `HALAL SCREENER` | `POST /revenue/halal/screener` |
| Coinformance | `COINFORMANCE` | Product integration |
| TijarX | `TIJARX` | Product integration |
| Zakat Calculator | `ZAKAT CALCULATOR` | Product integration |
| Sahal Give | `SAHAL GIVE` | Donation flows |

Each revenue row typically includes:

- `revenueUSD` — USD value at time of recording (uses token price service)
- `revenueInToken` / `tokenPrice`
- Referral split: `referralRevenueUSD`, `subOrgRevenueUSD`, MRHB remainder
- Links: `userAccountId`, `supportedTokenId`, `storeOrderId`, `txHash`, `walletAddress`

Historic USD assignment for older transactions is handled in revenue/transaction pipelines where integrated; admin list supports date and amount filters.

---

## Admin revenue APIs

**Tag:** `Admin Revenue`  
**Base path:** `/admin/revenue`  
**Auth:** Admin

### `GET /admin/revenue/list`

Paginated revenue ledger with filters.

**Query parameters**

| Parameter | Type | Description |
|---|---|---|
| `pageNum` | number | Page index (default `0`) |
| `pageSize` | number | Page size (default `10`) |
| `revenueModule` | `REVENUE_MODULE` | Filter by product module |
| `userAccountId` | number | Filter by account |
| `userWalletId` | number | Deprecated — filter by wallet |
| `supportedTokenId` | number | Filter by token |
| `storeOrderId` | number | MRHB Store order |
| `syncedWithEarning` | boolean | Synced to earning balance |
| `minRevenueUSD` / `maxRevenueUSD` | number | USD range |
| `minRevenueInToken` / `maxRevenueInToken` | string | Token amount range |
| `startDate` / `endDate` | ISO date | Created-at range |
| `search` | string | Wallet address or tx hash |
| `walletAddress` | string | Exact wallet filter |
| `isoCode` | string | User country (2–3 char) |
| `countryId` | number | User country ID |

**Use case:** Wallet-wise revenue table with product/date/earnings filters (MRHB Admin Dashboard — Wallet Overview).

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listRevenue).

---

### `GET /admin/revenue/stats`

Aggregated revenue statistics.

**Query parameters:** Same filters as list, plus:

| Parameter | Type | Description |
|---|---|---|
| `subOrgId` | number | Filter by sub-organisation |

**Response highlights**

- `overall`: `totalGeneratedRevenueUSD`, `totalReferralRevenueUSD`, `totalSubOrgRevenueUSD`, `mrhbRevenueUSD`
- `byToken`: per-token breakdown
- `byModule`: per `REVENUE_MODULE` breakdown

**Use case:** Revenue summary cards and module comparison.

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_getRevenueStats).

---

### `GET /admin/revenue/graph`

Time-series revenue for charts.

**Query parameters:** Stats filters +

| Parameter | Type | Description |
|---|---|---|
| `groupBy` | `day` \| `week` \| `month` \| `year` | Time bucket (default `day`) |

**Response:** Series of totals (generated, referral, sub-org, MRHB) per period.

**Use case:** Graphical revenue analytics (admin + geo/org filters via `countryId`, `isoCode`, `subOrgId`).

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_getRevenueGraph).

---

### `GET /admin/revenue/pending/conversions`

Lists earning balances pending USD conversion, grouped by token.

**Use case:** Treasury ops — convert referral earnings to USD.

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listPendingUsdConversionByToken).

---

### `GET /admin/revenue/withdrawal/requests`

Lists user withdrawal requests with earning balance details.

**Use case:** Admin review of referral payout requests.

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listWithdrawalRequests).

---

### `POST /admin/revenue/treasury/conversion`

Submit treasury conversion for selected earning balance IDs.

**Use case:** Mark token balances as converted after treasury action.

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_submitTreasuryConversion).

---

### `POST /admin/revenue/withdrawal/req/approved`

Approve/process a user withdrawal request.

**Use case:** Admin payout workflow.

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_withdrawalReqApproval).

---

## User revenue & referral APIs

**Tag:** `Revenue`  
**Base path:** `/revenue`

### `POST /revenue/halal/screener`

Record HalalScreener revenue (service-to-service or app callback).

**Body:** `InsertHalalScreenerRevenueDTO`

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_addHalalScreenerRevenue).

---

### `GET /revenue/earning/history` (User)

**Auth:** User  
**Query:** `pageNum`, `pageSize`, `supportedTokenId`, `startDate`, `endDate`, `balanceStatus`, `version`

**Use case:** Referral analytics dashboard — earnings history, commission breakdown by status.

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_getWalletEarningHistory).

---

### `POST /revenue/earning/withdrawal/request` (User)

**Auth:** User  

**Use case:** Claim/withdraw earnings when minimum balance is met (configured in Sahal config).

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_requestEarningWithdrawal).

---

### `GET /revenue/leaderboard`

**Auth:** Public (no user guard on controller method)  
**Query:** `month` (optional, `YYYY-MM`; defaults to current month), `version`

Returns leaderboard split by simple referrals vs ambassadors.

**Use case:** Referral leaderboard.

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_getReferralLeaderboard).

---

## Admin user & activity stats APIs

**Tag:** `User Admin`  
**Base path:** `/admin`  
**Auth:** Admin

### Ambassador management

| Method | Path | Description | Swagger |
|---|---|---|---|
| `GET` | `/admin/ambassador/request` | List ambassador requests (`status`, `search`, pagination) | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_listAmbassadorRequests) |
| `PUT` | `/admin/ambassador/request` | Approve/reject/update request (commission, status) | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_updateAmbassadorRequest) |
| `PUT` | `/admin/account/ambassador` | Mark account as ambassador with tier | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_markReferralAccountAsAmbassador) |

**Use case:** Admin controls for ambassadors — review applications, custom commission.

---

### User & account listing

| Method | Path | Description | Swagger |
|---|---|---|---|
| `GET` | `/admin/user/accounts` | List user accounts (filters: country, org, referral, search) | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_listAccounts) |
| `PUT` | `/admin/user/account` | Update user account | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_updateUserAccount) |

---

### Active users (engagement graphs)

Activity is based on `lastActiveTimestamp` (epoch ms string on device/account).

| Method | Path | Description | Swagger |
|---|---|---|---|
| `GET` | `/admin/active/users/device/graph` | Active **devices** graph (rich filters) | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getActiveUserDeviceGraph) |
| `GET` | `/admin/active/users/account/graph` | Active **accounts** graph (rich filters) | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getActiveUserAccountGraph) |

**Common query parameters**

| Parameter | Description |
|---|---|
| `startDate` / `endDate` | ISO8601 date range |
| `groupBy` | `day` \| `week` \| `month` \| `year` |
| `countryId` / `isoCode` | Geo filter |
| `deviceType` | `ANDROID` / `IOS` / etc. |

**Device graph additional filters:** `userApp`, `isBlocked`, `pushNotification`, `orgId`, `userAccountId`, `referralType`, `search`

**Account graph additional filters:** `referralType`, `orgId`, `userAccountId`, `search`, `deviceType`, `userApp`, `isBlocked`, `pushNotification`

**Response shape (graph endpoints):**

```json
{
  "data": [{ "date": "...", "activeDeviceCount": 0 }],
  "metadata": { "startDate", "endDate", "groupBy", "totalDataPoints", "appliedFilters" },
  "summary": { "totalActiveDevices": 0 }
}
```

**Use case:**

- Weekly/monthly wallet activations
- Geo-level engagement (country filters)
- Sub-org user activity (`orgId` on device graph)

---

### Transaction volume stats (by asset category)

| Method | Path | Description | Swagger |
|---|---|---|---|
| `GET` | `/admin/tx/stats/weekly` | Weekly aggregates: stablecoin, bitcoin, altcoin, rwa | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getWeeklyTxStats) |
| `GET` | `/admin/tx/stats/monthly` | Monthly aggregates (same categories) | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getMonthlyTxStats) |

**Query parameters**

| Parameter | Description |
|---|---|
| `startDate` | `YYYY-MM-DD` (optional; weekly default last 6 weeks) |
| `endDate` | `YYYY-MM-DD` (optional) |

**Response**

```json
{
  "stats": [
    {
      "period_start": "2024-01-01",
      "period_type": "week",
      "categories": [
        { "category": "stablecoin", "total_amount": "...", "tx_count": 0 }
      ]
    }
  ],
  "filters": { "startDate", "endDate" }
}
```

**Notes:**

- Historical weeks use materialized view `mv_weekly_tx_stats`
- Current week may include live query from `transaction_history`
- Some txs may be missing depending on chain/token mapping (documented product limitation)

**Use case:** Aggregate stablecoin/BTC/altcoin/RWA tx amounts on a weekly/monthly basis.

---

## Sahal config (commission & referral settings)

**Tag:** `Sahal Config`  
**Base path:** `/sahal/config`  
**Auth:** Admin

| Method | Path | Description | Swagger |
|---|---|---|---|
| `GET` | `/sahal/config/` | Get referral/commission/platform settings | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Config/SahalConfigController_getSahalConfig) |
| `PUT` | `/sahal/config/` | Update settings (swap fees, referral %, min withdrawal, etc.) | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Config/SahalConfigController_updateSahalConfig) |

**Use case:** Admin commission controls per product/service (global config; per-ambassador commission via ambassador request approval / account update).

---

## Quick reference — all stats-related endpoints

| Endpoint | Swagger |
|---|---|
| `GET /admin/revenue/list` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listRevenue) |
| `GET /admin/revenue/stats` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_getRevenueStats) |
| `GET /admin/revenue/graph` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_getRevenueGraph) |
| `GET /admin/revenue/pending/conversions` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listPendingUsdConversionByToken) |
| `GET /admin/revenue/withdrawal/requests` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listWithdrawalRequests) |
| `POST /admin/revenue/treasury/conversion` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_submitTreasuryConversion) |
| `POST /admin/revenue/withdrawal/req/approved` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_withdrawalReqApproval) |
| `POST /revenue/halal/screener` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_addHalalScreenerRevenue) |
| `GET /revenue/earning/history` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_getWalletEarningHistory) |
| `POST /revenue/earning/withdrawal/request` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_requestEarningWithdrawal) |
| `GET /revenue/leaderboard` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_getReferralLeaderboard) |
| `GET /admin/ambassador/request` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_listAmbassadorRequests) |
| `PUT /admin/ambassador/request` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_updateAmbassadorRequest) |
| `PUT /admin/account/ambassador` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_markReferralAccountAsAmbassador) |
| `GET /admin/user/accounts` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_listAccounts) |
| `PUT /admin/user/account` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_updateUserAccount) |
| `GET /admin/active/users/device/graph` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getActiveUserDeviceGraph) |
| `GET /admin/active/users/account/graph` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getActiveUserAccountGraph) |
| `GET /admin/tx/stats/weekly` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getWeeklyTxStats) |
| `GET /admin/tx/stats/monthly` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_getMonthlyTxStats) |
| `GET /user/referral/stats` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_getReferralStats) |
| `POST /user/ambassador/request` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_submitAmbassadorRequest) |
| `GET /user/ambassador/request` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_getAmbassadorRequest) |
| `PUT /user/custom/referral/code` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_setCustomReferralCode) |
| `GET /sahal/config/` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Config/SahalConfigController_getSahalConfig) |
| `PUT /sahal/config/` | [Docs](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Config/SahalConfigController_updateSahalConfig) |

---
