**TON (TVM) Blockchain Integration**      

We are expanding our platform's multi-chain capabilities with upcoming support for the **TON blockchain**, powered by the **TON Virtual Machine (TVM)**. This integration reflects our ongoing commitment to supporting a wide range of blockchain ecosystems and enabling interoperability across decentralized networks.      

**Our platform currently supports:**    

* **SVM-based** chains such as **Solana**

* **EVM-compatible** chains including Ethereum, BNB Smart Chain, Polygon, and Avalanche........

* **Bitcoin (BTC)**

With the upcoming integration of **TON**, we are enhancing our platform’s interoperability and expanding support for the growing ecosystem of decentralized blockchains.    

**Note:** For detailed API specifications and technical references, please refer to the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api).     

These are the endpoints that need to be updated on the frontend to support the TON blockchain.         

# Sahal BE Changes   
A detailed module-wise document about Sahal BE development and integration for the TON chain.    
## Supported Addresses      
### Add public address    
**API:**  
```
{{baseUrl}}/supported/addresses/add
```
**Method:** POST  
**Payload:**  
```
blockChain: enum // required and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607)
address: string // required
example:
{
    "addresses":[
            {
                "blockChain":607,
                "address":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY"
            }
            
        ]
}
```
**Response:**
```
{
    "message": "Address registered for the user",
    "data": {
        "addresses": [
            {
                "blockChain": 607,
                "address": "UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY"
            }
        ]
    },
    "status": 200
}
```  

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Supported%20Registered%20User%20(Wallet)%20Addresses/SupportedAddressesController_addAddress)
   
### Generate ton wallet address    
**API:**  
```
{{baseUrl}}/supported/addresses/ton/generate
```
**Method:** POST  
**Payload:**  
```
encodedPublicKey: string // Required. The base64 or hex-encoded public key to derive the wallet address from.
workchain: number // Optional. The workchain to use for the wallet. Defaults to 0.
bounceable: boolean // Optional. Whether the returned address should be in bounceable format. Defaults to false.
walletVersion: enum // Optional. The TON wallet contract version to use. Defaults to 'V5R1'. Possible enum values: 'V5R1', 'V1R1', 'V1R2', 'V1R3', 'V2R1', 'V2R2', 'V3R1', 'V3R2', 'V4'.
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "walletAddress": "0QDwWxN4IAYh0wL0hC8pVmQ2JE23xTb5rW7fss7oNPZ74rH_"
    },
    "status": 200
}
```  

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Supported%20Registered%20User%20(Wallet)%20Addresses/SupportedAddressesController_generateTonAddress)

## Supported Tokens    
### Get system supported tokens    
**Versioning**
```
When version =1 commodity tokens are also included in the listing
When version =3 commodity and TVM tokens are also included in the listing
```
**API:**  
```
{{baseUrl}}/supported/tokens
```
**Method:** GET  
**Params:**   
```
blockChain: enum // deprecated and will be removed in the next release, Please avoid using this and replace it with 'blockChains' to support multiple chains such as 60, 966, 607.........
blockChains: enum // optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607) e.g... 60,607,...
isNativeToken: boolean // optional
isStableToken: boolean // optional
isMoonPayEnabled: boolean // optional
isCommodityToken: boolean // optional
enabledForMpower: boolean // optional // deprecated and will be removed in the next release
enabledForScreening: boolean // optional
isEnabledForMrhbStore: boolean // optional
changeNowSupported: boolean // optional
version: number // optional
```
**Response:**   
```
{
    "message": "Success",
    "data": {
        "tokens": [
            {
                "id": 57,
                "name": "avalanche",
                "symbol": "avax",
                "unit": null,
                "blockChain": 10009000,
                "ercType": null,
                "decimals": 18,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5805.png",
                "address": "0x0000dead",
                "isNativeToken": true,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": false,
                "isDefaultEnabled": true,
                "isMoonPayEnabled": false,
                "shariahTokenId": 191,
                "disableDate": null,
                "chainId": 43113,
                "enabledForReloadly": true,
                "enabledForMpower": true,
                "isEnabledForMrhbStore": true,
                "changeNowSupported": false,
                "enabledForScreening": false,
                "screeningDiscount": 0,
                "tokenType": "SYSTEM",
                "createdAt": "2022-07-04T13:18:04.610Z",
                "updatedAt": "2025-01-16T08:25:18.289Z",
                "price": 19.20599090729476
            }
        ]
    },
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/supported-token/SupportedTokensController_systemSupportedTokens)

## User   
### Logout   
**API:**  
```
{{baseUrl}}/user/logout
```
**Method:** POST  

* Possible values for **chainType** enums are (evm, svm, btc, tvm)   

**Note:** **Version** and **walletAddresses** will be removed after Minor release.    
**Payload:**     
```
{
    "walletAddresses":["0x235de0c7c2a963dabf4736255866c57ac53bf917"], // required if version !=2 and deprecated and will be removed after minor release
    "version":2, // will be removed after minor release
    // required if version = 2
    "walletAddressInfo":[
        {
            "walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
            "chainType":"tvm"
         },
         ................
    ]
}
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/user/UserController_logout)

