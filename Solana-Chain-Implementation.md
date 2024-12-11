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
**Versioning**
```
When version =1 commodity tokens are also included in the listing
When version =2 commodity and SVM tokens are also included in the listing
```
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
version: number // optional.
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
## Swap    
### Get routes    
**toAddress** will be required in the case of cross-ecosystem swap like:      
* EVM to SVM
* EVM to BTC
* SVM to BTC
* SVM to EVM
* BTC to EVM
* BTC to SVM      
**API:**     
```
{{baseUrl}}/swap/quote
```
**Method:** GET   
**Params:**   
```
fromToken: number // required 
toToken: number // required 
fromAddress: string //required
toAddress: string // optional and will be required in the case of cross-ecosystem
amount : number // required
slippage : number // optional and default will be 0.005
order: enum // optional and possible enums are (Preferred, Rapid, Economical)
```  
**Response:**
```
{
    "message": "Success",
    "data": {
        "routes": [
            {
                "protocol": "lifi",
                "fromAmount": "5000000",
                "fromAmountUSD": "1.1320",
                "fromToken": {
                    "symbol": "SOL",
                    "decimals": 9,
                    "chainId": 1151111081099710,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "blockChain": 501
                },
                "toToken": {
                    "symbol": "USDT",
                    "decimals": 6,
                    "chainId": 1151111081099710,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                    "blockChain": 501
                },
                "toAmount": "1135246",
                "toAmountMin": "1129570",
                "toAmountUSD": "1.1351",
                "gasCostUSD": 0.495992992,
                "tags": [
                    "RECOMMENDED",
                    "CHEAPEST",
                    "FASTEST"
                ],
                "executionTime": 5,
                "steps": [
                    {
                        "type": "lifi",
                        "id": "4e72ea8d-0aa3-4dce-87f8-841440184981:0",
                        "tool": "jupiter",
                        "toolDetails": {
                            "key": "jupiter",
                            "name": "Jupiter",
                            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/jupiter.svg"
                        },
                        "action": {
                            "fromToken": {
                                "address": "11111111111111111111111111111111",
                                "chainId": 1151111081099710,
                                "symbol": "SOL",
                                "decimals": 9,
                                "name": "SOL",
                                "coinKey": "SOL",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                "priceUSD": "226.4"
                            },
                            "fromAmount": "5000000",
                            "toToken": {
                                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                "chainId": 1151111081099710,
                                "symbol": "USDT",
                                "decimals": 6,
                                "name": "USDT",
                                "coinKey": "USDT",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                "priceUSD": "0.999912"
                            },
                            "fromChainId": 1151111081099710,
                            "toChainId": 1151111081099710,
                            "slippage": 0.005,
                            "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                            "toAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                        },
                        "estimate": {
                            "tool": "jupiter",
                            "approvalAddress": "0x1231DEB6f5749EF6cE6943a275A1D3E7486F4EaE",
                            "toAmountMin": "1129570",
                            "toAmount": "1135246",
                            "fromAmount": "5000000",
                            "feeCosts": [
                                {
                                    "name": "LIFI Fixed Fee",
                                    "description": "Fixed LIFI fee, independent of any other fee",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "226.4"
                                    },
                                    "amount": "7500",
                                    "amountUSD": "0.0017",
                                    "percentage": "0.0015",
                                    "included": true
                                },
                                {
                                    "included": false,
                                    "amount": "2039280",
                                    "amountUSD": "0.461692992",
                                    "description": "A deposit needed to open a new token account, paid in native SOL. This deposit can be refunded when the account is closed.",
                                    "name": "Rent Exemption Deposit",
                                    "percentage": "0",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "226.4"
                                    }
                                }
                            ],
                            "gasCosts": [
                                {
                                    "type": "SEND",
                                    "price": "1",
                                    "estimate": "144000",
                                    "limit": "144000",
                                    "amount": "144000",
                                    "amountUSD": "0.0326",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "226.4"
                                    }
                                }
                            ],
                            "executionDuration": 5,
                            "fromAmountUSD": "1.1320",
                            "toAmountUSD": "1.1351"
                        },
                        "includedSteps": [
                            {
                                "id": "0be414db-7283-4b68-b613-4928ac19f51a",
                                "type": "protocol",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "5000000",
                                    "fromToken": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "226.4"
                                    },
                                    "toChainId": 1151111081099710,
                                    "toToken": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "226.4"
                                    },
                                    "slippage": 0.005,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "fromAmount": "5000000",
                                    "toAmount": "4992500",
                                    "toAmountMin": "4992500",
                                    "tool": "feeCollection",
                                    "approvalAddress": "0x0000000000000000000000000000000000000000",
                                    "gasCosts": [
                                        {
                                            "type": "SEND",
                                            "price": "1",
                                            "estimate": "130000",
                                            "limit": "169000",
                                            "amount": "130000",
                                            "amountUSD": "0.0294",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "226.4"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "name": "LIFI Fixed Fee",
                                            "description": "Fixed LIFI fee, independent of any other fee",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "226.4"
                                            },
                                            "amount": "7500",
                                            "amountUSD": "0.0017",
                                            "percentage": "0.0015",
                                            "included": true
                                        }
                                    ],
                                    "executionDuration": 0
                                },
                                "tool": "feeCollection",
                                "toolDetails": {
                                    "key": "feeCollection",
                                    "name": "Integrator Fee",
                                    "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/protocols/feeCollection.png"
                                }
                            },
                            {
                                "id": "93e003e3-9aed-4ab1-adb5-5c04a66d9fb7",
                                "type": "swap",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "4992500",
                                    "fromToken": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "226.4"
                                    },
                                    "toChainId": 1151111081099710,
                                    "toToken": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "0.999912"
                                    },
                                    "slippage": 0.005,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "tool": "jupiter",
                                    "fromAmount": "4992500",
                                    "executionDuration": 5,
                                    "gasCosts": [
                                        {
                                            "type": "SEND",
                                            "price": "1",
                                            "estimate": "14000",
                                            "limit": "18200",
                                            "amount": "14000",
                                            "amountUSD": "0.0032",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "226.4"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "included": false,
                                            "amount": "2039280",
                                            "amountUSD": "0.461692992",
                                            "description": "A deposit needed to open a new token account, paid in native SOL. This deposit can be refunded when the account is closed.",
                                            "name": "Rent Exemption Deposit",
                                            "percentage": "0",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "226.4"
                                            }
                                        }
                                    ],
                                    "approvalAddress": "1111111111111111111111111111111111111111111",
                                    "toAmount": "1135246",
                                    "toAmountMin": "1129570",
                                    "fromAmountUSD": "1.1303",
                                    "toAmountUSD": "1.1296"
                                },
                                "tool": "jupiter",
                                "toolDetails": {
                                    "key": "jupiter",
                                    "name": "Jupiter",
                                    "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/jupiter.svg"
                                }
                            }
                        ],
                        "integrator": "marhaba_defi"
                    }
                ]
            }
        ]
    },
    "status": 200
}
```

