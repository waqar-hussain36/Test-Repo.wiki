# Revamp UI — API Changes 

**Purpose:** This document lists every API contract change introduced by the new UI (revamp) work, module-wise. For each endpoint it shows the request payload, the **old (deprecated)** payload/response and the **new (versioned)** payload/response side by side, with every added, deprecated or replaced attribute called out.

**Versioning convention used below:**

| Label | Meaning |
| --- | --- |
| `v0 (legacy)` | The response returned when the `version` query param is **omitted**. ⚠️ **Deprecated — kept only for existing FE consumers and will be removed in a future minor release once FE fully migrates.** |
| `v1 (latest)` | The response returned when `version=1` is passed. `1` is the **only** accepted value — anything else is rejected with `400`. |

**Auth (applies to all endpoints in this document):** `UserAuthGuard` (Authorization header)

---

# 1. Sahal Give Module — User Donations

## List User Donations *(response now versioned)*

Lists the authenticated user's donations with optional filters and pagination. The response shape is now controlled by the new `version` query param.

API: `{{baseUrl}}/sahal/give/user/donation`

Method: `GET`

### Payload (Query)

```
{
  id: number                     // optional, fetch a single donation by ID (detail screen). gasFeeTokenId is ONLY retrieved when id is passed — list responses skip it (both v0 and v1)
  walletAddressId: number        // optional, filter by donation wallet address ID
  status: enum                   // optional, TRANSACTON_STATUS: CONFIRMED | PENDING | FAILED
  subStatus: enum                // optional, USER_DONATION_SUB_STATUS
  tokenId: number                // optional, filter by donated token ID
  txHash: string                 // optional, filter by transaction hash
  walletsAddresses: object       // optional, { evm, btc, svm, tvm, cosmos } — filters by fromAddress
  startDate: string              // optional, ISO date, e.g. 2026-01-01
  endDate: string                // optional, ISO date
  donationInitiativeType: enum   // optional, DONATION_INITIATIVE_TYPE_ENUM, e.g. INTENTION | PROJECT | CAMPAIGN
  pageNum: number                // optional, default 0
  pageSize: number               // optional, default 10
  version: number                // 🆕 New, optional. Pass 1 for the latest grouped-by-cause response. Omit for the legacy flat response. Any value other than 1 → 400.
}
```

**New attribute in the payload:** `version` — this is the only request-side change on this endpoint. *(Marked in code with a TODO: the field itself will be dropped once the legacy response is removed.)*

### Old payload — v0 (legacy) ⚠️ DEPRECATED

Real-time request (no `version`):

```
GET {{baseUrl}}/sahal/give/user/donation?pageNum=0&pageSize=10
```

Real-time response:

```json
{
    "message": "User donations listed successfully",
    "data": {
        "total": {
            "donationUsdAmount": 106444.84,
            "tipUsdAmount": 1035.12
        },
        "userDonations": [
            {
                "id": 7,
                "tokenAmount": "1234",
                "usdAmount": 106444.84,
                "tokenPrice": "86.26",
                "txHash": "3vsHie2AZZZPer3eTL2F1Gr1KB2QCGsr6JLMt8uT2V8gApNcgxSy4iRnrBhyVRfbHUHzqAma5XSGpdpaEzqGNEnG",
                "status": "FAILED",
                "subStatus": "PENDING",
                "tipTokenAmount": "12",
                "tipUsdAmount": 1035.12,
                "tipAddress": "cEcuxaa9DByv3WKfaRiMEyqJTMFYuSJChsDrQB95dwh",
                "fromAddress": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                "remarks": null,
                "createdAt": "2026-03-03T05:18:37.300Z",
                "walletAddressId": {
                    "id": 11,
                    "address": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                    "chainType": "svm",
                    "isActive": true
                },
                "orgDonationTypeId": null,
                "fundingInitiativeId": {
                    "id": 3,
                    "slug": "flood-relief-2026",
                    "title": "Flood Relief Fund 2026",
                    "conciseDescription": "Providing immediate relief to flood-affected families",
                    "description": null,
                    "isActive": true,
                    "goalAmountUsd": 1000,
                    "type": "CAMPAIGN",
                    "orgId": {
                        "id": 2,
                        "name": "organization 1",
                        "slug": "organization-1",
                        "isActive": true,
                        "logoUrl": "https://example.com/logo.png",
                        "link": "https://example.com"
                    },
                    "fundingInitiativeTypes": [
                        { "id": 10, "donationTypeId": { "id": 3, "slug": "zakata", "name": "zakat" } }
                    ]
                },
                "tokenId": {
                    "id": 217,
                    "name": "usd coin",
                    "symbol": "usdc",
                    "blockChain": 501,
                    "decimals": 6,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                    "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr",
                    "isEnabled": true,
                    "shariahTokenId": 178,
                    "tokenType": "SYSTEM"
                },
                "gasFeeTokenId": {
                    "id": 214,
                    "name": "solana",
                    "symbol": "sol",
                    "blockChain": 501,
                    "decimals": 9,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "address": "0x0000000000dead",
                    "isEnabled": true,
                    "shariahTokenId": 183,
                    "tokenType": "SYSTEM"
                }
            }
        ]
    },
    "status": 200
}
```