## User Token   
### Token enable   
**API:**  
```
{{baseUrl}}/user/token/enable
```
**Method:** POST  
**Payload:**
```
{
    "walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
    "tokenAddress":"EQDtSJyon_pvLOyVFhMkXZi3_VUvl-jCzlA_ye_ZTsVde9fa",
    "blockChain":607
}
```
**Response:**
```
{
    "message": "Token enabled successfully",
    "data": {},
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_enableToken)

### Token bulk enable   
**API:**  
```
{{baseUrl}}/user/token/bulk/enable
```
**Method:** POST  
**Payload:**
```
{
    "tokens":[
        {
            "walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
            "tokenAddress":"EQDtSJyon_pvLOyVFhMkXZi3_VUvl-jCzlA_ye_ZTsVde9fa",
            "blockChain":607
        },
        ...............
    ]
}
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_enableBulkToken)

### Token disable   
**API:**  
```
{{baseUrl}}/user/token/disable
```
**Method:** PUT  
**Payload:**
```
{
    "walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
    "tokenAddress":"EQDtSJyon_pvLOyVFhMkXZi3_VUvl-jCzlA_ye_ZTsVde9fa",
    "blockChain":607
}
```
**Response:**
```
{
    "message": "Token disabled successfully",
    "data": {},
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_disableToken)

### Token favourite toggle     
**API:**  
```
{{baseUrl}}/user/token/favourite
```
**Method:** PUT  
**Payload:**
```
{
    "tokenId":547,
    "walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
    "blockChain":607
}
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_favouriteToken)

### Get user enabled tokens   
**API:**  
```
{{baseUrl}}/user/token
```
**Method:** GET  

* Possible values for **chainType** enums are (evm, svm, btc, tvm)    

**Note:** **Version** and **walletAddress** will be removed after Minor release.    
**Params:**
```
version: number // optional 
walletAddress: string[] // deprecated and currently required if version != 2 
walletAddresses: [{"walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY","chainType":"tvm"},......] // required if version = 2
commodityTokens: boolean //optional
onlyFavourite: boolean //optional
blockChain: enum //optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607)
```
**Response:**
```
{
   {
    "message": "User enable tokens",
    "data": {
        "totalWorthInUsd": 0,
        "userEnabledTokens": [
            {
                "id": 547,
                "name": "ORBIT BRIDGE TON ELYSIA",
                "symbol": "OEL",
                "unit": null,
                "blockChain": 607,
                "ercType": null,
                "decimals": 18,
                "logoURI": "https://raw.githubusercontent.com/orbit-chain/bridge-token-image/main/ton/el.png",
                "address": "EQDtSJyon_pvLOyVFhMkXZi3_VUvl-jCzlA_ye_ZTsVde9fa",
                "isNativeToken": false,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": false,
                "isDefaultEnabled": false,
                "isMoonPayEnabled": false,
                "shariahTokenId": 2897,
                "disableDate": null,
                "chainId": 1000,
                "enabledForReloadly": false,
                "enabledForMpower": false,
                "isEnabledForMrhbStore": false,
                "changeNowSupported": false,
                "enabledForScreening": false,
                "screeningDiscount": 0,
                "tokenType": "CUSTOM",
                "createdAt": "2025-06-12T04:58:34.681Z",
                "updatedAt": "2025-06-12T04:58:34.681Z",
                "graph": [
                    "0.004450317351601553",
                    "0.004427916971546049",
                    "0.0044405834455446555",
                    "0.004424920323559253",
                    "0.004426126611310912",
                    "0.0044341892326949",
                    "0.0044409844406623445"
                ],
                "historicalPrices24h": [
                    [
                        1749720600011,
                        "0.004606655680980542"
                    ],
                    [
                        1749721200005,
                        "0.004616174604532777"
                    ],
                    ........................
                ],
                "price": 0.0044409844406623445,
                "bal": "0",
                "balance": 0,
                "usdValue": 0
            }
        ]
    },
    "status": 200
}
``` 

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_getUserTokens)

### Get user tokens balance  
**API:**  
```
{{baseUrl}}/user/token/balances
```
**Method:** GET  
**Params:**
```
walletAddress: string // required
tokenIds: number // required e.g. 214,217,.......
blockChain: enum //required and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607)

```
**Response:**
```
{
    "message": "Success",
    "data": {
        "tokensBalances": [
            {
                "id": 547,
                "address": "EQDtSJyon_pvLOyVFhMkXZi3_VUvl-jCzlA_ye_ZTsVde9fa",
                "balance": 0,
                "bal": "0"
            }
        ]
    },
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_tokenBalances)

## Get User Custom Tokens      
The User Custom Token endpoint is designed to manage tokens added manually by users, with conditional visibility based on whether the token is supported system-wide.     
**Behavior Rules:**
* When a user adds a custom token, it is listed under User Custom Tokens only if the token is not already supported by the system.
* If the token is already a system-supported token, it will not appear in the user's custom token list.
* If a token that was previously a user custom token becomes system-supported (e.g., added to the system token registry), it will be automatically removed from the user's custom token list.   
* We maintain an enum with the name **tokenType**(CUSTOM,SYSTEM) in the tokens list to identify the token.        
  
**API:** {{baseUrl}}/user/token/custom    
**Type:** GET     
**Payload:**  
```
blockChain: enum // optional and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501,607)
walletAddresses:// required, example: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....], Possible values for chainType enums are (evm, svm, btc, tvm)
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
                "id": 548,
                "name": "tether usdt",
                "symbol": "usdt",
                "unit": null,
                "blockChain": "607",
                "ercType": null,
                "decimals": 6,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                "isNativeToken": false,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": true,
                "isDefaultEnabled": false,
                "isMoonPayEnabled": false,
                "shariahTokenId": 2773,
                "disableDate": null,
                "chainId": 1000,
                "enabledForReloadly": false,
                "enabledForMpower": false,
                "isEnabledForMrhbStore": false,
                "changeNowSupported": false,
                "enabledForScreening": false,
                "screeningDiscount": 0,
                "tokenType": "CUSTOM",
                "createdAt": "2025-06-12T05:09:35.295Z",
                "updatedAt": "2025-06-12T05:09:35.295Z"
            }
        ]
    },
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_getUserCustomTokens)