### Build transaction  
**API:**  
```
{{baseUrl}}/swap/transactions
```
**Method:** POST   
**Payload:**    
```
{
    "protocol":"lifi",
    "payload": [
                    {
                        "type": "lifi",
                        "id": "38c6fd54-4bb4-4bbe-83d7-d5fe1a28facb:0",
                        "tool": "jupiter",
                        "toolDetails": {
                            "key": "jupiter",
                            "name": "Jupiter",
                            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/jupiter.svg"
                        },
                        "action": {
                            "fromToken": {
                                "address": "11111111111111111111111111111111",
                                "chainId": 1151111081099710,
                                "symbol": "SOL",
                                "decimals": 9,
                                "name": "SOL",
                                "coinKey": "SOL",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                "priceUSD": "225.06"
                            },
                            "fromAmount": "5000000",
                            "toToken": {
                                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                "chainId": 1151111081099710,
                                "symbol": "USDT",
                                "decimals": 6,
                                "name": "USDT",
                                "coinKey": "USDT",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                "priceUSD": "1.001"
                            },
                            "fromChainId": 1151111081099710,
                            "toChainId": 1151111081099710,
                            "slippage": 0.9,
                            "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                            "toAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                        },
                        "estimate": {
                            "tool": "jupiter",
                            "approvalAddress": "0x1231DEB6f5749EF6cE6943a275A1D3E7486F4EaE",
                            "toAmountMin": "112759",
                            "toAmount": "1127590",
                            "fromAmount": "5000000",
                            "feeCosts": [
                                {
                                    "name": "LIFI Fixed Fee",
                                    "description": "Fixed LIFI fee, independent of any other fee",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "225.06"
                                    },
                                    "amount": "7500",
                                    "amountUSD": "0.0017",
                                    "percentage": "0.0015",
                                    "included": true
                                },
                                {
                                    "included": false,
                                    "amount": "2039280",
                                    "amountUSD": "0.4589603568",
                                    "description": "A deposit needed to open a new token account, paid in native SOL. This deposit can be refunded when the account is closed.",
                                    "name": "Rent Exemption Deposit",
                                    "percentage": "0",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "225.06"
                                    }
                                }
                            ],
                            "gasCosts": [
                                {
                                    "type": "SEND",
                                    "price": "1",
                                    "estimate": "144000",
                                    "limit": "144000",
                                    "amount": "144000",
                                    "amountUSD": "0.0324",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "225.06"
                                    }
                                }
                            ],
                            "executionDuration": 5,
                            "fromAmountUSD": "1.1253",
                            "toAmountUSD": "1.1287"
                        },
                        "includedSteps": [
                            {
                                "id": "72ef17c4-8ada-427f-a743-ca4af79fd344",
                                "type": "protocol",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "5000000",
                                    "fromToken": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "225.06"
                                    },
                                    "toChainId": 1151111081099710,
                                    "toToken": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "225.06"
                                    },
                                    "slippage": 0.9,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "fromAmount": "5000000",
                                    "toAmount": "4992500",
                                    "toAmountMin": "4992500",
                                    "tool": "feeCollection",
                                    "approvalAddress": "0x0000000000000000000000000000000000000000",
                                    "gasCosts": [
                                        {
                                            "type": "SEND",
                                            "price": "1",
                                            "estimate": "130000",
                                            "limit": "169000",
                                            "amount": "130000",
                                            "amountUSD": "0.0293",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "225.06"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "name": "LIFI Fixed Fee",
                                            "description": "Fixed LIFI fee, independent of any other fee",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "225.06"
                                            },
                                            "amount": "7500",
                                            "amountUSD": "0.0017",
                                            "percentage": "0.0015",
                                            "included": true
                                        }
                                    ],
                                    "executionDuration": 0
                                },
                                "tool": "feeCollection",
                                "toolDetails": {
                                    "key": "feeCollection",
                                    "name": "Integrator Fee",
                                    "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/protocols/feeCollection.png"
                                }
                            },
                            {
                                "id": "bd180bf7-d3f7-4a74-b2e0-e9406f0cb283",
                                "type": "swap",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "4992500",
                                    "fromToken": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "225.06"
                                    },
                                    "toChainId": 1151111081099710,
                                    "toToken": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "1.001"
                                    },
                                    "slippage": 0.9,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "tool": "jupiter",
                                    "fromAmount": "4992500",
                                    "executionDuration": 5,
                                    "gasCosts": [
                                        {
                                            "type": "SEND",
                                            "price": "1",
                                            "estimate": "14000",
                                            "limit": "18200",
                                            "amount": "14000",
                                            "amountUSD": "0.0032",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "225.06"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "included": false,
                                            "amount": "2039280",
                                            "amountUSD": "0.4589603568",
                                            "description": "A deposit needed to open a new token account, paid in native SOL. This deposit can be refunded when the account is closed.",
                                            "name": "Rent Exemption Deposit",
                                            "percentage": "0",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "225.06"
                                            }
                                        }
                                    ],
                                    "approvalAddress": "1111111111111111111111111111111111111111111",
                                    "toAmount": "1127590",
                                    "toAmountMin": "112759",
                                    "fromAmountUSD": "1.1236",
                                    "toAmountUSD": "0.1129"
                                },
                                "tool": "jupiter",
                                "toolDetails": {
                                    "key": "jupiter",
                                    "name": "Jupiter",
                                    "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/jupiter.svg"
                                }
                            }
                        ],
                        "integrator": "marhaba_defi"
                    }
                ]
}
```
**Response:**
```
{
    "message": "Success",
    "data": [
        {
            "protocol": "lifi",
            "approvalRequired": [],
            "fromToken": {
                "address": "11111111111111111111111111111111",
                "chainId": 1151111081099710,
                "symbol": "SOL",
                "decimals": 9,
                "name": "SOL",
                "coinKey": "SOL",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "priceUSD": "225.06"
            },
            "toToken": {
                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                "chainId": 1151111081099710,
                "symbol": "USDT",
                "decimals": 6,
                "name": "USDT",
                "coinKey": "USDT",
                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                "priceUSD": "1.001"
            },
            "txReq": {
                "data": "AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACAAQALFD8a4niCRYXdW9GZeM37E/WiVygKEIHsFyigvE7j3UIwHoxPq4mUSUyPHlwSh0RbKRfWDEPHmqlZFi9dYABZjTICO2B8x6Qd6di4eGExt38//83xvcZdTf2mKwFrH55d3BKmRVIj5tskp4vHR8XCrzbCauwaw1HPJzH/ku6bcxe7cTN9kd8r51/xwc6IwfXwKTzn7kVi9u4+BF+gf6rTEd1WdzRYdfSIFrvqY+VHkMzKx2zWH38U06/6r93MSOJKpO2N0i32wDKRMooPmooVGt5aN0HV7WanJ5FafYbPUOppuWAHLiOc/Mv6GlQhe1gJ8rzDMqpkOvkPdMc4HC2VIpvb7Xs1RIr8qssGfZ5MxuxsI7mRfUzyouUOffAzh6JnOCg9DdKCNU/vCuOw4ifTfNicomb7F93498t8zvvk69xVBqfVFxjHdMkoVmOYaR1etoteuKObS21cc1VbIQAAAAABYj4LZPQpZqHim3kYMDMTCFcP762KOy/VfAjkPPeoWQMGRm/lIRcy/+ytunLDm+e8jOW7xfcSayxDmzpAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACMlyWPTiSJ8bs9ECkUjg2DC1oTmdr/EIQEjnvY2+n4WQbd9uHXZaGT2cvhRs7reawctIXtX1s3kTqM9YV+/wCpzgEOYK/tsicXvWMZL1QUWj+WWjO7gtLHAp6yzh4ggmQEedVb8jHAbu50xW7OaBUH/bGy3qP0jlECsc2iVrwTj5qAC/9MhzaIlsIPwUBz6/HLWqN1/oH+Tb3IK6Tft154tD/6J/XX9kp0wJsfKVh53ksJqzbfyd1RSzIap7OM5ej7EOss4VVKWb9KhbBZOQMlM6awRgWAaPWiV8MqDCfLGQoJAgoLCQB1Oj6VZzfXAAwABQLAXBUADAAJA0ANAwAAAAAADQIAAQwCAAAATB0AAAAAAAAOBgACACINDwEBDQIAAgwCAAAA9C1MAAAAAAAPAQIBEQ4GAAMAEA0PAQERMw8SAAIEBQMiEBERExEqDyssEgQgBiEHIxIkFAYIFRYXDxgZGhsRJRIIBRwdHh8mJygpDyzBIJszQdacgQIDAAAAAGQAARpkAQI5ZAID9C1MAAAAAAB9OREAAAAAACgjAA8DAgAAAQkDWHNoGXu8V04FYpYsVCl05eM7k2SGK5k1FU5d3z6HcRAIHGoVGBYXGmkDEBtsWX05K6qoNBpFvohhQGiBxG4ZEV+GAgS6FrxyNTh9k9oEHggKGwUCCQEDB80GB4k074aeoU4PZVq+MWo8TIg1aAI3gdQLJIhHkp6pAg4NAwsRCg=="
            }
        }
    ],
    "status": 200
}
```