**Deprecation notes on the v0 response:**

| Attribute | Status | Comment |
| --- | --- | --- |
| `userDonations` (flat root list) | ⚠️ Deprecated | Replaced in v1 by donations **grouped under their cause** (`orgDonationTypes[]` / `fundingInitiatives[]`) to normalize the response for the new UI. |
| `userDonations[].orgDonationTypeId` | ⚠️ Deprecated / removed in v1 | The cause relation is implied by the group the donation sits under — no longer repeated per donation. |
| `userDonations[].fundingInitiativeId` | ⚠️ Deprecated / removed in v1 | Same as above — replaced by the parent `fundingInitiatives[]` group object. |
| `userDonations[].walletAddressId.isActive` | ✅ Kept in v1 | v1 rows carry `id`, `address`, `chainType`, `isActive` — same as legacy. |
| `userDonations[].gasFeeTokenId` | ✅ Kept in v1 — conditional | Only retrieved when `id` is passed in the payload (detail screen fetches by id); skipped on plain list responses to avoid the extra join/payload. |
| `total` (only `donationUsdAmount` + `tipUsdAmount`) | Extended in v1 | v1 adds `totalTypes` and `peopleReached` impact stats. |

### New payload — v1 (latest)

Real-time request:

```
GET {{baseUrl}}/sahal/give/user/donation?version=1&pageNum=0&pageSize=10
```

Real-time response:

