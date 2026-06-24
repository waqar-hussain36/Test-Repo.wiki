# Sahal Pool & User KYC Module

**Module Purpose:**
This document covers two recently implemented features:

- **Sahal Pool** — on-chain investment pool module. Provides APIs for users to discover, record and view pool activities, and for admins to register/manage pools synced directly from the blockchain.
- **User KYC** — identity verification module. Provides APIs for users to submit KYC details and verify their KYC email, and for admins to review and approve/reject submissions.

This document is split into two parts: **User APIs** (consumed by the mobile/web app on behalf of an authenticated end user) and **Admin APIs** (consumed by the admin dashboard). Both parts are organized into the same sections — Sahal Pool, User KYC — so you can compare the user-facing and admin-facing surface of each feature side by side.

---

# User APIs

## Sahal Pool

Sahal Pool lets users discover open investment pools and track their on-chain reservation/settlement history.

**Auth (applies to all endpoints in this section):** `UserAuthGuard` (Authorization header)

### Get Pools

Returns a paginated list of **enabled** pools that are in a user-visible lifecycle state: `Subscription Open`, `Subscription Closed`, `Cycle Active`, `Expiry Pending Reconciliation`, `Decision Window`, `Settlement`, `Closed`.

API: `{{baseUrl}}/sahal/pool/`

Method: `GET`

**Payload (Query):**

```
{
  id: number          // optional, fetch a single pool by ID
  slug: string         // optional, fetch a single pool by slug
  lifecycleState: enum           // optional, one of: Subscription Open, Subscription Closed, Cycle Active, Expiry Pending Reconciliation, Decision Window, Settlement, Closed 
  category: string      // optional, e.g. "Commodity"
  risk: enum             // optional, enum SAHAL_POOL_RISK: low | medium | high
  assetSymbol: string    // optional, e.g. "USDC"
  search: string          // optional, search by pool name, 1–50 chars
  orderBy: enum            // optional, enum SORRT_BY_ENUM: ASC | DESC, default DESC
  sortBy: enum               // optional, enum SAHAL_POOL_SORT_BY: createdAt | minInvestment | maxPoolSize | totalConfirmedCapital , default createdAt
  pageNum: number              // optional, default 0
  pageSize: number               // optional, default 10
}
```

**Response (shape — see note above regarding the live Swagger example):**

