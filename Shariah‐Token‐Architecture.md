# System Architecture Overview for shariah tokens.         
Coin Manager acts as the source of truth for Shariah-compliant tokens.
Any admin action (add, update, review, enable/disable) triggers a synchronization call to Sahal BE.
Sahal BE updates its supported tokens list accordingly.     
Additionally, a nightly cron job ensures data consistency by re-syncing all tokens.
Only approved and Sahal-enabled tokens are considered valid for wallet usage.  

1️⃣ **Coin Manager**

**Core Responsibilities**

* Maintain a unique registry of Shariah-compliant tokens

* Manage token lifecycle (creation, update, review, approval, rejection)

* **Store and manage:**

    * Token metadata (name, symbol, logo, etc.)

    * Blockchain-specific configurations

    * Shariah compliance review status

    * Sahal wallet enable/disable status

* Maintain token metrics via scheduled cron jobs

**Token Governance Flow**

Each token goes through a governance process:

* Token creation

* Metadata verification

* Shariah review

* Approval or rejection

* Enable/disable for Sahal wallet usage

**Background Processing**

* Coin Manager runs scheduled cron jobs to:

* Update token metrics

* Refresh metadata

* Maintain data integrity

* Ensure pricing and related information remain accurate


2️⃣ **Sahal BE**

Sahal BE is responsible for managing supported tokens across all blockchains within the Sahal ecosystem.

**Core Responsibilities**

* Store supported tokens per blockchain

* Maintain blockchain-level configurations

* Handle wallet-level token enablement

* Consume Shariah token data from Coin Manager

 
**Synchronization Principle**

Whenever a token is:

* Added

* Updated

* Approved/Rejected

* Enabled/Disabled for Sahal

Coin Manager triggers a synchronization mechanism to update Sahal BE accordingly.

Additionally, a scheduled cron job runs every midnight to ensure data consistency and synchronization between both systems.

## **Admin Endpoints(coin manager)**.   
 
We have multiple administrative roles with clearly defined permissions:

* Super Admin: Has full access to all APIs, including adding, updating, and managing tokens, as well as performing any system-level changes.

* Shariah Admin: Responsible for reviewing tokens and updating their Shariah compliance status.  

### Get Token Metadata      
**Note:** For token metadata, we only pass the **coinGeckoId** or token **symbol** from the Admin Portal. Sahal BE then retrieves the complete token metadata (such as name, logo, market data, and other relevant details) directly from the corresponding external provider based on the provided identifier.     
**Request:** mutation     
**API:** GetTokenMetadataByCoinGecko()   
**Example Request:**     
```json
query{GetTokenMetadataByCoinGecko(symbol:"ZOOM"){
  coinGeckoId
  name
  symbol
  logoURI
  marketCapRank
  circulatingSupply
  totalSupply
  totalVolume
  maxSupply
  price
}}
```
**Response:**    
```json
{
  "data": {
    "GetTokenMetadataByCoinGecko": {
      "coinGeckoId": "coinzoom-token",
      "name": "CoinZoom",
      "symbol": "ZOOM",
      "logoURI": "https://coin-images.coingecko.com/coins/images/15060/large/Coinzoom.png?1696514718",
      "marketCapRank": 1324,
      "circulatingSupply": 402601512.3304,
      "totalSupply": 600000000,
      "totalVolume": 23949,
      "maxSupply": null,
      "price": 0.0188451
    }
  }
}
```

### Get Token Decimals     
**Note:** This will be used when an admin adds Sahal-supported chains through the Admin Portal. During this process, the relevant blockchain details (such as chain ID, contract address, and network configuration) will be captured from the Shariah token and related enums. However, since decimals are not stored there, we will consume the dedicated endpoint to fetch token decimals dynamically based on the contract address and selected blockchain.    
**Request:** mutation     
**API:** TokenDecimalsByAddr()   
**Example Request:**     
```
query{TokenDecimalsByAddr(address:"0x559abc72c6f18eea58a8e963e483c921c47d39d3",blockChain:60)}
```
**Response:**    
```json
{
  "data": {
    "TokenDecimalsByAddr": 18
  }
}
```

