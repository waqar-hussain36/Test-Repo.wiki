This document outlines the integration process for the Add Custom Token feature. This functionality enables users to:     
* Fetch token information using a token's contract address and blockchain (chainId).
* Add a custom token to their wallet, which will then be associated specifically with their wallet address.    
   
# GraphQL APIs   
## Fetch Token Info    
**Purpose:** Retrieve detailed information about a token using its contract address and chainId.   
**Request:** query   
**API:** GetTokenInfo()    
**Payload:**  
```
tokenAddress: string // required
blockChain: enum // required and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501)
```
**Response:**
```
{
  "data": {
    "GetTokenInfo": {
      "name": "vector smart gas",
      "symbol": "vsg",
      "logoURI": "https://coin-images.coingecko.com/coins/images/35275/small/vsg.png?1736543006",
      "decimals": 18,
      "blockChain": 60,
      "tokenAddress": "0x58aea10748a00d1781d6651f9d78a414ea32ca46",
      "price": "0.00001627"
    }
  }
}
```
## Add Custom Token   
**Purpose:** Add a custom token to a user's wallet, enabling it for that specific wallet.    
**Request:** mutation   
**API:** AddCustomToken()    
**Payload:**  
```
tokenAddress: string // required
blockChain: enum // required and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501)
walletAddress: string // required
```
**Response:**
```
{
  "data": {
    "AddCustomToken": {
      "id": 500,
      "name": "vector smart gas",
      "symbol": "vsg",
      "blockChain": 60,
      "decimals": 18,
      "logoURI": "https://coin-images.coingecko.com/coins/images/35275/small/vsg.png?1736543006",
      "address": "0x58aea10748a00d1781d6651f9d78a414ea32ca46",
      "isSystemToken": true,
      "isNativeToken": false,
      "isEnabled": true,
      "isStableToken": false,
      "isDefaultEnabled": false,
      "shariahTokenId": 2755,
      "chainId": 11155111,
      "isCustomToken": false,
      "createdAt": "2025-05-22T11:01:55.996Z",
      "updatedAt": "2025-05-22T11:01:55.996Z"
    }
  }
}
```
**For more detail please visit** [GRAPHQL-PLAYGROUND](https://shariah-staging.mrhb.network/graphql)

# Rest APIs   
## Get User Custom Tokens      
**Purpose:** The User Custom Token endpoint is designed to manage tokens added manually by users, with conditional visibility based on whether the token is supported system-wide.     
**Behavior Rules:**
* When a user adds a custom token, it is listed under User Custom Tokens only if the token is not already supported by the system.
* If the token is already a system-supported token, it will not appear in the user's custom token list.
* If a token that was previously a user custom token becomes system-supported (e.g., added to the system token registry), it will be automatically removed from the user's custom token list.   
  
**API:** {{baseUrl}}/user/token/custom    
**Type:** GET     
**Payload:**  
```
blockChain: enum // optional and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501)
walletAddresses:// required, example: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....], Possible values for chainType enums are (evm, svm, btc)
pageSize: number // optional, defaults = 10
pageNumber: number // optional, defaults = 0
```
**Response:**
```
{
    "message": "User custom tokens",
    "data": {
        "userCustomTokens": [
            {
                "id": 499,
                "name": "usdc",
                "symbol": "usdc",
                "unit": null,
                "blockchain": "60",
                "erctype": null,
                "decimals": 9,
                "logouri": null,
                "address": "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48",
                "issystemtoken": false,
                "isnativetoken": false,
                "isenabled": true,
                "iscommoditytoken": false,
                "isstabletoken": false,
                "isdefaultenabled": false,
                "ismoonpayenabled": false,
                "shariahtokenid": 894,
                "disabledate": null,
                "chainid": "11155111",
                "enabledforreloadly": false,
                "enabledformpower": false,
                "isenabledformrhbstore": false,
                "changenowsupported": false,
                "enabledforscreening": false,
                "screeningdiscount": 0,
                "iscustomtoken": true,
                "createdat": "2025-05-20T10:12:58.049Z",
                "updatedat": "2025-05-20T10:12:58.049Z"
            },
            ................................
        ]
    },
    "status": 200
}
```
**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api)