```json
{
  "message": "Pools retrieved successfully",
  "data": {
    "pools": [
      {
        "id": 6,
        "poolId": 2,
        "deployTxHash": "0x950a5b51733d8903472477323db6cb797cc45616c6761d164b9cf09380cbc5f1",
        "contractAddr": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
        "factoryAddr": "0x00A226f702463613635539b3f8fB9e7a5f283967",
        "treasuryAddr": "0x3b307ABe57ec983bD019D4eC2d75b4b92C28feAe",
        "chainId": "11155111",
        "blockChain": 60,
        "slug": "pool1",
        "name": "sahalPool",
        "isEnabled": true,
        "category": "Commodity",
        "risk": "low",
        "summary": "A diversified pool focused on short-term commodity-backed assets.",
        "description": "Channels investor capital into short-term commodity trade financing, targeting predictable returns with quarterly settlement cycles.",
        "summaryTags": ["Low Risk", "Quarterly Payout"],
        "descriptionTags": ["Shariah Compliant", "Quarterly Settlement", "Capital Protected"],
        "poolManager": ["0x8f3CF7ad23Cd3CaDbD9735AFf958023239c6A063"],
        "introMaterial": "https://cdn.sahal.com/pools/pool1/intro.mp4",
        "poolDocuments": ["https://cdn.sahal.com/pools/pool1/prospectus.pdf"],
        "lifecycleState": "Subscription Open",
        "isPaused": false,
        "minInvestment": "10",
        "maxPerMember": "500",
        "minPoolSize": "500",
        "maxPoolSize": "1000",
        "reservationDuration": "180",
        "minDecisionWindow": "1209600",
        "totalPendingCapital": "10",
        "totalConfirmedCapital": "0",
        "activeConfirmedPositions": 0,
        "pendingSlotCount": 1,
        "maxMemberSlots": 149,
        "decisionWindowOpenedAt": "0",
        "pnlFinalized": false,
        "finalizedPnL": "0",
        "returnedCapital": "0",
        "settlementRateBps": "0",
        "operatorPerfFeeBps": "4500",
        "operatorAumFeeBps": "200",
        "protocolPerfFeeBps": "1000",
        "protocolAumFeeBps": "100",
        "hurdleBps": "800",
        "receiptTokenAddr": "0x0700d439A7990A28F912E63f0c99B1FBc1C319FE",
        "p.targetYield": "12.5",
        "createdAt": "2026-06-10T08:26:35.982Z",
        "assetTokenId": {
          "id": 22,
          "name": "usd coin",
          "symbol": "usdc",
          "blockChain": 60,
          "decimals": 18,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
          "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
          "isEnabled": true,
          "isStableToken": true,
          "shariahTokenId": 178,
          "chainId": "11155111"
        }
      }
    ]
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20User/SahalPoolUserController_getPools)

---

### Record Pool History

Creates a history record when a pool on-chain event fires (Reservation Created, Settlement Processed, Decision Recorded, etc.). Token amounts must be supplied in base units. The `metadata` object's shape depends on the `type` value — see the metadata reference table below.

API: `{{baseUrl}}/sahal/pool/history`

Method: `POST`

**Payload:**

```
{
  poolId: number          // required, database ID of the Sahal Pool this event belongs to
  type: enum                // required, enum SAHAL_POOL_HISTORY_TYPE (see below)
  txHash: string              // required, on-chain transaction hash
  userWalletAddr: string        // required, lowercased, 26–62 chars, member wallet address
  tokenAmount: string             // required, numeric string, base units
  metadata: object                  // optional, shape depends on `type` — see table below
  status: enum                        // optional, enum SAHAL_POOL_HISTORY_STATUS, overrides the derived status (required when type = RESERVATION_INVALIDATED, to distinguish Rejected vs Expired)
  txStatus: enum                        // optional, enum TRANSACTON_STATUS: CONFIRMED | PENDING | FAILED, default CONFIRMED
}
```

**`type` enum (SAHAL_POOL_HISTORY_TYPE) and matching `metadata` shape:**

| `type` value | Required `metadata` fields |
|---|---|
| `Reservation Created` | `member` (string), `amount` (numeric string), `expiresAt` (numeric string) |
| `Reservation Confirmed` | `member`, `amount`, `actor` (string) |
| `Reservation Invalidated` | `member`, `amount`, `status` (`Rejected` \| `Expired`), `actor` |
| `Capital Routed To Treasury` | `member`, `amount`, `actor` |
| `Rollover Confirmed` | `member`, `grossRollover` (numeric string), `sourcePool` (string), `actor` |
| `Decision Recorded` | `member`, `decision` (enum `SAHAL_POOL_DECISION_PRESET`), `actor` |
| `Decision Defaulted` | `member`, `decision`, `actor` |
| `Settlement Processed` | `member`, `principal`, `entitlement`, `cashPayout`, `rolloverAmount` (all numeric strings), `decision`, `actor` |
| `Refund Processed` | `member`, `amount`, `actor` |
| `Rollover Consumed` | `member`, `amount`, `destinationPool` (string) |

`SAHAL_POOL_DECISION_PRESET` values: `Unset`, `Withdraw All`, `Withdraw Half`, `Withdraw Profit Only`, `Reinvest Everything`.
`SAHAL_POOL_HISTORY_STATUS` values: `Pending`, `Confirmed`, `Rejected`, `Expired`, `Completed`, `Failed`.

**Response:**

```json
{
  "message": "Pool history submitted successfully.",
  "data": {
    "history": {
      "txHash": "0xffe555a31d95131ac94bc41d880c2f5d2c42fc1a47d38e18f346e49cf940d9eb",
      "userWalletAddr": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
      "type": "Reservation Created",
      "status": "Pending",
      "txStatus": "CONFIRMED",
      "metadata":{
        "amount": "200000000000000000000",
        "member": "0xfD45742D17Eef5Fa754364253807989C675b6e17",
        "expiresAt": "1781853396"
      },
      "tokenAmount": "101",
      "chainId": "11155111",
      "blockChain": 60,
      "sahalPoolId": {
        "id": 6,
        "poolId": 2,
        "deployTxHash": "0x950a5b51733d8903472477323db6cb797cc45616c6761d164b9cf09380cbc5f1",
        "contractAddr": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
        "factoryAddr": "0x00A226f702463613635539b3f8fB9e7a5f283967",
        "treasuryAddr": "0x3b307ABe57ec983bD019D4eC2d75b4b92C28feAe",
        "chainId": "11155111",
        "blockChain": 60,
        "slug": "pool1",
        "name": "sahalPool",
        "isEnabled": true,
        "category": "Commodity",
        "risk": "low",
        "summary": "A diversified pool focused on short-term commodity-backed assets.",
        "description": "Channels investor capital into short-term commodity trade financing, targeting predictable returns with quarterly settlement cycles.",
        "summaryTags": ["Low Risk", "Quarterly Payout"],
        "descriptionTags": ["Shariah Compliant", "Quarterly Settlement", "Capital Protected"],
        "poolManager": ["0x8f3CF7ad23Cd3CaDbD9735AFf958023239c6A063"],
        "introMaterial": "https://cdn.sahal.com/pools/pool1/intro.mp4",
        "poolDocuments": ["https://cdn.sahal.com/pools/pool1/prospectus.pdf"],
        "lifecycleState": "Subscription Open",
        "isPaused": false,
        "minInvestment": "10",
        "maxPerMember": "50",
        "minPoolSize": "50",
        "maxPoolSize": "100",
        "reservationDuration": "180",
        "minDecisionWindow": "1209600",
        "totalPendingCapital": "10",
        "totalConfirmedCapital": "0",
        "activeConfirmedPositions": 0,
        "pendingSlotCount": 1,
        "maxMemberSlots": 149,
        "decisionWindowOpenedAt": "0",
        "pnlFinalized": false,
        "finalizedPnL": "0",
        "returnedCapital": "0",
        "settlementRateBps": "0",
        "operatorPerfFeeBps": "4500",
        "operatorAumFeeBps": "200",
        "protocolPerfFeeBps": "1000",
        "protocolAumFeeBps": "100",
        "hurdleBps": "800",
        "receiptTokenAddr": "0x0700d439A7990A28F912E63f0c99B1FBc1C319FE",
        "p.targetYield": "12.5",
        "createdAt": "2026-06-10T08:26:35.982Z",
        "updatedAt": "2026-06-10T08:42:21.566Z",
        "assetTokenId": {
          "id": 22,
          "name": "usd coin",
          "symbol": "usdc",
          "blockChain": 60,
          "decimals": 18,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
          "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
          "isEnabled": true,
          "isStableToken": true,
          "shariahTokenId": 178,
          "chainId": "11155111"
        }
      },
      "id": 9,
      "createdAt": "2026-06-10T10:27:06.647Z",
      "updatedAt": "2026-06-10T11:26:13.252Z"
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20User/SahalPoolUserController_recordHistory)

---

### Get History

Retrieves on-chain event history for the authenticated user. Amounts returned in token base units.

API: `{{baseUrl}}/sahal/pool/history`

Method: `GET`

**Payload (Query):**

```
{
  id: number                  // optional, fetch a single history record by ID
  poolId: number                // optional
  status: enum                    // optional, enum SAHAL_POOL_HISTORY_STATUS: Pending | Confirmed | Rejected | Expired | Completed | Failed
  type: enum                        // optional, enum SAHAL_POOL_HISTORY_TYPE (see table above)
  userWalletAddress: string           // optional, filter by investor wallet address
  orderBy: enum                         // optional, enum SORRT_BY_ENUM: ASC | DESC, default DESC
  sortBy: enum                            // optional, enum SAHAL_POOL_HISTORY_SORT_BY: createdAt | blockTimestamp | tokenAmount, default createdAt
  pageNum: number                           // optional, default 0
  pageSize: number                            // optional, default 10
}
```

**Response:**

```json
{
  "message": "History records retrieved successfully",
  "data": {
    "history": [
      {
        "id": 9,
        "txHash": "0xffe555a31d95131ac94bc41d880c2f5d2c42fc1a47d38e18f346e49cf940d9eb",
        "userWalletAddr": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
        "type": "Reservation Created",
        "status": "Pending",
        "txStatus": "CONFIRMED",
        "metadata": {
           "amount": "200000000000000000000",
           "member": "0xfD45742D17Eef5Fa754364253807989C675b6e17",
           "expiresAt": "1781853396"
         },
        "tokenAmount": "10",
        "chainId": "11155111",
        "blockChain": 60,
        "blockNumber": 8345210,
        "blockTimestamp": "1781853396",
        "createdAt": "2026-06-10T10:27:06.647Z",
        "updatedAt": "2026-06-10T10:28:35.105Z",
        "sahalPoolId": {
          "id": 6,
          "poolId": 2,
          "deployTxHash": "0x950a5b51733d8903472477323db6cb797cc45616c6761d164b9cf09380cbc5f1",
          "contractAddr": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
          "factoryAddr": "0x00A226f702463613635539b3f8fB9e7a5f283967",
          "treasuryAddr": "0x3b307ABe57ec983bD019D4eC2d75b4b92C28feAe",
          "chainId": "11155111",
          "blockChain": 60,
          "slug": "pool1",
          "name": "sahalPool",
          "isEnabled": true,
          "lifecycleState": "Subscription Open",
          "isPaused": false,
          "minInvestment": "10",
          "maxPerMember": "500",
          "minPoolSize": "5000",
          "maxPoolSize": "1000",
          "reservationDuration": "180",
          "minDecisionWindow": "1209600",
          "totalPendingCapital": "10",
          "totalConfirmedCapital": "0",
          "activeConfirmedPositions": 0,
          "pendingSlotCount": 1,
          "maxMemberSlots": 149,
          "decisionWindowOpenedAt": "0",
          "pnlFinalized": false,
          "finalizedPnL": "0",
          "returnedCapital": "0",
          "settlementRateBps": "0",
          "operatorPerfFeeBps": "4500",
          "operatorAumFeeBps": "200",
          "protocolPerfFeeBps": "1000",
          "protocolAumFeeBps": "100",
          "hurdleBps": "800",
          "receiptTokenAddr": "0x0700d439A7990A28F912E63f0c99B1FBc1C319FE",
          "p.targetYield": "12.5",
          "createdAt": "2026-06-10T08:26:35.982Z",
          "assetTokenId": {
            "id": 22,
            "name": "usd coin",
            "symbol": "usdc",
            "blockChain": 60,
            "decimals": 18,
            "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
            "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
            "isEnabled": true,
            "isStableToken": true,
            "shariahTokenId": 178,
            "chainId": "11155111"
          }
        }
      }
    ]
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20User/SahalPoolUserController_getHistory)

---

## User KYC

User KYC lets a user submit their identity details and verify ownership of the email associated with their KYC record before it goes to admin review.

**Auth (applies to all endpoints in this section):** `UserAuthGuard` (Authorization header)

### Submit KYC

Submits/updates the user's KYC record (first name, last name, email). If the user already has an `APPROVED` KYC record, the request is rejected with `409`. Submitting again while `PENDING` overwrites the existing record and resets email verification if the email changed.

> Note: identity-document upload and provider verification are not yet wired up on the backend — this endpoint currently only persists `firstName`, `lastName`, and `email`.

API: `{{baseUrl}}/user/kyc`

Method: `POST`

**Payload:**

```
{
  firstName: string   // optional, 2–50 chars
  lastName: string     // optional, 2–50 chars
  email: string           // required, valid email, normalized to lowercase
}
```

**Response:**

```json
{
  "message": "KYC status updated successfully",
  "data": {
    "userKyc": {
      "id": 1,
      "status": "APPROVED",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "isEmailVerified": true,
      "verifiedBy": "Admin",
      "verifiedAt": "2026-05-29T08:24:50.927Z",
      "remarks": null,
      "createdAt": "2026-05-29T08:24:50.927Z",
      "userAccountId": {
        "id": 1,
        "referralCode": "abc123def456",
        "customReferralCode": "JOHN2026",
        "referralType": "SIMPLE"
      }
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User%20KYC/UserKycController_submitKyc)

---

### Get KYC Status

Returns the most recent KYC record for the authenticated user. No payload — the user is resolved from the auth token.

API: `{{baseUrl}}/user/kyc`

Method: `GET`

**Response:**

```json
{
  "message": "KYC status retrieved successfully",
  "data": {
    "userKyc": {
      "id": 1,
      "status": "PENDING",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "isEmailVerified": false,
      "verifiedBy": null,
      "verifiedAt": null,
      "remarks": null,
      "createdAt": "2026-05-29T08:24:50.927Z",
      "userAccountId": {
        "id": 1,
        "referralCode": "abc123def456",
        "customReferralCode": "JOHN2026",
        "referralType": "SIMPLE"
      }
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User%20KYC/UserKycController_getKycStatus)

---

### Resend KYC Email Verification Code

Resends the 6-digit verification code to the KYC email. Enforces a 5-minute cooldown — calling again before the previous code expires returns `429`. No payload.

API: `{{baseUrl}}/user/kyc/resend/verification`

Method: `POST`

**Response:**

```json
{
  "message": "Verification code sent successfully",
  "data": {
    "userKyc": {
      "id": 1,
      "status": "PENDING",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "isEmailVerified": false,
      "verifiedBy": null,
      "verifiedAt": null,
      "remarks": null,
      "createdAt": "2026-05-29T08:24:50.927Z",
      "userAccountId": {
        "id": 1,
        "referralCode": "abc123def456",
        "customReferralCode": "JOHN2026",
        "referralType": "SIMPLE"
      }
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User%20KYC/UserKycController_resendVerificationCode)

---

### Verify KYC Email

Validates the 6-digit code sent to the KYC email. Codes are valid for 5 minutes.

API: `{{baseUrl}}/user/kyc/email/verify`

Method: `PUT`

**Payload:**

```
{
  code: string   // required, exactly 6 characters
}
```

**Response:**

```json
{
  "message": "KYC email verified successfully",
  "data": {
    "userKyc": {
      "id": 1,
      "status": "PENDING",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "isEmailVerified": true,
      "verifiedBy": null,
      "verifiedAt": null,
      "remarks": null,
      "createdAt": "2026-05-29T08:24:50.927Z",
      "userAccountId": {
        "id": 1,
        "referralCode": "abc123def456",
        "customReferralCode": "JOHN2026",
        "referralType": "SIMPLE"
      }
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User%20KYC/UserKycController_verifyKycEmail)

---

# Admin APIs

## Sahal Pool

Admin Sahal Pool APIs let the admin dashboard register pools by contract address (all financial configuration is pulled from the blockchain automatically), patch display metadata, enable/disable pools, and link new contracts to the Moralis event stream.

**Auth (applies to all endpoints in this section):** `AdminAuthGuard`

### Create Pool

Registers a new Sahal Pool by contract address. All sizing/fee/asset/lifecycle-state fields are fetched automatically from the blockchain — only the contract address is mandatory. Optional metadata fields enrich the display (name, slug, category, risk, summary, description, tags).

API: `{{baseUrl}}/admin/sahal/pool/`

Method: `POST`

**Payload:**

```
{
  contractAddr: string       // required, on-chain pool contract address, 42–48 chars, validated as Ethereum address
  blockChain: enum             // required, enum BLOCKCHAINS (e.g. ETHEREUM, BSC, POLYGON, SOLANA, ...)
  deployTxHash: string           // optional, deployment tx hash, format /^0x([A-Fa-f0-9]{64})$/ — used to resolve deploy block timestamp
  slug: string                     // optional, 1–100 chars, auto-generated from contract address if omitted
  name: string                       // optional, 1–100 chars, defaults to on-chain asset name if omitted
  category: string                     // optional
  risk: enum                             // optional, enum SAHAL_POOL_RISK: low | medium | high
  isEnabled: boolean                       // optional, whether the pool is visible to users
  summary: string                            // optional, short summary shown on pool card
  description: string                         // optional, full rich-text description
  summaryTags: string[]                          // optional, short bullet tags shown on pool card
  descriptionTags: string[]                        // optional, detail tags shown on pool detail screen
  poolId: string                                     // optional
  poolManager: string[]                                // optional
  targetYield: string                                    // optional, numeric string
}
```

**Response:**

```json
{
  "message": "Pool created successfully",
  "data": {
    "pool": {
      "contractAddr": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
      "factoryAddr": "0x00A226f702463613635539b3f8fB9e7a5f283967",
      "treasuryAddr": "0x3b307ABe57ec983bD019D4eC2d75b4b92C28feAe",
      "chainId": "11155111",
      "blockChain": 60,
      "slug": "pool1",
      "name": "sahalPool",
      "category": "Commodity",
      "risk": "low",
      "isEnabled": true,
      "summary": "A diversified pool focused on short-term commodity-backed assets.",
      "description": "Channels investor capital into short-term commodity trade financing, targeting predictable returns with quarterly settlement cycles.",
      "summaryTags": ["Low Risk", "Quarterly Payout"],
      "descriptionTags": ["Shariah Compliant", "Quarterly Settlement", "Capital Protected"],
      "lifecycleState": "Subscription Open",
      "isPaused": false,
      "assetTokenId": {
        "id": 22,
        "name": "usd coin",
        "symbol": "usdc",
        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
        "blockChain": 60,
        "chainId": "11155111",
        "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
        "isStableToken": true,
        "isEnabled": true,
        "shariahTokenId": 178
      },
      "minInvestment": "10",
      "maxPerMember": "50",
      "minPoolSize": "50",
      "maxPoolSize": "100",
      "reservationDuration": "180",
      "minDecisionWindow": "1209600",
      "maxMemberSlots": 149,
      "totalPendingCapital": "10",
      "totalConfirmedCapital": "0",
      "activeConfirmedPositions": 0,
      "pendingSlotCount": 1,
      "decisionWindowOpenedAt": "0",
      "pnlFinalized": false,
      "finalizedPnL": "0",
      "returnedCapital": "0",
      "settlementRateBps": "0",
      "operatorPerfFeeBps": "4500",
      "operatorAumFeeBps": "200",
      "protocolPerfFeeBps": "1000",
      "protocolAumFeeBps": "100",
      "hurdleBps": "800",
      "receiptTokenAddr": "0x0700d439A7990A28F912E63f0c99B1FBc1C319FE",
      "p.targetYield": "12.5",
      "deployTxHash": "0x950a5b51733d8903472477323db6cb797cc45616c6761d164b9cf09380cbc5f1",
      "poolId": 2,
      "poolManager": ["0x8f3CF7ad23Cd3CaDbD9735AFf958023239c6A063"],
      "id": 6,
      "createdAt": "2026-06-10T08:26:35.982Z",
      "updatedAt": "2026-06-10T08:26:35.982Z"
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/SahalPoolAdminController_createPool)

---

### Update Pool

Patches admin-provided display metadata on an existing pool by `id`. Blockchain-fetched fields (state, sizing, fees) cannot be changed here.

API: `{{baseUrl}}/admin/sahal/pool/`

Method: `PUT`

**Payload:**

```
{
  id: number              // required, pool ID to update
  slug: string               // optional
  name: string                 // optional
  category: string               // optional
  risk: enum                       // optional, enum SAHAL_POOL_RISK: low | medium | high
  isEnabled: boolean                 // optional
  summary: string                      // optional
  description: string                    // optional
  summaryTags: string[]                    // optional
  descriptionTags: string[]                  // optional
  poolId: string                                // optional
  poolManager: string[]                           // optional
  targetYield: string                               // optional, numeric string
}
```

**Response:**

```json
{
  "message": "Pool updated successfully",
  "data": {
    "pool": {
      "id": 5,
      "poolId": "1",
      "deployTxHash": "23",
      "contractAddr": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
      "factoryAddr": "0x00A226f702463613635539b3f8fB9e7a5f283967",
      "treasuryAddr": "0x3b307ABe57ec983bD019D4eC2d75b4b92C28feAe",
      "chainId": "11155111",
      "blockChain": 60,
      "slug": "pool1",
      "name": "sahalPool",
      "isEnabled": true,
      "category": "Commodity",
      "risk": "low",
      "summary": "A diversified pool focused on short-term commodity-backed assets.",
      "description": "Channels investor capital into short-term commodity trade financing, targeting predictable returns with quarterly settlement cycles.",
      "summaryTags": ["Low Risk", "Quarterly Payout"],
      "descriptionTags": ["Shariah Compliant", "Quarterly Settlement", "Capital Protected"],
      "poolManager": ["0x8f3CF7ad23Cd3CaDbD9735AFf958023239c6A063"],
      "introMaterial": "https://cdn.sahal.com/pools/pool1/intro.mp4",
      "poolDocuments": ["https://cdn.sahal.com/pools/pool1/prospectus.pdf"],
      "lifecycleState": "Subscription Open",
      "isPaused": false,
      "minInvestment": "10",
      "maxPerMember": "50",
      "minPoolSize": "50",
      "maxPoolSize": "100",
      "reservationDuration": "180",
      "minDecisionWindow": "1209600",
      "totalPendingCapital": "10",
      "totalConfirmedCapital": "0",
      "activeConfirmedPositions": 0,
      "pendingSlotCount": 1,
      "maxMemberSlots": 149,
      "decisionWindowOpenedAt": "0",
      "pnlFinalized": false,
      "finalizedPnL": "0",
      "returnedCapital": "0",
      "settlementRateBps": "0",
      "operatorPerfFeeBps": "4500",
      "operatorAumFeeBps": "200",
      "protocolPerfFeeBps": "1000",
      "protocolAumFeeBps": "100",
      "hurdleBps": "800",
      "receiptTokenAddr": "0x0700d439A7990A28F912E63f0c99B1FBc1C319FE",
      "p.targetYield": "12.5",
      "createdAt": "2026-06-10T07:58:06.865Z",
      "updatedAt": "2026-06-10T07:58:06.865Z",
      "assetTokenId": {
        "id": 22,
        "name": "usd coin",
        "symbol": "usdc",
        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
        "blockChain": 60,
        "chainId": "11155111",
        "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
        "isStableToken": true,
        "isEnabled": true,
        "shariahTokenId": 178
      }
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/SahalPoolAdminController_updatePool)

---

### Toggle Pool

Flips the `isEnabled` flag for a pool. Disabled pools are hidden from the user-facing Get Pools endpoint.

API: `{{baseUrl}}/admin/sahal/pool/toggle`

Method: `PUT`

**Payload:**

```
{
  id: number   // required, positive integer, max 999999999
}
```

**Response:**

```json
{
  "message": "Pool status toggled successfully",
  "data": {
    "pool": {
      "id": 6,
      "poolId": 2,
      "deployTxHash": "0x950a5b51733d8903472477323db6cb797cc45616c6761d164b9cf09380cbc5f1",
      "contractAddr": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
      "factoryAddr": "0x00A226f702463613635539b3f8fB9e7a5f283967",
      "treasuryAddr": "0x3b307ABe57ec983bD019D4eC2d75b4b92C28feAe",
      "chainId": "11155111",
      "blockChain": 60,
      "slug": "pool1",
      "name": "sahalPool",
      "isEnabled": true,
      "category": "Commodity",
      "risk": "low",
      "summary": "A diversified pool focused on short-term commodity-backed assets.",
      "description": "Channels investor capital into short-term commodity trade financing, targeting predictable returns with quarterly settlement cycles.",
      "summaryTags": ["Low Risk", "Quarterly Payout"],
      "descriptionTags": ["Shariah Compliant", "Quarterly Settlement", "Capital Protected"],
      "poolManager": ["0x8f3CF7ad23Cd3CaDbD9735AFf958023239c6A063"],
      "introMaterial": "https://cdn.sahal.com/pools/pool1/intro.mp4",
      "poolDocuments": ["https://cdn.sahal.com/pools/pool1/prospectus.pdf"],
      "lifecycleState": "Subscription Open",
      "isPaused": false,
      "minInvestment": "10",
      "maxPerMember": "50",
      "minPoolSize": "50",
      "maxPoolSize": "100",
      "reservationDuration": "180",
      "minDecisionWindow": "1209600",
      "totalPendingCapital": "10",
      "totalConfirmedCapital": "0",
      "activeConfirmedPositions": 0,
      "pendingSlotCount": 1,
      "maxMemberSlots": 149,
      "decisionWindowOpenedAt": "0",
      "pnlFinalized": false,
      "finalizedPnL": "0",
      "returnedCapital": "0",
      "settlementRateBps": "0",
      "operatorPerfFeeBps": "4500",
      "operatorAumFeeBps": "200",
      "protocolPerfFeeBps": "1000",
      "protocolAumFeeBps": "100",
      "hurdleBps": "800",
      "receiptTokenAddr": "0x0700d439A7990A28F912E63f0c99B1FBc1C319FE",
      "p.targetYield": "12.5",
      "createdAt": "2026-06-10T08:26:35.982Z",
      "updatedAt": "2026-06-10T08:40:47.074Z",
      "assetTokenId": {
        "id": 22,
        "name": "usd coin",
        "symbol": "usdc",
        "decimals": 18,
        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
        "blockChain": 60,
        "chainId": "11155111",
        "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
        "isStableToken": true,
        "isEnabled": true,
        "shariahTokenId": 178
      }
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/SahalPoolAdminController_togglePool)

---

### Get Pools

Returns a paginated list of all pools (enabled and disabled). Pass `id` or `slug` to fetch a single pool.

API: `{{baseUrl}}/admin/sahal/pool/`

Method: `GET`

**Payload (Query):**

```
{
  id: number                // optional, fetch a single pool by ID
  slug: string                 // optional, fetch a single pool by slug
  contractAddress: string        // optional
  lifecycleState: enum                       // optional, enum SAHAL_POOL_LIFECYCLE_STATE: Inactive | Subscription Open | Subscription Closed | Cycle Active | Expiry Pending Reconciliation | Decision Window | Settlement | Closed
  category: string                    // optional
  risk: enum                            // optional, enum SAHAL_POOL_RISK: low | medium | high
  isEnabled: boolean                      // optional
  isPaused: boolean                         // optional
  assetSymbol: string                         // optional, e.g. "USDC"
  search: string                                // optional, search by pool name
  orderBy: enum                                   // optional, enum SORRT_BY_ENUM: ASC | DESC, default DESC
  sortBy: enum                                      // optional, enum SAHAL_POOL_SORT_BY: createdAt | minInvestment | maxPoolSize | totalConfirmedCapital, default createdAt
  pageNum: number                                     // optional, default 0
  pageSize: number                                      // optional, default 10
}
```

**Response:**

```json
{
  "message": "Pools retrieved successfully",
  "data": {
    "pools": [
      {
        "id": 6,
        "poolId": 2,
        "deployTxHash": "0x950a5b51733d8903472477323db6cb797cc45616c6761d164b9cf09380cbc5f1",
        "contractAddr": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
        "factoryAddr": "0x00A226f702463613635539b3f8fB9e7a5f283967",
        "treasuryAddr": "0x3b307ABe57ec983bD019D4eC2d75b4b92C28feAe",
        "chainId": "11155111",
        "blockChain": 60,
        "slug": "pool1",
        "name": "sahalPool",
        "isEnabled": true,
        "category": "Commodity",
        "risk": "low",
        "summary": "A diversified pool focused on short-term commodity-backed assets.",
        "description": "Channels investor capital into short-term commodity trade financing, targeting predictable returns with quarterly settlement cycles.",
        "summaryTags": ["Low Risk", "Quarterly Payout"],
        "descriptionTags": ["Shariah Compliant", "Quarterly Settlement", "Capital Protected"],
        "poolManager": ["0x8f3CF7ad23Cd3CaDbD9735AFf958023239c6A063"],
        "introMaterial": "https://cdn.sahal.com/pools/pool1/intro.mp4",
        "poolDocuments": ["https://cdn.sahal.com/pools/pool1/prospectus.pdf"],
        "lifecycleState": "Subscription Open",
        "isPaused": false,
        "minInvestment": "10",
        "maxPerMember": "500",
        "minPoolSize": "500",
        "maxPoolSize": "1000",
        "reservationDuration": "180",
        "minDecisionWindow": "1209600",
        "totalPendingCapital": "10",
        "totalConfirmedCapital": "0",
        "activeConfirmedPositions": 0,
        "pendingSlotCount": 1,
        "maxMemberSlots": 149,
        "decisionWindowOpenedAt": "0",
        "pnlFinalized": false,
        "finalizedPnL": "0",
        "returnedCapital": "0",
        "settlementRateBps": "0",
        "operatorPerfFeeBps": "4500",
        "operatorAumFeeBps": "200",
        "protocolPerfFeeBps": "1000",
        "protocolAumFeeBps": "100",
        "hurdleBps": "800",
        "receiptTokenAddr": "0x0700d439A7990A28F912E63f0c99B1FBc1C319FE",
        "p.targetYield": "12.5",
        "createdAt": "2026-06-10T08:26:35.982Z",
        "assetTokenId": {
          "id": 22,
          "name": "usd coin",
          "symbol": "usdc",
          "blockChain": 60,
          "decimals": 18,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
          "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
          "isEnabled": true,
          "isStableToken": true,
          "shariahTokenId": 178,
          "chainId": "11155111"
        }
      }
    ]
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/SahalPoolAdminController_getPools)

---

### Sync Address With Moralis

We will register the pool factory address with Moralis so its on-chain events (reservations, settlements, decisions, etc.) are streamed in and recorded as pool history automatically.

API: `{{baseUrl}}/admin/sahal/pool/sync/address`

Method: `POST`

**Payload:**

```
{
  contractAddr: string   // required, lowercased on submit, 26–62 chars
}
```

**Response:**

```json
{
  "message": "Address synced with moralis stream successfully",
  "data": {},
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/AF%20Pool%20Admin/SahalPoolAdminController_syncAddressWithPoolStreams)

---

## User KYC

Admin User KYC APIs let the admin dashboard list submitted KYC records and approve or reject them.

**Auth (applies to all endpoints in this section):** `AdminAuthGuard`

### List KYC

Returns a paginated list of KYC records with optional filters: status, email, and a general search term matching email, firstName, or lastName.

API: `{{baseUrl}}/admin/kyc`

Method: `GET`

**Payload (Query):**

```
{
  email: string     // optional, valid email format
  status: enum         // optional, enum KYC_STATUS: PENDING | APPROVED | REJECTED
  search: string          // optional, search by email, firstName, or lastName
  pageNum: number            // optional, default 0
  pageSize: number             // optional, default 10
}
```

**Response:**

```json
{
  "message": "KYC records retrieved successfully",
  "data": {
    "userKycs": [
      {
        "id": 1,
        "status": "PENDING",
        "firstName": "John",
        "lastName": "Doe",
        "email": "john.doe@example.com",
        "isEmailVerified": false,
        "verifiedBy": null,
        "verifiedAt": null,
        "remarks": null,
        "createdAt": "2026-05-29T08:24:50.927Z",
        "updatedAt": "2026-05-29T08:28:25.688Z",
        "userAccountId": {
          "id": 1,
          "referralCode": "abc123def456",
          "customReferralCode": "JOHN2026",
          "referralType": "SIMPLE"
        }
      }
    ],
    "total": 1
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20KYC/AdminKycController_listKyc)

---

### Update KYC Status

Updates a KYC record's status to `APPROVED` or `REJECTED` and records the admin as verifier. `remarks` is optional when approving but **required when rejecting**. Returns `409` if the record has already been approved or rejected.

API: `{{baseUrl}}/admin/kyc/status`

Method: `PUT`

**Payload:**

```
{
  id: number           // required, positive integer, max 999999999
  status: enum            // required, enum KYC_STATUS: PENDING | APPROVED | REJECTED
  remarks: string            // optional for approval, required when status = REJECTED
}
```

**Response:**

```json
{
  "message": "KYC status updated successfully",
  "data": {
    "userKyc": {
      "id": 1,
      "status": "APPROVED",
      "firstName": "John",
      "lastName": "Doe",
      "email": "john.doe@example.com",
      "isEmailVerified": true,
      "verifiedBy": "Admin",
      "verifiedAt": "2026-06-18T10:00:00.000Z",
      "remarks": "Document is clear and valid",
      "createdAt": "2026-05-29T08:24:50.927Z",
      "userAccountId": {
        "id": 1,
        "referralCode": "abc123def456",
        "customReferralCode": "JOHN2026",
Subscription Open        "referralType": "SIMPLE"
      }
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20KYC/AdminKycController_updateKycStatus)

---

## Reference Enums

**KYC_STATUS**
```
PENDING | APPROVED | REJECTED
```

**SAHAL_POOL_RISK**
```
low | medium | high
```

**SAHAL_POOL_LIFECYCLE_STATE**
```
Inactive | Subscription Open | Subscription Closed | Cycle Active |
Expiry Pending Reconciliation | Decision Window | Settlement | Closed
```

**SAHAL_POOL_HISTORY_STATUS**
```
Pending | Confirmed | Rejected | Expired | Completed | Failed
```

**SAHAL_POOL_HISTORY_TYPE**
```
Reservation Created | Reservation Confirmed | Reservation Invalidated |
Capital Routed To Treasury | Rollover Confirmed | Decision Recorded |
Decision Defaulted | Settlement Processed | Refund Processed | Rollover Consumed
```

**SAHAL_POOL_DECISION_PRESET**
```
Unset | Withdraw All | Withdraw Half | Withdraw Profit Only | Reinvest Everything
```

**TRANSACTON_STATUS**
```
CONFIRMED | PENDING | FAILED
```

**KYC_VERIFIED_BY**
```
Admin | System | KYC Provider
```

**SORRT_BY_ENUM**
```
ASC | DESC
```