### Add New Shariah Token   
**Note:** Ensure that all blockchain details (including address, decimals, chainId, etc.) are included in the sahalSupportedChains object so they can be correctly added to Sahal BE. Any missing blockchain information in this object will result in the token being treated as a custom token.

* Admin can add and manage shariah token manually.      
**Request:** mutation     
**API:** AddNewShariahToken()   
**Example Request:**     
```json
mutation{AddNewShariahToken(args:{coinGeckoId:"coinzoom-token",reviewStatus:"PENDING",symbol:"CoinZoom",name:"CoinZoom",isEnabledForSahal:false,logoURI:"https://bitcoinworld.co.in/wp-content/uploads/woo-token-burn-proposal-passes-803x600.jpg",
  sahalSupportedChains:[
 {
    address: "0x69cf3091c91eb72db05e45c76e58225177dea742",
    chainId: 60,
    decimals: 18,
    screeningDiscount: 0,
    enabledForScreening: false,
    isEnabledForMrhbStore: false
  }
]}){
  id
  cmcId
  name
  symbol
  unit
  cmcRank
  coinGeckoId
  numMarketPairs
  circulatingSupply
  circulatingSupply
  totalSupply
  maxSupply
  category
  description
  logoURI
  website
  twitter
  explorer
  technicalDoc
  blockchains
  sourceCode
  reviewStatus
  shariahComments
  isEnabledForSahal
  sahalSupportedChains
  isEnabledForCommodity
  commoditySupportedChains
  isCommodityToken
  isStableToken
  isDefaultEnabledInSahal
  priceFeedAddress
  heartBeat
  heartBeat
  socials
  approvedAt
  createdAt
}}
```
**Response:**    
```json
{
  "data": {
    "AddNewShariahToken": [
      {
        "id": 3366,
        "cmcId": null,
        "name": "coinzoom",
        "symbol": "coinzoom",
        "unit": null,
        "cmcRank": null,
        "coinGeckoId": "coinzoom-token",
        "numMarketPairs": null,
        "circulatingSupply": null,
        "totalSupply": null,
        "maxSupply": null,
        "category": "token",
        "description": null,
        "logoURI": "https://bitcoinworld.co.in/wp-content/uploads/woo-token-burn-proposal-passes-803x600.jpg",
        "website": null,
        "twitter": null,
        "explorer": null,
        "technicalDoc": null,
        "blockchains": null,
        "sourceCode": null,
        "reviewStatus": "PENDING",
        "shariahComments": null,
        "isEnabledForSahal": false,
        "sahalSupportedChains": [
          {
            "chainId": 60,
            "address": "0x69cf3091c91eb72db05e45c76e58225177dea742",
            "decimals": 18,
            "isEnabledForMrhbStore": false,
            "enabledForScreening": false,
            "screeningDiscount": 0
          }
        ],
        "isEnabledForCommodity": false,
        "commoditySupportedChains": null,
        "isCommodityToken": false,
        "isStableToken": false,
        "isDefaultEnabledInSahal": false,
        "priceFeedAddress": null,
        "heartBeat": null,
        "socials": null,
        "approvedAt": null,
        "createdAt": "1772441525072"
      }
    ]
  }
}
```