## Transaction History      
### Insert bulk transactions history         
**API:**  
```
{{baseUrl}}/transaction/history/bulk/insert
```
**Method:** POST  
**Payload:**
```
{
     "insertionSecret": "Z%4fgm24FDPO&2@",
    "bulkTxns": [
        {
            "txHash": "c5911a8ddd923dbecb5a2a584439585f83b6f167489a165354547021b5736394b30bc90353f43d2b677f79b0b1ac7e6d17094c655e9daab1b053b3677713d80e",
            "fromAddr": "UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
            "toAddr": "EQDtSJyon_pvLOyVFhMkXZi3_VUvl-jCzlA_ye_ZTsVde9fa",
            "amount": "9.99999999",
            "tokenId": 547,
            "walletAddress": "UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY"
        },
        { "txHash": "c9f0688f366f212fd47be72c9c399a656b8f11f2a55c48606b9e71fc62850855",
            "fromAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
            "toAddr": "3E8uEvX8bYEuepJ6jBwAegWFJSC9mdghj9Yr8cRozmUT",
            "amount": "9.99999999",
            "tokenId": 214,
            "walletAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
            },
        { "txHash": "c9f0688f366f212fd47be72c9c399a656b8f11f2a55c48606b9e71fc62850855",
            "fromAddr": "0x30aD323136e7Bd732cdbD7662E0bb9ff430C4aFC",
            "toAddr": "0xc9b874cc735793b7DBeC07fBc047E6810cD731c7",
            "amount": "9.99999999",
            "tokenId": 131,
            "walletAddress": "0xc9b874cc735793b7DBeC07fBc047E6810cD731c7"
            },
            ......................
    ]
}
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/transaction-history/TransactionHistoryController_insertBulkTxns)

### Get transactions history         
**API:**  
```
{{baseUrl}}/transaction/history
```
**Method:** GET    
   
* Possible values for **chainType** enums are (evm, svm, btc, tvm)   

**Note:** **version, walletAddress and contactAddresses** are deprecated and will be removed in the next release.     

**Params:**
```
version: number // optional, deprecated and will be removed in the next release. 
walletAddress: string[] // required if version != 2 , deprecated and will be removed in the next release. 
walletAddresses: [{"walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY","chainType":"tvm"},.....]  // required if version = 2
contactAddresses: string[] // optional, deprecated and will be removed in the next release. 
contactAddressesInfo: [{"walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY","chainType":"tvm"},......] // optional
tokenSymbol: string // optional
tokenaddress: string // optional, deprecated, and will be removed in the next release
tokenAddr: {} // optional e.g {"tokenAddress":"EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs","chainType":"tvm"}
poolAddress: string // optional
blockChain: enum // optional and possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501, 607)
chainIds: enum // optional and possible enums are (11155111, 97, 80002, 43113, 338, 4002, 421614, 420, 102, 1000 0, 1, 56, 137, 43114, 25, 250, 42161, 10, 101, 1001)
transferType: enum // optional and possible enums are (INCOMING,OUTGOING)
getAllPoolsHistory: boolean // optional
formatted: boolean // optional
fromDate: Date // optional
toDate: Date // optional
pageNumber: number // optional
pageSize: number // optional
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "history": [
            {
                "id": 44241,
                "toAddr": "0QDtuj_a-ziAVHDFlRrg-KKTWmyUWduSYRyb_NlHXA6fNcCN",
                "fromAddr": "UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
                "amount": "9.99999999",
                "status": "PENDING",
                "txHash": "c5911a8ddd923dbecb5a2a584439585f83b6f167489a165354547021b5736394b30bc90353f43d2b677f79b0b1ac7e6d17094c655e9daab1b053b3677713d80e",
                "timestamp": "1749801375",
                "blockChain": 607,
                "chainId": 1000,
                "blockNum": 0,
                "tokenAddress": "EQDtSJyon_pvLOyVFhMkXZi3_VUvl-jCzlA_ye_ZTsVde9fa",
                "symbol": "OEL",
                "createdAt": "2025-06-13T02:56:21.430Z",
                "tokenIcon": "https://raw.githubusercontent.com/orbit-chain/bridge-token-image/main/ton/el.png",
                "unit": null,
                "letsExcSwapId": null,
                "swapId": null,
                "confirmations": null,
                "gasFee": null,
                "type": "TRANSFER",
                "protocol": null,
                "gasFeeTokenId": null
            }
        ]
    },
    "status": 200
}
```      

## Swap     
We support token swapping on the TON blockchain using both ChangeNOW and STON.fi:     

**ChangeNOW** is used for cross-chain swaps involving TON, as well as same-chain swaps for supported assets.     

**STON.fi** is used exclusively for same-chain swaps within the TON ecosystem, providing deep liquidity and optimal rates for Jetton-to-Jetton or Jetton-to-TON swaps.  

### Get routes    
**toAddress** will be required in the case of cross-ecosystem swap like:     
* TVM <-> SVM
* TVM <-> BTC
* TVM <-> EVM
     
**API:**     
```
{{baseUrl}}/swap/quote
```
**Method:** GET   
**Params:**   
```
fromToken: number // required token id
toToken: number // required token id
fromAddress: string //required
toAddress: string // optional and will be required in the case of cross-ecosystem
amount : number // required
slippage : number // optional and default will be 0.5% max limit is 0.9%
```  
**Response for the same-chain swap:**
```
{
    "message": "Success",
    "data": {
        "routes": [
            {
                "protocol": "stonfi",
                "fromAmount": "15000000",
                "fromAmountUSD": 15.0074,
                "gasCostUSD": 0.0629,
                "fromToken": {
                    "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                    "symbol": "usdt",
                    "name": "dev-usdt",
                    "decimals": 6,
                    "chainId": 1101,
                    "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                    "blockChain": 607,
                    "priceUSD": "1.0005"
                },
                "toToken": {
                    "address": "0x00000000000dead",
                    "symbol": "ton",
                    "name": "toncoin",
                    "decimals": 9,
                    "chainId": 1101,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11419.png",
                    "blockChain": 607,
                    "priceUSD": "3.1465"
                },
                "toAmount": "4778092783",
                "toAmountMin": "4754202320",
                "toAmountUSD": 15.0341,
                "tags": [],
                "executionTime": 20,
                "routeExpiryTime": 298,
                "toolDetails": {
                    "exchangeType": "DEX",
                    "tools": [
                        {
                            "key": "dedust",
                            "name": "DeDust",
                            "logoURI": ""
                        }
                    ]
                },
                "routesId": "46a5a0a1-5fab-4c65-915e-e70d7feb1a63"
            },
             ................................................,
            {
                "protocol": "change now",
                "fromAmount": "15000000",
                "fromAmountUSD": 15.0074,
                "gasCostUSD": 0.2197,
                "fromToken": {
                    "symbol": "usdt",
                    "name": "dev-usdt",
                    "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                    "decimals": 6,
                    "chainId": 1101,
                    "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                    "blockChain": 607,
                    "priceUSD": "1.0005"
                },
                "toToken": {
                    "symbol": "ton",
                    "name": "toncoin",
                    "address": "0x00000000000dead",
                    "decimals": 9,
                    "chainId": 1101,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11419.png",
                    "blockChain": 607,
                    "priceUSD": "3.1465"
                },
                "toAmount": "4633532290",
                "toAmountMin": "4633532290",
                "toAmountUSD": 14.5792,
                "tags": [],
                "executionTime": 0,
                "routeExpiryTime": 120,
                "toolDetails": {
                    "exchangeType": "CEX",
                    "tools": [
                        {
                            "key": "changenow",
                            "name": "Change Now",
                            "logoURI": "https://changenow.io/images/icons/apple/apple-touch-icon-152x152-1.png"
                        }
                    ]
                },
                "routesId": "fa1b6599-0d91-48d8-98e3-36254a36cf24"
            }
        ]
    },
    "status": 200
}
```

**Response for the cross-chain swap:**
```
{
    "message": "Success",
    "data": {
        "routes": [
            {
                "protocol": "change now",
                "fromAmount": "15000000",
                "fromAmountUSD": 15.0082,
                "gasCostUSD": 0.2197,
                "fromToken": {
                    "symbol": "usdt",
                    "name": "dev-usdt",
                    "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                    "decimals": 6,
                    "chainId": 1101,
                    "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                    "blockChain": 607,
                    "priceUSD": "1.0005"
                },
                "toToken": {
                    "symbol": "bnb",
                    "name": "bnb coin",
                    "address": "0x00dead",
                    "decimals": 18,
                    "chainId": 97,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
                    "blockChain": 20000714,
                    "priceUSD": "715.7355"
                },
                "toAmount": "20177950000000000",
                "toAmountMin": "20177950000000000",
                "toAmountUSD": 14.4421,
                "tags": [],
                "executionTime": 0,
                "routeExpiryTime": 119,
                "toolDetails": {
                    "exchangeType": "CEX",
                    "tools": [
                        {
                            "key": "changenow",
                            "name": "Change Now",
                            "logoURI": "https://changenow.io/images/icons/apple/apple-touch-icon-152x152-1.png"
                        }
                    ]
                },
                "routesId": "6cefd6f7-711f-437a-acf4-aece12d6cb8d"
            }
        ]
    },
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://github.com/waqar-hussain36/Test-Repo/wiki/Ton-Blockchain-Integration#get-routes](https://api-sahal-v2-staging.mrhb.network/api#/Swap%20Tokens/SwapController_qoute))

### Build transaction    
**Payload change:**      
* We are including **routesId** to replace **payload** in the build transaction payload. The **payload** attribute will be removed in the next release, so please use **routesId** moving forward.  
* We are including the **version** in the payload, which will be removed in the next release.   
     
**Request:** POST  
**API:**  
```
{{baseUrl}}/swap/transactions
```
**Payload:**
```
protocol: enum, // required and enum values are (lifi, change now, stonfi)
version: number, // optional, only version = 2 will be acceptable
routesId: string, // required if version = 2
payload: [] // deprecated and will be removed in the next release, will be required without version for now
```   

**Response:**
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "stonfi",
            "swapId": "43294e6087519cbb1edd4bcfb6a0e79ccc986cd41e3752b5ae465fefa6f97fd7",
            "fromAmount": "200000",
            "fromAmountUSD": 0.2001,
            "gasCostUSD": 0.0628,
            "fromToken": {
                "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                "symbol": "usdt",
                "name": "dev-usdt",
                "decimals": 6,
                "chainId": 1101,
                "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg",
                "blockChain": 607,
                "priceUSD": "1.0005"
            },
            "toToken": {
                "address": "0x00000000000dead",
                "symbol": "ton",
                "name": "toncoin",
                "decimals": 9,
                "chainId": 1101,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11419.png",
                "blockChain": 607,
                "priceUSD": "3.1388"
            },
            "toAmount": "63779947",
            "toAmountMin": "63461048",
            "toAmountUSD": 0.2002,
            "executionTime": 1752783018,
            "sender": "UQCFhlsRxDJTV4dmjElm9Btra8u4BOIJOPXH1vV37zJCGi31",
            "receiver": "UQCFhlsRxDJTV4dmjElm9Btra8u4BOIJOPXH1vV37zJCGi31",
            "toolDetails": {
                "exchangeType": "DEX",
                "tool": {
                    "key": "dedust",
                    "name": "DeDust",
                    "logoURI": ""
                }
            },
            "txReq": {
                "data": "W3sidGFyZ2V0QWRkcmVzcyI6IkVRQVdUS0IzRUlheF9PUktIbFNLc1NjeGdqYVM2dklBbUd0YlE1RTB3UkxiaXlBYSIsInNlbmRBbW91bnQiOiIxNTAwMDAwMDAiLCJwYXlsb2FkIjoidGU2Y2NrRUJBd0VBc0FBQnJnK0tmcVd1UmwvdnB2bC8xekF3MUFnQU1WVWNYZHFpNlB0Y0JuZ1BOeWNRZXlnNVd4N0tpejVkMDVybzZXMXgycnNBSVdHV3hIRU1sTlhoMmFNU1diMEcydHJ5N2dFNGdrNDljZlc5WGZ2TWtJYUlDK3ZDQVFFQlZlT2cxSUtBQjh2L2xSdS9ubTJHMlQvbzNtS3NWVmFqY3lLUWkxcllUWmU4eVRxeFNyRUVBOGhXdDBBQ0FFc0FBQUFBZ0JDd3kySTRoa3BxOE96UmlTemVnMjF0ZVhjQW5FRW5Icmo2M3E3OTVraERRZlg0T0FnPSIsImpldHRvbldhbGxldFN0YXRlSW5pdCI6IiJ9XQ=="
            }
        }
    ],
    "status": 200
}
```
**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Swap%20Tokens/SwapController_buildTxs)

**Note:** 
* **swapId** is used to check the transaction status and will be stored in the transaction history for tracking purposes.
* In the txReq **data** field contains the transaction created stonfi or sahal backend.  
* **Method to use data directly to assign the transaction** 

* TVM -> SVM
* TVM -> BTC
* TVM -> EVM 

```
const { mnemonicToWalletKey } = require("@ton/crypto")
const { TonClient, internal, Address, WalletContractV5R1, Cell } = require("@ton/ton")
const { getHttpEndpoint } = require('@orbs-network/ton-access');