```json
{
    "message": "User donations listed successfully",
    "data": {
        "total": {
            "donationUsdAmount": 106444.84,
            "tipUsdAmount": 1035.12,
            "totalTypes": 2,
            "peopleReached": 128
        },
        "orgDonationTypes": [
            {
                "id": 1,
                "isActive": true,
                "donationTypeId": {
                    "id": 1,
                    "slug": "zakat-al-fitr",
                    "name": "Zakat-al-Fitr",
                    "description": "Obligatory donation before Eid Prayer.",
                    "isActive": true
                },
                "total": {
                    "donationUsdAmount": 1.074085,
                    "tipUsdAmount": 0.532691,
                    "donationsCount": 1
                },
                "userDonations": [
                    {
                        "id": 124,
                        "tokenAmount": "1234",
                        "usdAmount": 1.074085,
                        "tokenPrice": "0.000870409528693996",
                        "txHash": "0x1981aa167bb5110184b3a60a67727a8155d29aa5511785016381455b9ecf917b",
                        "status": "PENDING",
                        "subStatus": "PENDING",
                        "tipTokenAmount": "000000612",
                        "tipUsdAmount": 0.532691,
                        "tipAddress": "0xcd567c7F896cD2D80D51A496f3aAC9a817ED13A9",
                        "fromAddress": "0x34e2F5c1e4D903294cB2714095678e716f97dFe4",
                        "remarks": null,
                        "createdAt": "2026-07-13T05:13:10.830Z",
                        "walletAddressId": {
                            "id": 3,
                            "address": "0x12ea7bfafa01d5061bbd2744a48dda283ccda7be",
                            "chainType": "evm",
                            "isActive": true
                        },
                        "tokenId": {
                            "id": 58342,
                            "name": "mrhb defi network",
                            "symbol": "mrhb",
                            "blockChain": 20000714,
                            "decimals": 18,
                            "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/12414.png",
                            "address": "0x5d1508be70e32f3d3384a83409a69efc5c466ec3",
                            "isEnabled": true,
                            "shariahTokenId": 735,
                            "tokenType": "SYSTEM"
                        }
                    }
                ]
            }
        ],
        "fundingInitiatives": [
            {
                "id": 3,
                "slug": "flood-relief-2026",
                "title": "Flood Relief Fund 2026",
                "conciseDescription": "Providing immediate relief to flood-affected families",
                "isActive": true,
                "goalAmountUsd": 1000,
                "type": "CAMPAIGN",
                "orgId": {
                    "id": 2,
                    "name": "organization 1",
                    "slug": "organization-1",
                    "isActive": true,
                    "logoUrl": "https://example.com/logo.png",
                    "link": "https://example.com"
                },
                "total": {
                    "donationUsdAmount": 106443.77,
                    "tipUsdAmount": 1034.59,
                    "donationsCount": 1
                },
                "userDonations": [
                    {
                        "id": 7,
                        "tokenAmount": "1234",
                        "usdAmount": 106443.77,
                        "tokenPrice": "86.26",
                        "txHash": "3vsHie2AZZZPer3eTL2F1Gr1KB2QCGsr6JLMt8uT2V8gApNcgxSy4iRnrBhyVRfbHUHzqAma5XSGpdpaEzqGNEnG",
                        "status": "FAILED",
                        "subStatus": "PENDING",
                        "tipTokenAmount": "12",
                        "tipUsdAmount": 1034.59,
                        "tipAddress": "cEcuxaa9DByv3WKfaRiMEyqJTMFYuSJChsDrQB95dwh",
                        "fromAddress": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                        "remarks": null,
                        "createdAt": "2026-03-03T05:18:37.300Z",
                        "walletAddressId": {
                            "id": 11,
                            "address": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                            "chainType": "svm",
                            "isActive": true
                        },
                        "tokenId": {
                            "id": 217,
                            "name": "usd coin",
                            "symbol": "usdc",
                            "blockChain": 501,
                            "decimals": 6,
                            "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                            "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr",
                            "isEnabled": true,
                            "shariahTokenId": 178,
                            "tokenType": "SYSTEM"
                        }
                    }
                ]
            }
        ]
    },
    "status": 200
}
```

**New attributes in the v1 response:**

| Attribute | Comment |
| --- | --- |
| `total.totalTypes` | 🆕 Count of distinct causes (orgDonationTypes + fundingInitiatives) the user donated to, matching applied filters. Shown to users as "causes". |
| `total.peopleReached` | 🆕 Distinct people **across all users** who donated to those same causes (impact stat; account/wallet-specific filters excluded). |
| `orgDonationTypes[]` | 🆕 Donations grouped by org donation type (cause), one entry per cause with its own subtotal and nested donations. Replaces part of the flat `userDonations` list. |
| `fundingInitiatives[]` | 🆕 Donations grouped by funding initiative (cause). Replaces the other part of the flat list. |
| `<cause>.total.donationUsdAmount` | 🆕 Per-cause donation subtotal. |
| `<cause>.total.tipUsdAmount` | 🆕 Per-cause tip subtotal. |
| `<cause>.total.donationsCount` | 🆕 Number of donation records under this cause. |
| `<cause>.userDonations[]` | Donation rows normalized — same fields as legacy **minus** `orgDonationTypeId` / `fundingInitiativeId` (implied by grouping). `walletAddressId` keeps `isActive`; `gasFeeTokenId` is included **only when `id` is passed in the payload** (detail screen) and skipped on list responses. |

**Pagination note (v1):** `orgDonationTypes` and `fundingInitiatives` paginate independently — page *N* returns up to `pageSize` causes of each. `total.totalTypes` always counts **all** matching causes, not just the current page. Causes are ordered by donation USD subtotal, descending.

---

# 2. MRHB Module — Invest

## Get MRHB Invest Holdings 🆕 *(new endpoint)*

