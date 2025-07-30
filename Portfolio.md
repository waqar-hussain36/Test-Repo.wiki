
# Portfolio Module

This document outlines the integration process for the Portfolio Module feature. This functionality enables users to:

* Create and manage portfolios (custom or imported from wallet addresses)
* Add portfolio assets (tokens) to portfolios
* Record and track portfolio transactions (buy, sell, transfer, etc.)
* View portfolio performance and transaction history

**Important Note:** The portfolio system implements cascading deletes to maintain data integrity:
- When a portfolio is deleted, all associated portfolio assets and their transactions are automatically deleted
- When a portfolio asset is deleted, all associated transactions for that asset are automatically deleted

# GraphQL APIs

## Portfolio Management

### Create Portfolio

**Purpose:** Create a new portfolio for the authenticated user.  
**Request:** mutation  
**API:** CreatePortfolio()  
**Payload:**

```
type: PortfolioType! // required - enum(custom, imported)
title: String // required for custom portfolios, max 50 characters
walletAddress: String // required for imported portfolios
blockChain: Blockchain // required for imported portfolios - enum(ETHEREUM, BSC, POLYGON, AVALANCHE, CRONOS, FANTOM, BITCOIN, ARBITRUM, OPTIMISM, SOLANA, TON)
description: String // optional, max 500 characters
```

**Response:**

```
{
  "data": {
    "CreatePortfolio": {
      "id": 1,
      "title": "My Custom Portfolio",
      "type": "custom",
      "walletAddress": null,
      "blockChain": null,
      "description": "My personal investment portfolio",
      "walletId": 123,
      "createdAt": "2025-01-15T10:30:00.000Z",
      "updatedAt": "2025-01-15T10:30:00.000Z"
    }
  }
}
```

### Get Portfolios

**Purpose:** Retrieve a list of portfolios with optional filtering and pagination.  
**Request:** query  
**API:** GetPortfolios()  
**Payload:**

```
id: Int // optional - specific portfolio ID
type: PortfolioType // optional - enum(custom, imported)
search: String // optional - search term for portfolio title
pageNum: Int // optional - page number for pagination
pageSize: Int // optional - number of items per page
```

**Response:**

```
{
  "data": {
    "GetPortfolios": {
      "portfolios": [
        {
          "id": 1,
          "title": "My Custom Portfolio",
          "type": "custom",
          "walletAddress": null,
          "blockChain": null,
          "description": "My personal investment portfolio",
          "walletId": 123,
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        },
        {
          "id": 2,
          "title": "Imported Wallet",
          "type": "imported",
          "walletAddress": "0x1234567890abcdef",
          "blockChain": "ETHEREUM",
          "description": "Imported from MetaMask",
          "walletId": 124,
          "createdAt": "2025-01-16T14:20:00.000Z",
          "updatedAt": "2025-01-16T14:20:00.000Z"
        }
      ]
    }
  }
}
```

### Update Portfolio

**Purpose:** Update an existing portfolio's title and description.  
**Request:** mutation  
**API:** UpdatePortfolio()  
**Payload:**

```
id: Int! // required - portfolio ID
title: String // optional - new title, max 50 characters
description: String // optional - new description, max 500 characters
```

**Response:**

```
{
  "data": {
    "UpdatePortfolio": {
      "id": 1,
      "title": "Updated Portfolio Title",
      "type": "custom",
      "walletAddress": null,
      "blockChain": null,
      "description": "Updated portfolio description",
      "walletId": 123,
      "createdAt": "2025-01-15T10:30:00.000Z",
      "updatedAt": "2025-01-15T11:45:00.000Z"
    }
  }
}
```

### Delete Portfolio

**Purpose:** Delete a portfolio and all its associated assets and transactions.  
**Request:** mutation  
**API:** DeletePortfolio()  
**Payload:**

```
id: Int! // required - portfolio ID
```

**Response:**

```
{
  "data": {
    "message": "Portfolio deleted successfully"
  }
}
```

**⚠️ Important:** When a portfolio is deleted, the system automatically performs cascading deletes:
- All portfolio assets associated with the deleted portfolio are removed
- All transactions associated with those portfolio assets are also deleted
- This ensures data integrity and prevents orphaned records