### Update Shariah Token   
**Note:**
* Super admin can update everything like status, symbol, name and all other metadata.  
* Ensure that all blockchain details (including address, decimals, chainId, etc.) are included in the sahalSupportedChains object so they can be correctly added to Sahal BE. Any missing blockchain information in this object will result in the token being treated as a custom token.      
**Request:** mutation     
**API:** UpdateShariahToken()   
**Example Request:**     
```json
mutation{UpdateShariahToken(args:{id:3366, symbol: "ZOOM"}){
  id
  cmcId
  name
  symbol
  unit
  cmcRank
  coinGeckoId
  numMarketPairs
  circulatingSupply
  circulatingSupply
  totalSupply
  maxSupply
  category
  description
  logoURI
  website
  twitter
  explorer
  technicalDoc
  blockchains
  sourceCode
  reviewStatus
  shariahComments
  isEnabledForSahal
  sahalSupportedChains
  isEnabledForCommodity
  commoditySupportedChains
  isCommodityToken
  isStableToken
  isDefaultEnabledInSahal
  priceFeedAddress
  heartBeat
  heartBeat
  socials
  approvedAt
  createdAt
}}
```
**Response:**    
```json
{
  "data": {
    "UpdateShariahToken": {
      "id": 3366,
      "cmcId": null,
      "name": "coinzoom",
      "symbol": "zoom",
      "unit": null,
      "cmcRank": null,
      "coinGeckoId": "coinzoom-token",
      "numMarketPairs": null,
      "circulatingSupply": null,
      "totalSupply": null,
      "maxSupply": null,
      "category": "token",
      "description": null,
      "logoURI": "https://bitcoinworld.co.in/wp-content/uploads/woo-token-burn-proposal-passes-803x600.jpg",
      "website": null,
      "twitter": null,
      "explorer": null,
      "technicalDoc": null,
      "blockchains": null,
      "sourceCode": null,
      "reviewStatus": "PENDING",
      "shariahComments": null,
      "isEnabledForSahal": false,
      "sahalSupportedChains": [
        {
          "address": "0x69cf3091c91eb72db05e45c76e58225177dea742",
          "chainId": 60,
          "decimals": 18,
          "screeningDiscount": 0,
          "enabledForScreening": false,
          "isEnabledForMrhbStore": false
        }
      ],
      "isEnabledForCommodity": false,
      "commoditySupportedChains": null,
      "isCommodityToken": false,
      "isStableToken": false,
      "isDefaultEnabledInSahal": false,
      "priceFeedAddress": null,
      "heartBeat": null,
      "socials": null,
      "approvedAt": null,
      "createdAt": "1772441525072"
    }
  }
}
```

### Enable/Disable Toggle For Sahal                     
**Request:** mutation     
**API:** ToggleSahalWalletStatus()   
**Example Request:**     
```json
mutation{ToggleSahalWalletStatus(id:3366){
  id
  cmcId
  name
  symbol
  unit
  cmcRank
  coinGeckoId
  numMarketPairs
  circulatingSupply
  circulatingSupply
  totalSupply
  maxSupply
  category
  description
  logoURI
  website
  twitter
  explorer
  technicalDoc
  blockchains
  sourceCode
  reviewStatus
  shariahComments
  isEnabledForSahal
  sahalSupportedChains
  isEnabledForCommodity
  commoditySupportedChains
  isCommodityToken
  isStableToken
  isDefaultEnabledInSahal
  priceFeedAddress
  heartBeat
  heartBeat
  socials
  approvedAt
  createdAt
}}
```
**Response:**    
```json
{
  "data": {
    "ToggleSahalWalletStatus": {
      "id": 3366,
      "cmcId": null,
      "name": "coinzoom",
      "symbol": "zoom",
      "unit": null,
      "cmcRank": null,
      "coinGeckoId": "coinzoom-token",
      "numMarketPairs": null,
      "circulatingSupply": null,
      "totalSupply": null,
      "maxSupply": null,
      "category": "token",
      "description": null,
      "logoURI": "https://bitcoinworld.co.in/wp-content/uploads/woo-token-burn-proposal-passes-803x600.jpg",
      "website": null,
      "twitter": null,
      "explorer": null,
      "technicalDoc": null,
      "blockchains": null,
      "sourceCode": null,
      "reviewStatus": "APPROVED",
      "shariahComments": null,
      "isEnabledForSahal": true,
      "sahalSupportedChains": [
        {
          "address": "0x69cf3091c91eb72db05e45c76e58225177dea742",
          "chainId": 60,
          "decimals": 18,
          "screeningDiscount": 0,
          "enabledForScreening": false,
          "isEnabledForMrhbStore": false
        }
      ],
      "isEnabledForCommodity": false,
      "commoditySupportedChains": null,
      "isCommodityToken": false,
      "isStableToken": false,
      "isDefaultEnabledInSahal": false,
      "priceFeedAddress": null,
      "heartBeat": null,
      "socials": null,
      "approvedAt": "1772442136991",
      "createdAt": "1772441525072"
    }
  }
}
```