### Transaction status   
**API:**  
```
{{baseUrl}}/swap/status
```
**Method:** GET       
**Params:**   
```
protocol: enum // required and possible enums are (lifi, letsexchange, socket)
txHash: string // required
fromChain: enum // required and possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
toChain: enum // optional and possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
```
**Response:**
```
{
    "message": "Transaction status",
    "data": {
        "status": "DONE",
        "substatus": "COMPLETED",
        "remarks": "COMPLETED",
        "sending": {
            "txHash": "0x15a1b64506787bc7ae2ef3fd494e3e5fe35fb9f0396a8f587b57c2dfbc8372d6",
            "txLink": "https://bscscan.com/tx/0x15a1b64506787bc7ae2ef3fd494e3e5fe35fb9f0396a8f587b57c2dfbc8372d6",
            "amount": "10000000000000000",
            "chainId": 56,
            "token": {
                "address": "0x0000000000000000000000000000000000000000",
                "chainId": 56,
                "symbol": "BNB",
                "name": "BNB"
            }
        },
        "receiving": {
            "txHash": "0xf3e85b1e5927b9e388c39d5a327c585f3752775014a7770ff4084cf910f1579d",
            "txLink": "https://polygonscan.com/tx/0xf3e85b1e5927b9e388c39d5a327c585f3752775014a7770ff4084cf910f1579d",
            "amount": "10095601280555823590",
            "chainId": 137,
            "token": {
                "address": "0x0000000000000000000000000000000000000000",
                "chainId": 137,
                "symbol": "MATIC",
                "name": "MATIC"
            }
        }
    },
    "status": 200
}
```