## Portfolio Assets Management

### Create Portfolio Asset

**Purpose:** Add a token asset to a portfolio.  
**Request:** mutation  
**API:** CreatePortfolioAsset()  
**Payload:**

```
tokenMetadataId: Int! // required - token metadata ID
portfolioId: Int! // required - portfolio ID
```

**Response:**

```
{
  "data": {
    "CreatePortfolioAsset": {
      "id": 1,
      "tokenMetadataId": {
        "id": 100,
        "name": "Ethereum",
        "symbol": "ETH",
        "maxSupply": 120000000,
        "totalSupply": 120000000,
        "circulatingSupply": 120000000,
        "price": "2500.50",
        "volume24H": 15000000000,
        "percentChange1H": 2.5,
        "percentChange24H": -1.2,
        "percentChange7D": 5.8,
        "percentChange30D": 12.3,
        "percentChange60D": 25.7,
        "percentChange90D": 45.2,
        "marketCap": 300000000000,
        "createdAt": "2025-01-01T00:00:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z"
      },
      "portfolioId": {
        "id": 1,
        "title": "My Custom Portfolio",
        "type": "custom",
        "walletAddress": null,
        "blockChain": null,
        "description": "My personal investment portfolio",
        "walletId": 123,
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z"
      },
      "createdAt": "2025-01-15T10:30:00.000Z",
      "updatedAt": "2025-01-15T10:30:00.000Z"
    }
  }
}
```

### Get Portfolio Assets

**Purpose:** Retrieve portfolio assets with optional filtering.  
**Request:** query  
**API:** GetPortfolioAssets()  
**Payload:**

```
portfolioId: Int // optional - filter by portfolio ID
tokenMetadataId: Int // optional - filter by token metadata ID
```

**Response:**

```
{
  "data": {
    "GetPortfolioAssets": [
      {
        "id": 1,
        "tokenMetadataId": {
          "id": 100,
          "name": "Ethereum",
          "symbol": "ETH",
          "maxSupply": 120000000,
          "totalSupply": 120000000,
          "circulatingSupply": 120000000,
          "price": "2500.50",
          "volume24H": 15000000000,
          "percentChange1H": 2.5,
          "percentChange24H": -1.2,
          "percentChange7D": 5.8,
          "percentChange30D": 12.3,
          "percentChange60D": 25.7,
          "percentChange90D": 45.2,
          "marketCap": 300000000000,
          "createdAt": "2025-01-01T00:00:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        },
        "portfolioId": {
          "id": 1,
          "title": "My Custom Portfolio",
          "type": "custom",
          "walletAddress": null,
          "blockChain": null,
          "description": "My personal investment portfolio",
          "walletId": 123,
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        },
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z"
      }
    ]
  }
}
```
### Delete Portfolio Asset

**Purpose:** Remove a token asset from a portfolio.  
**Request:** mutation  
**API:** DeletePortfolioAsset()  
**Payload:**

```
id: Int! // required - portfolio asset ID
```

**Response:**

```
{
  "data": {
    "message": "Portfolio asset deleted successfully"
  }
}
```

**⚠️ Important:** When a portfolio asset is deleted, the system automatically performs cascading deletes:
- All transactions associated with the deleted portfolio asset are automatically removed
- This ensures that no orphaned transaction records remain in the database

## Portfolio Transactions Management

### Create Portfolio Transaction

**Purpose:** Record a new transaction for a portfolio asset.  
**Request:** mutation  
**API:** CreatePortfolioTransaction()  
**Payload:**

```
portfolioAssetId: Int! // required - portfolio asset ID
quantity: Float! // required - transaction quantity
price: Float! // required for buy/sell transactions
transactionDateTime: String! // required - ISO date string
transactionAction: TransactionAction! // required - enum(buy, sell, transfer_in, transfer_out)
fees: Float // optional - transaction fees
notes: String // optional - transaction notes, max 500 characters
tag: TransactionTag // optional - enum(sent, received, transfer, swap, gas_fee)
```