### Review Shariah Token   
**Note:** Super admin and Shariah admin can review and update token status.              
**Request:** mutation     
**API:** ReviewShariahToken()   
**Example Request:**     
```json
mutation{ReviewShariahToken(tokenId:3366, status: "APPROVED"){
  id
  cmcId
  name
  symbol
  unit
  cmcRank
  coinGeckoId
  numMarketPairs
  circulatingSupply
  circulatingSupply
  totalSupply
  maxSupply
  category
  description
  logoURI
  website
  twitter
  explorer
  technicalDoc
  blockchains
  sourceCode
  reviewStatus
  shariahComments
  isEnabledForSahal
  sahalSupportedChains
  isEnabledForCommodity
  commoditySupportedChains
  isCommodityToken
  isStableToken
  isDefaultEnabledInSahal
  priceFeedAddress
  heartBeat
  heartBeat
  socials
  approvedAt
  createdAt
}}
```
**Response:**    
```json
{
  "data": {
    "ReviewShariahToken": {
      "id": 3366,
      "cmcId": null,
      "name": "coinzoom",
      "symbol": "zoom",
      "unit": null,
      "cmcRank": null,
      "coinGeckoId": "coinzoom-token",
      "numMarketPairs": null,
      "circulatingSupply": null,
      "totalSupply": null,
      "maxSupply": null,
      "category": "token",
      "description": null,
      "logoURI": "https://bitcoinworld.co.in/wp-content/uploads/woo-token-burn-proposal-passes-803x600.jpg",
      "website": null,
      "twitter": null,
      "explorer": null,
      "technicalDoc": null,
      "blockchains": null,
      "sourceCode": null,
      "reviewStatus": "APPROVED",
      "shariahComments": null,
      "isEnabledForSahal": false,
      "sahalSupportedChains": [
        {
          "address": "0x69cf3091c91eb72db05e45c76e58225177dea742",
          "chainId": 60,
          "decimals": 18,
          "screeningDiscount": 0,
          "enabledForScreening": false,
          "isEnabledForMrhbStore": false
        }
      ],
      "isEnabledForCommodity": false,
      "commoditySupportedChains": null,
      "isCommodityToken": false,
      "isStableToken": false,
      "isDefaultEnabledInSahal": false,
      "priceFeedAddress": null,
      "heartBeat": null,
      "socials": null,
      "approvedAt": "1772442136991",
      "createdAt": "1772441525072"
    }
  }
}
```

-------------------------------------------------------------

## **Admin Endpoints(sahal BE)**.      
### Update Supported tokens.    
**Note:** The complete Shariah token object will be passed as the payload, and Sahal BE will extract and process only the required data accordingly.     
**API:** {{baseUrl}}/supported/tokens       
**Type:** POST        
**Payload Example:**      
```json
[
 {
      "id": 3366,
      "cmcId": null,
      "name": "coinzoom",
      "symbol": "zoom",
      "unit": null,
      "cmcRank": null,
      "coinGeckoId": "coinzoom-token",
      "numMarketPairs": null,
      "circulatingSupply": null,
      "totalSupply": null,
      "maxSupply": null,
      "category": "token",
      "description": null,
      "logoURI": "https://bitcoinworld.co.in/wp-content/uploads/woo-token-burn-proposal-passes-803x600.jpg",
      "website": null,
      "twitter": null,
      "explorer": null,
      "technicalDoc": null,
      "blockchains": null,
      "sourceCode": null,
      "reviewStatus": "APPROVED",
      "shariahComments": null,
      "isEnabledForSahal": true,
      "sahalSupportedChains": [
        {
          "address": "0x69cf3091c91eb72db05e45c76e58225177dea742",
          "chainId": 60,
          "decimals": 18,
          "screeningDiscount": 0,
          "enabledForScreening": false,
          "isEnabledForMrhbStore": false
        }
      ],
      "isEnabledForCommodity": false,
      "commoditySupportedChains": null,
      "isCommodityToken": false,
      "isStableToken": false,
      "isDefaultEnabledInSahal": false,
      "priceFeedAddress": null,
      "heartBeat": null,
      "socials": null,
      "approvedAt": "1772442136991",
      "createdAt": "1772441525072"
    }
]
```

**Response:**
```json
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

All administrative actions impacting token state may trigger synchronization with Sahal BE.