async function main() {
    try {
        const mnemonic = '********'.split(' ') // replace with your mnemonic
        // open wallet v4 (notice the correct wallet version here)
        const key = await mnemonicToWalletKey(mnemonic);
        const wallet = WalletContractV5R1.create({ publicKey: key.publicKey, workchain: 0 }) // user Correct wallet version
        // initialize ton rpc client on testnet
        const endpoint = await getHttpEndpoint({ network: "mainnet" })
        const client = new TonClient({ endpoint });
        const walletContract = client.open(wallet);
        
        const base64String = "*********" // replace with your base64 string getting from build transaction Response data->txReq->data

        const messages = JSON.parse(Buffer.from(base64String, 'base64').toString('utf-8'))

        const internalMessages = messages.map((msg) =>
            
            internal({
                to: Address.parse(msg.targetAddress),
                value: BigInt(msg.sendAmount),
                body: Cell.fromBoc(Buffer.from(msg.payload, "base64"))[0], // ✅ parsed Cell
                bounce: false,
                init: msg.jettonWalletStateInit
                    ? {
                        code: Cell.fromBoc(Buffer.from(msg.jettonWalletStateInit, "base64"))[0],
                        data: new Cell(),
                    }
                    : undefined,
            })
        );

        const seqno = await walletContract.getSeqno();

        await walletContract.sendTransfer({
                seqno,
                secretKey: key.secretKey,
                messages: internalMessages, // ✅ this matches your expected format
        })
        
        let currentSeqno = seqno;
        while (currentSeqno == seqno) {
            console.log("waiting for transaction to confirm...")
            await sleep(1500);
            currentSeqno = await walletContract.getSeqno()
        }
        console.log("transaction confirmed!");

    } catch (error) {
        console.log(error);
    }
}

