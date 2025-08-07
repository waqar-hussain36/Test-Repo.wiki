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
- ✅ All transactions associated with those portfolio assets are automatically deleted
- ✅ All graph data with those portfolio are automatically deleted
- ✅ This ensures complete cleanup and prevents orphaned records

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
- `TON` - TON blockchain

### TransactionAction
- `buy` - Purchase transaction
- `sell` - Sale transaction
- `transfer_in` - Incoming transfer
- `transfer_out` - Outgoing transfer

### TransactionMode
- `manual` - Manually entered transaction
- `automatic` - Automatically imported transaction

### TransactionTag
- `sent` - Sent transaction
- `received` - Received transaction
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
  type: PortfolioType!           # Required - custom | imported 'Note': Only custom is currently supported.
  title: String                  # Required for custom portfolios, max 50 chars
  walletAddress: String          # Required for imported portfolios
  blockChain: Blockchain         # Required for imported portfolios
  description: String            # Optional, max 500 chars
)
```

**Example Request:**
```graphql
mutation {
  CreatePortfolio(
    type: "custom"
    title: "My Investment Portfolio"
    description: "My personal cryptocurrency investments"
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
    "CreatePortfolio": {
      "portfolio": {
        "id": 1,
        "title": "My Investment Portfolio",
        "type": "custom",
        "walletAddress": null,
        "blockChain": null,
        "description": "My personal cryptocurrency investments",
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z"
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
  pageNum: Int                   # Optional - page number for pagination
  pageSize: Int                  # Optional - number of items per page
)
```

**Example Request:**
```graphql
query {
  GetPortfolios(
    type: "custom"
    search: "investment"
    pageNum: 0
    pageSize: 10
  ) {
    portfolios {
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
    "GetPortfolios": {
      "portfolios": [
        {
          "id": 1,
          "title": "My Investment Portfolio",
          "type": "custom",
          "walletAddress": null,
          "blockChain": null,
          "description": "My personal cryptocurrency investments",
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        }
      ]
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
        "id": 1,
        "title": "Updated Portfolio Title",
        "type": "custom",
        "walletAddress": null,
        "blockChain": null,
        "description": "Updated portfolio description",
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T11:45:00.000Z"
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

### 1. Create Portfolio Asset

**Mutation:** `CreatePortfolioAsset`

**Payload:**
```graphql
CreatePortfolioAsset(
  tokenId: Int!                  # Required - token metadata ID
  portfolioId: Int!              # Required - portfolio ID
)
```

**Example Request:**
```graphql
mutation {
  CreatePortfolioAsset(
    tokenId: 100
    portfolioId: 1
  ) {
    portfolioAsset {
      id
      tokenMetadataId {
        id
        name
        symbol
        price
        marketCap
      }
      portfolioId {
        id
        title
        type
      }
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
    "CreatePortfolioAsset": {
      "portfolioAsset": {
        "id": 1,
        "tokenMetadataId": {
          "id": 100,
          "name": "Ethereum",
          "symbol": "ETH",
          "price": "2500.50",
          "marketCap": 300000000000,
          ..............
        },
        "portfolioId": {
          "id": 1,
          "title": "My Investment Portfolio",
          "type": "custom"
        },
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z"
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
  portfolioId: Int               # Optional - filter by portfolio ID
  tokenId: Int                   # Optional - filter by token ID
  pageNum: Int                   # Optional - page number for pagination
  pageSize: Int                  # Optional - number of items per page
)
```

**Example Request:**
```graphql
query {
  GetPortfolioAssets(
    portfolioId: 1
    pageNum: 0
    pageSize: 10
  ) {
    portfolioAssets {
      id
      tokenMetadataId {
        id
        name
        symbol
        price
        marketCap
        .............
      }
      portfolioId {
        id
        title
        type
      }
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
    "GetPortfolioAssets": {
      "portfolioAssets": [
        {
          "id": 1,
          "tokenMetadataId": {
            "id": 100,
            "name": "Ethereum",
            "symbol": "ETH",
            "price": "2500.50",
            "marketCap": 300000000000
             ....................
          },
          "portfolioId": {
            "id": 1,
            "title": "My Investment Portfolio",
            "type": "custom"
          },
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        }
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

## Portfolio Transactions Management

### 1. Create Portfolio Transaction

**Mutation:** `CreatePortfolioTransaction`

**Payload:**
```graphql
CreatePortfolioTransaction(
  portfolioAssetId: Int!         # Required - portfolio asset ID
  quantity: Float!               # Required - transaction quantity
  price: Float                   # Required for buy/sell transactions
  transactionDateTime: String    # Required - ISO date string
  transactionAction: TransactionAction # Required - buy | sell | transfer_in | transfer_out
  fees: Float                    # Optional - transaction fees
  notes: String                  # Optional - transaction notes, max 500 chars
  tag: TransactionTag            # Optional - sent | received | transfer | swap | gas_fee
  isActive: Boolean              # Optional - active status
)
```

**Example Request:**
```graphql
mutation {
  CreatePortfolioTransaction(
    portfolioAssetId: 1
    quantity: 2.5
    price: 2500.50
    transactionDateTime: "2025-01-15T10:30:00.000Z"
    transactionAction: "buy"
    fees: 15.25
    notes: "Bought ETH during dip"
    tag: "swap"
    isActive: true
  ) {
    transaction {
      id
      price
      quantity
      transactionDateTime
      transactionAction
      fees
      notes
      tag
      isActive
      createdAt
      updatedAt
      portfolioAssetId {
        id
        tokenMetadataId {
          name
          symbol
          ............
        },
        portfolioId: {
        id
        ...........
        }
      }
    }
  }
}
```

**Example Response:**
```json
{
  "data": {
    "CreatePortfolioTransaction": {
      "transaction": {
        "id": 1,
        "price": 2500.50,
        "quantity": 2.5,
        "transactionDateTime": "2025-01-15T10:30:00.000Z",
        "transactionAction": "buy",
        "fees": 15.25,
        "notes": "Bought ETH during dip",
        "tag": "swap",
        "isActive": true,
        "cost": 6261.50,
        "profitLoss": 0,
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z",
        "portfolioAssetId": {
          "id": 1,
          "tokenMetadataId": {
            "name": "Ethereum",
            "symbol": "ETH"
            .............
          },
          "portfolioId": {
            "id": 1
            ...........
           }
        }
      }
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
  portfolioId: Int!              # Required - portfolio ID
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
query {
  GetPortfolioTransactions(
    portfolioId: 1
    transactionAction: "buy"
    startDate: "2025-01-01T00:00:00.000Z"
    endDate: "2025-01-31T23:59:59.000Z"
    pageNum: 0
    pageSize: 10
  ) {
    transactions {
      id
      price
      quantity
      transactionDateTime
      transactionAction
      fees
      notes
      tag
      isActive
      cost
      profitLoss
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
    "GetPortfolioTransactions": {
      "transactions": [
        {
          "id": 1,
          "price": 2500.50,
          "quantity": 2.5,
          "transactionDateTime": "2025-01-15T10:30:00.000Z",
          "transactionAction": "buy",
          "fees": 15.25,
          "notes": "Bought ETH during dip",
          "tag": "swap",
          "isActive": true,
          "cost": 6261.50,
          "profitLoss": 0,
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        }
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
  quantity: Float                # Optional - new quantity
  price: Float                   # Optional - new price
  transactionDateTime: String    # Optional - new transaction date (ISO string)
  transactionAction: TransactionAction # Optional - buy | sell | transfer_in | transfer_out
  fees: Float                    # Optional - new fees
  notes: String                  # Optional - new notes, max 500 chars
  tag: TransactionTag            # Optional - sent | received | transfer | swap | gas_fee
  isActive: Boolean              # Optional - new active status
)
```

**Example Request:**
```graphql
mutation {
  UpdatePortfolioTransaction(
    id: 1
    price: 2600.00
    quantity: 3.0
    notes: "Updated transaction notes"
  ) {
    transaction {
      id
      price
      quantity
      transactionDateTime
      transactionAction
      fees
      notes
      tag
      isActive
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
    "UpdatePortfolioTransaction": {
      "transaction": {
        "id": 1,
        "price": 2600.00,
        "quantity": 3.0,
        "transactionDateTime": "2025-01-15T10:30:00.000Z",
        "transactionAction": "buy",
        "fees": 15.25,
        "notes": "Updated transaction notes",
        "tag": "swap",
        "isActive": true,]
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T12:00:00.000Z"
      }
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
): GetPortfoliosSummaryResponse
```

**Example Request:**
```graphql
query {
  GetPortfoliosSummary(portfolioId: 1) {
    assets {
      tokenMetadataId
      symbol
      name
      status
      currentPrice
      currentHoldings
      currentHoldingsValue
      costBasis
      averageBuyPrice
      realizedProfit
      unrealizedProfit
      allTimeProfit
      pnlPercentage
      totalBuyQuantity
      totalSellQuantity
      totalBuyCost
      totalSellRevenue
    }
    overall {
      totalCostBasis
      totalCurrentValue
      totalRealizedProfit
      totalUnrealizedProfit
      totalAllTimeProfit
      overallPnlPercentage
      totalAssets
      assetsWithHoldings
      approvedAsset
      debatableAsset
      pendingAsset
      rejectedAsset
    }
    graphData {
      portfolioWorth24h
      portfolioWorth7d
      portfolioWorth1m
      portfolioWorth1y
    }
  }
}
```

**Example Response:**
```json
{
  "data": {
    "GetPortfoliosSummary": {
      "assets": [
        {
          "tokenMetadataId": 100,
          "symbol": "ETH",
          "name": "Ethereum",
          "currentPrice": 2500.50,
          "currentHoldings": 2.5,
          "currentHoldingsValue": 6251.25,
          "costBasis": 6261.50,
          "averageBuyPrice": 2504.60,
          "realizedProfit": 0,
          "unrealizedProfit": -10.25,
          "allTimeProfit": -10.25,
          "pnlPercentage": -0.16,
          "totalBuyQuantity": 2.5,
          "totalSellQuantity": 0,
          "totalBuyCost": 6261.50,
          "totalSellRevenue": 0
        }
      ],
      "overall": {
        "totalCostBasis": 6261.50,
        "totalCurrentValue": 6251.25,
        "totalRealizedProfit": 0,
        "totalUnrealizedProfit": -10.25,
        "totalAllTimeProfit": -10.25,
        "overallPnlPercentage": -0.16,
        "totalAssets": 1,
        "assetsWithHoldings": 1,
        "approvedAsset": {
          "worthUSD": 2768.9203995648186,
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
      }
      },
      "graphData": {
        "portfolioWorth24h": {
          "1754481395430": 2435,
          "1754481395430": 0.9837
        },
        "portfolioWorth7d": {
          "1754481395430": 2435
        },
        "portfolioWorth1m": {
          "1754481395430": 2435
        },
        "portfolioWorth1y": {
          "1754481395430": 2435
        }
      }
    }
  }
}
```