Aggregates a user's **live** investment holdings across all investment sources for the authenticated user: **wallet-scoped** sources — **Sahal Stake** (Cosmos), **Sahal Pool** (EVM), **Emplifai** (Arkonix vaults, EVM) and **Miro** (MRHB vote-escrow lock, BSC) — grouped per requested wallet, plus **account-scoped** sources — **Coinformance** (exchange portfolio holdings, resolved via the user's account, not a wallet address) — returned separately since they aren't tied to any one wallet. All sources are queried in parallel; one source failing never fails the others (it just contributes zero). Added to serve the new UI's investments screen. There is **no old payload/response** — this endpoint is entirely new.

API: `{{baseUrl}}/mrhb/invest`

Method: `GET`

### Payload (Query)

```
{
  walletsInfo: array    // required, min 1 wallet. Each entry optionally carries:
                        //   evm: string                                  — EVM wallet address
                        //   cosmos: [{ address: string, blockChain: number }] — per-chain cosmos addresses
                        // Each address is format-validated (400 on malformed).
}
```

Real-time request:

```
GET {{baseUrl}}/mrhb/invest?walletsInfo=[{"evm":"0x5b38da6a701c568545dcfcb03fcb875f56beddc4","cosmos":[{"address":"cosmos1x4cawtq39z49nkzqut29djeuqclt0aca7y8ru4","blockChain":118}]}]
```

Real-time response:

```json
{
    "message": "Investment holdings retrieved successfully",
    "data": {
        "userWalletsInvestments": [
            {
                "walletAddresses": {
                    "evm": "0x5b38da6a701c568545dcfcb03fcb875f56beddc4",
                    "cosmos": [
                        { "address": "cosmos1x4cawtq39z49nkzqut29djeuqclt0aca7y8ru4", "blockChain": 118 }
                    ]
                },
                "investments": [
                    {
                        "sourceKey": "sahalStake",
                        "sourceLabel": "Sahal Stake",
                        "totalWorthInUsd": 540.12,
                        "positions": [
                            {
                                "blockChain": 118,
                                "chainName": "Cosmos Hub",
                                "validatorAddress": "cosmosvaloper1...",
                                "assetAddress": "uatom",
                                "symbol": "ATOM",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/3794.png",
                                "investedAmount": "62.5",
                                "price": 8.64,
                                "worthInUsd": 540.12
                            }
                        ]
                    },
                    {
                        "sourceKey": "sahalPool",
                        "sourceLabel": "Sahal Pool",
                        "totalWorthInUsd": 200,
                        "positions": [
                            {
                                "poolId": 6,
                                "poolName": "sahalPool",
                                "slug": "pool1",
                                "contractAddress": "0x6ba804ad57ac26933208b00f7dc461413a5eb8ba",
                                "blockChain": 60,
                                "chainName": "Ethereum",
                                "assetAddress": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
                                "symbol": "usdc",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                                "investedAmount": "200",
                                "price": 1,
                                "worthInUsd": 200
                            }
                        ]
                    },
                    {
                        "sourceKey": "emplifai",
                        "sourceLabel": "Emplifai",
                        "totalWorthInUsd": 150,
                        "positions": [
                            {
                                "contractAddress": "0x9f8f72aa9304c8b593d555f12ef6589cc3a579a",
                                "blockChain": 10042221,
                                "chainName": "Arbitrum",
                                "assetAddress": "0xaf88d065e77c8cc2239327c5edb3a432268e5831",
                                "symbol": "USDC",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                                "investedAmount": "150",
                                "sharePrice": 1.02,
                                "price": 1,
                                "worthInUsd": 150
                            }
                        ]
                    },
                    {
                        "sourceKey": "miro",
                        "sourceLabel": "Miro",
                        "totalWorthInUsd": 75.5,
                        "positions": [
                            {
                                "contractAddress": "0x1234567890abcdef1234567890abcdef12345678",
                                "blockChain": 20000714,
                                "chainName": "BNB Smart Chain",
                                "assetAddress": "0x5d1508be70e32f3d3384a83409a69efc5c466ec3",
                                "symbol": "MRHB",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/12414.png",
                                "investedAmount": "5000",
                                "price": 0.0151,
                                "worthInUsd": 75.5,
                                "endWeek": 208,
                                "startWeek": 104
                            }
                        ]
                    }
                ],
                "totalWorthInUsd": 965.62
            }
        ],
        "accountInvestments": [
            {
                "sourceKey": "coinformance",
                "sourceLabel": "Coinformance",
                "totalWorthInUsd": 320.4,
                "positions": [
                    {
                        "portId": "port_9f8f72aa",
                        "exchangeId": "binance",
                        "blockChain": 20000714,
                        "assetAddress": "0x0dead",
                        "symbol": "BTC",
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                        "investedAmount": "0.005",
                        "price": 64080,
                        "worthInUsd": 320.4
                    }
                ]
            }
        ],
        "totalsBySource": [
            { "sourceKey": "sahalStake", "sourceLabel": "Sahal Stake", "totalWorthInUsd": 540.12 },
            { "sourceKey": "sahalPool", "sourceLabel": "Sahal Pool", "totalWorthInUsd": 200 },
            { "sourceKey": "emplifai", "sourceLabel": "Emplifai", "totalWorthInUsd": 150 },
            { "sourceKey": "miro", "sourceLabel": "Miro", "totalWorthInUsd": 75.5 },
            { "sourceKey": "coinformance", "sourceLabel": "Coinformance", "totalWorthInUsd": 320.4 }
        ],
        "allWalletsWorthInUsd": 1286.02
    },
    "status": 200
}
```

