# Sahal BE changes   
A detailed module-wise document about Sahal BE development and integration for the Solana chain.    
## Supported Addresses      
### Add public address    
**API:**  
```
{{baseUrl}}/supported/addresses/add
```
**Method:** POST  
**Payload:**  
```
{
    "addresses":[
            {
                "blockChain":501,
                "address":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGD"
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
                "blockChain": 501,
                "address": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDm"
            }
        ]
    },
    "status": 200
}
```
## Supported Tokens    
### Get system supported tokens    
**API:**  
```
{{baseUrl}}/supported/tokens
```
**Method:** GET  
**Params:**   
```
blockChains: enum // optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501)
isNativeToken: boolean // optional
isStableToken: boolean // optional
isMoonPayEnabled: boolean // optional
isCommodityToken: boolean // optional
enabledForMpower: boolean // optional
version: number // optional, When a version parameter is passed, commodity tokens are also included in the listing.
```
**Response:**   
```
{
    "message": "Success",
    "data": {
        "tokens": [
            {
                "id": 170,
                "name": "bitcoin",
                "symbol": "btc",
                "unit": null,
                "blockChain": 0,
                "ercType": null,
                "decimals": 8,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                "address": "0x0000000dead",
                "isSystemToken": true,
                "isNativeToken": true,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": false,
                "isDefaultEnabled": true,
                "isMoonPayEnabled": false,
                "shariahTokenId": 175,
                "disableDate": null,
                "chainId": 0,
                "enabledForReloadly": false,
                "enabledForMpower": true,
                "createdAt": "2022-07-04T18:18:04.610Z",
                "updatedAt": "2024-11-09T22:57:52.477Z",
                "price": 99611.9340301771
            },
            .......................
        ]
    },
    "status": 200
}
```
## User   
### Logout   
**API:**  
```
{{baseUrl}}/user/logout
```
**Method:** POST  
* Initially, we collect all wallet addresses in a comma-separated array under the **walletAddresses** attribute. Now, as we are implementing the **Solana** chain, please note that Solana addresses are **case-sensitive**. Therefore, we need to recognize these addresses along with their respective chain types on the backend. Going forward, please use the **walletAddressInfo** attribute with version 2 to log out specific addresses.   
* Possible values for **chainType** enums are (evm, svm, btc)   

**Note:** **Version** and **walletAddresses** will be removed after Minor release.    
**Payload:**     
```
{
    "walletAddresses":["0x235de0c7c2a963dabf4736255866c57ac53bf917"], // required if version !=2 and deprecated and will be removed after minor release
    "version":2, // will be removed after minor release
    // required if version = 2
    "walletAddressInfo":[
        {
            "walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDm",
            "chainType":"svm"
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
    "walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDm",
    "tokenAddress":"0x0000000000dead",
    "blockChain":501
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
            "walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDm",
            "tokenAddress":"0x0000000000dead",
            "blockChain":501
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
### Token disable   
**API:**  
```
{{baseUrl}}/user/token/disable
```
**Method:** PUT  
**Payload:**
```
{
    "walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDm",
    "tokenAddress":"0x0000000000dead",
    "blockChain":501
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
### Token favourite toggle     
**API:**  
```
{{baseUrl}}/user/token/favourite
```
**Method:** PUT  
**Payload:**
```
{
    "tokenId":214,
    "walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDm",
    "blockChain":501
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
### Get user enabled tokens   
**API:**  
```
{{baseUrl}}/user/token
```
**Method:** GET  
* Initially, we collect all wallet addresses in a comma-separated array under the **walletAddress** attribute. Now, as we are implementing the **Solana** chain, please note that Solana addresses are **case-sensitive**. Therefore, we need to recognize these addresses along with their respective chain types on the backend. Going forward, please use the **walletAddresses** attribute with version 2 to get user enabled tokens along with specific addresses.  
* Possible values for **chainType** enums are (evm, svm, btc)    

**Note:** **Version** and **walletAddress** will be removed after Monir release.    
**Params:**
```
version: number // optional 
walletAddress: string[] // deprecated and currently required if version != 2 
walletAddresses: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....] // required if version = 2
commodityTokens: boolean //optional
onlyFavourite: boolean //optional
blockChain: enum //optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501)
```
**Response:**
```
{
    "message": "User enable tokens",
    "data": {
        "totalWorthInUsd": 0,
        "userEnabledTokens": [
            {
                "id": 214,
                "name": "SOLANA",
                "symbol": "SOL",
                "unit": null,
                "blockChain": 501,
                "ercType": null,
                "decimals": 9,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "address": "0x0000000000dead",
                "isSystemToken": true,
                "isNativeToken": true,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": false,
                "isDefaultEnabled": true,
                "isMoonPayEnabled": false,
                "shariahTokenId": 183,
                "disableDate": null,
                "chainId": 102,
                "enabledForReloadly": false,
                "enabledForMpower": false,
                "createdAt": "2024-12-04T17:05:59.429Z",
                "updatedAt": "2024-12-04T17:05:59.429Z",
                "graph": [
                    "228.08052115118687",
                    "227.89583813453368",
                    "227.58728786293295",
                    "227.48796808813273",
                    "227.9505416605685",
                    "228.33792545362837",
                    "228.13788497017035"
                ],
                "historicalPrices24h": [
                    [
                        1732792200009,
                        "235.93976189100715"
                    ],
                    [
                        1732792800005,
                        "235.52803460869185"
                    ],
                    .....................
                ],
                "price": 235.5340534354589,
                "bal": "0",
                "balance": 0,
                "usdValue": 0
            }
        ]
    },
    "status": 200
}
``` 
### Get user tokens balance  
**API:**  
```
{{baseUrl}}/user/token/balances
```
**Method:** GET  
**Params:**
```
walletAddress: string // required
tokenIds: number[] // required
blockChain: enum //required and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501)