**Response:**

```
{
  "data": {
    "CreatePortfolioTransaction": {
      "id": 1,
      "price": 2500.50,
      "quantity": 2.5,
      "transactionDateTime": "2025-01-15T10:30:00.000Z",
      "transactionAction": "buy",
      "transactionMode": "manual",
      "fees": 15.25,
      "notes": "Bought ETH during dip",
      "blockChain": "ETHEREUM",
      "txHash": "0x1234567890abcdef",
      "tag": "swap",
      "isActive": true,
      "createdAt": "2025-01-15T10:30:00.000Z",
      "updatedAt": "2025-01-15T10:30:00.000Z",
      "portfolioAssetId": {
        "id": 1,
        "tokenMetadataId": {
          "id": 100,
          "name": "Ethereum",
          "symbol": "ETH",
          "maxSupply": 120000000,
          "totalSupply": 120000000,
          "circulatingSupply": 120000000,
          "price": "2500.50",
          "volume24H": 15000000000,
          "percentChange1H": 2.5,
          "percentChange24H": -1.2,
          "percentChange7D": 5.8,
          "percentChange30D": 12.3,
          "percentChange60D": 25.7,
          "percentChange90D": 45.2,
          "marketCap": 300000000000,
          "createdAt": "2025-01-01T00:00:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        },
        "portfolioId": {
          "id": 1,
          "title": "My Custom Portfolio",
          "type": "custom",
          "walletAddress": null,
          "blockChain": null,
          "description": "My personal investment portfolio",
          "walletId": 123,
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        },
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z"
      }
    }
  }
}
```

### Get Portfolio Transactions

**Purpose:** Retrieve portfolio transactions with optional filtering.  
**Request:** query  
**API:** GetPortfolioTransactions()  
**Payload:**

```
portfolioId: Int // optional - filter by portfolio ID
portfolioAssetId: Int // optional - filter by portfolio asset ID
transactionAction: TransactionAction // optional - enum(buy, sell, transfer_in, transfer_out)
tag: TransactionTag // optional - enum(sent, received, transfer, swap, gas_fee)
isActive: Boolean // optional - filter by active status
startDate: String // optional - filter transactions from this date (ISO string)
endDate: String // optional - filter transactions until this date (ISO string)
```

**Response:**

```
{
  "data": {
    "GetPortfolioTransactions": [
      {
        "id": 1,
        "price": 2500.50,
        "quantity": 2.5,
        "transactionDateTime": "2025-01-15T10:30:00.000Z",
        "transactionAction": "buy",
        "transactionMode": "manual",
        "fees": 15.25,
        "notes": "Bought ETH during dip",
        "blockChain": "ETHEREUM",
        "txHash": "0x1234567890abcdef",
        "tag": "swap",
        "isActive": true,
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z",
        "portfolioAssetId": {
          "id": 1,
          "tokenMetadataId": {
            "id": 100,
            "name": "Ethereum",
            "symbol": "ETH",
            "maxSupply": 120000000,
            "totalSupply": 120000000,
            "circulatingSupply": 120000000,
            "price": "2500.50",
            "volume24H": 15000000000,
            "percentChange1H": 2.5,
            "percentChange24H": -1.2,
            "percentChange7D": 5.8,
            "percentChange30D": 12.3,
            "percentChange60D": 25.7,
            "percentChange90D": 45.2,
            "marketCap": 300000000000,
            "createdAt": "2025-01-01T00:00:00.000Z",
            "updatedAt": "2025-01-15T10:30:00.000Z"
          },
          "portfolioId": {
            "id": 1,
            "title": "My Custom Portfolio",
            "type": "custom",
            "walletAddress": null,
            "blockChain": null,
            "description": "My personal investment portfolio",
            "walletId": 123,
            "createdAt": "2025-01-15T10:30:00.000Z",
            "updatedAt": "2025-01-15T10:30:00.000Z"
          },
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        }
      }
    ]
  }
}
```

### Update Portfolio Transaction

**Purpose:** Update an existing portfolio transaction.  
**Request:** mutation  
**API:** UpdatePortfolioTransaction()  
**Payload:**