**Response attributes:**

| Attribute | Comment |
| --- | --- |
| `userWalletsInvestments[]` | One entry per requested wallet: the echoed `walletAddresses`, per-source `investments[]` (wallet-scoped sources only), and the wallet's `totalWorthInUsd`. |
| `investments[].sourceKey` / `sourceLabel` | Stable machine key (`sahalStake` \| `sahalPool` \| `emplifai` \| `miro`) and display label for each wallet-scoped source. |
| `accountInvestments[]` 🆕 | Account-scoped sources (currently just `coinformance`) — same `sourceKey`/`sourceLabel`/`totalWorthInUsd`/`positions[]` shape as a wallet-scoped source, but resolved once per user account rather than once per wallet, since Coinformance holdings aren't tied to any single wallet address. |
| `investments[].positions[]` / `accountInvestments[].positions[]` | Per-position breakdown. **Field names are normalized across all five sources**: `assetAddress`, `symbol`, `logoURI`, `investedAmount` (human-readable, not base units), `price` (live unit price in USD), `worthInUsd` mean the same thing everywhere. Source-specific extras: `validatorAddress` (stake), `poolId`/`poolName`/`slug`/`contractAddress` (pool), `contractAddress`/`sharePrice` (Emplifai vault share price in the underlying asset, distinct from `price`), `contractAddress`/`endWeek`/`startWeek` (Miro lock schedule), `portId`/`exchangeId` (Coinformance). `blockChain`/`chainName` are present on all wallet-scoped sources; Coinformance only sets `blockChain` (always BSC — the only chain it supports) since it has no on-chain contract to name a chain for. |
| `totalsBySource[]` | Grand total per source, summed across every requested wallet plus the account-scoped sources. |
| `allWalletsWorthInUsd` | Grand total across all wallets and all sources (wallet-scoped + account-scoped). |

---

# 3. User Token Module — Enabled Tokens (Multi-Wallet)

## Get User Enabled Tokens *(response extended — Halal vs Other assets split, plus 7-day change)*

Fetches user-enabled tokens with live balances, grouped by wallet. The revamp UI needs a **halal vs. other assets** worth breakdown and a **7-day value change**; the response now includes both, per token, per wallet and across all wallets. **The request payload is unchanged** and the old response attributes are all still present — these changes are purely **additive** (no version param needed).

API: `{{baseUrl}}/user/token/`

Method: `GET`

### Payload (Query) — unchanged

```
{
  walletsInfo: array          // required, min 1. Each entry optionally carries evm / btc / svm / tvm / cosmos addresses (shared WalletsInfoDTO)
  blockChain: enum            // optional, BLOCKCHAINS enum value, e.g. 60
  onlyFavourite: boolean      // optional, only favourite tokens
  commodityTokens: boolean    // optional ⚠️ deprecated — will be removed once FE shifts to `userEnabledRWAs`
}
```

Real-time request:

```
GET {{baseUrl}}/user/token/?walletsInfo=[{"evm":"0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a","svm":"68ZjUxpeDJ48CrJp87uvfPLC9LQnheXBrHrrP9mCF2Nw"}]
```

