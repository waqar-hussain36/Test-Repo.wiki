# Revamp UI Changes (Version 1)

This document describes the payload changes introduced by the **revamp-ui-changes** branch (new UI re-ramp) for the portfolio endpoints of Coin Manager, as well as the `CryptoInsights` (crypto metrics) endpoint.

**Versioning strategy**

- **v0 (legacy)** — `version` omitted from the request. Response shape is 100% unchanged (backward compatible). **Deprecated: will be removed once the FE is fully migrated to version 1.**
- **v1 (new)** — pass `version: 1` in the request. Response is normalized across all four portfolio endpoints and includes the halal-meter (review status) breakdown. Only `1` is accepted; any other value fails validation.

**Goal of the change:** every portfolio read endpoint (`GetPortfolios`, `GetPortfoliosSummary`, `GetPortfolioAssets`, `GetPortfolioAccounts`) now returns the **same** `overall` summary object and the **same** review-status grouping, so the FE no longer needs to merge/reshape different summary shapes per screen.

---

## Summary Of Changes

| Endpoint               | New request args    | New response attributes (v1)                                                                                                               | Deprecated                                                      |
| ---------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `GetPortfolios`        | `version`, `status` | `overall`, per-portfolio `approvedAsset` / `debatableAsset` / `pendingAsset` / `rejectedAsset`, `portfolioAssets[].tokenMetadataId.status` | `overallPortfoliosSummary` (superseded by normalized `overall`) |
| `GetPortfoliosSummary` | `version`, `status` | `groupedAssets`, `count` inside each status bucket of `overall`                                                                            | `assets` (flat list → use `groupedAssets`)                      |
| `GetPortfolioAssets`   | `version`, `status` | `groupedAssets`, `overall`                                                                                                                 | `portfolioAssets` (flat list → use `groupedAssets`)             |
| `GetPortfolioAccounts` | `version`, `status` | `overall`, per-account `approvedAsset` / `debatableAsset` / `pendingAsset` / `rejectedAsset`                                               | —                                                               |
| `CryptoInsights`       | — (unversioned)     | `overall.marketCapChangeBreakdown24H`, `overall.marketCap`                                                                                 | —                                                               |

## Common New Request Arguments

These two optional arguments were added to **all four** queries:

