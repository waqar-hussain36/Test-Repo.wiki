# Portfolio Module   
---

## Authentication & Authorization

### Authentication Requirements

All Portfolio module APIs require authentication using the `UserAuthGuard`. The user must be authenticated and have a valid callSecret token.

---

## Data Integrity & Cascading Deletes

The portfolio system implements strict data integrity rules to prevent orphaned records:

### Portfolio Deletion Cascade

When a portfolio is deleted:
- ✅ All portfolio assets associated with the portfolio are automatically deleted
- ✅ All portfolio accounts associated with the portfolio are automatically deleted
- ✅ All transactions associated with those portfolio assets are automatically deleted
- ✅ All graph data with those portfolio are automatically deleted
- ✅ This ensures complete cleanup and prevents orphaned records

### Portfolio Account Deletion Cascade

When a portfolio account is deleted:
- ✅ All portfolio assets associated with the portfolio account are automatically deleted
- ✅ All transactions associated with the portfolio account are automatically deleted
- ✅ This maintains referential integrity in the database

### Portfolio Asset Deletion Cascade

When a portfolio asset is deleted:
- ✅ All transactions associated with the portfolio asset are automatically deleted
- ✅ This maintains referential integrity in the database

### Transaction Deletion

When a portfolio transaction is deleted:
- ✅ Only the specific transaction is removed
- ✅ No cascading effects on other records

---

## Enums Reference

### PortfolioType
- `custom` - User-created portfolio
- `imported` - Portfolio imported from wallet address

### Blockchain
- `ETHEREUM` - Ethereum blockchain
- `BSC` - Binance Smart Chain
- `POLYGON` - Polygon blockchain
- `AVALANCHE` - Avalanche blockchain
- `CRONOS` - Cronos blockchain
- `FANTOM` - Fantom blockchain
- `BITCOIN` - Bitcoin blockchain
- `ARBITRUM` - Arbitrum blockchain
- `OPTIMISM` - Optimism blockchain
- `SOLANA` - Solana blockchain

### TransactionAction
- `buy` - Purchase transaction
- `sell` - Sale transaction
- `transfer_in` - Incoming transfer
- `transfer_out` - Outgoing transfer

### TransactionMode
- `manual` - Manually entered transaction
- `automatic` - Automatically imported transaction

### TransactionTag
- `send` - Send transaction
- `receive` - Receive transaction
- `transfer` - Transfer transaction
- `swap` - Swap transaction
- `gas_fee` - Gas fee transaction  