### Old response — v0 (before this PR)

```json
{
    "message": "User enabled tokens grouped by wallets",
    "data": {
        "allWalletsWorthInUsd": 54558.29039,
        "userWalletsTokens": [
            {
                "walletAddresses": {
                    "evm": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
                    "svm": "68ZjUxpeDJ48CrJp87uvfPLC9LQnheXBrHrrP9mCF2Nw"
                },
                "totalWorthInUsd": 54558.29039,
                "userEnabledTokens": [
                    {
                        "id": 139,
                        "name": "USD COIN",
                        "symbol": "USDC",
                        "blockChain": 60,
                        "decimals": 18,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
                        "tokenType": "SYSTEM",
                        "price": 0.9997435835144204,
                        "percentChange24h": -0.01986837,
                        "bal": "48170.880259999999997388",
                        "balance": 48170.88025999,
                        "usdValue": 48158.355831132394
                    }
                ]
            }
        ]
    },
    "status": 200
}
```

*(Token objects trimmed for brevity — all existing token fields are unchanged.)*

### New response — with Halal/Other assets breakdown + 7-day change

```json
{
    "message": "User enabled tokens grouped by wallets",
    "data": {
        "allWalletsWorthInUsd": 54558.29039,
        "allWalletsHalalAssets": { "worthUSD": 48158.35583, "percent": 88.27, "tokensCount": 4 },
        "allWalletsOtherAssets": { "worthUSD": 6399.93456, "percent": 11.73, "tokensCount": 2 },
        "allWalletsValueChangeUSD7d": 1284.62,
        "allWalletsPercentChange7d": 2.35,
        "userWalletsTokens": [
            {
                "walletAddresses": {
                    "evm": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
                    "svm": "68ZjUxpeDJ48CrJp87uvfPLC9LQnheXBrHrrP9mCF2Nw"
                },
                "totalWorthInUsd": 54558.29039,
                "halalAssets": { "worthUSD": 48158.35583, "percent": 88.27, "tokensCount": 4 },
                "otherAssets": { "worthUSD": 6399.93456, "percent": 11.73, "tokensCount": 2 },
                "holdingAssetValueChangeUSD7d": 1284.62,
                "holdingAssetPercentChange7d": 2.35,
                "userEnabledTokens": [
                    {
                        "…unchanged fields…": "id, name, symbol, blockChain, decimals, logoURI, address, tokenType, price, percentChange24h, bal, balance, usdValue",
                        "percentChange7d": 2.35,
                        "holdingAssetValueChangeUSD7d": 1131.72,
                        "holdingAssetPercentChange7d": 2.35
                    }
                ],
                "userEnabledRWAs": [ "… commodity/RWA tokens …" ]
            }
        ]
    },
    "status": 200
}
```

**New attributes in the response (all additive):**

| Attribute | Comment |
| --- | --- |
| `userWalletsTokens[].halalAssets` | `{ worthUSD, percent, tokensCount }` — worth, share and number of this wallet's tokens whose `tokenType` is `SYSTEM` (halal-verified). |
| `userWalletsTokens[].otherAssets` | `{ worthUSD, percent, tokensCount }` — worth, share and number of everything else. |
| `allWalletsHalalAssets` | Same breakdown accumulated across every requested wallet — `tokensCount` counts **distinct** tokens (see note below). |
| `allWalletsOtherAssets` | Same breakdown accumulated across every requested wallet — `tokensCount` counts **distinct** tokens (see note below). |
| `userEnabledTokens[].percentChange7d` | 🆕 This token's price % change over the trailing 7 days, from the coin-manager price feed (same source as `percentChange24h`). `null` when unavailable. |
| `userEnabledTokens[].holdingAssetValueChangeUSD7d` | 🆕 This token's `usdValue` change over the trailing 7 days for the amount currently held, i.e. `usdValue - (usdValue / (1 + percentChange7d/100))`. |
| `userEnabledTokens[].holdingAssetPercentChange7d` | 🆕 Same as `percentChange7d` on the position (mirrors the token's price % change since holdings didn't change size, only value). |
| `userWalletsTokens[].holdingAssetValueChangeUSD7d` | 🆕 Sum of `holdingAssetValueChangeUSD7d` across this wallet's tokens. |
| `userWalletsTokens[].holdingAssetPercentChange7d` | 🆕 This wallet's 7-day value change as a percent of its `totalWorthInUsd` 7 days ago. |
| `allWalletsValueChangeUSD7d` | 🆕 Sum of `holdingAssetValueChangeUSD7d` across every requested wallet. |
| `allWalletsPercentChange7d` | 🆕 All-wallets 7-day value change as a percent of the all-wallets worth 7 days ago. |