```
id: Int! // required - transaction ID
price: Float // optional - new price
quantity: Float // optional - new quantity
transactionDateTime: String // optional - new transaction date (ISO string)
transactionAction: TransactionAction // optional - enum(buy, sell, transfer_in, transfer_out)
fees: Float // optional - new fees
notes: String // optional - new notes, max 500 characters
tag: TransactionTag // optional - enum(sent, received, transfer, swap, gas_fee)
isActive: Boolean // optional - new active status
```

**Response:**

```
{
  "data": {
    "UpdatePortfolioTransaction": {
      "id": 1,
      "price": 2600.00,
      "quantity": 2.5,
      "transactionDateTime": "2025-01-15T10:30:00.000Z",
      "transactionAction": "buy",
      "transactionMode": "manual",
      "fees": 20.00,
      "notes": "Updated transaction notes",
      "blockChain": "ETHEREUM",
      "txHash": "0x1234567890abcdef",
      "tag": "swap",
      "isActive": true,
      "createdAt": "2025-01-15T10:30:00.000Z",
      "updatedAt": "2025-01-15T11:45:00.000Z",
      "portfolioAssetId": {
        "id": 1,
        "tokenMetadataId": {
          "id": 100,
          "name": "Ethereum",
          "symbol": "ETH",
          "maxSupply": 120000000,
          "totalSupply": 120000000,
          "circulatingSupply": 120000000,
          "price": "2500.50",
          "volume24H": 15000000000,
          "percentChange1H": 2.5,
          "percentChange24H": -1.2,
          "percentChange7D": 5.8,
          "percentChange30D": 12.3,
          "percentChange60D": 25.7,
          "percentChange90D": 45.2,
          "marketCap": 300000000000,
          "createdAt": "2025-01-01T00:00:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        },
        "portfolioId": {
          "id": 1,
          "title": "My Custom Portfolio",
          "type": "custom",
          "walletAddress": null,
          "blockChain": null,
          "description": "My personal investment portfolio",
          "walletId": 123,
          "createdAt": "2025-01-15T10:30:00.000Z",
          "updatedAt": "2025-01-15T10:30:00.000Z"
        },
        "createdAt": "2025-01-15T10:30:00.000Z",
        "updatedAt": "2025-01-15T10:30:00.000Z"
      }
    }
  }
}
```

### Delete Portfolio Transaction

**Purpose:** Delete a portfolio transaction.  
**Request:** mutation  
**API:** DeletePortfolioTransaction()  
**Payload:**

```
id: Int! // required - transaction ID
```

**Response:**

```
{
  "data": {
    "DeletePortfolioTransaction": "Portfolio transaction deleted successfully"
  }
}
```

**For more detail please visit** GRAPHQL-PLAYGROUND

# Data Integrity & Cascading Deletes

The portfolio system implements strict data integrity rules to prevent orphaned records:

## Portfolio Deletion
When a portfolio is deleted:
- ✅ All portfolio assets associated with the portfolio are automatically deleted
- ✅ All transactions associated with those portfolio assets are automatically deleted
- ✅ This ensures complete cleanup and prevents orphaned records

## Portfolio Asset Deletion
When a portfolio asset is deleted:
- ✅ All transactions associated with the portfolio asset are automatically deleted
- ✅ This maintains referential integrity in the database

## Transaction Deletion
When a portfolio transaction is deleted:
- ✅ Only the specific transaction is removed
- ✅ No cascading effects on other records

# Enums Reference

## PortfolioType
- `custom` - User-created portfolio
- `imported` - Portfolio imported from wallet address

## Blockchain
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

## TransactionAction
- `buy` - Purchase transaction
- `sell` - Sale transaction
- `transfer_in` - Incoming transfer
- `transfer_out` - Outgoing transfer

## TransactionMode
- `manual` - Manually entered transaction
- `automatic` - Automatically imported transaction

## TransactionTag
- `sent` - Sent transaction
- `received` - Received transaction
- `transfer` - Transfer transaction
- `swap` - Swap transaction
- `gas_fee` - Gas fee transaction