## Portfolio Management   
📘 **Note:** This documentation provides an overview of available GraphQL queries and mutations. For complete response structures, examples, and real-time testing, **please visit** [GRAPHQL-PLAYGROUND](https://shariah-staging.mrhb.network/graphql)       

### 1. Create Portfolio

**Mutation:** `CreatePortfolio`

**Payload:**
```graphql
CreatePortfolio(
  type: PortfolioType!           # Required - custom | imported
  title: String                  # Required, max 50 chars
  description: String            # Optional, max 500 chars
)
```

**Example Request:**
```graphql
mutation{CreatePortfolio(type:custom,title:" portfolio 5",description:"custom portfolio"){
  portfolio{
    id
    title
    type
    description
    lastSyncedAt
    createdAt
    updatedAt
  }
}}
```

**Example Response:**
```json
{
  "data": {
    "CreatePortfolio": {
      "portfolio": {
        "id": 84,
        "title": "portfolio 5",
        "type": "custom",
        "description": "custom portfolio",
        "lastSyncedAt": "1757929564599",
        "createdAt": "1758524887737",
        "updatedAt": "1758524887737"
      }
    }
  }
}
```

---

### 2. Get Portfolios

**Query:** `GetPortfolios`

**Payload:**
```graphql
GetPortfolios(
  id: Int                        # Optional - specific portfolio ID
  type: PortfolioType            # Optional - custom | imported
  search: String                 # Optional - search term for portfolio title
)
```

**Example Request:**
```graphql
query{GetPortfolios{
  portfolios{
    id
    title
    type
    description
    createdAt
    updatedAt
    portfolioWorthChangeUSD24H
    portfolioWorthChangePercentage24H
    totalHoldingsWorthUSD
    totalPnlPercentage
    totalPnlUSD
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
        percentChange24H
      }
    }
  }
  overallPortfoliosSummary{
    allPortfoliosWorthChangeUSD24H
    allPortfoliosWorthChangePercentage24H
    totalHoldingsWorthUSD
    totalPnlUSD
    totalPnlPercentage
  }
}}
```

**Example Response:**
```json
{
  "data": {
    "GetPortfolios": {
      "portfolios": [
        {
          "id": 9,
          "title": "portfolio 2",
          "type": "custom",
          "description": null,
          "createdAt": "1754592071733",
          "updatedAt": "1754592071733",
          "portfolioWorthChangeUSD24H": 0,
          "portfolioWorthChangePercentage24H": 0,
          "totalHoldingsWorthUSD": 0,
          "totalPnlPercentage": 0,
          "totalPnlUSD": 0,
          "portfolioAssets": null
        },
        {
          "id": 8,
          "title": "portfolio 1",
          "type": "custom",
          "walletAddress": null,
          "blockChain": null,
          "description": null,
          "createdAt": "1754485954628",
          "updatedAt": "1754485954628",
          "portfolioWorthChangeUSD24H": 218.84151198130243,
          "portfolioWorthChangePercentage24H": 2.2619946825814266,
          "totalHoldingsWorthUSD": 8168.786073303537,
          "totalPnlPercentage": -10.448291,
          "totalPnlUSD": -853.4985206444518,
          "portfolioAssets": [
            {
              "id": 11,
              "createdAt": "1754486386596",
              "updatedAt": "1754486386596",
              "tokenMetadataId": {
                "id": 7623873,
                "name": "bnb coin",
                "symbol": "bnb",
                "price": "785.1729115087622",
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
                "percentChange24H": 1.30252291
              }
            },
            {
              "id": 12,
              "createdAt": "1754486843193",
              "updatedAt": "1754592686031",
              "tokenMetadataId": {
                "id": 7621122,
                "name": "solana",
                "symbol": "sol",
                "price": "175.32675067130117",
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "percentChange24H": 2.81630196
              }
            },
            ```...................```
          ]
        },
         ```..................```
      ],
      "overallPortfoliosSummary": {
        "allPortfoliosWorthChangeUSD24H": 218.84151198130243,
        "allPortfoliosWorthChangePercentage24H": 2.2619946825814266,
        "totalHoldingsWorthUSD": 8168.786073303537,
        "totalPnlUSD": -853.4985206444518,
        "totalPnlPercentage": -10.448291
      }
    }
  }
}
```

---

### 3. Update Portfolio

**Mutation:** `UpdatePortfolio`

**Payload:**
```graphql
UpdatePortfolio(
  id: Int!                       # Required - portfolio ID
  title: String                  # Optional - new title, max 50 chars
  description: String            # Optional - new description, max 500 chars
)
```

**Example Request:**
```graphql
mutation {
  UpdatePortfolio(
    id: 1
    title: "Updated Portfolio Title"
    description: "Updated portfolio description"
  ) {
    portfolio {
      id
      title
      type
      description
      createdAt
      updatedAt
    }
  }
}
```

**Example Response:**
```json
{
  "data": {
    "UpdatePortfolio": {
      "portfolio": {
        "id": 8,
        "title": "portfolio 1",
        "type": "custom",
        "description": null,
        "createdAt": "1754467954628",
        "updatedAt": "1754467954628"
      }
    }
  }
}
```

---

### 4. Delete Portfolio

**Mutation:** `DeletePortfolio`

**Payload:**
```graphql
DeletePortfolio(
  id: Int!                       # Required - portfolio ID
)
```

**Example Request:**
```graphql
mutation {
  DeletePortfolio(id: 1) {
    message
  }
}
```

**Example Response:**
```json
{
  "data": {
    "DeletePortfolio": {
      "message": "Portfolio deleted successfully"
    }
  }
}
```

---

## Portfolio Assets Management

### 1. Create Custom Portfolio Asset

**Mutation:** `CreatePortfolioAssets`

**Payload:**
```graphql
CreatePortfolioAssets(
  tokenIds: [Int]!                  # Required - array of token ids retreived from 'CryptoInsights' API 
  portfolioId: Int!              # Required - portfolio ID
)
```

**Example Request:**
```graphql
mutation{ CreatePortfolioAssets(tokenIds:[7621122],portfolioId:8){
  portfolioAssets{
    id
     createdAt
    updatedAt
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
  }
  portfolioId{
      id
      title
      description
      createdAt
      updatedAt
    }
}}
```

**Example Response:**
```json
{
  "data": {
    "CreatePortfolioAssets": {
      "portfolioAssets": [
        {
          "id": 12,
          "createdAt": "1754468843193",
          "updatedAt": "1754574686030",
          "tokenMetadataId": {
            "id": 7621122,
            "name": "solana",
            "symbol": "sol",
            "maxSupply": null,
            "totalSupply": 606900800.2548449,
            "circulatingSupply": 539132358.3514107,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
            "price": "169.3063278857807",
            "status": "APPROVED",
            "volume24H": 4483031739.484434,
            "historicalPrices24H": [
              [
                1754506404808,
                "168.60783515729403"
              ],
              [
                1754506704818,
                "168.6297212519422"
              ],
              ```...................```
            ],
            "percentChange1H": -0.01836527,
            "percentChange24H": 0.45561287,
            "percentChange7D": -4.81206088,
            "percentChange30D": 11.03699188,
            "percentChange60D": 10.08783832,
            "percentChange90D": -1.73751365,
            "marketCap": 91278519836.87816
          }
        },
        ```.................```
      ],
      "portfolioId": {
        "id": 8,
        "title": "portfolio 1",
        "description": null,
        "createdAt": "1754467954628",
        "updatedAt": "1754467954628"
      }
    }
  }
}
```

---

### 2. Get Portfolio Assets

**Query:** `GetPortfolioAssets`

**Payload:**
```graphql
GetPortfolioAssets(
  portfolioId: Int              # Optional - filter by portfolio ID
  tokenId: Int                   # Optional - filter by token ID
  pageNum: Int                   # Optional - page number for pagination
  pageSize: Int                  # Optional - number of items per page
)
```

**Example Request:**
```graphql
query{GetPortfolioAssets(portfolioId:8,pageSize:1){
  portfolioAssets{
    id
    portfolioId
    currentHoldings
    currentHoldingsWorthUSD
    createdAt
    updatedAt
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
  }
}}
```

**Example Response:**
```json
{
  "data": {
    "GetPortfolioAssets": {
      "portfolioAssets": [
        {
          "id": 12,
          "portfolioId": 8,
          "currentHoldings": 2.001168768494714,
          "currentHoldingsWorthUSD": 7918.789502200574,
          "createdAt": "2025-08-06 13:27:23",
          "updatedAt": "2025-08-07 18:51:26",
          "tokenMetadataId": {
            "id": 7621122,
            "name": "solana",
            "symbol": "sol",
            "maxSupply": null,
            "totalSupply": 606900800.2548449,
            "circulatingSupply": 539132358.3514107,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
            "price": "169.5231868307867",
            "status": "APPROVED",
            "volume24H": 4481490085.683334,
            "historicalPrices24H": [
              [
                1754506704818,
                "168.6297212519422"
              ],
              ```....................```
            ],
            "percentChange1H": 0.13656003,
            "percentChange24H": 0.49300499,
            "percentChange7D": -4.72798464,
            "percentChange30D": 11.12052641,
            "percentChange60D": 10.11333077,
            "percentChange90D": -1.5636931,
            "marketCap": 91395435511.32884
          }
        },
         ```....................```
      ]
    }
  }
}
```

---

### 3. Delete Portfolio Asset

**Mutation:** `DeletePortfolioAsset`

**Payload:**
```graphql
DeletePortfolioAsset(
  id: Int!                       # Required - portfolio asset ID
)
```

**Example Request:**
```graphql
mutation {
  DeletePortfolioAsset(id: 1) {
    message
  }
}
```

**Example Response:**
```json
{
  "data": {
    "DeletePortfolioAsset": {
      "message": "Portfolio asset deleted successfully"
    }
  }
}
```
---

## Portfolio Account Management

### 1. Create Imported Portfolio Account

**Mutation:** `CreatePortfolioAccount`

**Payload:**
```graphql
CreatePortfolioAccount(
portfolioId: Int       # Optional - Required if title is not provided
title: String          # Optional - required if portfolioId is not given
description: String    # Optional - portfolio description
btc: String            # Optional - Bitcoin wallet address
svm: String            # Optional - Solana wallet address
evm: String            # Optional - EVM wallet address
evmBlockChains: [EvmBlockchain!]  # Optional - EVM chains to sync (required if evm provided)
)
```


**Example Request:**

```graphql
mutation {
  CreatePortfolioAccount(
    portfolioId: 82
    evm: "0x57acB29702Ed629A9e81a0936E5428FF84a5c278"
    evmBlockChains: [ETHEREUM]
  ) {
    portfolio {
      id
      title
      type
      description
      createdAt
      updatedAt
    }
    accounts {
      id
      accountTitle
      walletAddress
      blockChain
      lastSyncedAt
      createdAt
      updatedAt
    }
  }
}
```

**Example Response:**

```json
{
  "data": {
    "CreatePortfolioAccount": {
      "portfolio": {
        "id": 82,
        "title": "12",
        "type": "imported",
        "description": null,
        "createdAt": "1758508639195",
        "updatedAt": "1758508639195"
      },
      "accounts": [
        {
          "id": 70,
          "accountTitle": "Ethereum wallet 0x57acb29702ed629a9e81a0936e5428ff84a5c278",
          "walletAddress": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
          "blockChain": "60",
          "lastSyncedAt": "1758577421898",
          "createdAt": "1758559421191",
          "updatedAt": "1758559421191"
        }
      ]
    }
  }
}
```

---

### 2. Get Portfolio Accounts

**Query:** `GetPortfolioAccounts`   
**Payload:**
```graphql
GetPortfolioAccounts(
id: Int   # Optional - specific account ID
portfolioId: Int   # Optional - filter by portfolio ID
blockChain: Blockchain.  # Optional - filter by blockchain
pageNum: Int   # Optional - page number for pagination
pageSize: Int.  # Optional - items per page
)
```

**Example Request:**

```graphql
query {
  GetPortfolioAccounts(
    portfolioId: 82
    blockChain: ETHEREUM
    pageNum: 1
    pageSize: 10
  ) {
    portfolioAccounts {
      id
      accountTitle
      walletAddress
      blockChain
      lastSyncedAt
      createdAt
      updatedAt
    }
  }
}
```

**Example Response:**

```json
{
  "data": {
    "GetPortfolioAccounts": {
      "portfolioAccounts": [
        {
          "id": 70,
          "accountTitle": "Ethereum wallet 0x57acb29702ed629a9e81a0936e5428ff84a5c278",
          "walletAddress": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
          "blockChain": "60",
          "lastSyncedAt": null,
          "createdAt": "1758559421191",
          "updatedAt": "1758559421191"
        },
        {
          "id": 69,
          "accountTitle": "Main Wallet (Cold)",
          "walletAddress": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
          "blockChain": "60",
          "lastSyncedAt": null,
          "createdAt": "1758559007829",
          "updatedAt": "1758560776156"
        },
        ```..................```
        }
      ]
    }
  }
}
```

---

### 3. Update Portfolio Account

**Mutation:** `UpdatePortfolioAccount`

**Payload:**
```graphql
UpdatePortfolioAccount(
id: Int! # Required - account ID
accountTitle: String # Optional - new account title
)
```


**Example Request:**

```graphql
mutation {
  UpdatePortfolioAccount(
    id: 82
    accountTitle: "Main Wallet (Cold)"
  ) {
    account {
      id
      accountTitle
      walletAddress
      blockChain
      lastSyncedAt
      createdAt
      updatedAt
    }
  }
}
```

**Example Response:**

```json
{
  "data": {
    "UpdatePortfolioAccount": {
      "account": {
        "id": 69,
        "accountTitle": "Main Wallet (Cold)",
        "walletAddress": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
        "blockChain": "60",
        "lastSyncedAt": "1758577008093",
        "createdAt": "1758559007829",
        "updatedAt": "1758560911847"
      }
    }
  }
}
```

---

### 4. Delete Portfolio Account

**Mutation:** `DeletePortfolioAccount`

**Payload:**
```graphql
DeletePortfolioAccount(
id: Int! # Required - account ID
)
```

**Example Request:**

```graphql
mutation {
  DeletePortfolioAccount(id: 1337) {
    message
  }
}
```

**Example Response:**

```json
{
  "data": {
    "DeletePortfolioAccount": {
      "message": "Account deleted successfully"
    }
  }
}
```

---

### 5. Sync Accounts Transactions

**Mutation:** `SyncAccountsTransactions`

**Payload:**
```graphql

SyncAccountsTransactions(
accountIds: [Int] # Optional - specific account IDs (non-empty array)
portfolioId: Int # Optional - sync all accounts in portfolio
)
```

**Note:** Provide either `accountIds` (non-empty) or `portfolioId`, not both.

**Example Request (by accounts):**

```graphql
mutation {
  SyncAccountsTransactions(accountIds: [1337, 1338]) {
    message
  }
}
```

**Example Request (by portfolio):**

```graphql
mutation {
  SyncAccountsTransactions(portfolioId: 82) {
    message
  }
}
```

**Example Response:**

```json
{
  "data": {
    "SyncAccountsTransactions": {
      "message": "Portfolio accounts synced successfully for portfolio id: 82"
    }
  }
}
```

---

## Portfolio Transactions Management

### 1. Create Custom Portfolio Transaction

**Mutation:** `CreatePortfolioTransaction`

**Payload:**
```graphql
CreatePortfolioTransaction(
  portfolioAssetId: Int         # Optional – Required only if 'portfolioId' and 'tokenId' are not provided.
  portfolioId: Int              # Required if 'portfolioAssetId' is not provided. Used in combination with 'tokenId' to create a new portfolio asset if it does not already exist.
  tokenId: Int                  # Required if 'portfolioAssetId' is not provided. Identifies the token to associate with the portfolio when creating a new asset.
  quantity: String!              # Required - transaction quantity
  price: Float                   # Required for buy/sell transactions
  transactionDateTime: String    # Required - ISO date string
  transactionAction: TransactionAction # Required - buy | sell | transfer_in | transfer_out
  feesUSD: Float                    # Optional - transaction fees
  notes: String                  # Optional - transaction notes, max 500 chars
  tag: TransactionTag            # Optional - send | receive | transfer | swap | gas_fee
  isActive: Boolean              # Optional - active status
)
```

**Example Request:**
```graphql
mutation{CreatePortfolioTransaction(transactionAction:buy,portfolioAssetId:12,price:160,quantity:"5",transactionDateTime:1754574802205){
  message
}}
```

**Example Response:**
```json
{
  "data": {
    "CreatePortfolioTransaction": {
      "message": "Transaction saved successfully"
    }
  }
}
```

---

### 2. Get Portfolio Transactions

**Query:** `GetPortfolioTransactions`

**Payload:**
```graphql
GetPortfolioTransactions(
  portfolioId: Int               # Optional - portfolio ID
  id: Int                        # Optional - specific transaction ID
  portfolioAssetId: Int          # Optional - filter by portfolio asset ID
  transactionAction: TransactionAction # Optional - buy | sell | transfer_in | transfer_out
  transactionMode: TransactionMode # Optional - manual | automatic
  tag: TransactionTag            # Optional - sent | received | transfer | swap | gas_fee
  isActive: Boolean              # Optional - filter by active status
  startDate: String              # Optional - filter transactions from this date (ISO string)
  endDate: String                # Optional - filter transactions until this date (ISO string)
  pageNum: Int                   # Optional - page number for pagination
  pageSize: Int                  # Optional - number of items per page
)
```

**Example Request:**
```graphql
query{GetPortfolioTransactions(portfolioId:79,pageSize:1){
  transactions{
    id
    price
    quantity
    transactionDateTime
    transactionAction
    transactionMode
    feesUSD
    tokenFees
    fromAddr
    toAddr
    txHash
    notes
    tag
    isActive
    createdAt
    updatedAt
    cost
    pnlUSD
    pnlPercentage
    portfolioId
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
  }
}}
```

**Example Response:**
```json
{
  "data": {
    "GetPortfolioTransactions": {
      "transactions": [
        {
          "id": 31494,
          "price": 4500,
          "quantity": "2",
          "transactionDateTime": "1757959088562",
          "transactionAction": "buy",
          "transactionMode": "manual",
          "feesUSD": 100,
          "tokenFees": "0",
          "fromAddr": null,
          "toAddr": null,
          "txHash": null,
          "notes": null,
          "tag": null,
          "isActive": true,
          "createdAt": "1757941156816",
          "updatedAt": "1757941156816",
          "cost": 9000,
          "pnlUSD": -610.2797206428586,
          "pnlPercentage": -6.780885784920651,
          "portfolioId": 79,
          "tokenMetadataId": {
            "id": 7623871,
            "name": "ethereum",
            "symbol": "eth",
            "maxSupply": null,
            "totalSupply": 120703827.07305808,
            "circulatingSupply": 120703827.07305808,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/1027.png",
            "price": "4194.860139678571",
            "status": "APPROVED",
            "volume24H": 49408277465.474525,
            "historicalPrices24H": null,
            "percentChange1H": 0.26337183,
            "percentChange24H": -6.17077312,
            "percentChange7D": -7.16175867,
            "percentChange30D": -10.99449492,
            "percentChange60D": 15.55323035,
            "percentChange90D": 73.543306,
            "marketCap": 506335672895.42645
          }
        },
        ```........................```
      ]
    }
  }
}
```

---

### 3. Update Portfolio Transaction

**Mutation:** `UpdatePortfolioTransaction`

**Payload:**
```graphql
UpdatePortfolioTransaction(
  id: Int!                       # Required - transaction ID
  quantity: String                # Optional - new quantity
  price: Float                   # Optional - new price
  transactionDateTime: Int    # Optional - new transaction date in miliseconds
  transactionAction: TransactionAction # Optional - buy | sell | transfer_in | transfer_out
  feesUSD: Float                    # Optional - new fees
  notes: String                  # Optional - new notes, max 500 chars
  tag: TransactionTag            # Optional - send | receive | transfer | swap | gas_fee
  isActive: Boolean              # Optional - new active status
)
```

**Example Request:**
```graphql
mutation{UpdatePortfolioTransaction(id:27){
  message
}}
```

**Example Response:**
```json
{
  "data": {
    "UpdatePortfolioTransaction": {
      "message": "Transaction updated successfully"
    }
  }
}
```

---

### 4. Delete Portfolio Transaction

**Mutation:** `DeletePortfolioTransaction`

**Payload:**
```graphql
DeletePortfolioTransaction(
  id: Int!                       # Required - transaction ID
)
```

**Example Request:**
```graphql
mutation {
  DeletePortfolioTransaction(id: 1) {
    message
  }
}
```

**Example Response:**
```json
{
  "data": {
    "DeletePortfolioTransaction": {
      "message": "Portfolio transaction deleted successfully"
    }
  }
}
```

---

## Portfolio Analytics

### 1. Get Portfolios Summary

**Query:** `GetPortfoliosSummary`

**Payload:**
```graphql
GetPortfoliosSummary(
  portfolioId: Int               # Optional - specific portfolio ID
)
```

**Example Request:**
```graphql
query{GetPortfoliosSummary(portfolioId:79){
  assets{
  tokenMetadataId
  percentChange24H
  percentChange1H
  percentChange7D
  percentChange30D
  percentChange60D
  percentChange90D
  marketCap
  volume24H
  historicalPrices24H
  logoURI
  symbol
  name
  status
  currentPriceUSD
  currentHoldings
  currentHoldingsWorthUSD
  costBasisUSD
  averageBuyPriceUSD
  averageBuyCostUSD
  realizedProfitUSD
  unrealizedProfitUSD
  allTimePnlUSD
  allTimePnlPercentage
  totalBuyQuantity
  totalSellQuantity
  transferInQuantity
  transferOutQuantity
  totalBuyCostUSD
  totalBuyFeesUSD
  totalSellRevenueUSD
  totalSellFeesUSD
  holdingAssetValueChangeUSD24H
  holdingAssetPercentChange24H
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

**Example Response:**
```json
{
  "data": {
    "GetPortfoliosSummary": {
      "assets": [
        {
          "tokenMetadataId": 7623871,
          "percentChange24H": -6.55667521,
          "percentChange1H": 0.99748296,
          "percentChange7D": -7.26900697,
          "percentChange30D": -11.84870379,
          "percentChange60D": 11.79884351,
          "percentChange90D": 71.15613638,
          "marketCap": 504982345061.588,
          "volume24H": 58182034954.06265,
          "historicalPrices24H": [
            [
              1758488805524,
              "4475.420776000852"
            ],
            [
              1758489105526,
              "4473.527413010434"
            ],
            ```.......................```
          ],
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1027.png",
          "symbol": "eth",
          "name": "ethereum",
          "status": "APPROVED",
          "currentPriceUSD": 4183.648168470571,
          "currentHoldings": 2,
          "currentHoldingsWorthUSD": 8367.296336941143,
          "costBasisUSD": 9100,
          "averageBuyPriceUSD": 4500,
          "averageBuyCostUSD": 4550,
          "realizedProfitUSD": 0,
          "unrealizedProfitUSD": -732.7036630588573,
          "allTimePnlUSD": -732.7036630588573,
          "allTimePnlPercentage": -8.051688605042388,
          "totalBuyQuantity": 2,
          "totalSellQuantity": 0,
          "transferInQuantity": 0,
          "transferOutQuantity": 0,
          "totalBuyCostUSD": 9000,
          "totalBuyFeesUSD": 100,
          "totalSellRevenueUSD": 0,
          "totalSellFeesUSD": 0,
          "holdingAssetValueChangeUSD24H": -548.616444671458,
          "holdingAssetPercentChange24H": -6.55667521
        }
      ],
      "overall": {
        "totalCostBasisUSD": 9100,
        "totalCurrentWorthUSD": 8367.296336941143,
        "totalRealizedProfitUSD": 0,
        "totalUnrealizedProfitUSD": -732.7036630588573,
        "overallPnlUSD": -732.7036630588573,
        "overallPnlPercentage": -8.051688605042388,
        "totalAssets": 1,
        "assetsWithHoldings": 1,
        "totalPortfoliosValueChangeUSD24H": -548.616444671458,
        "totalPortfoliosPercentChange24H": -6.55667521,
        "approvedAsset": {
          "worthUSD": 8367.296336941143,
          "percent": 100
        },
        "debatableAsset": {
          "worthUSD": 0,
          "percent": 0
        },
        "pendingAsset": {
          "worthUSD": 0,
          "percent": 0
        },
        "rejectedAsset": {
          "worthUSD": 0,
          "percent": 0
        }
      },
      "graphData": {
        "portfolioWorth24h": {
          "1758575049018": 8367.296336941143
        },
        "portfolioWorth7d": {
          "1758575049018": 8367.296336941143
        },
        "portfolioWorth1m": {
          "1758575049018": 8367.296336941143
        },
        "portfolioWorth1y": {
          "1758575049018": 8367.296336941143
        }
      }
    }
  }
}
```