`worthUSD` is rounded to 5 decimals; `percent` to 2 decimals (0 when total worth is 0 — no divide-by-zero). `halalAssets.percent + otherAssets.percent ≈ 100` per scope.

**`tokensCount` note (distinct counting):** per wallet, `tokensCount` is the number of tokens that wallet holds on that side of the split. At the all-wallets level, the same token held by several requested wallets is counted **once** — e.g. 3 wallets each holding USDT contribute 3 to their own wallets' counts but only 1 to `allWalletsHalalAssets.tokensCount` — while its **worth still sums across all wallets** exactly as before.

---

# 4. User Module — Email & Username & Name

`email`, `username`, `firstName` and `lastName` are new fields on `UserAccount`. All four can be added or updated at any time via a single combined endpoint. `username` must be unique platform-wide (checked against `referralCode` / `customReferralCode` / `username`). `email` does **not** need to be unique — multiple accounts may share the same email while it's unverified; verifying an email on one account clears it from every other account that shared it. `firstName` / `lastName` are free-text display fields with **no uniqueness constraint**, and are independent of the `firstName`/`lastName` captured on `UserKyc` during KYC submission.

**`customReferralCode` is now deprecated in favor of `username`.** `username` is its full replacement — unique platform-wide, and (unlike `customReferralCode`) editable any number of times, not just once. `PUT /user/custom/referral/code` and the `customReferralCode` field are kept for backward compatibility only and **will be removed in a future release** once the FE fully migrates to `username`.

**`PUT /user/account` is the only endpoint through which a user can add or update `email`, `username`, `firstName`, or `lastName` on their own `UserAccount`.** Every other endpoint only ever **returns** the `userAccount` object (itself or nested under a relation) — it never accepts these fields as input.

## Update User Account (Email / Username / First Name / Last Name) 🆕 *(new endpoint)*

Adds or updates `email`, `username`, `firstName`, and/or `lastName` on the caller's account in a single call — no need for separate endpoints per field.

API: `{{baseUrl}}/user/account`

Method: `PUT`

### Payload

```
{
  email: string       // optional. Not required to be unique while unverified — see note above. Resets isEmailVerified to false when changed and triggers a new verification code.
  username: string    // optional. Must be unique platform-wide. Auto-populates customReferralCode if it isn't already set.
  firstName: string   // optional, 🆕. Free-text, 1–50 chars. No uniqueness constraint.
  lastName: string    // optional, 🆕. Free-text, 1–50 chars. No uniqueness constraint.
}
```

At least one of `email`, `username`, `firstName`, or `lastName` must be provided.

Real-time request:

```
PUT {{baseUrl}}/user/account
{ "email": "investor@example.com", "username": "my-username123", "firstName": "Zaigham", "lastName": "Javaid" }
```

Real-time response:

```json
{
    "message": "User account updated successfully",
    "data": {
        "userAccount": {
            "id": 21,
            "accountId": "uHdf9mh2coMR",
            "referralCode": "tgapiyndlh7g",
            "customReferralCode": "zaigham_javaid",
            "username": "zaigham_javaid",
            "firstName": "Zaigham",
            "lastName": "Javaid",
            "email": "zaigham.javaid@gmail.com",
            "isEmailVerified": false,
            "referralExpiryTime": "1805245102603",
            "referralType": "SIMPLE",
            "referralLevels": { "level_1": 10, "level_2": 5, "level_3": 2 },
            "ambassadorTier": null,
            "orgId": null,
            "lastActiveTimestamp": "1773709102608",
            "isPortfolioCreated": false,
            "createdAt": "2026-03-17T00:58:22.586Z",
            "updatedAt": "2026-03-17T00:58:22.586Z"
        }
    },
    "status": 200
}
```

---

## Resend Email Verification Code 🆕 *(new endpoint)*