```
**Response:**
```
{
    "message": "Success",
    "data": {
        "tokensBalances": [
            {
                "id": 214,
                "address": "0x0000000000dead",
                "balance": 0
            }
        ]
    },
    "status": 200
}
```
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
            "txHash": "c9f0688f366f212fd47be72c9c399a656b8f11f2a55c48606b9e71fc62850855",
            "fromAddr": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0",
            "toAddr": "tb1qyusn8sf9dqfntxpwzjhtek5u94xcehsq5fpkqf",
            "amount": "9.99999999",
            "tokenId": 170,
            "walletAddress": "tb1qyusn8sf9dqfntxpwzjhtek5u94xcehsq5fpkqf"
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
### Get transactions history         
**API:**  
```
{{baseUrl}}/transaction/history
```
**Method:** GET    
* Initially, we collect all wallet addresses and contact addresses in a comma-separated array under the **walletAddress and contactAddresses** attributes. Now, as we are implementing the **Solana** chain, please note that Solana addresses are **case-sensitive**. Therefore, we need to recognize these addresses along with their respective chain types on the backend. Going forward, please use the **walletAddresses and contactAddressesInfo** attributes with version 2 to get transaction history along with specific addresses.   
* Possible values for **chainType** enums are (evm, svm, btc)   

**Note:** **Version, walletAddress and contactAddresses** will be removed after Monir release.     
**Params:**
```
version: number // optional
walletAddress: string[] // required if version != 2
walletAddresses: [{"walletAddress":"tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0","chainType":"btc"},.....]  // required if version = 2
contactAddresses: string[] // optional
contactAddressesInfo: [{"walletAddress":"tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0","chainType":"btc"},......] // optional
tokenSymbol: string // optional
tokenAddress: string // optional
poolAddress: string // optional
blockChain: enum // optional and possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
chainIds: enum // optional and possible enums are (11155111, 97, 80002, 43113, 338, 4002, 421614, 420, 102, 0, 1, 56, 137, 43114, 25, 250, 42161, 10, 101)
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
                "id": 23063,
                "toAddr": "3E8uEvX8bYEuepJ6jBwAegWFJSC9mdghj9Yr8cRozmUT",
                "fromAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "amount": "9.99999999",
                "status": "PENDING",
                "txHash": "c9f0688f366f212fd47be72c9c399a656b8f11f2a55c48606b9e71fc62850855",
                "timestamp": "1733661907",
                "blockChain": 501,
                "chainId": 102,
                "blockNum": 0,
                "tokenAddress": "0x0000000000dead",
                "symbol": "SOL",
                "createdAt": "2024-12-06T12:47:27.109Z",
                "tokenIcon": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "unit": null,
                "letsExcSwapId": null,
                "confirmations": null,
                "gasFee": null,
                "type": "TRANSFER",
                "protocol": null,
                "gasFeeTokenId": null
            },
            ........................
        ]
    },
    "status": 200
}
```