main()

function sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
```

### Transaction status      
         
**Request:** GET  
**API:**  
```
{{baseUrl}}/swap/status            
```         
      
**Payload:**   

**Note:** Currently, we pass the swapId in the **txHash** field to check the status of a swap for **ChangeNow**. However, in the next release, we will accept the swapId in a separate field named **swapId**. Please avoid using the **swapId** in the **txHash** field going forward and in the txHash pass the original transaction hash.       
```
protocol: enum, // required and enum values are (lifi, change now, stonfi)
txHash: string, // required
fromChain : enum, // required
fromAddress: string, // required for stonfi protocol 
swapId: string // required for stonfi and change now, We use the swapId `3a2360771439a3`, generated by ChangeNow or stonfi, as received in the build transaction response and in the transaction history.  
```
     
**Note:**
* Possible status for swap are( PENDING, DONE, FAILED, NOT FOUND, INVALID)            
**Response:**   
```
{
    "message": "Transaction status",
    "data": {
        "status": "DONE",
        "sending": {
            "txHash": "c3fa831c3903d1f47d6e1a8910b11b1b19387e25d8bd8d8ff4994bc51156eea3",
            "amount": "1",
            "chainId": 1101,
            "token": {
                "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
                "chainId": 1101,
                "symbol": "usdt",
                "name": "dev-usdt",
                "decimals": 6,
                "logoURI": "https://storage.googleapis.com/jettons/dev-usdt.svg"
            }
        },
        "receiving": {
            "txHash": "c3fa831c3903d1f47d6e1a8910b11b1b19387e25d8bd8d8ff4994bc51156eea3",
            "amount": "0.339688982",
            "chainId": 1101,
            "token": {
                "address": "0x00000000000dead",
                "chainId": 1101,
                "symbol": "ton",
                "name": "toncoin",
                "decimals": 9,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/11419.png"
            }
        }
    },
    "status": 200
}
```
**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Swap%20Tokens/SwapController_txStatus)

## NFTs         
### Get NFTs      
* **Version** will be removed after the Minor release      
* Possible chain types are (evm, svm, tvm)   
* **Note:** BTC chain doesn’t have NFTs support, so don’t send the BTC wallet address to the list NFTs

**API:**   
```
{{baseUrl}}/supported/addresses/nfts   
```
**Method:** GET       
**Params:**   
```
version: number // optional
address: string // deprecated and will be required if version !=2
walletAddresses: [{}] // required if version = 2 , e.g [{"walletAddress":"UQDxA-yXh7YZy3Gq_xdApSt-qXTARZfMISiGc10avnTAuMIT","chainType":"tvm"},...]
blockChain: enum // optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607)
cursor: string //optional
pageNumber: number //optional and default 0
pageSize: number //optional and default 20           
```  
**Response:**
```
{
    "message": "Nfts",
    "data": {
        "nfts": [
            {
                "tokenAddress": "EQAALvLatiLKCWnQfTqnTVIwVILAyRRoTj0I4O6jPMG_87dA",
                "tokenId": "EQDGqxNDhR6GQIGMtfXlo1SQ99IjVXo_xeANgeW-mtFIZ1rQ",
                "quantity": 1,
                "tokenType": "TonNft",
                "name": "Catizen_NFT#1",
                "symbol": "Catizen_NFT#1",
                "tokenUri": "https://cache.tonapi.io/imgproxy/FmiSIBh0R68PWESoR9rJKNx_90dfJaoGSmGXc4SJa58/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYzMGZkMzEyZWZhMTY1Nzc3MTFlMmRiLzAvaW1hZ2UucG5n.webp",
                "metadata": {
                    "marketplace": "getgems.io",
                    "name": "Catizen_NFT#1",
                    "image": "https://s.getgems.io/nft/c/6630fd312efa16577711e2db/0/image.png",
                    "description": "Cats are not just pets, they are members of our families who give boundless love and joy.  Check out our collection of wonderful cats, each with their own unique personality and charm.\n Our collection of cats is diverse and unique, and each family member brings their own special joy and warmth to our hearts.  From playful to independent, shy to affectionate, these cats are truly priceless.\n They are an integral part of the ton ecosystem, our lives, and we cannot imagine our world without their love and charm.  Collecting these furry friends is a privilege we will cherish forever.  And by purchasing cats from our collection, you provide great help for children."
                },
                "tokenMetadata": {
                    "tokenId": "EQDGqxNDhR6GQIGMtfXlo1SQ99IjVXo_xeANgeW-mtFIZ1rQ",
                    "imageUrl": "https://s.getgems.io/nft/c/6630fd312efa16577711e2db/0/image.png",
                    "tokenUri": "https://cache.tonapi.io/imgproxy/FmiSIBh0R68PWESoR9rJKNx_90dfJaoGSmGXc4SJa58/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYzMGZkMzEyZWZhMTY1Nzc3MTFlMmRiLzAvaW1hZ2UucG5n.webp",
                    "tokenName": "Catizen_NFT",
                    "description": "Cats are not just pets, they are members of our families who give boundless love and joy.  Check out our collection of wonderful cats, each with their own unique personality and charm.\n Our collection of cats is diverse and unique, and each family member brings their own special joy and warmth to our hearts.  From playful to independent, shy to affectionate, these cats are truly priceless.\n They are an integral part of the ton ecosystem, our lives, and we cannot imagine our world without their love and charm.  Collecting these furry friends is a privilege we will cherish forever.  And by purchasing cats from our collection, you provide great help for children.",
                    "blockChain": 607,
                    "contractAddress": "EQDGqxNDhR6GQIGMtfXlo1SQ99IjVXo_xeANgeW-mtFIZ1rQ",
                    "createdAt": "2025-07-17T20:55:56.946Z"
                }
            },
            {
                "tokenAddress": "EQAayZbUY-6HjmBHFFRoPouzth1PoQgbUYVqtwxGKqio7i85",
                "tokenId": "EQDMAMeaXbT7DKyHJ1pkgBocLwutgQXwaMjq8_3SMYR_3mjQ",
                "quantity": 1,
                "tokenType": "TonNft",
                "name": "Alley Cats NFT 🐱",
                "symbol": "Alley Cats NFT 🐱",
                "tokenUri": "https://cache.tonapi.io/imgproxy/Fx06KeRTBZ68k5fN5BGQ3OAlOL7awAtyGTMUW-2zUag/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjY3MDdmOGNjNzczMzBlYjM3YzMyOTljLzE1L2ltYWdlLnBuZw.webp",
                "metadata": {
                    "image": "https://s.getgems.io/nft/c/66707f8cc77330eb37c3299c/15/image.png",
                    "description": "Without a doubt, Alley Cats NFT 🐱 is an amazing digital project with amazing collectible non-traditional tokens (NFTs). These unique stray cats represent an exciting combination of art, technology, and community.\nEach Alley Cats NFT has its own unique personality, with meticulously crafted details and artistic execution. They reflect the diversity and charm of street cats, attracting the attention of both art lovers and crypto enthusiasts.\nOverall, Alley Cats NFT is a creative and innovative project that gives art lovers and crypto enthusiasts the opportunity to own unique digital treasures, as well as be part of a fascinating cat-loving community.",
                    "marketplace": "getgems.io",
                    "name": "Alley Cats NFT 🐱"
                },
                "tokenMetadata": {
                    "tokenId": "EQDMAMeaXbT7DKyHJ1pkgBocLwutgQXwaMjq8_3SMYR_3mjQ",
                    "imageUrl": "https://s.getgems.io/nft/c/66707f8cc77330eb37c3299c/15/image.png",
                    "tokenUri": "https://cache.tonapi.io/imgproxy/Fx06KeRTBZ68k5fN5BGQ3OAlOL7awAtyGTMUW-2zUag/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjY3MDdmOGNjNzczMzBlYjM3YzMyOTljLzE1L2ltYWdlLnBuZw.webp",
                    "tokenName": "Alley Cats NFT 🐱",
                    "description": "Without a doubt, Alley Cats NFT 🐱 is an amazing digital project with amazing collectible non-traditional tokens (NFTs). These unique stray cats represent an exciting combination of art, technology, and community.\nEach Alley Cats NFT has its own unique personality, with meticulously crafted details and artistic execution. They reflect the diversity and charm of street cats, attracting the attention of both art lovers and crypto enthusiasts.\nOverall, Alley Cats NFT is a creative and innovative project that gives art lovers and crypto enthusiasts the opportunity to own unique digital treasures, as well as be part of a fascinating cat-loving community.",
                    "blockChain": 607,
                    "contractAddress": "EQDMAMeaXbT7DKyHJ1pkgBocLwutgQXwaMjq8_3SMYR_3mjQ",
                    "createdAt": "2025-07-17T20:55:56.947Z"
                }
            },
            {
                "tokenAddress": "EQByR7eHOFV-1Pnlnnmf5SBKE597K9wDWBGcKoJKw9v2ksM7",
                "tokenId": "EQB8_NPx8acz91QLdLV-PWGQ1dQdCgJ7ZPUJx-9wlw0tlQ_Q",
                "quantity": 1,
                "tokenType": "TonNft",
                "name": "1K NOT-TON",
                "symbol": "1K NOT-TON",
                "tokenUri": "https://cache.tonapi.io/imgproxy/NhBN97PMPxebHu6oPjlj-QW7imFSLUEDdPa39f1B_H8/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYyNTFiNzk1NjAyMDJhNzViMWE2NDczLzIwMDAxNjkvaW1hZ2UucG5n.webp",
                "metadata": {
                    "description": "Rumor has it that this nft will cost more than 0, but that's not certain.",
                    "marketplace": "getgems.io",
                    "content_type": "video/mp4",
                    "name": "1K NOT-TON",
                    "image": "https://s.getgems.io/nft/c/66251b79560202a75b1a6473/2000169/image.png",
                    "attributes": [
                        {
                            "trait_type": "Value",
                            "value": "1K"
                        }
                    ],
                    "content_url": "https://s.getgems.io/nft/c/66251b79560202a75b1a6473/2000169/video.mp4"
                },
                "tokenMetadata": {
                    "tokenId": "EQB8_NPx8acz91QLdLV-PWGQ1dQdCgJ7ZPUJx-9wlw0tlQ_Q",
                    "imageUrl": "https://s.getgems.io/nft/c/66251b79560202a75b1a6473/2000169/image.png",
                    "tokenUri": "https://cache.tonapi.io/imgproxy/NhBN97PMPxebHu6oPjlj-QW7imFSLUEDdPa39f1B_H8/rs:fill:100:100:1/g:no/aHR0cHM6Ly9zLmdldGdlbXMuaW8vbmZ0L2MvNjYyNTFiNzk1NjAyMDJhNzViMWE2NDczLzIwMDAxNjkvaW1hZ2UucG5n.webp",
                    "tokenName": "NOTTON",
                    "description": "MEME NFT, created in 12 minutes, 0% royalties on sale\nIt's only 500 nft.",
                    "attributes": [
                        {
                            "trait_type": "Value",
                            "value": "1K"
                        }
                    ],
                    "blockChain": 607,
                    "contractAddress": "EQB8_NPx8acz91QLdLV-PWGQ1dQdCgJ7ZPUJx-9wlw0tlQ_Q",
                    "createdAt": "2025-07-17T20:55:56.948Z"
                }
            },
             ................................................
        ],
        "total": 4
    },
    "status": 200
}
```

**For more detail please visit** [SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Supported%20Registered%20User%20(Wallet)%20Addresses/SupportedAddressesController_getNfts)

# Sahal App Changes    
## Crypto Coin Manager Changes (User-panel)    

### Fetch Token Info    
Retrieve detailed information about a token using its contract address and chainId.   

**Request:** query   
**API:** GetTokenInfo()    
**Payload:**  
```
tokenAddress: string // required
blockChain: enum // required and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501,607)
```
**Response:**
```
{
  "data": {
    "GetTokenInfo": {
      "name": "tether",
      "symbol": "usdt",
      "logoURI": "https://coin-images.coingecko.com/coins/images/325/small/Tether.png?1696501661",
      "decimals": 6,
      "blockChain": 607,
      "tokenAddress": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
      "price": "1"
    }
  }
}
```

**For more detail please visit** [GRAPHQL-PLAYGROUND](https://shariah-staging.mrhb.network/graphql)

### Add Custom Token   
Add a custom token to a user's wallet, enabling it for that specific wallet.    

**Request:** mutation   
**API:** AddCustomToken()    
**Payload:**  
```
tokenAddress: string // required
blockChain: enum // required and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501,607)
walletAddress: string // required
```
**Response:**
```
{
  "data": {
    "AddCustomToken": {
      "id": 548,
      "name": "tether usdt",
      "symbol": "usdt",
      "blockChain": 607,
      "decimals": 6,
      "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
      "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
      "tokenType": "SYSTEM",
      "chainId": 1000,
      "shariahTokenId": 2773,
      "isDefaultEnabled": false,
      "isStableToken": true,
      "isNativeToken": false,
      "isEnabled": true,
      "createdAt": "2025-06-12T05:09:35.295Z",
      "updatedAt": "2025-06-12T05:09:35.295Z"
    }
  }
}
```
**For more detail please visit** [GRAPHQL-PLAYGROUND](https://shariah-staging.mrhb.network/graphql)

## Crypto Coin Manager Changes (Admin-panel)    

### Add New Shariah Token   
* Admin can add and manage shariah token manually.      
**Request:** mutation     
**API:** AddNewShariahToken()   
**Payload example:**     
```
args:{cmcId:12414,reviewStatus:"APPROVED",symbol:"mrhb",name:"mrhb",isEnabledForSahal:true,logoURI:"https://s2.coinmarketcap.com/static/img/coins/64x64/12414.png",reviewStatus:"APPROVED",sahalSupportedChains:[
  {
    address: "0x45202955b5a2770a4dc526b6fb3634ddb275c8df", // required
    chainId: 20000714, // required
    decimals: 18, // required
    enabledForMpower: false, // optional and default will be false
    isMoonPayEnabled: false, // optional and default will be false
    enabledForScreening:false // optional and default will be false
    screeningDiscount:0 // optional and default will be 0
  },
 {
    address: "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
    chainId: 607,
    decimals: 6,
    screeningDiscount: 0,
    enabledForScreening: false,
    isEnabledForMrhbStore: false
  }
]}
```
**Response:**    
```
{
  "data": {
    "UpdateShariahToken": {
      "id": 275,
      "cmcId": 12414,
      "symbol": "mrhb",
      "unit": null,
      "isEnabledForSahal": true,
      "sahalSupportedChains": [
        {
          "chainId": 20000714,
          "address": "0x45202955b5a2770a4dc526b6fb3634ddb275c8df",
          "decimals": 18,
          "isMoonPayEnabled": false,
          "enabledForMpower": false,
          "enabledForScreening": false,
          "screeningDiscount": 0
        },
        {
          "chainId": 607,
          "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
          "decimals": 6,
          "isMoonPayEnabled": false,
          "enabledForMpower": false,
          "enabledForScreening": false,
          "screeningDiscount": 0
        }
      ],
      ...............................
    }
  }
}
```

**For more detail please visit** [GRAPHQL-PLAYGROUND](https://shariah-staging.mrhb.network/graphql)

### Update Shariah Token   
* Admin can update and manage shariah token manually.  
    
**Request:** mutation     
**API:** UpdateShariahToken()   
**Payload example:**     
```
args:{id:275,symbol:"mrhb",name:"mrhb",isEnabledForSahal:true,logoURI:"https://s2.coinmarketcap.com/static/img/coins/64x64/12414.png",reviewStatus:"APPROVED",sahalSupportedChains:[
  {
    address: "0x45202955b5a2770a4dc526b6fb3634ddb275c8df",
    chainId: 20000714,
    decimals: 18
    enabledForMpower: false,
    isMoonPayEnabled: false,
    enabledForScreening:true
    screeningDiscount:10
  }.
  {
    address: "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
    chainId: 607,
    decimals: 6,
    screeningDiscount: 0,
    enabledForScreening: false,
    isEnabledForMrhbStore: false
  }
]}
```
**Response:**    
```
{
  "data": {
    "UpdateShariahToken": {
      "id": 275,
      "cmcId": 12414,
      "symbol": "mrhb",
      "unit": null,
      "isEnabledForSahal": true,
      "sahalSupportedChains": [
        {
          "chainId": 20000714,
          "address": "0x45202955b5a2770a4dc526b6fb3634ddb275c8df",
          "decimals": 18,
          "isMoonPayEnabled": false,
          "enabledForMpower": false,
          "enabledForScreening": true,
          "screeningDiscount": 10
        },
        {
          "chainId": 607,
          "address": "EQCxE6mUtQJKFnGfaROTKOt1lZbDiiX1kCixRv7Nw2Id_sDs",
          "decimals": 6,
          "isMoonPayEnabled": false,
          "enabledForMpower": false,
          "enabledForScreening": true,
          "screeningDiscount": 10
        }
      ],
      ...............................
    }
  }
}
```

**For more detail please visit** [GRAPHQL-PLAYGROUND](https://shariah-staging.mrhb.network/graphql)