Resends the verification code for the account's current `email`. Rejected with `429` if the previous code hasn't yet expired (5-minute cooldown).

API: `{{baseUrl}}/user/email/resend/verification`

Method: `POST`

### Payload — none (uses the account's current `email`)

Real-time request:

```
POST {{baseUrl}}/user/email/resend/verification
```

Real-time response:

```json
{
    "message": "Verification code sent successfully",
    "data": {
        "userAccount": {
            "id": 21,
            "accountId": "uHdf9mh2coMR",
            "referralCode": "tgapiyndlh7g",
            "customReferralCode": "zaigham_javaid",
            "username": "zaigham_javaid",
            "firstName": "Zaigham",
            "lastName": "Javaid",
            "email": "zaigham.javaid@gmail.com",
            "isEmailVerified": false,
            "referralExpiryTime": "1805245102603",
            "referralType": "SIMPLE",
            "referralLevels": { "level_1": 10, "level_2": 5, "level_3": 2 },
            "ambassadorTier": null,
            "orgId": null,
            "lastActiveTimestamp": "1773709102608",
            "isPortfolioCreated": false,
            "createdAt": "2026-03-17T00:58:22.586Z",
            "updatedAt": "2026-03-17T00:58:22.586Z"
        }
    },
    "status": 200
}
```

---

## Verify Email 🆕 *(new endpoint)*

Validates the 6-digit code sent to the account's `email`. Codes are valid for 5 minutes. On success, `isEmailVerified` is set to `true` and the email is cleared (set to `null`) from every other account that shared it while unverified.

API: `{{baseUrl}}/user/email/verify`

Method: `PUT`

### Payload

```
{
  code: string    // required, the 6-digit verification code
}
```

Real-time request:

```
PUT {{baseUrl}}/user/email/verify
{ "code": "123456" }
```

Real-time response:

```json
{
    "message": "Email verified",
    "data": {
        "userKyc": {
            "id": 1,
            "status": "PENDING",
            "firstName": "John",
            "lastName": "Doe",
            "verifiedBy": null,
            "verifiedAt": null,
            "remarks": null,
            "createdAt": "2026-05-29T08:24:50.927Z",
            "userAccountId": {
                "id": 1,
                "referralCode": "abc123def456",
                "customReferralCode": null,
                "username": "my-username123",
                "referralType": "SIMPLE",
                "email": "investor@example.com",
                "isEmailVerified": true
            }
        }
    },
    "status": 200
}
```

---

## Attribute changes summary — `UserAccount`

| Attribute | Status | Comment |
| --- | --- | --- |
| `username` | 🆕 New | Unique platform-wide (checked against `referralCode` / `customReferralCode` / `username`). Editable at any time via `PUT /user/account`. Replaces `customReferralCode`. |
| `customReferralCode` | ⚠️ Deprecated | Replaced by `username`. Settable once only, via `PUT /user/custom/referral/code`. Kept for backward compatibility — **will be removed in a future release**. |
| `email` | 🆕 New | Editable at any time via `PUT /user/account`. Not required to be unique — see note above. |
| `isEmailVerified` | 🆕 New | Resets to `false` whenever `email` changes; set to `true` via `PUT /user/email/verify`. |
| `firstName` | 🆕 New | Free-text display field, editable at any time via `PUT /user/account`. No uniqueness constraint. |
| `lastName` | 🆕 New | Free-text display field, editable at any time via `PUT /user/account`. No uniqueness constraint. |

---

## Deprecation summary

| Item | Status | Removal plan |
| --- | --- | --- |
| `GET /sahal/give/user/donation` legacy (no `version`) response | ⚠️ Deprecated | Removed once FE fully migrates to `version=1`; the `version` param itself is dropped at that point and v1 becomes the only response. |
| `userDonations[].orgDonationTypeId` / `fundingInitiativeId` (flat rows) | ⚠️ Deprecated | Gone in v1 — implied by the cause grouping. |
| `PUT /user/custom/referral/code` / `customReferralCode` field | ⚠️ Deprecated | Replaced by `username` (via `PUT /user/account`). Will be removed in a future release once FE fully migrates. |

To view detailed schemas and live examples, please visit the Swagger documentation (both legacy and v1 examples are documented on the 200 response of the donation endpoint).