| Argument  | Type            | Description                                                                                                                                                                                                                                                |
| --------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version` | `Int`           | Response-shape version. Only `1` is valid. Omit for the legacy (deprecated) shape.                                                                                                                                                                         |
| `status`  | `REVIEW_STATUS` | `APPROVED` \| `DEBATABLE` \| `PENDING` \| `REJECTED`. Restricts results to assets with this halal-meter review status — all totals/metrics are **recomputed** as if only assets in this status existed. Tokens with no review status default to `PENDING`. |

```
"overall": {
  "totalCostBasisUSD": 4917.73,
  "totalCurrentWorthUSD": 5230.18,
  "totalRealizedProfitUSD": 120.00,
  "totalUnrealizedProfitUSD": 192.45,
  "overallPnlUSD": 312.45,
  "overallPnlPercentage": 6.35,
  "totalAssets": 4,
  "assetsWithHoldings": 3,
  "totalPortfoliosValueChangeUSD24H": -54.21,
  "totalPortfoliosPercentChange24H": -1.02,
  "totalPortfoliosValueChangeUSD7D": 80.99,
  "totalPortfoliosPercentChange7D": 1.55,
  "approvedAsset":  { "worthUSD": 4184.14, "percent": 80.0, "count": 2 },
  "debatableAsset": { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
  "pendingAsset":   { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
  "rejectedAsset":  { "worthUSD": 0,       "percent": 0,    "count": 0 }
}
```

### Status Bucket — Old vs New

The per-status bucket shape was normalized and enriched:

| Attribute  | Old (`AssetWorthType`) | New (`StatusWorthCounterType`) | Comment                                                                      |
| ---------- | ---------------------- | ------------------------------ | ---------------------------------------------------------------------------- |
| `worthUSD` | ✔                     | ✔                             | Unchanged.                                                                   |
| `percent`  | ✔                     | ✔                             | Unchanged.                                                                   |
| `count`    | ✖                     | ✔                             | **New** — number of assets in the bucket (needed by the new halal-meter UI). |

---

## 1. GetPortfolios

**Description:** Lists the user's portfolios with per-portfolio totals. In v1 it also returns each portfolio's halal-meter breakdown and the unified `overall` summary.
**Request:** query
**API:** `GetPortfolios(id, type, search, version, status)`

### Request Payload (`version: 1`)

```
query{GetPortfolios(type: custom, version: 1){
  portfolios{
    id
    title
    type
    description
    createdAt
    updatedAt
    portfolioWorthChangeUSD24H
    portfolioWorthChangePercentage24H
    portfolioWorthChangeUSD7D
    portfolioWorthChangePercentage7D
    lastSyncedAt
    isSyncing
    totalPnlUSD
    totalHoldingsWorthUSD
    totalPnlPercentage
    approvedAsset
    debatableAsset
    pendingAsset
    rejectedAsset
    portfolioAssets{
      id
      createdAt
      updatedAt
      tokenMetadataId{
        id
        name
        symbol
        price
        logoUri
        status
        percentChange24H
      }
    }
  }
  overall{
    totalCostBasisUSD
    totalCurrentWorthUSD
    totalRealizedProfitUSD
    totalUnrealizedProfitUSD
    overallPnlUSD
    overallPnlPercentage
    totalAssets
    assetsWithHoldings
    totalPortfoliosValueChangeUSD24H
    totalPortfoliosPercentChange24H
    totalPortfoliosValueChangeUSD7D
    totalPortfoliosPercentChange7D
    approvedAsset
    debatableAsset
    pendingAsset
    rejectedAsset
  }
}}
```

**Response:**

```
{
  "data": {
    "GetPortfolios": {
      "portfolios": [
        {
          "id": 101,
          "title": "Main Portfolio",
          "type": "custom",
          "description": "Long term holdings",
          "createdAt": "1772441525072",
          "updatedAt": "1772442136991",
          "portfolioWorthChangeUSD24H": -54.21,
          "portfolioWorthChangePercentage24H": -1.02,
          "portfolioWorthChangeUSD7D": 80.99,
          "portfolioWorthChangePercentage7D": 1.55,
          "lastSyncedAt": null,
          "isSyncing": false,
          "totalPnlUSD": 312.45,
          "totalHoldingsWorthUSD": 5230.18,
          "totalPnlPercentage": 6.35,
          "approvedAsset":  { "worthUSD": 4184.14, "percent": 80.0, "count": 2 },
          "debatableAsset": { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
          "pendingAsset":   { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
          "rejectedAsset":  { "worthUSD": 0,       "percent": 0,    "count": 0 },
          "portfolioAssets": [
            {
              "id": 9001,
              "createdAt": "1772441525072",
              "updatedAt": "1772442136991",
              "tokenMetadataId": {
                "id": 3366,
                "name": "CoinZoom",
                "symbol": "ZOOM",
                "price": "0.0188451",
                "logoUri": "https://coin-images.coingecko.com/coins/images/15060/large/Coinzoom.png",
                "status": "APPROVED",
                "percentChange24H": -1.2
              }
            }
          ]
        }
      ],
      "overall": {
        "totalCostBasisUSD": 4917.73,
        "totalCurrentWorthUSD": 5230.18,
        "totalRealizedProfitUSD": 120.00,
        "totalUnrealizedProfitUSD": 192.45,
        "overallPnlUSD": 312.45,
        "overallPnlPercentage": 6.35,
        "totalAssets": 4,
        "assetsWithHoldings": 3,
        "totalPortfoliosValueChangeUSD24H": -54.21,
        "totalPortfoliosPercentChange24H": -1.02,
        "totalPortfoliosValueChangeUSD7D": 80.99,
        "totalPortfoliosPercentChange7D": 1.55,
        "approvedAsset":  { "worthUSD": 4184.14, "percent": 80.0, "count": 2 },
        "debatableAsset": { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
        "pendingAsset":   { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
        "rejectedAsset":  { "worthUSD": 0,       "percent": 0,    "count": 0 }
      }
    }
  }
}
```

### Attribute Changes — GetPortfolios

| Attribute                                                                     | Change         | Comment                                                                                                                     |
| ------------------------------------------------------------------------------ | -------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `version`, `status` (args)                                                    | **New**        | See common arguments above.                                                                                                 |
| `overall`                                                                     | **New (v1)**   | Unified summary — same shape as the other 3 endpoints. Only returned when `version: 1` is requested.                       |
| `overallPortfoliosSummary`                                                    | **Deprecated** | Replaced by `overall` to normalize responses; will be removed after FE migration.                                          |
| `portfolios[].approvedAsset / debatableAsset / pendingAsset / rejectedAsset`  | **New (v1)**   | Per-portfolio halal-meter breakdown (`worthUSD` / `percent` / `count`).                                                     |
| `portfolios[].portfolioAssets[].tokenMetadataId.status`                       | **New**        | Token's Shariah review status, exposed inline so the FE doesn't need a second lookup.                                       |
| `portfolios[].portfolioWorthChangeUSD7D` / `portfolioWorthChangePercentage7D` | **New**        | 7-day equivalents of `portfolioWorthChangeUSD24H` / `portfolioWorthChangePercentage24H`, computed the same way. Present regardless of the `version` argument, same as their 24H counterparts. |
| `overall.totalPortfoliosValueChangeUSD7D` / `totalPortfoliosPercentChange7D`  | **New (v1)**   | 7-day equivalents of `totalPortfoliosValueChangeUSD24H` / `totalPortfoliosPercentChange24H`. Present whenever `overall` is (i.e. `version: 1`). |

---

## 2. GetPortfoliosSummary

**Description:** Per-asset metrics + overall summary + graph data for a portfolio (or all portfolios). In v1, the flat asset list is replaced by assets grouped by review status.
**Request:** query
**API:** `GetPortfoliosSummary(portfolioId, type, accountId, version, status)`

All fields of `PortfolioAssetMetrics` (used by both the deprecated `assets` and the `groupedAssets` groups — identical selection either way):

```
tokenMetadataId percentChange24H percentChange1H percentChange7D percentChange30D
percentChange60D percentChange90D marketCap volume24H historicalPrices24H logoURI
symbol name status currentPriceUSD accountId accountTitle walletAddress blockChain
lastSyncedAt portfolioAccountIsSyncing currentHoldings currentHoldingsWorthUSD
costBasisUSD averageBuyPriceUSD averageBuyCostUSD realizedProfitUSD unrealizedProfitUSD
allTimePnlUSD allTimePnlPercentage totalBuyQuantity totalSellQuantity transferInQuantity
transferOutQuantity totalBuyCostUSD totalBuyFeesUSD totalSellRevenueUSD totalSellFeesUSD
holdingAssetValueChangeUSD24H holdingAssetPercentChange24H holdingAssetValueChangeUSD7D
holdingAssetPercentChange7D
```

### Request Payload (`version: 1`)

Each group of `groupedAssets` (`approved` / `debatable` / `pending` / `rejected`) supports the **full `PortfolioAssetMetrics` selection** shown above.

```
query{GetPortfoliosSummary(portfolioId: 101, version: 1){
  groupedAssets{
    approved{
      tokenMetadataId percentChange24H percentChange1H percentChange7D percentChange30D
      percentChange60D percentChange90D marketCap volume24H historicalPrices24H logoURI
      symbol name status currentPriceUSD accountId accountTitle walletAddress blockChain
      lastSyncedAt portfolioAccountIsSyncing currentHoldings currentHoldingsWorthUSD
      costBasisUSD averageBuyPriceUSD averageBuyCostUSD realizedProfitUSD unrealizedProfitUSD
      allTimePnlUSD allTimePnlPercentage totalBuyQuantity totalSellQuantity transferInQuantity
      transferOutQuantity totalBuyCostUSD totalBuyFeesUSD totalSellRevenueUSD totalSellFeesUSD
      holdingAssetValueChangeUSD24H holdingAssetPercentChange24H holdingAssetValueChangeUSD7D holdingAssetPercentChange7D
    }
    debatable{
      tokenMetadataId percentChange24H percentChange1H percentChange7D percentChange30D
      percentChange60D percentChange90D marketCap volume24H historicalPrices24H logoURI
      symbol name status currentPriceUSD accountId accountTitle walletAddress blockChain
      lastSyncedAt portfolioAccountIsSyncing currentHoldings currentHoldingsWorthUSD
      costBasisUSD averageBuyPriceUSD averageBuyCostUSD realizedProfitUSD unrealizedProfitUSD
      allTimePnlUSD allTimePnlPercentage totalBuyQuantity totalSellQuantity transferInQuantity
      transferOutQuantity totalBuyCostUSD totalBuyFeesUSD totalSellRevenueUSD totalSellFeesUSD
      holdingAssetValueChangeUSD24H holdingAssetPercentChange24H holdingAssetValueChangeUSD7D holdingAssetPercentChange7D
    }
    pending{
      tokenMetadataId percentChange24H percentChange1H percentChange7D percentChange30D
      percentChange60D percentChange90D marketCap volume24H historicalPrices24H logoURI
      symbol name status currentPriceUSD accountId accountTitle walletAddress blockChain
      lastSyncedAt portfolioAccountIsSyncing currentHoldings currentHoldingsWorthUSD
      costBasisUSD averageBuyPriceUSD averageBuyCostUSD realizedProfitUSD unrealizedProfitUSD
      allTimePnlUSD allTimePnlPercentage totalBuyQuantity totalSellQuantity transferInQuantity
      transferOutQuantity totalBuyCostUSD totalBuyFeesUSD totalSellRevenueUSD totalSellFeesUSD
      holdingAssetValueChangeUSD24H holdingAssetPercentChange24H holdingAssetValueChangeUSD7D holdingAssetPercentChange7D
    }
    rejected{
      tokenMetadataId percentChange24H percentChange1H percentChange7D percentChange30D
      percentChange60D percentChange90D marketCap volume24H historicalPrices24H logoURI
      symbol name status currentPriceUSD accountId accountTitle walletAddress blockChain
      lastSyncedAt portfolioAccountIsSyncing currentHoldings currentHoldingsWorthUSD
      costBasisUSD averageBuyPriceUSD averageBuyCostUSD realizedProfitUSD unrealizedProfitUSD
      allTimePnlUSD allTimePnlPercentage totalBuyQuantity totalSellQuantity transferInQuantity
      transferOutQuantity totalBuyCostUSD totalBuyFeesUSD totalSellRevenueUSD totalSellFeesUSD
      holdingAssetValueChangeUSD24H holdingAssetPercentChange24H holdingAssetValueChangeUSD7D holdingAssetPercentChange7D
    }
  }
  overall{
    totalCostBasisUSD
    totalCurrentWorthUSD
    totalRealizedProfitUSD
    totalUnrealizedProfitUSD
    overallPnlUSD
    overallPnlPercentage
    totalAssets
    assetsWithHoldings
    totalPortfoliosValueChangeUSD24H
    totalPortfoliosPercentChange24H
    totalPortfoliosValueChangeUSD7D
    totalPortfoliosPercentChange7D
    approvedAsset
    debatableAsset
    pendingAsset
    rejectedAsset
  }
  graphData{
    portfolioWorth24h
    portfolioWorth7d
    portfolioWorth1m
    portfolioWorth1y
  }
}}
```

**Response:**

```
{
  "data": {
    "GetPortfoliosSummary": {
      "groupedAssets": {
        "approved": [
          {
            "tokenMetadataId": 3366,
            "percentChange24H": -1.2,
            "percentChange1H": 0.15,
            "percentChange7D": 3.4,
            "percentChange30D": 8.9,
            "percentChange60D": 12.5,
            "percentChange90D": 20.1,
            "marketCap": 7587340,
            "volume24H": 23949,
            "historicalPrices24H": [{ "timestamp": 1752624000, "price": 0.019 }, { "timestamp": 1752667200, "price": 0.0188 }],
            "logoURI": "https://coin-images.coingecko.com/coins/images/15060/large/Coinzoom.png",
            "symbol": "ZOOM",
            "name": "CoinZoom",
            "status": "APPROVED",
            "currentPriceUSD": 0.0188451,
            "accountId": null,
            "accountTitle": null,
            "walletAddress": null,
            "blockChain": null,
            "lastSyncedAt": null,
            "portfolioAccountIsSyncing": null,
            "currentHoldings": 111000,
            "currentHoldingsWorthUSD": 2091.80,
            "costBasisUSD": 1980.00,
            "averageBuyPriceUSD": 0.01783,
            "averageBuyCostUSD": 0.01787,
            "realizedProfitUSD": 50.00,
            "unrealizedProfitUSD": 61.80,
            "allTimePnlUSD": 111.80,
            "allTimePnlPercentage": 5.64,
            "totalBuyQuantity": 120000,
            "totalSellQuantity": 9000,
            "transferInQuantity": 0,
            "transferOutQuantity": 0,
            "totalBuyCostUSD": 2139.60,
            "totalBuyFeesUSD": 4.20,
            "totalSellRevenueUSD": 209.60,
            "totalSellFeesUSD": 0.90,
            "holdingAssetValueChangeUSD24H": -25.40,
            "holdingAssetPercentChange24H": -1.2,
            "holdingAssetValueChangeUSD7D": 71.12,
            "holdingAssetPercentChange7D": 3.4
          }
        ],
        "debatable": [],
        "pending": [
          {
            "tokenMetadataId": 3401,
            "percentChange24H": 0.8,
            "percentChange1H": -0.05,
            "percentChange7D": 1.9,
            "percentChange30D": 4.2,
            "percentChange60D": 6.1,
            "percentChange90D": 9.8,
            "marketCap": 52000000,
            "volume24H": 810450,
            "historicalPrices24H": [{ "timestamp": 1752624000, "price": 1.04 }, { "timestamp": 1752667200, "price": 1.05 }],
            "logoURI": "https://coin-images.coingecko.com/coins/images/9999/large/xyz.png",
            "symbol": "XYZ",
            "name": "XYZ Token",
            "status": "PENDING",
            "currentPriceUSD": 1.05,
            "accountId": null,
            "accountTitle": null,
            "walletAddress": null,
            "blockChain": null,
            "lastSyncedAt": null,
            "portfolioAccountIsSyncing": null,
            "currentHoldings": 498.11,
            "currentHoldingsWorthUSD": 523.02,
            "costBasisUSD": 500.00,
            "averageBuyPriceUSD": 1.0038,
            "averageBuyCostUSD": 1.0040,
            "realizedProfitUSD": 0,
            "unrealizedProfitUSD": 23.02,
            "allTimePnlUSD": 23.02,
            "allTimePnlPercentage": 4.60,
            "totalBuyQuantity": 498.11,
            "totalSellQuantity": 0,
            "transferInQuantity": 0,
            "transferOutQuantity": 0,
            "totalBuyCostUSD": 500.00,
            "totalBuyFeesUSD": 1.10,
            "totalSellRevenueUSD": 0,
            "totalSellFeesUSD": 0,
            "holdingAssetValueChangeUSD24H": 4.15,
            "holdingAssetPercentChange24H": 0.8,
            "holdingAssetValueChangeUSD7D": 9.94,
            "holdingAssetPercentChange7D": 1.9
          }
        ],
        "rejected": []
      },
      "overall": {
        "totalCostBasisUSD": 4917.73,
        "totalCurrentWorthUSD": 5230.18,
        "totalRealizedProfitUSD": 120.00,
        "totalUnrealizedProfitUSD": 192.45,
        "overallPnlUSD": 312.45,
        "overallPnlPercentage": 6.35,
        "totalAssets": 4,
        "assetsWithHoldings": 3,
        "totalPortfoliosValueChangeUSD24H": -54.21,
        "totalPortfoliosPercentChange24H": -1.02,
        "totalPortfoliosValueChangeUSD7D": 80.99,
        "totalPortfoliosPercentChange7D": 1.55,
        "approvedAsset":  { "worthUSD": 4184.14, "percent": 80.0, "count": 2 },
        "debatableAsset": { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
        "pendingAsset":   { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
        "rejectedAsset":  { "worthUSD": 0,       "percent": 0,    "count": 0 }
      },
      "graphData": {
        "portfolioWorth24h": [{ "timestamp": 1752624000, "worthUSD": 5284.39 }, { "timestamp": 1752667200, "worthUSD": 5230.18 }],
        "portfolioWorth7d":  [{ "timestamp": 1752105600, "worthUSD": 5061.10 }, { "timestamp": 1752667200, "worthUSD": 5230.18 }],
        "portfolioWorth1m":  [{ "timestamp": 1750118400, "worthUSD": 4804.55 }, { "timestamp": 1752667200, "worthUSD": 5230.18 }],
        "portfolioWorth1y":  [{ "timestamp": 1721131200, "worthUSD": 3122.90 }, { "timestamp": 1752667200, "worthUSD": 5230.18 }]
      }
    }
  }
}
```

### Attribute Changes — GetPortfoliosSummary

| Attribute                                                                      | Change         | Comment                                                                                                                                  |
| ------------------------------------------------------------------------------ | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `version`, `status` (args)                                                     | **New**        | See common arguments above.                                                                                                              |
| `assets`                                                                       | **Deprecated** | Only populated when `version` is omitted; replaced by `groupedAssets`.                                                                   |
| `groupedAssets`                                                                | **New (v1)**   | Same asset objects, grouped by review status. Empty statuses serialize as `[]` (never `null`).                                           |
| `overall.*Asset.count`                                                         | **New**        | Asset count added to each status bucket.                                                                                                 |
| `holdingAssetValueChangeUSD7D` / `holdingAssetPercentChange7D` (per asset)     | **New**        | 7-day equivalents of `holdingAssetValueChangeUSD24H` / `holdingAssetPercentChange24H`, computed the same way. Present on both the deprecated `assets` (v0) rows and `groupedAssets` (v1) rows. |
| `overall.totalPortfoliosValueChangeUSD7D` / `totalPortfoliosPercentChange7D`   | **New**        | 7-day equivalents of `totalPortfoliosValueChangeUSD24H` / `totalPortfoliosPercentChange24H`. `overall` is returned by this endpoint regardless of `version`, so these are present either way. |

---

## 3. GetPortfolioAssets

**Description:** Asset listing for a portfolio/account/token. In v1, the flat list is replaced by review-status groups, and the endpoint now also returns the unified `overall` summary (previously the FE had to call `GetPortfoliosSummary` separately).
**Request:** query
**API:** `GetPortfolioAssets(portfolioId, tokenId, accountId, type, version, status)`

Full `PortfolioAssetListing` selection (used by both the deprecated `portfolioAssets` and each `groupedAssets` group): `id`, `portfolioId`, `createdAt`, `updatedAt`, `currentHoldings`, `currentHoldingsWorthUSD`, `tokenMetadataId { id name symbol maxSupply totalSupply circulatingSupply logoUri price status volume24H historicalPrices24H percentChange1H percentChange24H percentChange7D percentChange30D percentChange60D percentChange90D marketCap }`, `accountId { id accountTitle walletAddress blockChain lastSyncedAt isSyncing portfolioId createdAt updatedAt totalWorthUSD }`.

### Request Payload (`version: 1`)

Each group supports the same full `PortfolioAssetListing` selection (shortened below for `debatable`/`pending`/`rejected` readability only — all fields are available on every group).

```
query{GetPortfolioAssets(portfolioId: 101, version: 1){
  groupedAssets{
    approved{
      id
      portfolioId
      createdAt
      updatedAt
      currentHoldings
      currentHoldingsWorthUSD
      tokenMetadataId{
        id
        name
        symbol
        maxSupply
        totalSupply
        circulatingSupply
        logoUri
        price
        status
        volume24H
        historicalPrices24H
        percentChange1H
        percentChange24H
        percentChange7D
        percentChange30D
        percentChange60D
        percentChange90D
        marketCap
      }
      accountId{
        id
        accountTitle
        walletAddress
        blockChain
        lastSyncedAt
        isSyncing
        portfolioId
        createdAt
        updatedAt
        totalWorthUSD
      }
    }
    debatable{ id portfolioId createdAt updatedAt currentHoldings currentHoldingsWorthUSD tokenMetadataId{ id name symbol logoUri price status percentChange24H } accountId{ id accountTitle walletAddress blockChain totalWorthUSD } }
    pending{ id portfolioId createdAt updatedAt currentHoldings currentHoldingsWorthUSD tokenMetadataId{ id name symbol logoUri price status percentChange24H } accountId{ id accountTitle walletAddress blockChain totalWorthUSD } }
    rejected{ id portfolioId createdAt updatedAt currentHoldings currentHoldingsWorthUSD tokenMetadataId{ id name symbol logoUri price status percentChange24H } accountId{ id accountTitle walletAddress blockChain totalWorthUSD } }
  }
  overall{
    totalCostBasisUSD
    totalCurrentWorthUSD
    totalRealizedProfitUSD
    totalUnrealizedProfitUSD
    overallPnlUSD
    overallPnlPercentage
    totalAssets
    assetsWithHoldings
    totalPortfoliosValueChangeUSD24H
    totalPortfoliosPercentChange24H
    totalPortfoliosValueChangeUSD7D
    totalPortfoliosPercentChange7D
    approvedAsset
    debatableAsset
    pendingAsset
    rejectedAsset
  }
}}
```

**Response:**

```
{
  "data": {
    "GetPortfolioAssets": {
      "groupedAssets": {
        "approved": [
          {
            "id": 9001,
            "portfolioId": 101,
            "createdAt": "1772441525072",
            "updatedAt": "1772442136991",
            "currentHoldings": 111000,
            "currentHoldingsWorthUSD": 2091.80,
            "tokenMetadataId": {
              "id": 3366,
              "name": "CoinZoom",
              "symbol": "ZOOM",
              "maxSupply": null,
              "totalSupply": 600000000,
              "circulatingSupply": 402601512.3304,
              "logoUri": "https://coin-images.coingecko.com/coins/images/15060/large/Coinzoom.png",
              "price": "0.0188451",
              "status": "APPROVED",
              "volume24H": 23949,
              "historicalPrices24H": [{ "timestamp": 1752624000, "price": 0.019 }, { "timestamp": 1752667200, "price": 0.0188 }],
              "percentChange1H": 0.15,
              "percentChange24H": -1.2,
              "percentChange7D": 3.4,
              "percentChange30D": 8.9,
              "percentChange60D": 12.5,
              "percentChange90D": 20.1,
              "marketCap": 7587340
            },
            "accountId": null
          }
        ],
        "debatable": [],
        "pending": [
          {
            "id": 9002,
            "portfolioId": 101,
            "createdAt": "1772441620110",
            "updatedAt": "1772442136991",
            "currentHoldings": 498.11,
            "currentHoldingsWorthUSD": 523.02,
            "tokenMetadataId": {
              "id": 3401,
              "name": "XYZ Token",
              "symbol": "XYZ",
              "logoUri": "https://coin-images.coingecko.com/coins/images/9999/large/xyz.png",
              "price": "1.05",
              "status": "PENDING",
              "percentChange24H": 0.8
            },
            "accountId": null
          }
        ],
        "rejected": []
      },
      "overall": {
        "totalCostBasisUSD": 4917.73,
        "totalCurrentWorthUSD": 5230.18,
        "totalRealizedProfitUSD": 120.00,
        "totalUnrealizedProfitUSD": 192.45,
        "overallPnlUSD": 312.45,
        "overallPnlPercentage": 6.35,
        "totalAssets": 4,
        "assetsWithHoldings": 3,
        "totalPortfoliosValueChangeUSD24H": -54.21,
        "totalPortfoliosPercentChange24H": -1.02,
        "totalPortfoliosValueChangeUSD7D": 80.99,
        "totalPortfoliosPercentChange7D": 1.55,
        "approvedAsset":  { "worthUSD": 4184.14, "percent": 80.0, "count": 2 },
        "debatableAsset": { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
        "pendingAsset":   { "worthUSD": 523.02,  "percent": 10.0, "count": 1 },
        "rejectedAsset":  { "worthUSD": 0,       "percent": 0,    "count": 0 }
      }
    }
  }
}
```

### Attribute Changes — GetPortfolioAssets

| Attribute                                                                    | Change         | Comment                                                                                      |
| ---------------------------------------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------- |
| `version`, `status` (args)                                                   | **New**        | See common arguments above.                                                                  |
| `portfolioAssets`                                                            | **Deprecated** | Only populated when `version` is omitted; replaced by `groupedAssets`.                       |
| `groupedAssets`                                                              | **New (v1)**   | Same listing rows, grouped by review status; empty groups are `[]`.                          |
| `overall`                                                                    | **New (v1)**   | Unified summary — identical to the other endpoints for the same filters.                     |
| `overall.totalPortfoliosValueChangeUSD7D` / `totalPortfoliosPercentChange7D` | **New (v1)**   | 7-day equivalents of `totalPortfoliosValueChangeUSD24H` / `totalPortfoliosPercentChange24H`. Present whenever `overall` is (i.e. `version: 1`). |

---

## 4. GetPortfolioAccounts

**Description:** Lists wallet accounts of an imported portfolio with per-account worth. In v1, each account also carries its own halal-meter breakdown and the response includes the unified `overall` summary.
**Request:** query
**API:** `GetPortfolioAccounts(id, portfolioId, blockChain, version, status)`

### Request Payload (`version: 1`)

```
query{GetPortfolioAccounts(portfolioId: 202, version: 1){
  portfolioAccounts{
    id
    accountTitle
    walletAddress
    blockChain
    lastSyncedAt
    isSyncing
    portfolioId
    createdAt
    updatedAt
    totalWorthUSD
    approvedAsset
    debatableAsset
    pendingAsset
    rejectedAsset
  }
  overall{
    totalCostBasisUSD
    totalCurrentWorthUSD
    totalRealizedProfitUSD
    totalUnrealizedProfitUSD
    overallPnlUSD
    overallPnlPercentage
    totalAssets
    assetsWithHoldings
    totalPortfoliosValueChangeUSD24H
    totalPortfoliosPercentChange24H
    totalPortfoliosValueChangeUSD7D
    totalPortfoliosPercentChange7D
    approvedAsset
    debatableAsset
    pendingAsset
    rejectedAsset
  }
}}
```

**Response:**

```
{
  "data": {
    "GetPortfolioAccounts": {
      "portfolioAccounts": [
        {
          "id": 55,
          "accountTitle": "Metamask Wallet",
          "walletAddress": "0x69cf3091c91eb72db05e45c76e58225177dea742",
          "blockChain": "ETHEREUM",
          "lastSyncedAt": "1772442136991",
          "isSyncing": false,
          "portfolioId": 202,
          "createdAt": "1772441525072",
          "updatedAt": "1772442136991",
          "totalWorthUSD": 3120.50,
          "approvedAsset":  { "worthUSD": 2496.40, "percent": 80.0, "count": 3 },
          "debatableAsset": { "worthUSD": 0,       "percent": 0,    "count": 0 },
          "pendingAsset":   { "worthUSD": 624.10,  "percent": 20.0, "count": 1 },
          "rejectedAsset":  { "worthUSD": 0,       "percent": 0,    "count": 0 }
        }
      ],
      "overall": {
        "totalCostBasisUSD": 2975.30,
        "totalCurrentWorthUSD": 3120.50,
        "totalRealizedProfitUSD": 45.20,
        "totalUnrealizedProfitUSD": 100.00,
        "overallPnlUSD": 145.20,
        "overallPnlPercentage": 4.88,
        "totalAssets": 4,
        "assetsWithHoldings": 4,
        "totalPortfoliosValueChangeUSD24H": 18.72,
        "totalPortfoliosPercentChange24H": 0.60,
        "totalPortfoliosValueChangeUSD7D": 42.10,
        "totalPortfoliosPercentChange7D": 1.35,
        "approvedAsset":  { "worthUSD": 2496.40, "percent": 80.0, "count": 3 },
        "debatableAsset": { "worthUSD": 0,       "percent": 0,    "count": 0 },
        "pendingAsset":   { "worthUSD": 624.10,  "percent": 20.0, "count": 1 },
        "rejectedAsset":  { "worthUSD": 0,       "percent": 0,    "count": 0 }
      }
    }
  }
}
```

### Attribute Changes — GetPortfolioAccounts

| Attribute                                                                           | Change       | Comment                                                                                                       |
| ------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------- |
| `version`, `status` (args)                                                          | **New**      | See common arguments above. With `status`, each account's `totalWorthUSD` is recomputed for that status only. |
| `portfolioAccounts[].approvedAsset / debatableAsset / pendingAsset / rejectedAsset` | **New (v1)** | Per-account halal-meter breakdown (`worthUSD` / `percent` / `count`).                                         |
| `overall`                                                                           | **New (v1)** | Unified summary, restricted to imported portfolios (the only type this endpoint serves).                      |
| `overall.totalPortfoliosValueChangeUSD7D` / `totalPortfoliosPercentChange7D`        | **New (v1)** | 7-day equivalents of `totalPortfoliosValueChangeUSD24H` / `totalPortfoliosPercentChange24H`. Present whenever `overall` is (i.e. `version: 1`). |

---

## 5. CryptoInsights

**Description:** Lists Shariah-reviewed crypto tokens (approved/debatable/pending/rejected) with pagination, filtering and sorting. The response now also returns an `overall` summary — a halal-meter breakdown of the token universe matched by the current filters, unaffected by pagination. Unlike the portfolio endpoints above, this addition is **unversioned** (no `version` arg): `overall` is always returned, on every request.
**Request:** query
**API:** `CryptoInsights(id, sortBy, orderBy, symbol, category, search, status, chainName, blockChain, pageSize, pageNum, interval, shariahTokenIds, portfolioIds, .......)`

### Request Payload

```
query{CryptoInsights(pageNum: 0, pageSize: 10, sortBy: market_cap, orderBy: DESC, ....){
  total
  cryptoInsights{
    id
    name
    symbol
    price
    market_cap
    percent_change_24h
    status
    .....................
  }
  overall{
    marketCapChangeBreakdown24H{
          approved
          debatable
          pending
          rejected
        }
    marketCap{
          approved
          debatable
          pending
          rejected
        }
  }
}}
```

**Response:**

```
{
  "data": {
    "CryptoInsights": {
      "total": 5,
      "cryptoInsights": [
        {
          "id": 3366,
          "name": "CoinZoom",
          "symbol": "ZOOM",
          "price": "0.0188451",
          "market_cap": 7587340,
          "percent_change_24h": -1.2,
          "status": "APPROVED",
          "category": "token"
        }
      ],
      "overall": {
        "marketCapChangeBreakdown24H": {
          "approved":  { "worthUSD": 0,                 "percent": 0,   "count": 2 },
          "debatable": { "worthUSD": 0,                 "percent": 0,   "count": 0 },
          "pending":   { "worthUSD": -5168187.499851245, "percent": 100, "count": 3 },
          "rejected":  { "worthUSD": 0,                 "percent": 0,   "count": 0 }
        },
        "marketCap": {
          "approved": 72378936334,
          "debatable": 0,
          "pending": 73562887184,
          "rejected": 0
        }
      }
    }
  }
}
```

### Attribute Changes — CryptoInsights

| Attribute                                   | Change  | Comment                                                                                                                                                                                                                                                                                                             |
| -------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `overall`                                    | **New** | Unaffected by pagination — each bucket is computed once, at the DB level, over every token matching the request's filters (`symbol`/`shariahTokenIds`/`status`/`search`/`category`/`blockChain`/`chainName`/`portfolioIds`), not just the current page.                                                          |
| `overall.marketCapChangeBreakdown24H`        | **New** | 24h market cap **change**, grouped by review status (`approved`/`debatable`/`pending`/`rejected`). Each bucket is `{ worthUSD, percent, count }`: `worthUSD` is the 24h change in that status's total market cap (not the current value), and `percent` is that bucket's share of the total 24h change across all four statuses — not a percentage of market cap. `count` is the number of tokens in the bucket. |
| `overall.marketCap`                          | **New** | Current (not 24h-change) total market cap per review status — a flat `{ approved, debatable, pending, rejected }` map of numbers, not `{worthUSD,percent,count}` buckets. Computed in the same query as `marketCapChangeBreakdown24H` (no extra DB round-trip).                                                    |

---