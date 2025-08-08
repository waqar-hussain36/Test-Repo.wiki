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
        "id": 9,
        "title": "portfolio 2",
        "type": "custom",
        "description": null,
        "createdAt": "1754574071732",
        "updatedAt": "1754574071732"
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
    walletAddress
    blockChain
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
          "walletAddress": null,
          "blockChain": null,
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

### 1. Create Portfolio Asset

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
      walletAddress
      blockChain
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
        "walletAddress": null,
        "blockChain": null,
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

## Portfolio Transactions Management

### 1. Create Portfolio Transaction

**Mutation:** `CreatePortfolioTransaction`

**Payload:**
```graphql
CreatePortfolioTransaction(
  portfolioAssetId: Int         # Optional – Required only if 'portfolioId' and 'tokenId' are not provided.
  portfolioId: Int              # Required if 'portfolioAssetId' is not provided. Used in combination with 'tokenId' to create a new portfolio asset if it does not already exist.
  tokenId: Int                  # Required if 'portfolioAssetId' is not provided. Identifies the token to associate with the portfolio when creating a new asset.
  quantity: Float!              # Required - transaction quantity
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
mutation{CreatePortfolioTransaction(transactionAction:buy,portfolioAssetId:12,price:160,quantity:5,transactionDateTime:1754574802205){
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
query{GetPortfolioTransactions(portfolioId:8,pageSize:1){
  transactions{
    id
    price
    quantity
    transactionDateTime
    transactionAction
    transactionMode
    fees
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
          "id": 28,
          "price": 160,
          "quantity": 5,
          "transactionDateTime": "1754574802205",
          "transactionAction": "buy",
          "transactionMode": "manual",
          "fees": 0,
          "notes": null,
          "tag": null,
          "isActive": true,
          "createdAt": "1754557191149",
          "updatedAt": "1754557191149",
          "cost": 800,
          "pnlUSD": 51.04300945654941,
          "pnlPercentage": 6.38,
          "portfolioId": 8,
          "tokenMetadataId": {
            "id": 7621122,
            "name": "solana",
            "symbol": "sol",
            "maxSupply": null,
            "totalSupply": 606900800.2548449,
            "circulatingSupply": 539132358.3514107,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
            "price": "170.20860189130988",
            "status": "APPROVED",
            "volume24H": 4497879965.313125,
            "historicalPrices24H": [
              [
                1754507904859,
                "168.6178113456625"
              ],
              ```........................```
            ],
            "percentChange1H": 0.60041699,
            "percentChange24H": 0.89935566,
            "percentChange7D": -3.73521679,
            "percentChange30D": 11.76299128,
            "percentChange60D": 10.22829587,
            "percentChange90D": -1.03680225,
            "marketCap": 91764964949.35829
          }
        }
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
  quantity: Float                # Optional - new quantity
  price: Float                   # Optional - new price
  transactionDateTime: Int    # Optional - new transaction date in miliseconds
  transactionAction: TransactionAction # Optional - buy | sell | transfer_in | transfer_out
  fees: Float                    # Optional - new fees
  notes: String                  # Optional - new notes, max 500 chars
  tag: TransactionTag            # Optional - sent | received | transfer | swap | gas_fee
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
query {
query{GetPortfoliosSummary(portfolioId:8){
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
  allTimeProfitUSD
  pnlPercentage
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
  totalAllTimeProfitUSD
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
          "tokenMetadataId": 7623873,
          "percentChange24H": 0.72860819,
          "percentChange1H": 0.15204217,
          "percentChange7D": -2.08939205,
          "percentChange30D": 17.812833,
          "percentChange60D": 18.89000939,
          "percentChange90D": 22.49987776,
          "marketCap": 108433629361.72166,
          "volume24H": 2042225537.7657633,
          "historicalPrices24H": [
            [
              1754509704902,
              "772.9807575811847"
            ],
            ```......................```
          ],
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
          "symbol": "bnb",
          "name": "bnb coin",
          "status": "APPROVED",
          "currentPriceUSD": 778.484477656046,
          "currentHoldings": 2.5,
          "currentHoldingsWorthUSD": 1946.211194140115,
          "costBasisUSD": 1510,
          "averageBuyPriceUSD": 755,
          "averageBuyCostUSD": 755,
          "realizedProfitUSD": 12.5,
          "unrealizedProfitUSD": 58.71119414011491,
          "allTimeProfitUSD": 71.21119414011491,
          "pnlPercentage": 4.715973121861914,
          "totalBuyQuantity": 2,
          "totalSellQuantity": 0.5,
          "transferInQuantity": 1.5,
          "transferOutQuantity": 0.5,
          "totalBuyCostUSD": 1510,
          "totalBuyFeesUSD": 0,
          "totalSellRevenueUSD": 390,
          "totalSellFeesUSD": 0,
          "holdingAssetValueChangeUSD24H": 14.180254155201677,
          "holdingAssetPercentChange24H": 0.72860819
        },
        {
          "tokenMetadataId": 7621122,
          "percentChange24H": 1.52954726,
          "percentChange1H": 0.90397557,
          "percentChange7D": -2.73267048,
          "percentChange30D": 12.66323526,
          "percentChange60D": 10.91303873,
          "percentChange90D": -0.41669301,
          "marketCap": 92117025947.96191,
          "volume24H": 4490649459.699175,
          "historicalPrices24H": [
            [
              1754509704902,
              "168.25496714001397"
            ],
            ```...................```
          ],
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
          "symbol": "sol",
          "name": "solana",
          "status": "APPROVED",
          "currentPriceUSD": 170.86162773395765,
          "currentHoldings": 35,
          "currentHoldingsWorthUSD": 5980.1569706885175,
          "costBasisUSD": 5600,
          "averageBuyPriceUSD": 160,
          "averageBuyCostUSD": 160,
          "realizedProfitUSD": 0,
          "unrealizedProfitUSD": 380.1569706885175,
          "allTimeProfitUSD": 380.1569706885175,
          "pnlPercentage": 6.788517333723528,
          "totalBuyQuantity": 35,
          "totalSellQuantity": 0,
          "transferInQuantity": 0,
          "transferOutQuantity": 0,
          "totalBuyCostUSD": 5600,
          "totalBuyFeesUSD": 0,
          "totalSellRevenueUSD": 0,
          "totalSellFeesUSD": 0,
          "holdingAssetValueChangeUSD24H": 91.46932708886523,
          "holdingAssetPercentChange24H": 1.52954726
        },
        {
          "tokenMetadataId": 7621129,
          "percentChange24H": 0.00658228,
          "percentChange1H": 0.00818751,
          "percentChange7D": 0.00240167,
          "percentChange30D": -0.00125763,
          "percentChange60D": -0.00226416,
          "percentChange90D": -0.00406005,
          "marketCap": 64749259885.03892,
          "volume24H": 12377954402.970379,
          "historicalPrices24H": [
            [
              1754509704902,
              "0.9999843819543426"
            ],
            ```.................```
          ],
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
          "symbol": "usdc",
          "name": "usdc",
          "status": "APPROVED",
          "currentPriceUSD": 0.9999038556175104,
          "currentHoldings": 5,
          "currentHoldingsWorthUSD": 4.999519278087552,
          "costBasisUSD": 800,
          "averageBuyPriceUSD": 160,
          "averageBuyCostUSD": 160,
          "realizedProfitUSD": 0,
          "unrealizedProfitUSD": -795.0004807219125,
          "allTimeProfitUSD": -795.0004807219125,
          "pnlPercentage": -99.37506009023906,
          "totalBuyQuantity": 5,
          "totalSellQuantity": 0,
          "transferInQuantity": 0,
          "transferOutQuantity": 0,
          "totalBuyCostUSD": 800,
          "totalBuyFeesUSD": 0,
          "totalSellRevenueUSD": 0,
          "totalSellFeesUSD": 0,
          "holdingAssetValueChangeUSD24H": 0.00032908235753770134,
          "holdingAssetPercentChange24H": 0.006582279999999999
        },
        ```....................```
      ],
      "overall": {
        "totalCostBasisUSD": 7910,
        "totalCurrentWorthUSD": 7931.367684106721,
        "totalRealizedProfitUSD": 12.5,
        "totalUnrealizedProfitUSD": -356.13231589328007,
        "totalAllTimeProfitUSD": -343.63231589328007,
        "overallPnlPercentage": -4.344277065654615,
        "totalAssets": 3,
        "assetsWithHoldings": 3,
        "totalPortfoliosValueChangeUSD24H": 105.64991032642445,
        "totalPortfoliosPercentChange24H": 1.3320516023753524,
        "approvedAsset": {
          "worthUSD": 7931.367684106721,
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
          "1754593200000": 7921.3955,
          "1754595985647": 7931.367684106721
        },
        "portfolioWorth7d": {
          "1754593200000": 7921.3955,
          "1754595985647": 7931.367684106721
        },
        "portfolioWorth1m": {
          "1754593200000": 7921.3955,
          "1754595985647": 7931.367684106721
        },
        "portfolioWorth1y": {
          "1754593200000": 7921.3955,
          "1754595985647": 7931.367684106721
        }
      }
    }
  }
}
```