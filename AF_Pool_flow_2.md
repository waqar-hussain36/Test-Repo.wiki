# AFPool — Investment Pool API Wiki

> **Version:** 2.0 &nbsp;|&nbsp; **Environment:** Staging &nbsp;|&nbsp; **Last Updated:** May 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture — Smart Contract Model](#2-architecture--smart-contract-model)
3. [Database Schema](#3-database-schema)
4. [Enumerations Reference](#4-enumerations-reference)
5. [Investment Flow Diagram](#5-investment-flow-diagram)
6. [KYC Verification Flow](#6-kyc-verification-flow)
7. [Authentication](#7-authentication)
8. [Admin APIs](#8-admin-apis)
   - [8.1 Create Pool](#81-create-pool)
   - [8.2 Update Pool](#82-update-pool)
   - [8.3 Toggle Pool Enabled / Disabled](#83-toggle-pool-enabled--disabled)
   - [8.4 Get Pools (Admin)](#84-get-pools-admin)
   - [8.5 Get Pool History (Admin)](#85-get-pool-history-admin)
9. [User — AF Pool APIs](#9-user--af-pool-apis)
   - [9.1 Get Pools (User)](#91-get-pools-user)
   - [9.2 Get My History](#92-get-my-history)
   - [9.3 Record Pool History](#93-record-pool-history)
10. [User — KYC APIs](#10-user--kyc-apis)
    - [10.1 Submit KYC](#101-submit-kyc)
    - [10.2 Get KYC Status](#102-get-kyc-status)

---

## 1. Overview

The **AFPool** feature allows Sahal Wallet users to invest in structured commodity and energy investment pools. Each pool has a defined target yield, investment cycle duration, minimum/maximum thresholds, and is managed entirely **on-chain via a Smart Contract (SC)**.

The backend's sole responsibility is to:
- Allow admins to **create, update, and view** pools
- **Record on-chain events** (investments, withdrawals, refunds, re-investments) sent by the user client as `AFPoolHistory` rows
- **Serve investment history** to users and admins

> **All financial operations — investing, withdrawing, refunding, re-investing — are executed on the Smart Contract directly. The backend does not initiate or process any transactions.**

---

## 2. Architecture — Smart Contract Model

```
┌──────────────────────────────────────────────────────────────────┐
│                        HIGH-LEVEL FLOW                           │
│                                                                  │
│   Admin                User (Wallet)              Smart Contract │
│     │                       │                          │         │
│  Creates Pool ──────────────►  Pool visible            │         │
│     │                       │  in Sahal App            │         │
│     │              User calls SC ──────────────────────►         │
│     │              (invest/withdraw/                   │         │
│     │               refund/re-invest)                  │         │
│     │                       │        SC emits event    │         │
│     │                       │◄─────────────────────────         │
│     │              POST /af/pool/history               │         │
│     │              (user records event on BE) ─────────►         │
│     │                       │         AFPoolHistory   │         │
│     │                       │         row created      │         │
│     │                       │                          │         │
│   Admin views history ◄─────────────────────────────────         │
│   GET /admin/af/pool/history                                     │
└──────────────────────────────────────────────────────────────────┘
```

### Key Principles

| Responsibility | Smart Contract | Backend |
|---|---|---|
| Execute investment | ✅ | ❌ |
| Execute withdrawal / refund | ✅ | ❌ |
| Re-invest at maturity | ✅ | ❌ |
| Yield calculation & settlement | ✅ | ❌ |
| Pool management (create/update) | ❌ | ✅ (Admin) |
| Store event history | ❌ | ✅ |
| Serve history to users | ❌ | ✅ |
| KYC verification | Third-party provider | ✅ (records only) |

---

## 3. Database Schema

### AFPool
```
AFPool {
  id                       PK — Auto-increment
  supportedTokenId         FK → SupportedToken (investment token, e.g. ARB)
  slug                     UNIQUE + REQUIRED — URL-friendly identifier
                           e.g. "nexst-energy-pool-1"
  name                     Display name shown to investors
  targetAmountUSD          Total target pool size in USD (Decimal 20,8)
  minInvestAmountUSD       Minimum per-investor investment in USD (Decimal 20,8)
  maxInvestors             Hard cap on number of investors (Decimal 10,0)
  investCycleDuration      JSON — e.g. { "DAYS": 90 }
  minPoolSizeUSD           Minimum USD raised before pool launches (Decimal 20,8)
  targetYieldUSD           Expected yield percentage e.g. 12.5 (Decimal 10,4)
  maturityDecisionDeadline JSON — investor decision window after cycle ends
                           e.g. { "DAYS": 7 }
  settlementDuration       JSON — time allowed to calculate and confirm yield
                           e.g. { "DAYS": 14 }
  status                   enum: available | funded | exited
  poolCycleStartAt         Timestamp — when the pool officially launched (nullable)
  category                 e.g. "Commodity", "Energy" (nullable)
  summaryTags              string[] — short bullet tags for pool card (nullable)
  descriptionTags          string[] — detail tags for pool detail screen (nullable)
  risk                     enum: low | medium | high
  contractAddress          UNIQUE + REQUIRED — On-chain smart contract address
  poolManager              JSON — { name, image, description } (nullable)
  isEnabled                boolean — admin visibility toggle
  summary                  Short text summary (nullable)
  description              Full rich-text description (nullable)
  introMaterial            JSON — { videoUrl, documentUrl } (nullable)
  poolDocuments            JSON[] — [{ name, url, type }] (nullable)
  createdAt / updatedAt
}
```

> **Uniqueness constraints:** Both `slug` and `contractAddress` are globally unique across all pools. Attempting to create or update a pool with a `slug` or `contractAddress` that already exists on another pool will return `409 Conflict`.

### AFPoolHistory
```
AFPoolHistory {
  id                   PK — Auto-increment
  investmentPoolId     FK → AFPool
  userAccountId        FK → UserAccount
  supportedTokenId     FK → SupportedToken
  amountUSD            Transaction amount in USD (Decimal 20,8)
  tokenAmount          Equivalent token amount at time of event (Decimal 20,8)
  txHash               On-chain transaction hash (nullable)
  walletAddress        User's wallet address (nullable)
  investCycleDuration  Snapshot of pool cycle duration at time of event (JSON)
  poolCycleStartAt     Pool cycle start timestamp as ms string (nullable)
  investCycleExpiredAt Cycle expiry timestamp as ms string (nullable)
  type                 enum: invested | reInvested | refunded |
                             withdrawalFull | withdrawalPartialYield | withdrawalYield
  status               enum: pending | pendingKyc | completed | failed
  actualYieldUSD       Yield after on-chain settlement — null until settled
                       (Decimal 10,4, nullable)
  manualReview         Admin manual review flag (Boolean)
  failedReason         Reason if event failed (nullable)
  createdAt / updatedAt
}
```

### UserKyc
```
UserKyc {
  id
  userAccountId        FK → UserAccount
  status               enum: PENDING | APPROVED | EXPIRED | FAILED
  email                Contact email (nullable)
  identityType         enum: PASSPORT | NATIONAL_ID | DRIVING_LICENSE
  identityNumber       Document number as it appears on the document
  identityDocument     JSON — { frontImage, backImage, selfieImage, providerReferenceId }
  kycCompletionDueAt   Deadline by which KYC must be approved (14-day window)
  verifiedBy           enum: ADMIN | SYSTEM | KYC_PROVIDER (nullable)
  verifiedAt           Timestamp when approved (nullable)
  failedReason         Reason if rejected (nullable)
  createdAt / updatedAt
}
```

> **Note:** `DecisionRequest` entity exists in the schema but is not yet wired to any active endpoint. Decision request management will be added in a future release.

---

## 4. Enumerations Reference

### `AFPool.status`
| Value | Description |
|---|---|
| `available` | Pool is open — users can invest via Smart Contract |
| `funded` | Pool has met `minPoolSizeUSD` and the investment cycle is running |
| `exited` | Investment cycle has ended and all positions are settled |

### `AFPoolHistory.type`
> Describes **what on-chain action** produced this history record.

| Value | Description |
|---|---|
| `invested` | Initial investment made by the user on-chain |
| `reInvested` | User (or SC) chose to re-invest principal + yield for another cycle |
| `refunded` | Investment was refunded on-chain (e.g. KYC failure, pool cancellation) |
| `withdrawalFull` | User withdrew full principal + yield at maturity |
| `withdrawalPartialYield` | User withdrew a partial amount from the yield |
| `withdrawalYield` | User withdrew yield only; principal remains in pool |

### `AFPoolHistory.status`
> Describes the **current processing state** of the history record.

| Value | Description |
|---|---|
| `pending` | SC event received; record created and awaiting confirmation |
| `pendingKyc` | Event confirmed; user KYC not yet verified |
| `completed` | Event fully processed and confirmed |
| `failed` | Event could not be processed (see `failedReason`) |

### `UserKyc.status`
| Value | Description |
|---|---|
| `PENDING` | Documents submitted; third-party provider verification in progress |
| `APPROVED` | Identity verified |
| `EXPIRED` | KYC window expired before approval |
| `FAILED` | Provider rejected the documents |

### `AFPool.risk`
| Value | Description |
|---|---|
| `low` | Lower risk profile — capital protected structures |
| `medium` | Moderate risk — diversified commodity exposure |
| `high` | Higher risk — growth-oriented structures |

### `UserKyc.identityType`
| Value | Description |
|---|---|
| `PASSPORT` | International passport (single-page — back image not required) |
| `NATIONAL_ID` | National identity card (front + back required) |
| `DRIVING_LICENSE` | Driving licence (front + back required) |

---

## 5. Investment Flow Diagram

```mermaid
flowchart TD
    A([User Opens App]) --> B[Browse Pools\nGET /af/pool]
    B --> C[View Pool Detail\nGET /af/pool?slug=nexst-energy-pool-1]
    C --> D{KYC Status?}
    D -- Not Verified --> E[Submit KYC\nPOST /user/kyc]
    E --> F[KYC Provider Reviews]
    F -- Approved --> G
    F -- Rejected/Expired --> H([Access Denied])
    D -- Verified --> G[User calls Smart Contract\nDirectly from Wallet]
    G --> I[SC executes transaction\nEmits on-chain event]
    I --> J[User records event on BE\nPOST /af/pool/history]
    J --> K[AFPoolHistory record created\ntype: invested, status: pending]
    K --> L[SC confirms & pool state updated]
    L --> M{Pool minPoolSizeUSD\nReached?}
    M -- Not Yet --> K
    M -- Reached --> N[Pool status: funded\nCycle running]
    N --> O[Investment cycle runs\ninvestCycleDuration]
    O --> P[Cycle ends — Settlement on SC\nYield calculated on-chain]
    P --> Q{User decision\nvia Smart Contract}
    Q -- withdrawalFull --> R1[SC executes full withdrawal\nUser records event\nPOST /af/pool/history\ntype: withdrawalFull]
    Q -- withdrawalYield --> R2[SC executes yield withdrawal\nPOST /af/pool/history\ntype: withdrawalYield]
    Q -- withdrawalPartialYield --> R3[SC executes partial yield withdrawal\nPOST /af/pool/history\ntype: withdrawalPartialYield]
    Q -- reInvest --> R4[SC re-invests for new cycle\nPOST /af/pool/history\ntype: reInvested]
    R1 & R2 & R3 & R4 --> S([Cycle Complete])
```

---

## 6. KYC Verification Flow

KYC is submitted by the user and verified by a third-party KYC provider. The backend records and serves the status — it does not make verification decisions.

```
User submits KYC documents
POST /user/kyc
         │
         ▼
UserKyc record created
status: PENDING
         │
         ▼
Documents forwarded to Third-Party KYC Provider
(TODO: KYC Provider Integration)
         │
    ┌────┴───────────────────────────┐
    ▼                                ▼
APPROVED                    REJECTED / EXPIRED
    │                                │
UserKyc.status = APPROVED   UserKyc.status = FAILED / EXPIRED
    │                                │
User can now invest         User must re-submit
via Smart Contract
```

**Key Rules:**
- If the user already has an `APPROVED` KYC recor### 8.1 Create Pool

**`POST /admin/af/pool`**

Creates a new investment pool. Only pools with `isEnabled: true` are visible to users. The pool begins in `available` status and transitions to `funded` once `minPoolSizeUSD` is reached on-chain.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/AfPoolAdminController_createPool)

#### Request Headers
| Header | Value |
|---|---|
| `Authorization` | Admin token |
| `Content-Type` | `application/json` |

#### Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `supportedTokenId` | `number` | ✅ | ID of the SupportedToken record used for investment (e.g. ARB → `2`) |
| `slug` | `string` | ✅ | **Globally unique** URL-friendly identifier. Max 100 chars — e.g. `nexst-energy-pool-1` |
| `name` | `string` | ✅ | Display name shown to investors. Max 50 chars |
| `targetAmountUSD` | `number` | ✅ | Total target pool size in USD — e.g. `500000` |
| `minInvestAmountUSD` | `number` | ✅ | Minimum per-investor investment in USD — e.g. `1000` |
| `maxInvestors` | `number` | ✅ | Hard cap on the number of investors allowed |
| `investCycleDuration` | `object` | ✅ | Duration of one investment cycle — e.g. `{ "value": 90, "unit": "DAYS" }` |
| `minPoolSizeUSD` | `number` | ✅ | Minimum USD raised before the pool launches — e.g. `50000` |
| `targetYieldUSD` | `number` | ✅ | Expected yield percentage for the cycle — e.g. `12.5` |
| `maturityDecisionDeadline` | `object` | ✅ | Investor decision window after cycle ends — e.g. `{ "value": 10, "unit": "DAYS" }` |
| `settlementDuration` | `object` | ✅ | Yield calculation window — e.g. `{ "value": 10, "unit": "DAYS" }` |
| `risk` | `string` | ✅ | Risk level: `low` \| `medium` \| `high` |
| `contractAddress` | `string` | ✅ | **Globally unique** on-chain smart contract address — e.g. `"0xfD45742D..."` |
| `isEnabled` | `boolean` | ✅ | `true` = visible to users; `false` = hidden |
| `poolCycleStartAt` | `string` | ❌ | ISO timestamp for when the pool cycle is scheduled to start |
| `category` | `string` | ❌ | Pool category label — e.g. `"Commodity"`, `"Energy"` |
| `summaryTags` | `string[]` | ❌ | Short bullet-point tags shown on the pool card |
| `descriptionTags` | `string[]` | ❌ | Longer detail tags shown on the pool detail screen |
| `summary` | `string` | ❌ | Short text summary shown on pool detail screen |
| `description` | `string` | ❌ | Full rich-text description |

```jsonc
{
  "supportedTokenId": 2,
  "slug": "nexst-energy-pool",
  "name": "NEXST Energy Pool",
  "targetAmountUSD": 3,
  "minInvestAmountUSD": 23,
  "maxInvestors": 300,
  "investCycleDuration": { "value": 90, "unit": "DAYS" },
  "minPoolSizeUSD": 7,
  "targetYieldUSD": 2,
  "maturityDecisionDeadline": { "value": 10, "unit": "DAYS" },
  "settlementDuration": { "value": 10, "unit": "DAYS" },
  "risk": "low",
  "contractAddress": "0xfD45742D17Eef5Fa757364253807989C675b6r17",
  "isEnabled": true,
  "poolCycleStartAt": "2026-07-01T12:00:00.000Z"
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Pool created successfully",
  "data": {
    "pool": {
      "slug": "pool1",
      "name": "afPool",
      "targetAmountUSD": 3,
      "minInvestAmountUSD": 23,
      "maxInvestors": "300",
      "investCycleDuration": {
        "DAYS": 90
      },
      "minPoolSizeUSD": 7,
      "targetYieldUSD": "2",
      "maturityDecisionDeadline": {
        "DAYS": 10
      },
      "settlementDuration": {
        "DAYS": 10
      },
      "risk": "low",
      "contractAddress": "0xfD45742D17Eef5Fa757364253807989C675b6r17",
      "isEnabled": true,
      "supportedTokenId": {
        "id": 2,
        "name": "arbitrum",
        "symbol": "arb",
        "unit": null,
        "blockChain": 60,
        "ercType": null,
        "decimals": 18,
        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
        "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
        "isNativeToken": false,
        "isEnabled": true,
        "isCommodityToken": false,
        "isStableToken": false,
        "isDefaultEnabled": false,
        "isMoonPayEnabled": false,
        "shariahTokenId": 366,
        "disableDate": null,
        "chainId": "11155111",
        "enabledForReloadly": false,
        "enabledForMpower": false,
        "isEnabledForMrhbStore": false,
        "isEnabledForSahalGive": false,
        "changeNowSupported": true,
        "enabledForScreening": false,
        "screeningDiscount": 0,
        "tokenType": "SYSTEM",
        "createdAt": "2025-08-21T14:25:00.741Z",
        "updatedAt": "2026-03-25T19:13:14.737Z"
      },
      "poolCycleStartAt": "2026-07-01T12:00:00.000Z",
      "id": 3,
      "status": "available",
      "createdAt": "2026-05-29T06:16:47.675Z",
      "updatedAt": "2026-05-29T06:16:47.675Z"
    }
  },
  "status": 200
}
```

---

### 8.2 Update Pool

**`PUT /admin/af/pool`**

Updates an existing pool. The pool `id` is passed in the **request body** — there are no path parameters. All fields are optional (partial update).

> ⚠️ **Financial fields** (`targetAmountUSD`, `minInvestAmountUSD`, `targetYieldUSD`, `investCycleDuration`) **cannot be modified** once the pool status is `funded` or `exited`.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/AfPoolAdminController_updatePool)

#### Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | ✅ | ID of the pool to update |
| *(all CreatePool fields)* | — | ❌ | Any field from Create Pool can be partially updated |

```jsonc
{
  "id": 2,
  "summaryTags": ["Capital Protected", "Halal Certified", "Updated Terms"]
  "name": "afPool",
  "targetYieldUSD": 2.0,
  "isEnabled": true
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Pool updated successfully",
  "data": {
    "pool": {
      "id": 2,
      "slug": "pool",
      "name": "afPool",
      "targetAmountUSD": "3.00000000",
      "minInvestAmountUSD": "23.00000000",
      "maxInvestors": "300",
      "investCycleDuration": {
        "DAYS": 90
      },
      "minPoolSizeUSD": "7.00000000",
      "targetYieldUSD": "2.0000",
      "maturityDecisionDeadline": {
        "DAYS": 10
      },
      "settlementDuration": {
        "DAYS": 10
      },
      "status": "available",
      "poolCycleStartAt": "2026-07-01T12:00:00.000Z",
      "category": null,
      "summaryTags": null,
      "descriptionTags": null,
      "risk": "low",
      "contractAddress": "0xfD45742D17Eef5Fa757364253807989C675b6r17",
      "poolManager": null,
      "isEnabled": true,
      "summary": null,
      "description": null,
      "introMaterial": null,
      "poolDocuments": null,
      "createdAt": "2026-05-29T06:12:32.278Z",
      "updatedAt": "2026-05-29T06:12:32.278Z",
      "supportedTokenId": {
        "id": 2,
        "name": "arbitrum",
        "symbol": "arb",
        "unit": null,
        "blockChain": 60,
        "ercType": null,
        "decimals": 18,
        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
        "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
        "isNativeToken": false,
        "isEnabled": true,
        "isCommodityToken": false,
        "isStableToken": false,
        "isDefaultEnabled": false,
        "isMoonPayEnabled": false,
        "shariahTokenId": 366,
        "disableDate": null,
        "chainId": "11155111",
        "enabledForReloadly": false,
        "enabledForMpower": false,
        "isEnabledForMrhbStore": false,
        "isEnabledForSahalGive": false,
        "changeNowSupported": true,
        "enabledForScreening": false,
        "screeningDiscount": 0,
        "tokenType": "SYSTEM",
        "createdAt": "2025-08-21T14:25:00.741Z",
        "updatedAt": "2026-03-25T19:13:14.737Z"
      }
    }
  },
  "status": 200
}
```

---

### 8.3 Toggle Pool Enabled / Disabled

**`PUT /admin/af/pool/toggle`**

Flips the `isEnabled` flag on a pool. A disabled pool is hidden from users but existing history records are not affected. The pool `id` is passed in the **request body**.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/AfPoolAdminController_togglePool)

#### Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | ✅ | ID of the pool to toggle |

```jsonc
{
  "id": 2
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Pool status toggled successfully",
  "status": 200,
  "data": {
    "pool": {
      "id": 2,
      "slug": "pool",
      "name": "afPool",
      "targetAmountUSD": "3.00000000",
      "minInvestAmountUSD": "23.00000000",
      "maxInvestors": "300",
      "investCycleDuration": { "DAYS": 90 },
      "minPoolSizeUSD": "7.00000000",
      "targetYieldUSD": "2.0000",
      "maturityDecisionDeadline": { "DAYS": 10 },
      "settlementDuration": { "DAYS": 10 },
      "status": "available",
      "poolCycleStartAt": "2026-07-01T12:00:00.000Z",
      "category": null,
      "summaryTags": null,
      "descriptionTags": null,
      "risk": "low",
      "contractAddress": "0xfD45742D17Eef5Fa754364253807989C675b6r17",
      "poolManager": null,
      "isEnabled": false,
      "summary": null,
      "description": null,
      "introMaterial": null,
      "poolDocuments": null,
      "createdAt": "2026-05-29T06:12:32.278Z",
      "updatedAt": "2026-05-29T06:20:38.660Z",
      "supportedTokenId": {
        "id": 2,
        "name": "arbitrum",
        "symbol": "arb",
        "decimals": 18,
        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
        "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
        "chainId": "11155111",
        "isEnabled": true,
        "shariahTokenId": 366,
        "createdAt": "2025-08-21T14:25:00.741Z",
        "updatedAt": "2026-03-25T19:13:14.737Z"
      }
    }
  }
}
```

---

### 8.4 Get Pools (Admin)

**`GET /admin/af/pool`**

Returns a paginated list of all pools (including disabled ones). Supports filtering by any combination of query parameters — always returns an array.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/AfPoolAdminController_getPools)

#### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | ❌ | Filter by pool ID |
| `slug` | `string` | ❌ | Filter by slug |
| `pageNum` | `number` | ❌ | Page number — default `0` |
| `pageSize` | `number` | ❌ | Results per page — default `10` |
| `status` | `string` | ❌ | Filter: `available` \| `funded` \| `exited` |
| `category` | `string` | ❌ | Filter by category (e.g. `"Commodity"`) |
| `risk` | `string` | ❌ | Filter: `low` \| `medium` \| `high` |
| `isEnabled` | `boolean` | ❌ | Filter by visibility flag |
| `supportedTokenId` | `number` | ❌ | Filter by investment token |
| `search` | `string` | ❌ | Full-text search on pool `name` |
| `sortBy` | `string` | ❌ | Sort field: `targetYieldUSD` \| `minInvestAmountUSD` \| `createdAt` \| `targetAmountUSD` |
| `orderBy` | `string` | ❌ | Sort direction: `ASC` \| `DESC` — default `DESC` |

#### Success Response `200 OK`
```jsonc
{
  "message": "Pools retrieved successfully",
  "status": 200,
  "data": {
    "pools": [
      {
        "id": 3,
        "slug": "pool1",
        "name": "afPool",
        "targetAmountUSD": "3.00000000",
        "minInvestAmountUSD": "23.00000000",
        "maxInvestors": "300",
        "investCycleDuration": { "DAYS": 90 },
        "minPoolSizeUSD": "7.00000000",
        "targetYieldUSD": "2.0000",
        "maturityDecisionDeadline": { "DAYS": 10 },
        "settlementDuration": { "DAYS": 10 },
        "status": "available",
        "poolCycleStartAt": "2026-07-01T12:00:00.000Z",
        "category": null,
        "summaryTags": null,
        "descriptionTags": null,
        "risk": "low",
        "contractAddress": "0xfD45742D17Eef5Fa757364253807989C675b6r17",
        "poolManager": null,
        "isEnabled": true,
        "summary": null,
        "description": null,
        "introMaterial": null,
        "poolDocuments": null,
        "createdAt": "2026-05-29T06:16:47.675Z",
        "updatedAt": "2026-05-29T06:16:47.675Z",
        "supportedTokenId": {
          "id": 2,
          "name": "arbitrum",
          "symbol": "arb",
          "decimals": 18,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
          "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
          "chainId": "11155111",
          "isEnabled": true,
          "shariahTokenId": 366,
          "createdAt": "2025-08-21T14:25:00.741Z",
          "updatedAt": "2026-03-25T19:13:14.737Z"
        }
      }
    ]
  }
}
```

> Returns an empty array `"pools": []` if no pools match the given filters.
---

### 8.5 Get Pool History (Admin)

**`GET /admin/af/pool/history`**

Returns a paginated, filterable list of all `AFPoolHistory` records across all pools — always returns an array.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/AfPoolAdminController_getHistory)

#### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | ❌ | Filter by history record ID |
| `pageNum` | `number` | ❌ | Page number — default `0` |
| `pageSize` | `number` | ❌ | Results per page — default `10` |
| `poolId` | `number` | ❌ | Filter by pool |
| `userAccountId` | `number` | ❌ | Filter by user account |
| `status` | `string` | ❌ | Filter by status: `pending` \| `pendingKyc` \| `completed` \| `failed` |
| `type` | `string` | ❌ | Filter by type: `invested` \| `reInvested` \| `refunded` \| `withdrawalFull` \| `withdrawalPartialYield` \| `withdrawalYield` |
| `fromDate` | `string` | ❌ | ISO date — filter `createdAt >= fromDate` |
| `toDate` | `string` | ❌ | ISO date — filter `createdAt <= toDate` |
| `sortBy` | `string` | ❌ | Sort field: `amountUSD` \| `createdAt` \| `status` \| `type` |
| `orderBy` | `string` | ❌ | `ASC` \| `DESC` — default `DESC` |

#### Success Response `200 OK`
```jsonc
{
  "message": "History retrieved successfully",
  "status": 200,
  "data": {
    "history": [
      {
        "id": 101,
        "amountUSD": "5000",
        "tokenAmount": "5000",
        "txHash": "0xabc123def456...",
        "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4",
        "investCycleDuration": { "DAYS": 90 },
        "poolCycleStartAt": "2026-05-25T12:00:00.000Z",
        "investCycleExpiredAt": "2026-11-25T10:00:00.000Z",
        "type": "invested",         // See AFPoolHistory.type enum above
        "status": "completed",      // See AFPoolHistory.status enum above
        "actualYieldUSD": null,     // Populated after on-chain settlement
        "manualReview": false,
        "failedReason": null,
        "investmentPool": {
          "id": 1,
          "slug": "nexst-energy-pool-1",
          "name": "NEXST Energy Pool"
        },
        "userAccount": { "id": 203050 },
        "supportedToken": { "id": 2, "symbol": "arb" },
        "createdAt": "2026-05-25T10:15:00.000Z",
        "updatedAt": "2026-05-25T10:15:00.000Z"
      }
    ]
  }
}
```

> Returns an empty array `"history": []` if no records match the given filters.

---

## 9. User — AF Pool APIs

**Base path:** `/af/pool`

---

### 9.1 Get Pools (User)

**`GET /af/pool`**

Returns all investment pools visible to users (`isEnabled: true`, status `available` or `funded`) — always returns an array.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20User/AfPoolUserController_getPools)

#### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `slug` | `string` | ❌ | Filter by slug |
| `pageNum` | `number` | ❌ | Page number — default `0` |
| `pageSize` | `number` | ❌ | Results per page — default `10` |
| `status` | `string` | ❌ | Filter: `available` \| `funded` |
| `category` | `string` | ❌ | Filter by category |
| `risk` | `string` | ❌ | Filter: `low` \| `medium` \| `high` |
| `search` | `string` | ❌ | Search by pool name |
| `sortBy` | `string` | ❌ | Sort field: `targetYieldUSD` \| `minInvestAmountUSD` \| `createdAt` |
| `orderBy` | `string` | ❌ | `ASC` \| `DESC` — default `DESC` |

#### Success Response `200 OK`
```jsonc
{
  "message": "Pools retrieved successfully",
  "status": 200,
  "data": {
    "pools": [
      {
        "id": 3,
        "slug": "pool1",
        "name": "afPool",
        "targetAmountUSD": "3.00000000",
        "minInvestAmountUSD": "23.00000000",
        "maxInvestors": "300",
        "investCycleDuration": { "DAYS": 90 },
        "minPoolSizeUSD": "7.00000000",
        "targetYieldUSD": "2.0000",
        "maturityDecisionDeadline": { "DAYS": 10 },
        "settlementDuration": { "DAYS": 10 },
        "status": "available",
        "poolCycleStartAt": "2026-07-01T12:00:00.000Z",
        "category": null,
        "summaryTags": null,
        "descriptionTags": null,
        "risk": "low",
        "contractAddress": "0xfD45742D17Eef5Fa757364253807989C675b6r17",
        "poolManager": null,
        "isEnabled": true,
        "createdAt": "2026-05-29T06:16:47.675Z",
        "updatedAt": "2026-05-29T06:16:47.675Z",
        "supportedTokenId": {
          "id": 2,
          "name": "arbitrum",
          "symbol": "arb",
          "decimals": 18,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
          "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
          "chainId": "11155111",
          "isEnabled": true,
          "shariahTokenId": 366,
          "createdAt": "2025-08-21T14:25:00.741Z",
          "updatedAt": "2026-03-25T19:13:14.737Z"
        }
      }
    ]
  }
}
```

> Returns an empty array `"pools": []` if no pools match the given filters.

---

### 9.2 Get My History

**`GET /af/pool/history`**

Returns `AFPoolHistory` records for the authenticated user — always returns an array.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20User/AfPoolUserController_getHistory)

#### Query Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | ❌ | Filter by history record ID |
| `pageNum` | `number` | ❌ | Page number — default `0` |
| `pageSize` | `number` | ❌ | Results per page — default `10` |
| `poolId` | `number` | ❌ | Filter by pool |
| `status` | `string` | ❌ | Filter: `pending` \| `pendingKyc` \| `completed` \| `failed` |
| `type` | `string` | ❌ | Filter: `invested` \| `reInvested` \| `refunded` \| `withdrawalFull` \| `withdrawalPartialYield` \| `withdrawalYield` |
| `sortBy` | `string` | ❌ | Sort field: `amountUSD` \| `createdAt` \| `type` |
| `orderBy` | `string` | ❌ | `ASC` \| `DESC` — default `DESC` |

#### Success Response `200 OK`
```jsonc
{
  "message": "History records retrieved successfully",
  "status": 200,
  "data": {
    "history": [
      {
        "id": 3,
        "amountUSD": "30.00000000",
        "tokenAmount": "286.67807008",
        "txHash": "rwqsuwuu",
        "walletAddress": "0x279579B6D450D935327ca09454F28B3B560e4D4C",
        "investCycleDuration": { "DAYS": 90 },
        "poolCycleStartAt": "1782907200000",
        "investCycleExpiredAt": "1790683200000",
        "type": "invested",           // See AFPoolHistory.type enum
        "status": "pending",          // See AFPoolHistory.status enum
        "actualYieldUSD": null,       // Populated after on-chain settlement
        "manualReview": false,
        "failedReason": null,
        "createdAt": "2026-05-29T07:46:38.506Z",
        "updatedAt": "2026-05-29T07:46:38.506Z",
        "investmentPoolId": {
          "id": 3,
          "slug": "pool1",
          "name": "afPool",
          "targetAmountUSD": "3.00000000",
          "minInvestAmountUSD": "23.00000000",
          "maxInvestors": "300",
          "investCycleDuration": { "DAYS": 90 },
          "minPoolSizeUSD": "7.00000000",
          "targetYieldUSD": "2.0000",
          "maturityDecisionDeadline": { "DAYS": 10 },
          "settlementDuration": { "DAYS": 10 },
          "status": "available",
          "poolCycleStartAt": "2026-07-01T12:00:00.000Z",
          "category": null,
          "summaryTags": null,
          "descriptionTags": null,
          "risk": "low",
          "contractAddress": "0xfD45742D17Eef5Fa757364253807989C675b6r17",
          "poolManager": null,
          "isEnabled": true,
          "summary": null,
          "description": null,
          "introMaterial": null,
          "poolDocuments": null,
          "createdAt": "2026-05-29T06:16:47.675Z",
          "updatedAt": "2026-05-29T06:16:47.675Z"
        },
        "supportedTokenId": {
          "id": 2,
          "name": "arbitrum",
          "symbol": "arb",
          "decimals": 18,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
          "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
          "chainId": "11155111",
          "isEnabled": true,
          "shariahTokenId": 366,
          "createdAt": "2025-08-21T14:25:00.741Z",
          "updatedAt": "2026-03-25T19:13:14.737Z"
        }
      }
    ]
  }
}
```

> Returns an empty array `"history": []` if no records match the given filters.

---

### 9.3 Record Pool History

**`POST /af/pool/history`**

Records an on-chain Smart Contract event as an `AFPoolHistory` row. This endpoint is called by the **user's client** after the SC emits an event (investment, withdrawal, refund, re-invest).

> ⚠️ **All financial operations must be performed on-chain first.** This endpoint only records the result — it does not initiate or validate any transaction.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20User/AfPoolUserController_recordHistory)

#### Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `poolId` | `number` | ✅ | ID of the AF Pool the event belongs to |
| `type` | `string` | ✅ | SC event type — see `AFPoolHistory.type` enum |
| `amountUSD` | `number` | ✅ | Transaction amount in USD (positive integer) |
| `txHash` | `string` | ✅ | On-chain transaction hash from the SC event |
| `walletAddress` | `string` | ✅ | Investor wallet address (26–62 chars) |
| `actualYieldUSD` | `string` | ❌ | Actual yield — populated only for post-settlement withdrawal/re-invest events |

**`type` enum values:**

| Value | When to use |
|---|---|
| `invested` | User made a new investment on SC |
| `reInvested` | User re-invested at cycle maturity |
| `refunded` | Investment was refunded by SC |
| `withdrawalFull` | User withdrew full principal + yield |
| `withdrawalPartialYield` | User withdrew a partial yield amount |
| `withdrawalYield` | User withdrew yield only |

```jsonc
{
  "poolId": 3,
  "type": "invested",
  "amountUSD": 30,
  "txHash": "0xabc123def456789...",
  "walletAddress": "0x279579B6D450D935327ca09454F28B3B560e4D4C"
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Investment submitted successfully. Awaiting payment confirmation.",
  "status": 200,
  "data": {
    "history": {
      "id": 3,
      "amountUSD": 30,
      "tokenAmount": "286.678070083232199681",
      "txHash": "0xabc123def456789...",
      "walletAddress": "0x279579B6D450D935327ca09454F28B3B560e4D4C",
      "investCycleDuration": { "DAYS": 90 },
      "poolCycleStartAt": "1782907200000",
      "investCycleExpiredAt": "1790683200000",
      "type": "invested",
      "status": "pending",
      "manualReview": false,
      "investmentPoolId": {
        "id": 3,
        "slug": "pool1",
        "name": "afPool",
        "targetAmountUSD": "3.00000000",
        "minInvestAmountUSD": "23.00000000",
        "maxInvestors": "300",
        "investCycleDuration": { "DAYS": 90 },
        "minPoolSizeUSD": "7.00000000",
        "targetYieldUSD": "2.0000",
        "maturityDecisionDeadline": { "DAYS": 10 },
        "settlementDuration": { "DAYS": 10 },
        "status": "available",
        "poolCycleStartAt": "2026-07-01T12:00:00.000Z",
        "category": null,
        "summaryTags": null,
        "descriptionTags": null,
        "risk": "low",
        "contractAddress": "0xfD45742D17Eef5Fa757364253807989C675b6r17",
        "poolManager": null,
        "isEnabled": true,
        "summary": null,
        "description": null,
        "introMaterial": null,
        "poolDocuments": null,
        "createdAt": "2026-05-29T06:16:47.675Z",
        "updatedAt": "2026-05-29T06:16:47.675Z",
        "supportedTokenId": {
          "id": 2,
          "name": "arbitrum",
          "symbol": "arb",
          "decimals": 18,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
          "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
          "chainId": "11155111",
          "isEnabled": true,
          "shariahTokenId": 366,
          "createdAt": "2025-08-21T14:25:00.741Z",
          "updatedAt": "2026-03-25T19:13:14.737Z"
        }
      },
      "userAccountId": {
        "id": 31,
        "accountId": "rPuHJY2iaGRn"
      },
      "supportedTokenId": {
        "id": 2,
        "name": "arbitrum",
        "symbol": "arb",
        "decimals": 18,
        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11841.png",
        "address": "0xb50721bcf8d664c30412cfbc6cf7a15145234ad1",
        "chainId": "11155111",
        "isEnabled": true,
        "shariahTokenId": 366,
        "createdAt": "2025-08-21T14:25:00.741Z",
        "updatedAt": "2026-03-25T19:13:14.737Z"
      },
      "createdAt": "2026-05-29T07:46:38.506Z",
      "updatedAt": "2026-05-29T07:46:38.506Z"
    }
  }
}
```

---

## 10. User — KYC APIs

**Base path:** `/user/kyc`

KYC verification is required before a user can invest in certain pools. Documents are submitted through this API and verified by a third-party KYC provider.

---

### 10.1 Submit KYC

**`POST /user/kyc`**

Submits identity documents for verification. Creates a `UserKyc` record with `status: PENDING`. If the user already has an `APPROVED` record, the request is rejected.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/User%20KYC/UserKycController_submitKyc)

> **TODO:** KYC Provider Integration — identity images will be uploaded to S3 and submitted to the third-party KYC provider automatically.

#### Request Body

| Field | Type | Required | Description |
|---|---|---|---|
| `email` | `string` | ❌ | Contact email to associate with this KYC record |
| `identityType` | `string` | ✅ | Document type: `PASSPORT` \| `NATIONAL_ID` \| `DRIVING_LICENSE` |
| `identityNumber` | `string` | ✅ | Document number as it appears on the identity document |
| `identityDocument.frontImageBase64` | `string` | ✅ | Base64-encoded front face of the document |
| `identityDocument.backImageBase64` | `string` | ❌ | Base64-encoded back face — **not required for PASSPORT** |
| `identityDocument.selfieImageBase64` | `string` | ✅ | Base64-encoded live selfie for liveness check |

```jsonc
{
  "email": "investor@example.com",
  "identityType": "NATIONAL_ID",
  "identityNumber": "33301-7363049-9",
  "identityDocument": {
    "frontImageBase64": "data:image/jpeg;base64,/9j/4AAQ...",
    "backImageBase64": "data:image/jpeg;base64,/9j/4AAQ...",
    "selfieImageBase64": "data:image/jpeg;base64,/9j/4AAQ..."
  }
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "KYC submitted successfully. Verification is in progress.",
  "status": 200,
  "data": {
    "kyc": {
      "status": "PENDING",          // Resolved asynchronously by third-party provider
      "identityDocument": {
        "frontImage": "",           // Stored after S3 upload (TODO: integration)
        "backImage": "",
        "selfieImage": "",
        "providerReferenceId": null // Set after provider submission
      },
      "kycCompletionDueAt": "2026-06-12T08:28:25.686Z"  // 14 days from submission
    }
  }
}
```

---

### 10.2 Get KYC Status

**`GET /user/kyc`**

Returns the most recent `UserKyc` record for the authenticated user. Poll this endpoint to check verification progress.

> 🔗 [View on Swagger](https://api-sahal-v2-staging.mrhb.network/api#/User%20KYC/UserKycController_getKycStatus)

#### Success Response `200 OK`
```jsonc
{
  "message": "KYC status retrieved successfully",
  "status": 200,
  "data": {
    "kyc": {
      "id": 1,
      "status": "PENDING",         // PENDING | APPROVED | EXPIRED | FAILED
      "email": null,
      "identityType": "NATIONAL_ID",
      "identityNumber": "33301-7363049-9",
      "identityDocument": {
        "frontImage": "",
        "backImage": "",
        "selfieImage": "",
        "providerReferenceId": null
      },
      "kycCompletionDueAt": "2026-06-12T08:28:25.686Z",
      "verifiedBy": null,          // ADMIN | SYSTEM | KYC_PROVIDER — set when approved
      "verifiedAt": null,          // Timestamp set when status = APPROVED
      "failedReason": null,        // Reason string set when status = FAILED
      "createdAt": "2026-05-29T08:24:50.927Z",
      "updatedAt": "2026-05-29T08:28:25.688Z"
    }
  }
}
```

---

*For API schema exploration and live testing, visit the [Staging Swagger UI](https://api-sahal-v2-staging.mrhb.network/api).*
