# AFPool — Investment Pool Feature
---

## Table of Contents

1. [Overview](#1-overview)
2. [Key Concepts & Terminology](#2-key-concepts--terminology)
3. [Database Schema Summary](#3-database-schema-summary)
4. [Status Enumerations](#4-status-enumerations)
5. [Complete Investment Flow Diagram](#5-complete-investment-flow-diagram)
6. [KYC Verification Flow](#6-kyc-verification-flow)
7. [Authentication](#7-authentication)
8. [Admin APIs](#8-admin-apis)
   - [8.1 Create Pool](#81-create-pool)
   - [8.2 Update Pool](#82-update-pool)
   - [8.3 Toggle Pool Enabled Status](#83-toggle-pool-enabled-status)
   - [8.4 Get Pools (Admin)](#84-get-pools-admin)
   - [8.5 Get Pool Investments (Admin)](#85-get-pool-investments-admin)
   - [8.6 Get Decision Requests (Admin)](#86-get-decision-requests-admin)
   - [8.7 Trigger Yield Settlement](#87-trigger-yield-settlement)
9. [User APIs](#9-user-apis)
   - [9.1 Get Pools (User)](#91-get-pools-user)
   - [9.2 Invest in a Pool](#92-invest-in-a-pool)
   - [9.3 Get My Investments](#93-get-my-investments)
   - [9.4 Get My Decision Requests](#94-get-my-decision-requests)
   - [9.5 Submit Decision](#95-submit-decision)
   - [9.6 Submit KYC](#96-submit-kyc)
   - [9.7 Get KYC Status](#97-get-kyc-status)
10. [Background Jobs (CronJob)](#10-background-jobs-cronjob)

---

## 1. Overview

The **AFPool** feature enables Sahal Wallet users to invest in structured commodity and energy investment pools. Each pool has a defined target yield, investment cycle duration, minimum/maximum thresholds, and a maturity decision window.

### High-Level Lifecycle

```
Pool Created (Admin)
      │
      ▼
Pool Available ──► Users Invest ──► CronJob confirms payment via txHash
                                          │
                                ┌─────────┴──────────┐
                          KYC Verified?          KYC Not Verified
                                │                     │
                                ▼                     ▼
                           Invested         KYC Deadline Still Active?
                                                  │           │
                                                 YES          NO
                                                  │           │
                                          pendingKyc       CronJob initiates Refund
                                                  │         & confirms via txHash
                                  Third-Party KYC Provider
                                  CronJob polls & updates
                                          │           │
                                        Approved    Rejected/Expired
                                          │           │
                                       Invested    CronJob initiates Refund
                                          │
                         ┌────────────────┘
                         ▼
                Pool Funded & Launched
                         │
                Cycle Duration Runs
                         │
                Settlement Period
                         │
                Yield Calculated (Admin)
                         │
                Decision Window Opens
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
   Withdraw Full  Withdraw Yield    Re-Invest
                          (No Action = Auto Re-Invest via CronJob)
```

---

## 2. Key Concepts & Terminology

| Term | Description |
|---|---|
| **AFPool** | An investment pool created and managed by admins. Users subscribe to earn a target yield. |
| **AFPoolHistory** | A per-user investment record within a pool. Tracks amounts, status, and yield for each investment cycle. |
| **DecisionRequest** | Represents a user's post-maturity action: withdraw full, withdraw yield only, or re-invest. |
| **investCycleDuration** | JSON defining cycle length — e.g. `{ "90": "days" }`. |
| **maturityDecisionDeadline** | Duration (ms) after cycle end within which the user must make a decision. After expiry, the cron auto-reinvests. |
| **settlementDuration** | Time window after cycle end used to calculate and confirm `actualYield`. |
| **minPoolSize** | Minimum total invested USD required before the pool launches. |
| **pendingPaymentConfirmation** | Investment recorded; cron job polls blockchain via `txHash` to confirm payment. |
| **pendingKyc** | Payment confirmed; user KYC not yet verified. CronJob polls third-party provider to update status. |
| **KYC Provider** | Third-party identity verification service (e.g. Sumsub). Verification is triggered on submission and polled via cron until a final status is returned. |

---

## 3. Database Schema Summary

### AFPool
```
AFPool {
  id                       PK
  supportedTokenId         FK → SupportedToken
  slug                     UNIQUE — URL-friendly identifier (e.g. "nexst-energy-pool-1")
  name                     Display name
  targetAmountUSD             Total target investment pool size in USD (Decimals)
  minInvestAmountUSD          Minimum per-investor investment in USD (Decimals)
  maxInvestors             Hard cap on number of investors (Decimals)
  investCycleDuration      { value: string, unit: "days"|"months"|"years" } (JSON), e.g {"90": :days"}
  minPoolSize              Minimum USD raised before pool launches (Decimals)
  targetYield              Expected yield percentage e.g. 12.5 (Decimals)
  maturityDecisionDeadline Duration in ms — decision window after cycle ends (Timestamp)
  status                   enum: available | funded | exited
  poolCycleStartAt         Date — when pool officially launched
  settlementDuration       Duration in ms — time allowed to calculate yield (Timestamp)
  category                 e.g. "Commodity", "Energy"
  summaryTags              string[] JSON — short bullet tags shown on pool card
  descriptionTags          string[] JSON — longer detail tags shown on detail screen
  risk                     enum: low | medium | high
  contractAddress          On-chain contract address
  poolManager              { name, image, description } (JSON)
  isEnabled                boolean — admin visibility toggle
  summary                  Short text summary (nullable)
  description              Full description (nullable)
  introMaterial            { videoUrl, documentUrl } (JSON, nullable)
  poolDocuments            [{ name, url, type }] (JSON, nullable)
  createdAt / updatedAt
}
```

### AFPoolHistory
```
AFPoolHistory {
  id                    PK
  investmentPoolId      FK → AFPool
  userAccountId         FK → UserAccount
  supportedTokenId      FK → SupportedToken
  investedAmountUSD     Amount invested in USD (Decimals)
  investedTokenAmount   Equivalent token amount (Decimals)
  txHash                Blockchain transaction hash — used by cron for confirmation
  walletAddress         User's wallet address used for investment
  investCycleDuration   Snapshot of pool cycle duration at time of investment (JSON)
  poolCycleStartAt      Date — when this investment's cycle started
  investCycleExpiredAt  Date — when this investment's cycle expires
  status                (see Status Enumerations below)
  actualYield           Yield after settlement — null until settled (Decimals, nullable)
  manualReview          Flag for admin manual review (Boolean, nullable)
  failedReason          Reason string if investment failed (nullable)
  createdAt / updatedAt
}
```

### DecisionRequest
```
DecisionRequest {
  id                    PK
  subscriptionHistoryId FK → AFPoolHistory
  amountUSD             Amount involved in the decision (Decimals)
  tokenAmount           Token equivalent (Decimals)
  status                enum: pending | completed | rejected | inProcess | PendingConfirmation | failed
  type                  enum: withdrawalPartialYield | withdrawalYield | withdrawalFull
  createdAt / updatedAt
}
```

### UserKyc (relevant fields)
```
UserKyc {
  id
  status               enum: PENDING | VERIFIED | EXPIRED | FAILED
  email                Varchar
  identityType         enum: PASSPORT | NATIONAL_ID | ...
  identityDocument     JSON — document images / references sent to KYC provider
  kycCompletionDueAt   Date — deadline by which KYC must be approved
  verifiedAt           Date — when third-party provider approved (nullable)
  identityNumber       Varchar
  createdAt / updatedAt
}
```

---

## 4. Status Enumerations

### AFPool.status
| Value | Meaning |
|---|---|
| `available` | Pool is open for investment |
| `funded` | Pool has met `minPoolSize` and has launched |
| `exited` | Pool cycle has ended and all decisions are settled |

### AFPoolHistory.status
| Value | Meaning |
|---|---|
| `pendingPaymentConfirmation` | Investment submitted; cron polls blockchain via `txHash` to confirm payment |
| `pendingKyc` | Payment confirmed; KYC not yet approved — cron polls third-party provider |
| `invested` | Fully confirmed and active investment |
| `reInvested` | User chose (or was auto-assigned) to re-invest at maturity |
| `failed` | Investment could not be processed |
| `pendingRefundConfirmation` | Refund initiated; cron polls blockchain via `txHash` to confirm |
| `refunded` | Amount successfully refunded to user |
| `refundFailed` | Refund attempt failed — requires manual admin intervention |
| `withdrawalFull` | User withdrew principal + yield at maturity |
| `withdrawalPartialYield` | User withdrew a partial yield amount at maturity |
| `withdrawalYield` | User withdrew full yield only at maturity |

### DecisionRequest.status
| Value | Meaning |
|---|---|
| `pending` | Decision submitted, not yet processed |
| `inProcess` | On-chain transaction in progress |
| `PendingConfirmation` | Cron polling blockchain for confirmation |
| `completed` | Decision fully executed |
| `rejected` | Decision rejected |
| `failed` | Decision execution failed |

---

## 5. Complete Investment Flow Diagram

```mermaid
flowchart TD
    A([User Opens App]) --> B[Browse / Filter Pools\nGET /user/af/pool]
    B --> C[View Pool Detail\nGET /user/af/pool?slug=nexst-energy-pool-1]
    C --> D[Submit Investment\nPOST /user/af/pool/invest]
    D --> E{Pool Criteria Met?}
    E -- Pool Full / Max Investors Reached --> F([Error: Pool Not Available])
    E -- Criteria Met --> G[AFPoolHistory created\nstatus: pendingPaymentConfirmation]
    G --> H[User Sends On-Chain Payment\nwith txHash]
    H --> I[CronJob polls blockchain\nvia txHash for payment confirmation]
    I --> J{Payment\nConfirmed?}
    J -- Not Yet --> I
    J -- Confirmed --> K{User KYC\nAlready VERIFIED?}
    K -- YES --> L[status: invested ✅]
    K -- NO --> M{kycCompletionDueAt\nStill Valid?}
    M -- Expired --> N[status: pendingRefundConfirmation\nCronJob polls blockchain\nfor refund txHash]
    N --> O[status: refunded]
    M -- Valid --> P[status: pendingKyc\nUser submits KYC docs\nPOST /user/af/pool/kyc/submit]
    P --> Q[Docs sent to Third-Party KYC Provider]
    Q --> R[CronJob polls provider\nfor status updates]
    R --> S{Provider\nDecision?}
    S -- VERIFIED --> L
    S -- REJECTED / EXPIRED --> N
    L --> T{Pool minPoolSize\nReached?}
    T -- Not Yet --> L
    T -- Reached --> U[Pool status: funded\npoolCycleStartAt set]
    U --> V[Cycle Duration Runs\ninvestCycleDuration]
    V --> W[Cycle Ends — Settlement Period]
    W --> X[Admin Triggers Settlement\nPOST /admin/af/pool/:id/settle\nactualYield saved on all AFPoolHistory records]
    X --> Y[Decision Window Opens\nmaturityDecisionDeadline countdown]
    Y --> Z{User submits decision\nPOST /user/af/pool/invest/decision}
    Z -- withdrawalFull --> AA1[status: withdrawalFull\nCronJob confirms withdrawal txHash]
    Z -- withdrawalYield --> AA2[status: withdrawalYield\nCronJob confirms withdrawal txHash]
    Z -- withdrawalPartialYield --> AA3[status: withdrawalPartialYield\nCronJob confirms withdrawal txHash]
    Z -- reInvest --> AA4[status: reInvested\nNew AFPoolHistory created]
    Z -- No Action Before Deadline --> AA5[CronJob Auto Re-Invest\nstatus: reInvested]
    AA1 & AA2 & AA3 & AA4 & AA5 --> AB([Investment Cycle Complete])
```

---

## 6. KYC Verification Flow

KYC is processed entirely via a third-party KYC provider (e.g. Sumsub) with a background cron job handling status synchronisation. There is no manual admin verification step.

```
User submits KYC docs
        │
        ▼
Backend sends docs to KYC Provider API
        │
        ▼
UserKyc.status = PENDING
        │
        ▼
CronJob (runs every N minutes) polls Provider API
        │
   ┌────┴──────────────────┐
   ▼                       ▼
VERIFIED                REJECTED / EXPIRED
   │                       │
UserKyc.status          UserKyc.status
= VERIFIED              = FAILED / EXPIRED
   │                       │
AFPoolHistory           AFPoolHistory
status → invested       status → pendingRefundConfirmation
                                │
                        CronJob polls blockchain
                        via refund txHash
                                │
                        status → refunded
```

**Key rules:**
- The cron job checks all `AFPoolHistory` records with `status: pendingKyc`.
- For each, it fetches the linked `UserKyc` and calls the provider API for the latest status.
- `VERIFIED` → transition `AFPoolHistory` to `invested`.
- `FAILED` or `kycCompletionDueAt` passed → transition to `pendingRefundConfirmation`.
- `POST /user/af/pool/kyc/submit` only collects documents and forwards them to the provider — status resolution is fully asynchronous.

---

## 7. Authentication

All endpoints require an `Authorization` header.

| Header | Value |
|---|---|
| `Authorization` | User callsecret (User endpoints) or Admin token (Admin endpoints) |

**User endpoints** are protected by `UserAuthGuard`.
**Admin endpoints** are protected by `AdminAuthGuard`.

---

## 8. Admin APIs

Base path: `/admin/af/pool`

---

### 8.1 Create Pool

**`POST /admin/af/pool`**

Creates a new investment pool. Only pools with `isEnabled: true` are visible to users.

#### Request Headers
```
Authorization: <admin-token>
Content-Type: application/json
```

#### Request Body
```jsonc
{
  "supportedTokenId": 3,              // ID of the investment token record (e.g. USDT)
  "slug": "nexst-energy-pool-1",      // Unique URL-friendly identifier
  "name": "NEXST Energy Pool",        // Display name shown to investors
  "targetAmount": 500000,             // Total target pool size in USD
  "minInvestAmount": 1000,            // Minimum a single user can invest in USD
  "maxInvestors": 100,                // Hard cap on number of investors allowed
  "investCycleDuration": {            // Duration of one investment cycle
    "days": 90 },               // "days" | "months" | "years"
  "minPoolSize": 50000,               // Minimum USD raised before pool launches
  "targetYield": 12.5,               // Expected yield percentage for the cycle
  "maturityDecisionDeadline": 604800000,   // Decision window in ms after cycle end (7 days)
  "settlementDuration": 1209600000,        // Yield calculation window in ms (14 days)
  "category": "Commodity",           // Pool category label
  "summaryTags": [                    // Short bullet points shown on the pool card
    "Capital Protected",
    "Halal Certified",
    "6 Month Cycle"
  ],
  "descriptionTags": [                // Longer detail tags shown on pool detail screen
    "Backed by structured commodity contracts",
    "Settlement guaranteed within 14 days of cycle end",
    "Monthly reporting provided"
  ],
  "risk": "low",                      // "low" | "medium" | "high"
  "contractAddress": "0xAbCd1234...", // On-chain pool contract address
  "poolManager": {                    // Fund manager information block
    "name": "Crescent Capital",
    "image": "https://cdn.sahal.io/managers/crescent-capital.png",
    "description": "Crescent Capital is a regulated commodity fund manager."
  },
  "isEnabled": true,                  // false = pool hidden from all users
  "summary": "Earn up to 12.5% yield on structured commodity investments over a 6-month cycle.",
  "description": "The NEXST Energy Pool invests in structured commodity contracts...",
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Pool created successfully",
  "status": 200,
  "data": {
    "id": 1,
    "slug": "nexst-energy-pool-1",
    "name": "NEXST Energy Pool",
    "status": "available",
    "targetAmount": "500000",
    "minInvestAmount": "1000",
    "maxInvestors": "100",
    "targetYield": "12.5",
    "investCycleDuration": { "value": 6, "unit": "months" },
    "minPoolSize": "50000",
    "maturityDecisionDeadline": "604800000",
    "settlementDuration": "1209600000",
    "category": "Commodity",
    "risk": "low",
    "isEnabled": true,
    "poolCycleStartAt": null,
    "contractAddress": "0xAbCd1234...",
    "poolManager": {
      "name": "Crescent Capital",
      "image": "https://cdn.sahal.io/managers/crescent-capital.png",
      "description": "Crescent Capital is a regulated commodity fund manager."
    },
    "createdAt": "2026-05-25T10:00:00.000Z",
    "updatedAt": "2026-05-25T10:00:00.000Z"
  }
}
```

---

### 8.2 Update Pool

**`PUT /admin/af/pool/:id`**

Updates an existing pool. Financial fields (`targetAmount`, `minInvestAmount`, `targetYield`, `investCycleDuration`) cannot be modified once the pool is `funded` or `exited`.

#### Path Parameters
| Param | Type | Description |
|---|---|---|
| `id` | `number` | Pool ID |

#### Request Body
All fields optional (partial update).

```jsonc
{
  "name": "NEXST Energy Pool — Series 2",
  "targetYield": 13.0,
  "isEnabled": false,
  "summaryTags": [
    "Capital Protected",
    "Halal Certified",
    "Updated Terms"
  ]
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Pool updated successfully",
  "status": 200,
  "data": {
    "id": 1,
    "name": "NEXST Energy Pool — Series 2",
    "targetYield": "13.0",
    "isEnabled": false,
    "updatedAt": "2026-05-25T11:00:00.000Z"
  }
}
```

---

### 8.3 Toggle Pool Enabled Status

**`PUT /admin/af/pool/:id/toggle`**

Toggles the `isEnabled` flag. A disabled pool is hidden from users but existing investments are not affected.

#### Success Response `200 OK`
```jsonc
{
  "message": "Pool disabled successfully",
  "status": 200,
  "data": {
    "id": 1,
    "isEnabled": false,
    "updatedAt": "2026-05-25T11:30:00.000Z"
  }
}
```

---

### 8.4 Get Pools (Admin)

**`GET /admin/af/pool`**

Returns a paginated list of all pools including disabled ones. Pass `id` or `slug` to retrieve a single pool's full detail. All other params act as filters for list views.

#### Query Parameters
| Param | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | No | Fetch a single pool by its ID — returns full detail including stats |
| `slug` | `string` | No | Fetch a single pool by its slug — returns full detail including stats |
| `pageSize` | `number` | No | Page number — default `1` |
| `pageNum` | `number` | No | Results per page — default `20` |
| `status` | `string` | No | Filter by pool status: `available` \| `funded` \| `exited` |
| `category` | `string` | No | Filter by category (e.g. `Commodity`, `Energy`) |
| `risk` | `string` | No | Filter by risk level: `low` \| `medium` \| `high` |
| `isEnabled` | `boolean` | No | Filter by enabled state |
| `search` | `string` | No | Search by pool `name` or `slug` |
| `supportedTokenId` | `number` | No | Filter by investment token |
| `sortBy` | `string` | No | Sort field: `targetYield` \| `minInvestAmount` \| `createdAt` \| `targetAmount` |
| `order` | `string` | No | Sort direction: `ASC` \| `DESC` — default `DESC` |

#### Success Response — List `200 OK`
```jsonc
{
  "message": "Pools retrieved successfully",
  "status": 200,
  "data": {
    "pools": [
      {
        "id": 1,
        "slug": "nexst-energy-pool-1",
        "name": "NEXST Energy Pool",
        "status": "available",
        "targetAmount": "500000",
        "minInvestAmount": "1000",
        "maxInvestors": "100",
        "targetYield": "12.5",
        "risk": "low",
        "category": "Commodity",
        "isEnabled": true,
        "totalInvestedUSD": "125000",    // Aggregated from active AFPoolHistory records
        "totalInvestors": 28,            // Count of unique investors with active investments
        "poolCycleStartAt": null,
        "createdAt": "2026-05-25T10:00:00.000Z",
        "updatedAt": "2026-05-25T10:00:00.000Z"
      }
    ],
  }
}
```

#### Success Response — Single Pool (when `id` or `slug` passed) `200 OK`
```jsonc
{
  "message": "Pool retrieved successfully",
  "status": 200,
  "data": {
    "id": 1,
    "slug": "nexst-energy-pool-1",
    "name": "NEXST Energy Pool",
    "status": "available",
    "targetAmount": "500000",
    "minInvestAmount": "1000",
    "maxInvestors": "100",
    "investCycleDuration": { "value": 6, "unit": "months" },
    "minPoolSize": "50000",
    "targetYield": "12.5",
    "maturityDecisionDeadline": "604800000",
    "settlementDuration": "1209600000",
    "category": "Commodity",
    "summaryTags": ["Capital Protected", "Halal Certified", "6 Month Cycle"],
    "descriptionTags": ["Backed by structured commodity contracts"],
    "risk": "low",
    "contractAddress": "0xAbCd1234...",
    "poolManager": {
      "name": "Crescent Capital",
      "image": "https://cdn.sahal.io/managers/crescent-capital.png",
      "description": "Crescent Capital is a regulated commodity fund manager."
    },
    "isEnabled": true,
    "summary": "Earn up to 12.5% yield on structured commodity investments over a 6-month cycle.",
    "description": "The NEXST Energy Pool invests in structured commodity contracts...",
    "poolCycleStartAt": null,
    "stats": {
      "totalInvestedUSD": "125000",
      "totalInvestors": 28,
      "remainingCapacity": "375000",      // targetAmount - totalInvestedUSD
      "remainingInvestorSlots": 72        // maxInvestors - totalInvestors
    },
    "createdAt": "2026-05-25T10:00:00.000Z",
    "updatedAt": "2026-05-25T10:00:00.000Z"
  }
}
```

---

### 8.5 Get Pool Investments (Admin)

**`GET /admin/af/pool/investment`**

Returns a paginated, filterable list of all `AFPoolHistory` records across all pools. Use `id` to retrieve a single investment's full detail.

#### Query Parameters
| Param | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | No | Fetch a single investment record by its ID — returns full detail |
| `pageSize` | `number` | No | Page number — default `1` |
| `pageNum` | `number` | No | Results per page — default `20` |
| `poolId` | `number` | No | Filter by pool |
| `userAccountId` | `number` | No | Filter by user account |
| `status` | `string` | No | Filter by `AFPoolHistory.status` enum value |
| `manualReview` | `boolean` | No | Filter records flagged for manual review |
| `fromDate` | `string` | No | ISO date — filter `createdAt >= fromDate` |
| `toDate` | `string` | No | ISO date — filter `createdAt <= toDate` |
| `sortBy` | `string` | No | Sort field: `investedAmountUSD` \| `createdAt` |
| `order` | `string` | No | `ASC` \| `DESC` — default `DESC` |

#### Success Response — List `200 OK`
```jsonc
{
  "message": "Investments retrieved successfully",
  "status": 200,
  "data": {
    "investments": [
      {
        "id": 101,
        "investmentPoolId": 1,
        "poolName": "NEXST Energy Pool",
        "poolSlug": "nexst-energy-pool-1",
        "userAccountId": 203050,
        "investedAmountUSD": "5000",
        "investedTokenAmount": "5000",
        "txHash": "0xabc123def456...",
        "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4",
        "status": "invested",
        "actualYield": null,             // Populated after yield settlement
        "manualReview": false,
        "failedReason": null,
        "investCycleExpiredAt": "2026-11-25T10:00:00.000Z",
        "poolCycleStartAt": "2026-05-25T12:00:00.000Z",
        "createdAt": "2026-05-25T10:15:00.000Z",
        "updatedAt": "2026-05-25T10:15:00.000Z"
      }
    ],
  }
}
```

#### Success Response — Single Investment (when `id` passed) `200 OK`
```jsonc
{
  "message": "Investment retrieved successfully",
  "status": 200,
  "data": {
    "id": 101,
    "investmentPoolId": 1,
    "poolName": "NEXST Energy Pool",
    "poolSlug": "nexst-energy-pool-1",
    "userAccountId": 203050,
    "investedAmountUSD": "5000",
    "investedTokenAmount": "5000",
    "txHash": "0xabc123def456...",
    "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4",
    "investCycleDuration": { "value": 6, "unit": "months" },
    "poolCycleStartAt": "2026-05-25T12:00:00.000Z",
    "investCycleExpiredAt": "2026-11-25T10:00:00.000Z",
    "status": "invested",
    "actualYield": null,
    "manualReview": false,
    "failedReason": null,
    "decisionRequest": null,             // DecisionRequest object if one exists
    "createdAt": "2026-05-25T10:15:00.000Z",
    "updatedAt": "2026-05-25T10:15:00.000Z"
  }
}
```

---

### 8.6 Get Decision Requests (Admin)

**`GET /admin/af/pool/decision`**

Returns a paginated, filterable list of all `DecisionRequest` records across all pools. Use `id` to retrieve a single decision's full detail.

#### Query Parameters
| Param | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | No | Fetch a single decision request by its ID — returns full detail |
| `pageSize` | `number` | No | Page number — default `1` |
| `pageNum` | `number` | No | Results per page — default `20` |
| `poolId` | `number` | No | Filter by pool |
| `userAccountId` | `number` | No | Filter by user account |
| `status` | `string` | No | Filter by `DecisionRequest.status` enum value |
| `type` | `string` | No | Filter by type: `withdrawalFull` \| `withdrawalYield` \| `withdrawalPartialYield` |
| `fromDate` | `string` | No | ISO date — filter `createdAt >= fromDate` |
| `toDate` | `string` | No | ISO date — filter `createdAt <= toDate` |
| `sortBy` | `string` | No | Sort field: `amountUSD` \| `createdAt` |
| `order` | `string` | No | `ASC` \| `DESC` — default `DESC` |

#### Success Response — List `200 OK`
```jsonc
{
  "message": "Decision requests retrieved successfully",
  "status": 200,
  "data": {
    "decisions": [
      {
        "id": 201,
        "subscriptionHistoryId": 101,
        "poolId": 1,
        "poolName": "NEXST Energy Pool",
        "userAccountId": 203050,
        "amountUSD": "5590",
        "tokenAmount": "5590",
        "type": "withdrawalFull",
        "status": "PendingConfirmation",
        "createdAt": "2026-12-01T09:00:00.000Z",
        "updatedAt": "2026-12-01T09:00:00.000Z"
      }
    ],
  }
}
```

#### Success Response — Single Decision (when `id` passed) `200 OK`
```jsonc
{
  "message": "Decision request retrieved successfully",
  "status": 200,
  "data": {
    "id": 201,
    "subscriptionHistoryId": 101,
    "poolId": 1,
    "poolName": "NEXST Energy Pool",
    "userAccountId": 203050,
    "amountUSD": "5590",
    "tokenAmount": "5590",
    "type": "withdrawalFull",
    "status": "PendingConfirmation",
    "investmentHistory": {
      "id": 101,
      "investedAmountUSD": "5000",
      "actualYield": "590",
      "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4"
    },
    "createdAt": "2026-12-01T09:00:00.000Z",
    "updatedAt": "2026-12-01T09:00:00.000Z"
  }
}
```

---

### 8.7 Trigger Yield Settlement

**`POST /admin/af/pool/:id/settle`**

Called after the investment cycle ends to record the actual yield for all `invested` / `reInvested` records in the pool. Sets `actualYield` on every qualifying `AFPoolHistory` record and opens the decision window.

#### Path Parameters
| Param | Type | Description |
|---|---|---|
| `id` | `number` | Pool ID |

#### Request Body
```jsonc
{
  "actualYieldPercentage": 11.8,
  // Actual achieved yield % — may differ from targetYield
  "settlementNote": "Settled based on commodity contract close on 2026-11-22"
  // Optional internal note for audit trail
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Yield settlement completed successfully",
  "status": 200,
  "data": {
    "poolId": 1,
    "poolName": "NEXST Energy Pool",
    "actualYieldPercentage": 11.8,
    "settledInvestmentsCount": 28,          // Number of AFPoolHistory records updated
    "totalYieldPaidUSD": "14750",
    "decisionDeadline": "2026-12-02T10:00:00.000Z",  // now + maturityDecisionDeadline
    "settledAt": "2026-11-25T10:00:00.000Z"
  }
}
```

---

## 9. User APIs

Base path: `/user/af/pool`

---

### 9.1 Get Pools (User)

**`GET /user/af/pool`**

Returns all pools visible to users (`isEnabled: true`, `status: available | funded`). Pass `slug` to retrieve a single pool's full detail. All other params act as filters for the listing screen.

#### Query Parameters
| Param | Type | Required | Description |
|---|---|---|---|
| `slug` | `string` | No | Fetch a single pool's full detail by slug |
| `pageSize` | `number` | No | Page number — default `1` |
| `pageNum` | `number` | No | Results per page — default `20` |
| `status` | `string` | No | Filter by pool status: `available` \| `funded` |
| `category` | `string` | No | Filter by category (e.g. `Commodity`, `Energy`) |
| `risk` | `string` | No | Filter by risk: `low` \| `medium` \| `high` |
| `search` | `string` | No | Search by pool `name` |
| `sortBy` | `string` | No | Sort field: `targetYield` \| `minInvestAmount` \| `createdAt` |
| `order` | `string` | No | `ASC` \| `DESC` — default `DESC` |

#### Success Response — List `200 OK`
```jsonc
{
  "message": "Pools retrieved successfully",
  "status": 200,
  "data": {
    "pools": [
      {
        "id": 1,
        "slug": "nexst-energy-pool-1",
        "name": "NEXST Energy Pool",
        "status": "available",
        "targetYield": "12.5",
        "risk": "low",
        "category": "Commodity",
        "minInvestAmount": "1000",
        "investCycleDuration": { "value": 6, "unit": "months" },
        "summaryTags": ["Capital Protected", "Halal Certified", "6 Month Cycle"],
        "poolManager": {
          "name": "Crescent Capital",
          "image": "https://cdn.sahal.io/managers/crescent-capital.png"
        },
        "totalInvestedUSD": "125000",
        "totalInvestors": 28,
        "remainingCapacity": "375000",
        "isFull": false                  // true when maxInvestors OR targetAmount is reached
      }
    ],
  }
}
```

#### Success Response — Single Pool (when `slug` passed) `200 OK`
```jsonc
{
  "message": "Pool retrieved successfully",
  "status": 200,
  "data": {
    "id": 1,
    "slug": "nexst-energy-pool-1",
    "name": "NEXST Energy Pool",
    "status": "available",
    "targetAmount": "500000",
    "minInvestAmount": "1000",
    "maxInvestors": "100",
    "targetYield": "12.5",
    "investCycleDuration": { "value": 6, "unit": "months" },
    "minPoolSize": "50000",
    "maturityDecisionDeadline": "604800000",
    "category": "Commodity",
    "summaryTags": ["Capital Protected", "Halal Certified", "6 Month Cycle"],
    "descriptionTags": [
      "Backed by structured commodity contracts",
      "Settlement guaranteed within 14 days",
      "Monthly reporting provided"
    ],
    "risk": "low",
    "poolManager": {
      "name": "Crescent Capital",
      "image": "https://cdn.sahal.io/managers/crescent-capital.png",
      "description": "Crescent Capital is a regulated commodity fund manager."
    },
    "summary": "Earn up to 12.5% yield on structured commodity investments over a 6-month cycle.",
    "description": "The NEXST Energy Pool invests in structured commodity contracts...",
    "poolCycleStartAt": null,
    "stats": {
      "totalInvestedUSD": "125000",
      "totalInvestors": 28,
      "remainingCapacity": "375000",
      "remainingInvestorSlots": 72,
      "isFull": false
    },
    "supportedToken": {
      "id": 3,
      "name": "Tether USD",
      "symbol": "USDT",
      "icon": "https://cdn.sahal.io/tokens/usdt.png",
      "contractAddress": "0xdAC17F958D2ee523a2206206994597C13D831ec7"
    }
  }
}
```

---

### 9.2 Invest in a Pool

**`POST /user/af/pool/invest`**

Initiates an investment. All business rule checks are enforced before the `AFPoolHistory` record is created with `status: pendingPaymentConfirmation`. The cron job then polls the blockchain via `txHash` to confirm payment.

**Business Rules Enforced:**
- Pool `status` must be `available` and `isEnabled` must be `true`
- Current `totalInvestors` must be less than `maxInvestors`
- Current `totalInvestedUSD` must be less than `targetAmount`
- `amountUSD` must be ≥ `minInvestAmount`
- Pool must not have launched yet (`poolCycleStartAt` must be `null`)
- A user may invest multiple times in the same pool as long as all above criteria are met

#### Request Body
```jsonc
{
  "poolId": 1,                              // Target pool ID
  "amountUSD": "5000",                      // Investment amount in USD
  "tokenAmount": "5000",                    // Equivalent in the pool's investment token
  "txHash": "0xabc123def456...",            // On-chain transaction hash of payment sent by user
  "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4",
  // User's wallet address from which payment was sent
  "supportedTokenId": 3                     // Token ID used for payment — must match pool's supportedTokenId
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "Investment submitted successfully. Awaiting payment confirmation.",
  "status": 200,
  "data": {
    "investmentHistoryId": 101,
    "poolId": 1,
    "poolName": "NEXST Energy Pool",
    "status": "pendingPaymentConfirmation",   // CronJob will confirm via txHash
    "amountUSD": "5000",
    "tokenAmount": "5000",
    "txHash": "0xabc123def456...",
    "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4",
    "supportedToken": {
      "symbol": "USDT",
      "contractAddress": "0xdAC17F958D2ee523a2206206994597C13D831ec7"
    },
    "createdAt": "2026-05-25T10:15:00.000Z"
  }
}
```

---

### 9.3 Get My Investments

**`GET /user/af/pool/investment`**

Returns all `AFPoolHistory` records for the authenticated user. Pass `id` to retrieve a single investment's full detail.

#### Query Parameters
| Param | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | No | Fetch a single investment's full detail by its ID |
| `pageSize` | `number` | No | Page number — default `1` |
| `pageNum` | `number` | No | Results per page — default `20` |
| `poolId` | `number` | No | Filter by a specific pool |
| `status` | `string` | No | Filter by `AFPoolHistory.status` enum value |
| `sortBy` | `string` | No | Sort field: `investedAmountUSD` \| `createdAt` \| `investCycleExpiredAt` |
| `order` | `string` | No | `ASC` \| `DESC` — default `DESC` |

#### Success Response — List `200 OK`
```jsonc
{
  "message": "Investments retrieved successfully",
  "status": 200,
  "data": {
    "investments": [
      {
        "id": 101,
        "pool": {
          "id": 1,
          "slug": "nexst-energy-pool-1",
          "name": "NEXST Energy Pool",
          "targetYield": "12.5",
          "risk": "low"
        },
        "investedAmountUSD": "5000",
        "investedTokenAmount": "5000",
        "status": "invested",
        "actualYield": null,               // Populated after admin triggers settlement
        "investCycleExpiredAt": "2026-11-25T10:00:00.000Z",
        "poolCycleStartAt": "2026-05-25T12:00:00.000Z",
        "canMakeDecision": false,          // true when decision window is open
        "decisionDeadline": null,
        "createdAt": "2026-05-25T10:15:00.000Z"
      }
    ],
  }
}
```

#### Success Response — Single Investment (when `id` passed) `200 OK`
```jsonc
{
  "message": "Investment retrieved successfully",
  "status": 200,
  "data": {
    "id": 101,
    "pool": {
      "id": 1,
      "slug": "nexst-energy-pool-1",
      "name": "NEXST Energy Pool",
      "targetYield": "12.5",
      "category": "Commodity",
      "risk": "low",
      "poolManager": {
        "name": "Crescent Capital",
        "image": "https://cdn.sahal.io/managers/crescent-capital.png"
      }
    },
    "investedAmountUSD": "5000",
    "investedTokenAmount": "5000",
    "txHash": "0xabc123def456...",
    "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4",
    "investCycleDuration": { "value": 6, "unit": "months" },
    "poolCycleStartAt": "2026-05-25T12:00:00.000Z",
    "investCycleExpiredAt": "2026-11-25T12:00:00.000Z",
    "status": "invested",
    "actualYield": null,
    "canMakeDecision": false,
    "decisionDeadline": null,
    "pendingDecision": null,               // DecisionRequest object if one exists
    "createdAt": "2026-05-25T10:15:00.000Z",
    "updatedAt": "2026-05-25T10:15:00.000Z"
  }
}
```

---

### 9.4 Get My Decision Requests

**`GET /user/af/pool/decision`**

Returns all `DecisionRequest` records for the authenticated user. Use `canDecide=true` to surface open decision windows. Pass `id` to retrieve a single decision's full detail.

#### Query Parameters
| Param | Type | Required | Description |
|---|---|---|---|
| `id` | `number` | No | Fetch a single decision request by its ID |
| `pageSize` | `number` | No | Page number — default `1` |
| `pageNum` | `number` | No | Results per page — default `20` |
| `poolId` | `number` | No | Filter by pool |
| `status` | `string` | No | Filter by `DecisionRequest.status` enum value |
| `type` | `string` | No | Filter by type: `withdrawalFull` \| `withdrawalYield` \| `withdrawalPartialYield` |
| `canDecide` | `boolean` | No | `true` = return only investments in the open decision window with no decision yet submitted |
| `sortBy` | `string` | No | Sort field: `amountUSD` \| `createdAt` |
| `order` | `string` | No | `ASC` \| `DESC` — default `DESC` |

#### Success Response — List `200 OK`
```jsonc
{
  "message": "Decision requests retrieved successfully",
  "status": 200,
  "data": {
    "decisions": [
      {
        "id": 201,
        "investmentHistoryId": 101,
        "pool": {
          "id": 1,
          "name": "NEXST Energy Pool",
          "slug": "nexst-energy-pool-1"
        },
        "investedAmountUSD": "5000",
        "actualYieldPercentage": "11.8",
        "actualYieldUSD": "590",
        "totalReturnUSD": "5590",
        "amountUSD": "5590",
        "tokenAmount": "5590",
        "type": "withdrawalFull",
        "status": "PendingConfirmation",
        "decisionDeadline": "2026-12-02T10:00:00.000Z",
        "timeRemainingMs": 518400000,
        "createdAt": "2026-12-01T09:00:00.000Z"
      }
    ],
  }
}
```

---

### 9.5 Submit Decision

**`POST /user/af/pool/invest/decision`**

Submits a post-maturity decision. Creates a `DecisionRequest` record and transitions `AFPoolHistory.status`. Only valid during the open decision window.

#### Request Body
```jsonc
{
  "investmentHistoryId": 101,
  // The matured investment to act on

  "decisionType": "withdrawalFull",
  // "withdrawalFull"         → withdraw principal + full yield
  // "withdrawalYield"        → withdraw yield only; principal re-invested for next cycle
  // "withdrawalPartialYield" → withdraw a specified partial amount from yield
  // "reInvest"               → explicitly re-invest principal + yield for next cycle

  "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4"
  // Destination wallet for withdrawn funds — required for all withdrawal types
}
```

#### Success Response — Withdrawal `200 OK`
```jsonc
{
  "message": "Withdrawal decision submitted successfully",
  "status": 200,
  "data": {
    "decisionRequestId": 201,
    "investmentHistoryId": 101,
    "decisionType": "withdrawalFull",
    "status": "PendingConfirmation",    // CronJob will confirm on-chain withdrawal via txHash
    "amountUSD": "5590",
    "tokenAmount": "5590",
    "walletAddress": "0x3073313816b449fcedaf461d52471130e39091b4"
  }
}
```

#### Success Response — Re-Invest `200 OK`
```jsonc
{
  "message": "Re-investment confirmed successfully",
  "status": 200,
  "data": {
    "decisionRequestId": 202,
    "investmentHistoryId": 101,
    "newInvestmentHistoryId": 150,      // New AFPoolHistory record for the next cycle
    "decisionType": "reInvest",
    "status": "completed",
    "reinvestedAmountUSD": "5590",
    "nextCycleExpiry": "2027-05-25T12:00:00.000Z"
  }
}
```

---

### 9.6 Submit KYC

**`POST /user/af/pool/kyc/submit`**

Submits identity documents to the third-party KYC provider. Creates or updates the `UserKyc` record with `status: PENDING`. Actual verification is asynchronous — the cron job polls the provider and transitions investment status automatically.

#### Request Body
```jsonc
{
  "investmentHistoryId": 101,
  // The pool investment that triggered the KYC requirement

  "identityType": "PASSPORT",
  // "PASSPORT" | "NATIONAL_ID" | "DRIVING_LICENSE"

  "identityNumber": "AB1234567",
  // Document number as it appears on the identity document

  "identityDocument": {
    "frontImageBase64": "data:image/jpeg;base64,/9j/4AAQ...",
    // Front face of the document
    "backImageBase64": "data:image/jpeg;base64,/9j/4AAQ...",
    // Back face — null for PASSPORT (single-page document)
    "selfieImageBase64": "data:image/jpeg;base64,/9j/4AAQ..."
    // Live selfie for liveness check
  }
}
```

#### Success Response `200 OK`
```jsonc
{
  "message": "KYC submitted successfully. Verification is in progress.",
  "status": 200,
  "data": {
    "kycId": 55,
    "status": "PENDING",               // Resolved asynchronously by cron polling provider
    "identityType": "PASSPORT",
    "identityNumber": "AB1234567",
    "kycCompletionDueAt": "2026-06-08T10:00:00.000Z",
    "submittedAt": "2026-05-25T10:20:00.000Z"
  }
}
```

---

### 9.7 Get KYC Status

**`GET /user/af/pool/kyc/status`**

Returns the current KYC verification status for the authenticated user. Poll this endpoint to reflect live status changes driven by the cron job.

#### Success Response `200 OK`
```jsonc
{
  "message": "KYC status retrieved",
  "status": 200,
  "data": {
    "kycId": 55,
    "status": "PENDING",               // "PENDING" | "VERIFIED" | "EXPIRED" | "FAILED"
    "identityType": "PASSPORT",
    "kycCompletionDueAt": "2026-06-08T10:00:00.000Z",
    "verifiedAt": null,                // Populated when status = VERIFIED (set by cron)
    "failedReason": null,              // Populated when status = FAILED (from provider response)
    "pendingInvestments": [
      {
        "investmentHistoryId": 101,
        "poolName": "NEXST Energy Pool",
        "investedAmountUSD": "5000",
        "status": "pendingKyc"
      }
    ]
  }
}
```

---

## 10. Background Jobs (CronJob)

These are server-side scheduled jobs — they have no API endpoints. All blockchain confirmation and KYC resolution flows run through these jobs.

---

### CronJob 1 — Payment Confirmation via Blockchain

**Trigger:** Scheduled (e.g. every 2–5 minutes)

**Purpose:** Polls the blockchain for all `AFPoolHistory` records with `status: pendingPaymentConfirmation` using their stored `txHash`. Confirms or fails each investment based on on-chain transaction status.

**Logic:**
```
1. Fetch all AFPoolHistory where status = pendingPaymentConfirmation
2. For each record:
   a. Query blockchain node for transaction status using txHash
   b. If transaction is confirmed and amounts match:
        - Check linked UserKyc.status
        - If VERIFIED  → AFPoolHistory.status = invested
        - If NOT VERIFIED and kycCompletionDueAt is in future
                       → AFPoolHistory.status = pendingKyc
        - If NOT VERIFIED and kycCompletionDueAt has passed
                       → AFPoolHistory.status = pendingRefundConfirmation
                       → trigger refund on-chain
   c. If transaction is failed or not found after timeout:
        - AFPoolHistory.status = failed
        - AFPoolHistory.failedReason = "Payment transaction not found or failed on-chain"
```

---

### CronJob 2 — KYC Status Sync via Third-Party Provider

**Trigger:** Scheduled (e.g. every 5 minutes)

**Purpose:** Polls the third-party KYC provider for all `UserKyc` records with `status: PENDING`. Updates `UserKyc.status` and transitions linked `AFPoolHistory` records.

**Logic:**
```
1. Fetch all UserKyc records where status = PENDING
2. For each record:
   a. Call KYC Provider API with the submission reference
   b. If provider returns VERIFIED:
        - UserKyc.status = VERIFIED, verifiedAt = now
        - AFPoolHistory (status = pendingKyc) → status = invested
   c. If provider returns REJECTED / FAILED:
        - UserKyc.status = FAILED, failedReason = provider message
        - AFPoolHistory (status = pendingKyc) → status = pendingRefundConfirmation
        - Trigger refund on-chain
   d. If kycCompletionDueAt has passed and still PENDING:
        - UserKyc.status = EXPIRED
        - AFPoolHistory (status = pendingKyc) → status = pendingRefundConfirmation
        - Trigger refund on-chain
```

---

### CronJob 3 — Refund Confirmation via Blockchain

**Trigger:** Scheduled (e.g. every 2–5 minutes)

**Purpose:** Polls the blockchain for all `AFPoolHistory` records with `status: pendingRefundConfirmation` using their stored refund `txHash`. Finalises the refund status.

**Logic:**
```
1. Fetch all AFPoolHistory where status = pendingRefundConfirmation
2. For each record:
   a. Query blockchain node for refund transaction status using txHash
   b. If refund transaction confirmed:
        - AFPoolHistory.status = refunded
   c. If refund transaction failed or not found after timeout:
        - AFPoolHistory.status = refundFailed
        - AFPoolHistory.manualReview = true
        - Flag for admin attention
```

---

### CronJob 4 — Withdrawal Confirmation via Blockchain

**Trigger:** Scheduled (e.g. every 2–5 minutes)

**Purpose:** Polls the blockchain for `DecisionRequest` records with `status: PendingConfirmation` (withdrawal types). Finalises withdrawal status once the on-chain transfer is confirmed.

**Logic:**
```
1. Fetch all DecisionRequest where:
   - status = PendingConfirmation
   - type IN (withdrawalFull, withdrawalYield, withdrawalPartialYield)
2. For each record:
   a. Query blockchain for withdrawal transaction status using txHash
   b. If confirmed:
        - DecisionRequest.status = completed
        - AFPoolHistory.status = withdrawalFull | withdrawalYield | withdrawalPartialYield
   c. If failed or not found after timeout:
        - DecisionRequest.status = failed
        - AFPoolHistory.manualReview = true
```

---

### CronJob 5 — Decision Window Auto Re-Invest

**Trigger:** Scheduled (e.g. every 15 minutes)

**Purpose:** Automatically re-invests any matured investment where the user has not submitted a decision before `maturityDecisionDeadline` expired.

**Logic:**
```
1. Fetch all AFPoolHistory where:
   - status = invested
   - actualYield IS NOT NULL
   - No DecisionRequest exists for this record
   - (poolCycleStartAt + investCycleDuration + maturityDecisionDeadline) < now
2. For each record:
   a. Create a new AFPoolHistory for the next cycle
      (reinvestedAmountUSD = investedAmountUSD + actualYield)
   b. Original AFPoolHistory.status = reInvested
   c. Create DecisionRequest with type = reInvest, status = completed
```

---

