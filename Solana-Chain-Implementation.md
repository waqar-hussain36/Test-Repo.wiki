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

**Note:** **Version** and **walletAddress** will be removed after Minor release.    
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
fromToken: number // required token id
toToken: number // required token id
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
                "fromAmount": "1000000",
                "fromAmountUSD": "0.9992",
                "fromToken": {
                    "symbol": "USDT",
                    "decimals": 6,
                    "chainId": 1151111081099710,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                    "blockChain": 501
                },
                "toToken": {
                    "symbol": "SOL",
                    "decimals": 9,
                    "chainId": 1151111081099710,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "blockChain": 501
                },
                "toAmount": "4347231",
                "toAmountMin": "434723",
                "toAmountUSD": "1.0085",
                "gasCostUSD": 0.5064721744,
                "tags": [
                    "RECOMMENDED",
                    "CHEAPEST",
                    "FASTEST"
                ],
                "executionTime": 5,
                "steps": [
                    {
                        "type": "lifi",
                        "id": "e4a2dd21-0540-4cd8-9935-80a0e94bd4c7:0",
                        "tool": "jupiter",
                        "toolDetails": {
                            "key": "jupiter",
                            "name": "Jupiter",
                            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/jupiter.svg"
                        },
                        "action": {
                            "fromToken": {
                                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                "chainId": 1151111081099710,
                                "symbol": "USDT",
                                "decimals": 6,
                                "name": "USDT",
                                "coinKey": "USDT",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                "priceUSD": "0.999181"
                            },
                            "fromAmount": "1000000",
                            "toToken": {
                                "address": "11111111111111111111111111111111",
                                "chainId": 1151111081099710,
                                "symbol": "SOL",
                                "decimals": 9,
                                "name": "SOL",
                                "coinKey": "SOL",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                "priceUSD": "231.98"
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
                            "toAmountMin": "434723",
                            "toAmount": "4347231",
                            "fromAmount": "1000000",
                            "feeCosts": [
                                {
                                    "name": "LIFI Fixed Fee",
                                    "description": "Fixed LIFI fee, independent of any other fee",
                                    "token": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "0.999181"
                                    },
                                    "amount": "1500",
                                    "amountUSD": "0.0015",
                                    "percentage": "0.0015",
                                    "included": true
                                },
                                {
                                    "included": false,
                                    "amount": "2039280",
                                    "amountUSD": "0.4730721744",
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
                                        "priceUSD": "231.98"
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
                                    "amountUSD": "0.0334",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "231.98"
                                    }
                                }
                            ],
                            "executionDuration": 5,
                            "fromAmountUSD": "0.9992",
                            "toAmountUSD": "1.0085"
                        },
                        "includedSteps": [
                            {
                                "id": "00f3a289-c44c-4c68-b9b3-938caeebc126",
                                "type": "protocol",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "1000000",
                                    "fromToken": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "0.999181"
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
                                        "priceUSD": "0.999181"
                                    },
                                    "slippage": 0.9,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "fromAmount": "1000000",
                                    "toAmount": "998500",
                                    "toAmountMin": "998500",
                                    "tool": "feeCollection",
                                    "approvalAddress": "0x0000000000000000000000000000000000000000",
                                    "gasCosts": [
                                        {
                                            "type": "SEND",
                                            "price": "1",
                                            "estimate": "130000",
                                            "limit": "169000",
                                            "amount": "130000",
                                            "amountUSD": "0.0302",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "231.98"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "name": "LIFI Fixed Fee",
                                            "description": "Fixed LIFI fee, independent of any other fee",
                                            "token": {
                                                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                                "chainId": 1151111081099710,
                                                "symbol": "USDT",
                                                "decimals": 6,
                                                "name": "USDT",
                                                "coinKey": "USDT",
                                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                                "priceUSD": "0.999181"
                                            },
                                            "amount": "1500",
                                            "amountUSD": "0.0015",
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
                                "id": "cff6b01f-c987-4e8a-a382-9fa850a17ed0",
                                "type": "swap",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "998500",
                                    "fromToken": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "0.999181"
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
                                        "priceUSD": "231.98"
                                    },
                                    "slippage": 0.9,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "tool": "jupiter",
                                    "fromAmount": "998500",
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
                                                "priceUSD": "231.98"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "included": false,
                                            "amount": "2039280",
                                            "amountUSD": "0.4730721744",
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
                                                "priceUSD": "231.98"
                                            }
                                        }
                                    ],
                                    "approvalAddress": "1111111111111111111111111111111111111111111",
                                    "toAmount": "4347231",
                                    "toAmountMin": "434723",
                                    "fromAmountUSD": "0.9977",
                                    "toAmountUSD": "0.1008"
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

**Retrieve steps from the get routes API and provide them in the built transaction API payload**   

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
                        "id": "e4a2dd21-0540-4cd8-9935-80a0e94bd4c7:0",
                        "tool": "jupiter",
                        "toolDetails": {
                            "key": "jupiter",
                            "name": "Jupiter",
                            "logoURI": "https://raw.githubusercontent.com/lifinance/types/main/src/assets/icons/exchanges/jupiter.svg"
                        },
                        "action": {
                            "fromToken": {
                                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                "chainId": 1151111081099710,
                                "symbol": "USDT",
                                "decimals": 6,
                                "name": "USDT",
                                "coinKey": "USDT",
                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                "priceUSD": "0.999181"
                            },
                            "fromAmount": "1000000",
                            "toToken": {
                                "address": "11111111111111111111111111111111",
                                "chainId": 1151111081099710,
                                "symbol": "SOL",
                                "decimals": 9,
                                "name": "SOL",
                                "coinKey": "SOL",
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                "priceUSD": "231.98"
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
                            "toAmountMin": "434723",
                            "toAmount": "4347231",
                            "fromAmount": "1000000",
                            "feeCosts": [
                                {
                                    "name": "LIFI Fixed Fee",
                                    "description": "Fixed LIFI fee, independent of any other fee",
                                    "token": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "0.999181"
                                    },
                                    "amount": "1500",
                                    "amountUSD": "0.0015",
                                    "percentage": "0.0015",
                                    "included": true
                                },
                                {
                                    "included": false,
                                    "amount": "2039280",
                                    "amountUSD": "0.4730721744",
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
                                        "priceUSD": "231.98"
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
                                    "amountUSD": "0.0334",
                                    "token": {
                                        "address": "11111111111111111111111111111111",
                                        "chainId": 1151111081099710,
                                        "symbol": "SOL",
                                        "decimals": 9,
                                        "name": "SOL",
                                        "coinKey": "SOL",
                                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                        "priceUSD": "231.98"
                                    }
                                }
                            ],
                            "executionDuration": 5,
                            "fromAmountUSD": "0.9992",
                            "toAmountUSD": "1.0085"
                        },
                        "includedSteps": [
                            {
                                "id": "00f3a289-c44c-4c68-b9b3-938caeebc126",
                                "type": "protocol",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "1000000",
                                    "fromToken": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "0.999181"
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
                                        "priceUSD": "0.999181"
                                    },
                                    "slippage": 0.9,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "fromAmount": "1000000",
                                    "toAmount": "998500",
                                    "toAmountMin": "998500",
                                    "tool": "feeCollection",
                                    "approvalAddress": "0x0000000000000000000000000000000000000000",
                                    "gasCosts": [
                                        {
                                            "type": "SEND",
                                            "price": "1",
                                            "estimate": "130000",
                                            "limit": "169000",
                                            "amount": "130000",
                                            "amountUSD": "0.0302",
                                            "token": {
                                                "address": "11111111111111111111111111111111",
                                                "chainId": 1151111081099710,
                                                "symbol": "SOL",
                                                "decimals": 9,
                                                "name": "SOL",
                                                "coinKey": "SOL",
                                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                                                "priceUSD": "231.98"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "name": "LIFI Fixed Fee",
                                            "description": "Fixed LIFI fee, independent of any other fee",
                                            "token": {
                                                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                                "chainId": 1151111081099710,
                                                "symbol": "USDT",
                                                "decimals": 6,
                                                "name": "USDT",
                                                "coinKey": "USDT",
                                                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                                "priceUSD": "0.999181"
                                            },
                                            "amount": "1500",
                                            "amountUSD": "0.0015",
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
                                "id": "cff6b01f-c987-4e8a-a382-9fa850a17ed0",
                                "type": "swap",
                                "action": {
                                    "fromChainId": 1151111081099710,
                                    "fromAmount": "998500",
                                    "fromToken": {
                                        "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                                        "chainId": 1151111081099710,
                                        "symbol": "USDT",
                                        "decimals": 6,
                                        "name": "USDT",
                                        "coinKey": "USDT",
                                        "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                                        "priceUSD": "0.999181"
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
                                        "priceUSD": "231.98"
                                    },
                                    "slippage": 0.9,
                                    "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                                },
                                "estimate": {
                                    "tool": "jupiter",
                                    "fromAmount": "998500",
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
                                                "priceUSD": "231.98"
                                            }
                                        }
                                    ],
                                    "feeCosts": [
                                        {
                                            "included": false,
                                            "amount": "2039280",
                                            "amountUSD": "0.4730721744",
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
                                                "priceUSD": "231.98"
                                            }
                                        }
                                    ],
                                    "approvalAddress": "1111111111111111111111111111111111111111111",
                                    "toAmount": "4347231",
                                    "toAmountMin": "434723",
                                    "fromAmountUSD": "0.9977",
                                    "toAmountUSD": "0.1008"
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
                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                "chainId": 1151111081099710,
                "symbol": "USDT",
                "decimals": 6,
                "name": "USDT",
                "coinKey": "USDT",
                "logoURI": "https://raw.githubusercontent.com/trustwallet/assets/master/blockchains/ethereum/assets/0xdAC17F958D2ee523a2206206994597C13D831ec7/logo.png",
                "priceUSD": "0.999181"
            },
            "toToken": {
                "address": "11111111111111111111111111111111",
                "chainId": 1151111081099710,
                "symbol": "SOL",
                "decimals": 9,
                "name": "SOL",
                "coinKey": "SOL",
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "priceUSD": "231.98"
            },
            "txReq": {
                "data": "AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACAAQALFD8a4niCRYXdW9GZeM37E/WiVygKEIHsFyigvE7j3UIwBVcdF9lftxu+RfTF0gCCX2Fg8El1vGZizQeUu5418NQSpkVSI+bbJKeLx0fFwq82wmrsGsNRzycx/5Lum3MXuwI7YHzHpB3p2Lh4YTG3fz//zfG9xl1N/aYrAWsfnl3cO7sAR2gDS0+R1HXkqqjr0Wo3+auYeJQtq0il4DAumgiiHZpJZ1Uy9xq1yiOta3BcBOI7Dv+jmETs0W7Leny+Au3lmUk+AGboT02FkLff2iWDfHa8/ybUT6mxDB6GLfUghVqK1IiaBXAGIagA/r0hxN1Ges6Ep4BZMiVxS30pzgjfsLhf7Ff9NofcPgIyAbMytm5ggTyKwmR+JqgXUXARVSg9DdKCNU/vCuOw4ifTfNicomb7F93498t8zvvk69xVBqfVFxjHdMkoVmOYaR1etoteuKObS21cc1VbIQAAAAABYj4LZPQpZqHim3kYMDMTCFcP762KOy/VfAjkPPeoWQMGRm/lIRcy/+ytunLDm+e8jOW7xfcSayxDmzpAAAAAjJclj04kifG7PRApFI4NgwtaE5na/xCEBI572Nvp+FkejE+riZRJTI8eXBKHRFspF9YMQ8eaqVkWL11gAFmNMgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABt324ddloZPZy+FGzut5rBy0he1fWzeROoz1hX7/AKkEedVb8jHAbu50xW7OaBUH/bGy3qP0jlECsc2iVrwTj09LbA5BCP0qaiR46uCsxZ2yG7Tt9RHBYs9gLR4MCQH7tD/6J/XX9kp0wJsfKVh53ksJqzbfyd1RSzIap7OM5egaZu5bJcKt+jwtg+joGLL5z7lnKJmendq7wCpEWMCbGAgJAgoLCQCge5jUUIPXAAwABQLxtwYADAAJA0iPCQAAAAAADQYAAQ4sDxABARAEAiwBAAoM3AUAAAAAAAAGDQYAAwAmDxABARE9EBIAAgQFAywmERETEScYJxkaBAYtLBsnEhAQKCcHES4cBggdHh8gISIjJCUSLxARESkqFBUIBRYXEisQES3BIJszQdacgQcDAAAAJmQAARNkAQISAWQCA2Q8DwAAAAAALVdCAAAAAAAoIwAQAwMAAAEJA8H6IzjCISU5n0xKHiocvZsbu6SQhDvAH+28mT7gSfwLBB0bFRkGKJH6EhgWaUgkZ9/ZRwEqAIDSna40+Y9hacBiwMARfu9XTeHxPWoEmJZZlwRYXGtqirxQrBuVKdpIfxMlxzNkjYukq+jfpbxtlFoiMhCvDcgKMTg5NjMuNy0wNAA="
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
txHash: string // required e.g 5Mtjycdap9YHsCjHUQ19GAAANmEVxtZiXhkgMf88J5yb34HWoJyQgcbXTPwq6ybAjtyeKTJMHPJWntfkfZZNYpQH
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
            "txHash": "5Mtjycdap9YHsCjHUQ19GAAANmEVxtZiXhkgMf88J5yb34HWoJyQgcbXTPwq6ybAjtyeKTJMHPJWntfkfZZNYpQH",
            "txLink": "https://explorer.solana.com/tx/5Mtjycdap9YHsCjHUQ19GAAANmEVxtZiXhkgMf88J5yb34HWoJyQgcbXTPwq6ybAjtyeKTJMHPJWntfkfZZNYpQH",
            "amount": "1000000",
            "chainId": 1151111081099710,
            "token": {
                "address": "Es9vMFrzaCERmJfrF4H2FYD4KCoNkY11McCe8BenwNYB",
                "chainId": 1151111081099710,
                "symbol": "USDT",
                "name": "USDT"
            }
        },
        "receiving": {
            "txHash": "5Mtjycdap9YHsCjHUQ19GAAANmEVxtZiXhkgMf88J5yb34HWoJyQgcbXTPwq6ybAjtyeKTJMHPJWntfkfZZNYpQH",
            "txLink": "https://explorer.solana.com/tx/5Mtjycdap9YHsCjHUQ19GAAANmEVxtZiXhkgMf88J5yb34HWoJyQgcbXTPwq6ybAjtyeKTJMHPJWntfkfZZNYpQH",
            "amount": "4335890",
            "chainId": 1151111081099710,
            "token": {
                "address": "11111111111111111111111111111111",
                "chainId": 1151111081099710,
                "symbol": "SOL",
                "name": "SOL"
            }
        }
    },
    "status": 200
}
```

## NFTs  
### Get nfts     
* **Version** will be removed after the Minor release      
* Possible chain types are (evm, svm)   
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
walletAddresses: [{}] // required if version = 2 , e.g [{"walletAddress":"0xfD45742D17Eef5Fa754364253807989C675b6e17","chainType":"evm"},{"walletAddress":"DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff","chainType":"svm"}]
blockChain: enum // optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501)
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
                "tokenAddress": "4zHVVeEN5vLjhBdFzcLkKGVeaCJCRFurSYvgr429STeH",
                "tokenId": "4zHVVeEN5vLjhBdFzcLkKGVeaCJCRFurSYvgr429STeH",
                "quantity": "1",
                "tokenType": "metadata",
                "name": "Claynosaurz",
                "symbol": "DINO",
                "tokenUri": "https://arweave.net/IDngljzpsO7VCikNFD7V6kbuFXkUkEr6RLrJNRMHTss/3103.json",
                "metadata": {
                    "tokenId": "4zHVVeEN5vLjhBdFzcLkKGVeaCJCRFurSYvgr429STeH",
                    "imageUrl": "https://nftstorage.link/ipfs/bafybeia6djkwwi2r6ttrj72ksyltabcvuccub26zrfblherc57s2357sva/3102.gif",
                    "tokenUri": "https://arweave.net/IDngljzpsO7VCikNFD7V6kbuFXkUkEr6RLrJNRMHTss/3103.json",
                    "tokenName": "Claynosaurz #3103",
                    "description": "Claynosaurz is a collection of 10,000 3D animated NFTs. Helmed by a team of leading animation and game industry artists, Claynosaurz aims to rewrite the narrative on how successful IP can be built out of web3. With massive potential for scaling, the Genesis collection is an all access pass to our Universe.",
                    "attributes": [
                        {
                            "trait_type": "Edition",
                            "value": "First"
                        },
                        {
                            "trait_type": "Species",
                            "value": "Stego"
                        },
                        {
                            "trait_type": "Skin",
                            "value": "Mirage"
                        },
                        {
                            "trait_type": "Color",
                            "value": "Volcanic"
                        },
                        {
                            "trait_type": "Motion",
                            "value": "Walk"
                        },
                        {
                            "trait_type": "Mood",
                            "value": "Scared"
                        },
                        {
                            "trait_type": "Background",
                            "value": "Sky"
                        },
                        {
                            "trait_type": "Layer Count",
                            "value": "3"
                        },
                        {
                            "trait_type": "Back",
                            "value": "On"
                        },
                        {
                            "trait_type": "Belly",
                            "value": "On"
                        },
                        {
                            "trait_type": "Pattern",
                            "value": "On"
                        },
                        {
                            "trait_type": "Details",
                            "value": "Off"
                        }
                    ],
                    "blockChain": 501,
                    "contractAddress": "4zHVVeEN5vLjhBdFzcLkKGVeaCJCRFurSYvgr429STeH",
                    "createdAt": "2024-12-18T12:38:54.079Z"
                },
                "tokenMetadata": {
                    "tokenId": "4zHVVeEN5vLjhBdFzcLkKGVeaCJCRFurSYvgr429STeH",
                    "imageUrl": "https://nftstorage.link/ipfs/bafybeia6djkwwi2r6ttrj72ksyltabcvuccub26zrfblherc57s2357sva/3102.gif",
                    "tokenUri": "https://arweave.net/IDngljzpsO7VCikNFD7V6kbuFXkUkEr6RLrJNRMHTss/3103.json",
                    "tokenName": "Claynosaurz #3103",
                    "description": "Claynosaurz is a collection of 10,000 3D animated NFTs. Helmed by a team of leading animation and game industry artists, Claynosaurz aims to rewrite the narrative on how successful IP can be built out of web3. With massive potential for scaling, the Genesis collection is an all access pass to our Universe.",
                    "attributes": [
                        {
                            "trait_type": "Edition",
                            "value": "First"
                        },
                        {
                            "trait_type": "Species",
                            "value": "Stego"
                        },
                        {
                            "trait_type": "Skin",
                            "value": "Mirage"
                        },
                        {
                            "trait_type": "Color",
                            "value": "Volcanic"
                        },
                        {
                            "trait_type": "Motion",
                            "value": "Walk"
                        },
                        {
                            "trait_type": "Mood",
                            "value": "Scared"
                        },
                        {
                            "trait_type": "Background",
                            "value": "Sky"
                        },
                        {
                            "trait_type": "Layer Count",
                            "value": "3"
                        },
                        {
                            "trait_type": "Back",
                            "value": "On"
                        },
                        {
                            "trait_type": "Belly",
                            "value": "On"
                        },
                        {
                            "trait_type": "Pattern",
                            "value": "On"
                        },
                        {
                            "trait_type": "Details",
                            "value": "Off"
                        }
                    ],
                    "blockChain": 501,
                    "contractAddress": "4zHVVeEN5vLjhBdFzcLkKGVeaCJCRFurSYvgr429STeH",
                    "createdAt": "2024-12-18T12:38:54.079Z"
                }
            }
        ],
        "total": 1
    },
    "status": 200
}
```

## Sahal Info   
### Get sahal info    

**Note:** If platformFee is 0 in solConfig object then there is no need to add second instruction in the transaction object.   

**API:**   
```
{{baseUrl}}/sahalinfo
```
**Method:** GET       
**Params:**  
```
onlyAppVersion: boolean // optional and default false
```
**Responses:**   
* Response if onlyAppVersion : true    
```
{
    "message": "sahal info",
    "data": {
        "sahalInfo": {
            "iosVersion": "3.01.25",
            "androidVersion": "3.01.25",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920"
        }
    },
    "status": 200
}
```

* Response if onlyAppVersion : false or not provided in the params.       
 ```
{
    "message": "sahal info",
    "data": {
        "sahalInfo": {
            "id": 1,
            "iosVersion": "3.01.25",
            "androidVersion": "3.01.25",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920",
            "referralBaseLink": "https://mrhb.network/",
            "referralUriPrefix": "https://mrhb.network/",
            "sahalReferralDescription": "<p>Sahal referral description</p>",
            "minBalanceForReferral": "0.1",
            "referralBalanceHoldingDays": "0.0104",
            "tokenDisableDays": "0",
            "privacyPolicy": "privacy policy for sahal wallet.",
            "termsAndConditions": "<p>terms and conditions for Sahal wallet</p>",
            "platformSwapFee": "0.5",
            "maxPlatformSwapFee": "5",
            "gateCurrencies": "USDT,ETH,BTC",
            "gateMerchantId": "144768100",
            "bitcoinBlockHash": "000000000000000000021247deffdda2732bc501312f27169fca030f02c92415",
            "lifiSwapFee": "0",
            "isUnderMaintenance": false,
            "maintenanceDescription": "Sahal Wallet will be under maintenance for 30 to 60 minutes today at 6 P.M ",
            "emplifaiUrl": "https://api.studio.thegraph.com/query/49464/lh-subgraph/version/latest",
            "appsStatus": {
                "mpower": true,
                "tijarx": false,
                "miro": true,
                "emplifai": false
            },
            "solConfig": {
                "feeReceiver": "EFcZTAvMDQvDHdFTBK18VPMzuF61DTpmmHhcuDZfmbEp",
                "feePayer": "7jQ6JoHeWxvXncorS2HYNJdA5ud1yT9bBh23XuRF3WUQ",
                "platformFee": 0.01,
                "gasRelayerFee": 0.01
            },
            "createdAt": "2022-06-24T02:45:46.305Z",
            "updatedAt": "2024-12-18T13:01:40.646Z"
        }
    },
    "status": 200
}
```  

## Solana   
### Gas relayer transaction request    
In the Solana gas relayer transaction the gas fee is paid by the platform and deducted from the user in any spl token. The transaction is sent on behalf of the user and the required fee (native Solana) is paid by the platform.   
 
* **Note:** The **platform relayer fee** is incorporated into the transaction fee     
* Amount to send to the fee receiver wallet: **estimatedTxFee + platformRelayerFee**    
* You can retrieve **feeReceiver,feePayer, gasRelayerFee** from the solConfig object given in the sahal info API   

**Formula to calculate the platform fee**   
```
const platformRelayerFee = (gasRelayerFee / currentTokenPrice) * 10 ** tokenDecimals
```
**API:**   
```
{{baseUrl}}/solana/gas/relayer/tx
```
**Method:** POST        
**Payload:**  
```
{ 
// The serialized transaction in Base64 format
"serializedTxBase64":"AgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAB+wCdN1LQtDkLdqhm7dFVu3X5SwMaHVMt2JiBeZuZVdBAgfj5UPoufL53Nvfw+Q00encMb4Hl6P+biqGD8ASYAAgEBBj8a4niCRYXdW9GZeM37E/WiVygKEIHsFyigvE7j3UIw2IFlmY6lQVl9SLq8eieAXYCXVGXo2g4u4HlMG97i9t9DDrkmLhMMgqmSpZQVNglEXYmwXSeIU9aOIIJEAMVUWY+UJv391AhVBOgq0C04Z6gHhHavIYzGeQK4+ljRPllPyl1uiySd5ZRJ43QPoZACfjnlMNoyrNYdW8lR0fWo4rYG3fbh12Whk9nL4UbO63msHLSF7V9bN5E6jPWFfv8AqYKr4rXMnPUB15qrjKnWG8k/i6SbXEatbU3iAAlNKWE8AgUDAwQBCQOAlpgAAAAAAAUDAwIBCQNQwwAAAAAAAA=="
}
```
**Responses:**   
```
{
    "message": "Success",
    "data": {
        "txHash": "5qcGV5tumQqVLEcppSXyXmJK4TXwv4VRPX24KRGFTFUgYWDuxsyhub7QYUDr7i9Uv2A2kc5xcfMv5PMHjLKf48Ar"
    },
    "status": 200
}
```
### Here are examples of transactions:   
* **Native transfer**   
```
async function solanaNativeTransfer() {
    try {
        const fromPrivateKey = ''
        const fromWallet = Keypair.fromSecretKey(Uint8Array.from(bs58.decode(fromPrivateKey)))
        const recipientPublicKey = new PublicKey('cEcuxaa9DByv3WKfaRiMEyqJTMFYuSJChsDrQB95dwh')
        const feePayer = new PublicKey('7jQ6JoHeWxvXncorS2HYNJdA5ud1yT9bBh23XuRF3WUQ')
        const feeReceiver = new PublicKey('EFcZTAvMDQvDHdFTBK18VPMzuF61DTpmmHhcuDZfmbEp')

        // Amount to send in lamports (1 SOL = 1,000,000,000 lamports)
        const amountToSend = 100000000 // Sending 0.1 SOL

        // Create the transaction
        const transaction = new Transaction().add(
            SystemProgram.transfer({
                fromPubkey: fromWallet.publicKey,
                toPubkey: recipientPublicKey,
                lamports: amountToSend,
            })
        )

        // add instructions for fee receiver 
        transaction.add(
            SystemProgram.transfer({
                fromPubkey: fromWallet.publicKey,
                toPubkey: feeReceiver,
                lamports: 10000,  // platform fee will be included
            })
        )

        // Fetch recent blockhash
        const { blockhash } = await connection.getLatestBlockhash()
        transaction.recentBlockhash = blockhash
        transaction.feePayer = feePayer // Set fee payer here
        // Sign with Wallet A
        transaction.partialSign(fromWallet)
        // Serialize the transaction to Base64
        const serializedTransaction = transaction.serialize({ requireAllSignatures: false })
        // await this.gasSupponserdTx(serializedTransaction)
        console.log("Serialized Transaction:", serializedTransaction.toString('base64'))

        return serializedTransaction
    } catch (error) {
        throw error
    }
}
```

* **Spl tokens transfer**  
```
async function SolanaSpltokenTransfer() {
    try {
        const fromPrivateKey = ''
        const toWallet = new PublicKey('cEcuxaa9DByv3WKfaRiMEyqJTMFYuSJChsDrQB95dwh')
        const fromWallet = Keypair.fromSecretKey(Uint8Array.from(bs58.decode(fromPrivateKey)))
        const mintAddrPubKey = new PublicKey('Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr')
        const feePayer = new PublicKey('7jQ6JoHeWxvXncorS2HYNJdA5ud1yT9bBh23XuRF3WUQ')
        const feeReceiver = new PublicKey('EFcZTAvMDQvDHdFTBK18VPMzuF61DTpmmHhcuDZfmbEp')

        // Get associated token addresses
        const transaction = new Transaction()

        //Get associated token addresses and Ensure associated token accounts exist
        const fromTokenAccount = await appendTokenIfNotExist(
            transaction,
            fromWallet.publicKey,
            fromWallet.publicKey,
            mintAddrPubKey
        )
        const toTokenAccount = await appendTokenIfNotExist(
            transaction,
            fromWallet.publicKey,
            toWallet,
            mintAddrPubKey
        )
        const feePayerTokenAccount = await appendTokenIfNotExist(
            transaction,
            fromWallet.publicKey,
            feeReceiver,
            mintAddrPubKey
        )

        // Add transfer instruction for SPL token transfer
        transaction.add(
            createTransferInstruction(
                fromTokenAccount,
                toTokenAccount,
                fromWallet.publicKey, // Authority (needs to sign)
                10000000, // Amount to transfer in lamports
                [],
                TOKEN_PROGRAM_ID
            )
        )

        // Add gas fee transfer instruction
        const gasFee = 15000 // Gas fee in USDC lamports
        transaction.add(
            createTransferInstruction(
                fromTokenAccount,
                feePayerTokenAccount,
                fromWallet.publicKey, // Authority (needs to sign)
                gasFee,
                [],
                TOKEN_PROGRAM_ID
            )
        )

        // Set fee payer
        transaction.feePayer = feePayer
        // Fetch recent blockhash
        const { blockhash } = await connection.getLatestBlockhash()
        transaction.recentBlockhash = blockhash
        // fetch estimated tx fee
        const estimatedFeeInLamports = (await connection.getFeeForMessage(transaction.compileMessage()))
            .value

        // Sign with `fromWallet` (required for SPL transfers)
        transaction.partialSign(fromWallet)
        // Serialize the transaction and send to the backend
        const serializedTransaction = transaction.serialize({ requireAllSignatures: false }).toString('base64')
        console.log(serializedTransaction);
    } catch (error) {
        throw error
    }
}

async function appendTokenIfNotExist(
    transaction,
    fromPubKey,
    toPubKey,
    mintPubKey
) {
    try {
        const associatedToken = await getAssociatedTokenAddress(mintPubKey, toPubKey)

        const tokenAccountInfo = await connection.getAccountInfo(associatedToken)
        if (!tokenAccountInfo) {
            transaction.add(createAssociatedTokenAccountInstruction(fromPubKey, associatedToken, toPubKey, mintPubKey))
        }
        return associatedToken
    } catch (error) {
        this.sharedService.sendError(error, this.gasSupponserd.name)
    }
}
```
## Esim  
### Purchase package     
This endpoint is used to place Esim pre-orders for both data-only and data-voice-sms bundles.   
**API:**
```
{{baseUrl}}/esim/purchase/package
```
**Method:** POST  
**Body Params:**
```
pkgId: number // required
userApp: enum // required and possible enums are (GATE,SAHAL)
walletAddr:: string // required
currency: string // required if user app is GATE
tokenId: number // required if user app is SAHAL
promoCode: string // optional
```

**Payload example:**
```
{
    "pkgId":406190,
    "userApp":"SAHAL",
    "walletAddr":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
    "tokenId":214
    // "currency":"usdt"
}
```
**Response:**   
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 1037,
            "convenienceFee": 0,
            "conversionRate": 211.42792145,
            "orderCost": 0.02344298,
            "totalAmount": 4.9565,
            "orderCostInUsd": 4.9565,
            "itemCost": 4.9565,
            "discountedItemCost": 4.9565,
            "totalDiscountInUsd": 0,
            "discountPercentage": 0,
            "originalOrderCost": 0.02344298,
            "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "orderType": null,
            "blockChain": 501,
            "orderExpiredAt": 1734594498207,
            "locationCode": null,
            "tokenId": {
                "id": 214,
                "name": "solana",
                "symbol": "sol",
                "blockChain": 501,
                "decimals": 9,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "address": "0x0000000000dead"
            },
            "pkgId": {
                "id": 406190,
                "name": "1GB Den Global Data for 30 days",
                "price": 4.9565,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": "MINUTES",
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "GLOBAL",
                "discountPercentage": 0,
                "platformFee": 0,
                "platformFeePercentage": 0
            },
            "item": {
                "id": 406190,
                "name": "1GB Den Global Data for 30 days",
                "price": 4.9565,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": "MINUTES",
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "GLOBAL",
                "discountPercentage": 0,
                "platformFee": 0,
                "platformFeePercentage": 0
            }
        }
    },
    "status": 200
}
```  
### Apply promo code   
This API is used to apply a promo code after placing a pre-order.      
**API:**
```
{{baseUrl}}/esim/preorder
```
**Method:** PUT  
**Body Params:**
```
orderId: number // required
promoCode: string // required
```  
**payload example:**
```
{
    "orderId":1037,
    "promoCode":"new test"
}
```
**Response:**
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        "order": {
            "id": 1037,
            "convenienceFee": 0,
            "conversionRate": 211.42792145,
            "orderCost": 0.02191918,
            "totalAmount": 4.6343275,
            "orderCostInUsd": 4.6343275,
            "itemCost": 4.9565,
            "discountedItemCost": 4.6343275,
            "totalDiscountInUsd": 0.3221725,
            "discountPercentage": 6.5,
            "originalOrderCost": 0.02344298,
            "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "orderType": null,
            "blockChain": 501,
            "orderExpiredAt": 1734594498207,
            "locationCode": null,
            "tokenId": {
                "id": 214,
                "name": "solana",
                "symbol": "sol",
                "blockChain": 501,
                "decimals": 9,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "address": "0x0000000000dead"
            },
            "pkgId": {
                "id": 406190,
                "name": "1GB Den Global Data for 30 days",
                "price": 4.9565,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": "MINUTES",
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "GLOBAL",
                "discountPercentage": 0,
                "platformFee": 0,
                "platformFeePercentage": 0
            },
            "item": {
                "id": 406190,
                "name": "1GB Den Global Data for 30 days",
                "price": 4.9565,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": "MINUTES",
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "GLOBAL",
                "discountPercentage": 0,
                "platformFee": 0,
                "platformFeePercentage": 0
            },
            "promoCode": {
                "id": 33,
                "promoCode": "new test",
                "discountPercentage": 6.5
            }
        }
    },
    "status": 200
}
```
### Payment confirmation     
**API:**
```
{{baseUrl}}/esim/order/update
```
**Method:** PUT  
**Body Params:**
```
orderId: number // required
txHash: string // required
```  
**payload example:**
```
{
    "orderId":1037,
    "txHash":"3i7VmvszPyahTimHTvtNLoPQNyc6bHYUnEpF5xXvyAa7BzGmGnVGuKyVU21XiAXWXFSs9TTZ6TYZP531pWHFoYDb"
}
```
**Response:**
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 1030,
            "orderStatus": "AWAITING CONFIRMATION",
            "txHash": "3i7VmvszPyahTimHTvtNLoPQNyc6bHYUnEpF5xXvyAa7BzGmGnVGuKyVU21XiAXWXFSs9TTZ6TYZP531pWHFoYDb"
        }
    },
    "status": 200
}
```
### Order history     
* Initially, we collect all wallet addresses in a comma-separated array under the **walletAddr** attribute. Now, as we are implementing the **Solana** chain, please note that Solana addresses are **case-sensitive**. Therefore, we need to recognize these addresses along with their respective chain types on the backend. Going forward, please use the **walletAddresses** attribute to get the user's order history.

* Possible values for **chainType** enums are (evm, svm, btc)    
* **Note:** **walletAddr** will be removed after the Minor        

**API:**
```
{{baseUrl}}/esim/orders/history
```
**Method:** GET    
**Params:**  
```
id: number //optional
walletAddr: string[] //optional, deprecated, and will be removed after a minor release. please use **walletAddresses** at this place.
walletAddresses: [{}] // optional e.g [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},......]
blockChain: enum //optional and possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
orderStatus: enum //optional and possible enums are (PRE ORDER, AWAITING CONFIRMATION, INPROGRESS, PENDING, SUCCESS, FAILED, REFUND INPROGRESS, REFUNDED, REFUND FAILED)
userApp: enum //optional and possible enums are (SAHAL, GATE)
pageSize: number // optional and default: 10
pageNum : number // optional and default: 0
```
**Responses:**  
**Response for data-only pkg**   
```
{
    "message": "Esims order history",
    "data": {
        "ordersHistory": {
            "id": 1038,
            "txHash": null,
            "blockChain": 501,
            "itemCost": 10.3845,
            "totalAmount": 10.17681,
            "convenienceFee": 0,
            "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
            "orderStatus": "PRE ORDER",
            "gasFee": null,
            "amountReceived": "0",
            "refundHash": null,
            "userApp": "SAHAL",
            "bundleId": null,
            "conversionRate": 209.9628806,
            "orderCost": 0.04846957,
            "discountPercentage": 2,
            "orderCostInUsd": 10.17681,
            "createdAt": "2024-12-19T08:37:39.120Z",
            "pkgId": {
                "id": 55358,
                "name": "eSIM, 1GB, 7 Days, Global, Unthrottled",
                "price": 10.3845,
                "pkgType": "DATA ONLY",
                "coverage": "GLOBAL",
                "countryId": null,
                "countries": [
                    {
                        "id": 32,
                        "name": "Croatia",
                        "isoCode": "hr",
                        "flagUrl": "https://flagcdn.com/w80/hr.png"
                    },
                    {
                        "id": 33,
                        "name": "Cyprus",
                        "isoCode": "cy",
                        "flagUrl": "https://flagcdn.com/w80/cy.png"
                    },
                    {
                        "id": 34,
                        "name": "Czech",
                        "isoCode": "cz",
                        "flagUrl": "https://flagcdn.com/w80/cz.png"
                    },
                    {
                        "id": 35,
                        "name": "Denmark",
                        "isoCode": "dk",
                        "flagUrl": "https://flagcdn.com/w80/dk.png"
                    },
                    {
                        "id": 51,
                        "name": "Gibraltar",
                        "isoCode": "gi",
                        "flagUrl": "https://flagcdn.com/w80/gi.png"
                    },
                    {
                        "id": 52,
                        "name": "Greece",
                        "isoCode": "gr",
                        "flagUrl": "https://flagcdn.com/w80/gr.png"
                    },
                    {
                        "id": 33348,
                        "name": "Guyana",
                        "isoCode": "gy",
                        "flagUrl": "https://flagcdn.com/w80/gy.png"
                    },
                    {
                        "id": 11433,
                        "name": "Mauritius",
                        "isoCode": "mu",
                        "flagUrl": "https://flagcdn.com/w80/mu.png"
                    },
                    {
                        "id": 1,
                        "name": "Aland Islands",
                        "isoCode": "ax",
                        "flagUrl": "https://flagcdn.com/w80/ax.png"
                    },
                    {
                        "id": 2,
                        "name": "Albania",
                        "isoCode": "al",
                        "flagUrl": "https://flagcdn.com/w80/al.png"
                    },
                    {
                        "id": 4,
                        "name": "Andorra",
                        "isoCode": "ad",
                        "flagUrl": "https://flagcdn.com/w80/ad.png"
                    },
                    {
                        "id": 5,
                        "name": "Argentina",
                        "isoCode": "ar",
                        "flagUrl": "https://flagcdn.com/w80/ar.png"
                    },
                    {
                        "id": 7,
                        "name": "Australia",
                        "isoCode": "au",
                        "flagUrl": "https://flagcdn.com/w80/au.png"
                    },
                    {
                        "id": 8,
                        "name": "Austria",
                        "isoCode": "at",
                        "flagUrl": "https://flagcdn.com/w80/at.png"
                    },
                    {
                        "id": 13,
                        "name": "Belgium",
                        "isoCode": "be",
                        "flagUrl": "https://flagcdn.com/w80/be.png"
                    },
                    {
                        "id": 14,
                        "name": "Bolivia",
                        "isoCode": "bo",
                        "flagUrl": "https://flagcdn.com/w80/bo.png"
                    },
                    {
                        "id": 15,
                        "name": "Bosnia Herzegovina",
                        "isoCode": "ba",
                        "flagUrl": "https://flagcdn.com/w80/ba.png"
                    },
                    {
                        "id": 17,
                        "name": "Brazil",
                        "isoCode": "br",
                        "flagUrl": "https://flagcdn.com/w80/br.png"
                    },
                    {
                        "id": 19,
                        "name": "Bulgaria",
                        "isoCode": "bg",
                        "flagUrl": "https://flagcdn.com/w80/bg.png"
                    },
                    {
                        "id": 21,
                        "name": "Cameroon",
                        "isoCode": "cm",
                        "flagUrl": "https://flagcdn.com/w80/cm.png"
                    },
                    {
                        "id": 22,
                        "name": "Canada",
                        "isoCode": "ca",
                        "flagUrl": "https://flagcdn.com/w80/ca.png"
                    },
                    {
                        "id": 26,
                        "name": "Chile",
                        "isoCode": "cl",
                        "flagUrl": "https://flagcdn.com/w80/cl.png"
                    },
                    {
                        "id": 27,
                        "name": "China",
                        "isoCode": "cn",
                        "flagUrl": "https://flagcdn.com/w80/cn.png"
                    },
                    {
                        "id": 28,
                        "name": "Colombia",
                        "isoCode": "co",
                        "flagUrl": "https://flagcdn.com/w80/co.png"
                    },
                    {
                        "id": 30,
                        "name": "Costa Rica",
                        "isoCode": "cr",
                        "flagUrl": "https://flagcdn.com/w80/cr.png"
                    },
                    {
                        "id": 38,
                        "name": "Ecuador",
                        "isoCode": "ec",
                        "flagUrl": "https://flagcdn.com/w80/ec.png"
                    },
                    {
                        "id": 44,
                        "name": "France",
                        "isoCode": "fr",
                        "flagUrl": "https://flagcdn.com/w80/fr.png"
                    },
                    {
                        "id": 95,
                        "name": "Montenegro",
                        "isoCode": "me",
                        "flagUrl": "https://flagcdn.com/w80/me.png"
                    },
                    {
                        "id": 39,
                        "name": "Egypt",
                        "isoCode": "eg",
                        "flagUrl": "https://flagcdn.com/w80/eg.png"
                    },
                    {
                        "id": 40,
                        "name": "El Salvador",
                        "isoCode": "sv",
                        "flagUrl": "https://flagcdn.com/w80/sv.png"
                    },
                    {
                        "id": 41,
                        "name": "Estonia",
                        "isoCode": "ee",
                        "flagUrl": "https://flagcdn.com/w80/ee.png"
                    },
                    {
                        "id": 43,
                        "name": "Finland",
                        "isoCode": "fi",
                        "flagUrl": "https://flagcdn.com/w80/fi.png"
                    },
                    {
                        "id": 49,
                        "name": "Germany",
                        "isoCode": "de",
                        "flagUrl": "https://flagcdn.com/w80/de.png"
                    },
                    {
                        "id": 55,
                        "name": "Guam",
                        "isoCode": "gu",
                        "flagUrl": "https://flagcdn.com/w80/gu.png"
                    },
                    {
                        "id": 56,
                        "name": "Guatemala",
                        "isoCode": "gt",
                        "flagUrl": "https://flagcdn.com/w80/gt.png"
                    },
                    {
                        "id": 57,
                        "name": "Guernsey",
                        "isoCode": "gg",
                        "flagUrl": "https://flagcdn.com/w80/gg.png"
                    },
                    {
                        "id": 107,
                        "name": "Panama",
                        "isoCode": "pa",
                        "flagUrl": "https://flagcdn.com/w80/pa.png"
                    },
                    {
                        "id": 108,
                        "name": "Paraguay",
                        "isoCode": "py",
                        "flagUrl": "https://flagcdn.com/w80/py.png"
                    },
                    {
                        "id": 109,
                        "name": "Peru",
                        "isoCode": "pe",
                        "flagUrl": "https://flagcdn.com/w80/pe.png"
                    },
                    {
                        "id": 111,
                        "name": "Poland",
                        "isoCode": "pl",
                        "flagUrl": "https://flagcdn.com/w80/pl.png"
                    },
                    {
                        "id": 112,
                        "name": "Portugal",
                        "isoCode": "pt",
                        "flagUrl": "https://flagcdn.com/w80/pt.png"
                    },
                    {
                        "id": 114,
                        "name": "Qatar",
                        "isoCode": "qa",
                        "flagUrl": "https://flagcdn.com/w80/qa.png"
                    },
                    {
                        "id": 115,
                        "name": "Reunion",
                        "isoCode": "re",
                        "flagUrl": "https://flagcdn.com/w80/re.png"
                    },
                    {
                        "id": 116,
                        "name": "Romania",
                        "isoCode": "ro",
                        "flagUrl": "https://flagcdn.com/w80/ro.png"
                    },
                    {
                        "id": 117,
                        "name": "Russia",
                        "isoCode": "ru",
                        "flagUrl": "https://flagcdn.com/w80/ru.png"
                    },
                    {
                        "id": 131,
                        "name": "Sweden",
                        "isoCode": "se",
                        "flagUrl": "https://flagcdn.com/w80/se.png"
                    },
                    {
                        "id": 132,
                        "name": "Switzerland",
                        "isoCode": "ch",
                        "flagUrl": "https://flagcdn.com/w80/ch.png"
                    },
                    {
                        "id": 139,
                        "name": "Uganda",
                        "isoCode": "ug",
                        "flagUrl": "https://flagcdn.com/w80/ug.png"
                    },
                    {
                        "id": 60,
                        "name": "Hong Kong",
                        "isoCode": "hk",
                        "flagUrl": "https://flagcdn.com/w80/hk.png"
                    },
                    {
                        "id": 61,
                        "name": "Hungary",
                        "isoCode": "hu",
                        "flagUrl": "https://flagcdn.com/w80/hu.png"
                    },
                    {
                        "id": 62,
                        "name": "Iceland",
                        "isoCode": "is",
                        "flagUrl": "https://flagcdn.com/w80/is.png"
                    },
                    {
                        "id": 63,
                        "name": "India",
                        "isoCode": "in",
                        "flagUrl": "https://flagcdn.com/w80/in.png"
                    },
                    {
                        "id": 64,
                        "name": "Indonesia",
                        "isoCode": "id",
                        "flagUrl": "https://flagcdn.com/w80/id.png"
                    },
                    {
                        "id": 65,
                        "name": "Iraq",
                        "isoCode": "iq",
                        "flagUrl": "https://flagcdn.com/w80/iq.png"
                    },
                    {
                        "id": 66,
                        "name": "Ireland",
                        "isoCode": "ie",
                        "flagUrl": "https://flagcdn.com/w80/ie.png"
                    },
                    {
                        "id": 67,
                        "name": "Isle of Man",
                        "isoCode": "im",
                        "flagUrl": "https://flagcdn.com/w80/im.png"
                    },
                    {
                        "id": 68,
                        "name": "Palestine/Israel",
                        "isoCode": "il",
                        "flagUrl": "https://flagcdn.com/w80/il.png"
                    },
                    {
                        "id": 69,
                        "name": "Italy",
                        "isoCode": "it",
                        "flagUrl": "https://flagcdn.com/w80/it.png"
                    },
                    {
                        "id": 70,
                        "name": "Japan",
                        "isoCode": "jp",
                        "flagUrl": "https://flagcdn.com/w80/jp.png"
                    },
                    {
                        "id": 71,
                        "name": "Jersey",
                        "isoCode": "je",
                        "flagUrl": "https://flagcdn.com/w80/je.png"
                    },
                    {
                        "id": 72,
                        "name": "Jordan",
                        "isoCode": "jo",
                        "flagUrl": "https://flagcdn.com/w80/jo.png"
                    },
                    {
                        "id": 73,
                        "name": "Kazakhstan",
                        "isoCode": "kz",
                        "flagUrl": "https://flagcdn.com/w80/kz.png"
                    },
                    {
                        "id": 74,
                        "name": "Kenya",
                        "isoCode": "ke",
                        "flagUrl": "https://flagcdn.com/w80/ke.png"
                    },
                    {
                        "id": 76,
                        "name": "Kuwait",
                        "isoCode": "kw",
                        "flagUrl": "https://flagcdn.com/w80/kw.png"
                    },
                    {
                        "id": 79,
                        "name": "Latvia",
                        "isoCode": "lv",
                        "flagUrl": "https://flagcdn.com/w80/lv.png"
                    },
                    {
                        "id": 81,
                        "name": "Liechtenstein",
                        "isoCode": "li",
                        "flagUrl": "https://flagcdn.com/w80/li.png"
                    },
                    {
                        "id": 82,
                        "name": "Lithuania",
                        "isoCode": "lt",
                        "flagUrl": "https://flagcdn.com/w80/lt.png"
                    },
                    {
                        "id": 83,
                        "name": "Luxembourg",
                        "isoCode": "lu",
                        "flagUrl": "https://flagcdn.com/w80/lu.png"
                    },
                    {
                        "id": 84,
                        "name": "Macau",
                        "isoCode": "mo",
                        "flagUrl": "https://flagcdn.com/w80/mo.png"
                    },
                    {
                        "id": 85,
                        "name": "Madagascar",
                        "isoCode": "mg",
                        "flagUrl": "https://flagcdn.com/w80/mg.png"
                    },
                    {
                        "id": 87,
                        "name": "Malaysia",
                        "isoCode": "my",
                        "flagUrl": "https://flagcdn.com/w80/my.png"
                    },
                    {
                        "id": 89,
                        "name": "Malta",
                        "isoCode": "mt",
                        "flagUrl": "https://flagcdn.com/w80/mt.png"
                    },
                    {
                        "id": 91,
                        "name": "Mexico",
                        "isoCode": "mx",
                        "flagUrl": "https://flagcdn.com/w80/mx.png"
                    },
                    {
                        "id": 92,
                        "name": "Moldova",
                        "isoCode": "md",
                        "flagUrl": "https://flagcdn.com/w80/md.png"
                    },
                    {
                        "id": 96,
                        "name": "Morocco",
                        "isoCode": "ma",
                        "flagUrl": "https://flagcdn.com/w80/ma.png"
                    },
                    {
                        "id": 98,
                        "name": "Netherlands",
                        "isoCode": "nl",
                        "flagUrl": "https://flagcdn.com/w80/nl.png"
                    },
                    {
                        "id": 99,
                        "name": "New Zealand",
                        "isoCode": "nz",
                        "flagUrl": "https://flagcdn.com/w80/nz.png"
                    },
                    {
                        "id": 100,
                        "name": "Nicaragua",
                        "isoCode": "ni",
                        "flagUrl": "https://flagcdn.com/w80/ni.png"
                    },
                    {
                        "id": 102,
                        "name": "Nigeria",
                        "isoCode": "ng",
                        "flagUrl": "https://flagcdn.com/w80/ng.png"
                    },
                    {
                        "id": 103,
                        "name": "North Macedonia",
                        "isoCode": "mk",
                        "flagUrl": "https://flagcdn.com/w80/mk.png"
                    },
                    {
                        "id": 104,
                        "name": "Norway",
                        "isoCode": "no",
                        "flagUrl": "https://flagcdn.com/w80/no.png"
                    },
                    {
                        "id": 105,
                        "name": "Oman",
                        "isoCode": "om",
                        "flagUrl": "https://flagcdn.com/w80/om.png"
                    },
                    {
                        "id": 106,
                        "name": "Pakistan",
                        "isoCode": "pk",
                        "flagUrl": "https://flagcdn.com/w80/pk.png"
                    },
                    {
                        "id": 119,
                        "name": "Saudi Arabia",
                        "isoCode": "sa",
                        "flagUrl": "https://flagcdn.com/w80/sa.png"
                    },
                    {
                        "id": 121,
                        "name": "Serbia",
                        "isoCode": "rs",
                        "flagUrl": "https://flagcdn.com/w80/rs.png"
                    },
                    {
                        "id": 122,
                        "name": "Seychelles",
                        "isoCode": "sc",
                        "flagUrl": "https://flagcdn.com/w80/sc.png"
                    },
                    {
                        "id": 123,
                        "name": "Singapore",
                        "isoCode": "sg",
                        "flagUrl": "https://flagcdn.com/w80/sg.png"
                    },
                    {
                        "id": 125,
                        "name": "Slovakia",
                        "isoCode": "sk",
                        "flagUrl": "https://flagcdn.com/w80/sk.png"
                    },
                    {
                        "id": 126,
                        "name": "Slovenia",
                        "isoCode": "si",
                        "flagUrl": "https://flagcdn.com/w80/si.png"
                    },
                    {
                        "id": 127,
                        "name": "South Africa",
                        "isoCode": "za",
                        "flagUrl": "https://flagcdn.com/w80/za.png"
                    },
                    {
                        "id": 128,
                        "name": "South Korea",
                        "isoCode": "kr",
                        "flagUrl": "https://flagcdn.com/w80/kr.png"
                    },
                    {
                        "id": 129,
                        "name": "Spain",
                        "isoCode": "es",
                        "flagUrl": "https://flagcdn.com/w80/es.png"
                    },
                    {
                        "id": 130,
                        "name": "Sri Lanka",
                        "isoCode": "lk",
                        "flagUrl": "https://flagcdn.com/w80/lk.png"
                    },
                    {
                        "id": 133,
                        "name": "Taiwan",
                        "isoCode": "tw",
                        "flagUrl": "https://flagcdn.com/w80/tw.png"
                    },
                    {
                        "id": 135,
                        "name": "Tanzania",
                        "isoCode": "tz",
                        "flagUrl": "https://flagcdn.com/w80/tz.png"
                    },
                    {
                        "id": 136,
                        "name": "Thailand",
                        "isoCode": "th",
                        "flagUrl": "https://flagcdn.com/w80/th.png"
                    },
                    {
                        "id": 137,
                        "name": "Tunisia",
                        "isoCode": "tn",
                        "flagUrl": "https://flagcdn.com/w80/tn.png"
                    },
                    {
                        "id": 138,
                        "name": "Turkey",
                        "isoCode": "tr",
                        "flagUrl": "https://flagcdn.com/w80/tr.png"
                    },
                    {
                        "id": 140,
                        "name": "Ukraine",
                        "isoCode": "ua",
                        "flagUrl": "https://flagcdn.com/w80/ua.png"
                    },
                    {
                        "id": 141,
                        "name": "United Arab Emirates",
                        "isoCode": "ae",
                        "flagUrl": "https://flagcdn.com/w80/ae.png"
                    },
                    {
                        "id": 142,
                        "name": "United Kingdom",
                        "isoCode": "gb",
                        "flagUrl": "https://flagcdn.com/w80/gb.png"
                    },
                    {
                        "id": 143,
                        "name": "United States",
                        "isoCode": "us",
                        "flagUrl": "https://flagcdn.com/w80/us.png"
                    },
                    {
                        "id": 144,
                        "name": "Uruguay",
                        "isoCode": "uy",
                        "flagUrl": "https://flagcdn.com/w80/uy.png"
                    },
                    {
                        "id": 145,
                        "name": "Uzbekistan",
                        "isoCode": "uz",
                        "flagUrl": "https://flagcdn.com/w80/uz.png"
                    },
                    {
                        "id": 147,
                        "name": "Vietnam",
                        "isoCode": "vn",
                        "flagUrl": "https://flagcdn.com/w80/vn.png"
                    },
                    {
                        "id": 149,
                        "name": "Zambia",
                        "isoCode": "zm",
                        "flagUrl": "https://flagcdn.com/w80/zm.png"
                    }
                ]
            },
            "tokenId": {
                "id": 214,
                "name": "solana",
                "symbol": "sol",
                "blockChain": 501,
                "decimals": 9,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                "address": "0x0000000000dead"
            },
            "esimId": null,
            "gasFeeToken": null
        }
    },
    "status": 200
}
```
**Response for data-voice-sms** 
```
{
    "message": "Esims order history",
    "data": {
        "ordersHistory": {
            "id": 1025,
            "txHash": "0x0a64107119c9e8185e216882a7ee3e36d4aa05d8799205300ef11b39acef0c22",
            "blockChain": 60,
            "itemCost": 4.9565,
            "totalAmount": 4.9565,
            "convenienceFee": 0,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "orderStatus": "SUCCESS",
            "gasFee": "109778413677910",
            "amountReceived": "4956500000000000000",
            "refundHash": null,
            "userApp": "SAHAL",
            "bundleId": "01a51d73-70b0-45b7-a227-2d4e3ec2ccd2",
            "conversionRate": 1,
            "orderCost": 4.9565,
            "discountPercentage": 0,
            "orderCostInUsd": 4.9565,
            "createdAt": "2024-12-06T05:21:42.450Z",
            "pkgId": {
                "id": 406190,
                "name": "1GB Den Global Data for 30 days",
                "price": 4.9565,
                "pkgType": "DATA ONLY",
                "coverage": "GLOBAL",
                "countryId": null,
                "countries": [
                    {
                        "id": 11336,
                        "name": "Bahamas",
                        "isoCode": "bs",
                        "flagUrl": "https://flagcdn.com/w80/bs.png"
                    },
                  ..........................
                ]
            },
            "tokenId": {
                "id": 131,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
            },
            "esimId": {
                "id": 376,
                "simId": "01a51d73-70b0-45b7-a227-2d4e3ec2lprd3",
                "iccid": "894310816100400000",
                "qrCode": "",
                "smdpAddress": "",
                "activationId": "",
                "status": "REQUESTED"
            },
            "gasFeeToken": null,
            "bundleDetails": {
                "id": "97f59350-ccd1-49d5-8619-9b8f4d40053b",
                "pkgId": 87297,
                "simId": 370,
                "package": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
                "initialDataQuantity": 1,
                "initialDataUnit": "GB",
                "remDataQuantity": 0.8709,
                "remDataUnit": "GB",
                "dateCreated": "2024-01-05 12:21:08",
                "dateActivated": "2024-01-05 16:22:54",
                "dateExpiry": "2024-01-12 16:22:54",
                "activated": true,
                "status": "Installed"
            }
        }
    },
    "status": 200
}
```

## Reloadly   
### Request pre-order           
**API:**
```
{{baseUrl}}/reloadly/request/order
```
**Method:** POST  
**Body Params:**
```
orderType: enum // required and possible enums are (AIRTIME,GIFT CARD)
quantity: number // optional and will be considered if orderType is GIFT CARD, default: 1
amount: number // required
recipientPhone: string // required
userApp: enum // required and possible enums are (GATE,SAHAL)
walletAddr:: string // required
currency: string // required if user app is GATE
tokenId: number // required if user app is SAHAL
itemId: number // required
promoCode: string // optional
locationCode: string // optional
```

**Payload example:**
```
{
    "orderType":"AIRTIME",
    "amount":0.13,
    "recipientPhone":"+923087510404",
    "walletAddr":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
    "userApp":"SAHAL",
    "itemId":724,
    "tokenId":214
}


```
**Response:**   
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "id": 2904,
        "convenienceFee": 1.0013,
        "conversionRate": 210.3238825,
        "orderCost": 0.00537267,
        "totalAmount": 1.13,
        "orderCostInUsd": 1.13,
        "itemCost": 0.13,
        "discountedItemCost": 0.1287,
        "totalDiscountInUsd": 0.0013,
        "discountPercentage": 1,
        "originalOrderCost": 0.00537885,
        "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
        "userApp": "SAHAL",
        "orderStatus": "PRE ORDER",
        "orderType": "AIRTIME",
        "blockChain": 501,
        "orderExpiredAt": 1734596557832,
        "locationCode": null,
        "tokenId": {
            "id": 214,
            "name": "solana",
            "symbol": "sol",
            "blockChain": 501,
            "decimals": 9,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
            "address": "0x0000000000dead"
        },
        "item": {
            "id": 724,
            "name": "Africell Gambia Data",
            "discountPercentage": 1,
            "countryCode": "gm",
            "platformFee": 1,
            "platformFeePercentage": 1,
            "category": "DATA"
        }
    },
    "status": 200
}
```  
### Apply promo code   
This API is used to apply a promo code after placing a pre-order.      
**API:**
```
{{baseUrl}}/reloadly/preorder
```
**Method:** PUT  
**Body Params:**
```
orderId: number // required
promoCode: string // required
```  
**payload example:**
```
{
    "orderId":"2904",
    "promoCode":"new test"
}
```
**Response:**
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        "id": 2904,
        "convenienceFee": 1.0013,
        "conversionRate": 210.3238825,
        "orderCost": 0.00533867,
        "totalAmount": 1.12285,
        "orderCostInUsd": 1.12285,
        "itemCost": 0.13,
        "discountedItemCost": 0.12155,
        "totalDiscountInUsd": 0.00845,
        "discountPercentage": 6.5,
        "originalOrderCost": 0.00537885,
        "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
        "userApp": "SAHAL",
        "orderStatus": "PRE ORDER",
        "orderType": "AIRTIME",
        "blockChain": 501,
        "orderExpiredAt": 1734596557832,
        "locationCode": null,
        "tokenId": {
            "id": 214,
            "name": "solana",
            "symbol": "sol",
            "blockChain": 501,
            "decimals": 9,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
            "address": "0x0000000000dead"
        },
        "item": {
            "id": 724,
            "name": "Africell Gambia Data",
            "discountPercentage": 1,
            "countryCode": "gm",
            "platformFee": 1,
            "platformFeePercentage": 1,
            "category": "DATA"
        },
        "promoCode": {
            "id": 33,
            "promoCode": "new test",
            "discountPercentage": 6.5
        }
    },
    "status": 200
}
```
### Payment confirmation     
**API:**
```
{{baseUrl}}/reloadly/order/update
```
**Method:** PUT  
**Body Params:**
```
orderId: number // required
txHash: string // required
```  
**payload example:**
```
{
    "orderId":2904,
    "txHash":"3i7VmvszPyahTimHTvtNLoPQNyc6bHYUnEpF5xXvyAa7BzGmGnVGuKyVU21XiAXWXFSs9TTZ6TYZP531pWHFoYDb"
}
```
**Response:**
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 2904,
            "orderStatus": "AWAITING CONFIRMATION",
            "txHash": "3i7VmvszPyahTimHTvtNLoPQNyc6bHYUnEpF5xXvyAa7BzGmGnVGuKyVU21XiAXWXFSs9TTZ6TYZP531pWHFoYDb"
        }
    },
    "status": 200
}
```
### Order history     
* Initially, we collect all wallet addresses in a comma-separated array under the **walletAddr** attribute. Now, as we are implementing the **Solana** chain, please note that Solana addresses are **case-sensitive**. Therefore, we need to recognize these addresses along with their respective chain types on the backend. Going forward, please use the **walletAddresses** attribute to get the user's order history.

* Possible values for **chainType** enums are (evm, svm, btc)    
* **Note:** **walletAddr** will be removed after the Minor        

**API:**
```
{{baseUrl}}/reloadly/order/txs
```
**Method:** GET    
**Params:**  
```
id: number //optional
walletAddr: string[] //optional, deprecated, and will be removed after a minor release. please use **walletAddresses** at this place.
walletAddresses: [{}] // optional e.g [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},......]
blockChain: enum //optional and possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
orderType: enum // optional and possible enums are (AIRTIME,GIFT CARD)
category: enum // optional and possible enums are (PAYMENT CARD,TRAVEL,FOOD & RESTAURANT,GAMING,FINANCE,SHOPPING,ENTERTAINMENT,GIFT CARD)
pageSize: number // optional and default: 10
pageNum : number // optional and default: 0
```
**Response:**    
```
{
    "message": "Order transactions",
    "data": {
        "orderTxs": [
            {
                "id": 2904,
                "txHash": "3i7VmvszPyahTimHTvtNLoPQNyc6bHYUnEpF5xXvyAa7BzGmGnVGuKyVU21XiAXWXFSs9TTZ6TYZP531pWHFoYDb",
                "blockChain": 501,
                "operatorId": 724,
                "amount": 0.13,
                "countryCode": "gm",
                "recipientPhone": "+923087510404",
                "productId": null,
                "unitPrice": null,
                "quantity": null,
                "totalAmount": 1.12285,
                "convenienceFee": 1.0013,
                "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "reloadlyTransactionId": null,
                "pinDetail": null,
                "orderStatus": "AWAITING CONFIRMATION",
                "orderType": "AIRTIME",
                "category": null,
                "gasFee": null,
                "amountReceived": "0",
                "localCurrencyRate": "59.661499",
                "userApp": "SAHAL",
                "gateTradeNo": null,
                "conversionRate": 210.3238825,
                "orderCost": 0.00533867,
                "discountPercentage": 6.5,
                "orderCostInUsd": 1.12285,
                "itemCost": 0.13,
                "locationCode": null,
                "createdAt": "2024-12-19T08:17:37.853Z",
                "tokenId": {
                    "name": "solana",
                    "symbol": "sol",
                    "decimals": 9,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png"
                },
                "oprId": {
                    "name": "Africell Gambia Data",
                    "operator": {
                        "id": 724,
                        "operatorId": 724,
                        "name": "Africell Gambia Data",
                        "bundle": false,
                        "data": true,
                        "pin": false,
                        "comboProduct": false,
                        "supportsLocalAmounts": true,
                        "supportsGeographicalRechargePlans": false,
                        "denominationType": "FIXED",
                        "senderCurrencyCode": "USD",
                        "senderCurrencySymbol": "$",
                        "destinationCurrencyCode": "GMD",
                        "destinationCurrencySymbol": "GMD",
                        "commission": 5,
                        "internationalDiscount": 5,
                        "localDiscount": 0,
                        "mostPopularAmount": 27.15,
                        "mostPopularLocalAmount": 17,
                        "minAmount": null,
                        "maxAmount": null,
                        "localMinAmount": null,
                        "localMaxAmount": null,
                        "country": {
                            "isoName": "GM",
                            "name": "Gambia"
                        },
                        "fx": {
                            "rate": 59.661499,
                            "currencyCode": "GMD"
                        },
                        "logoUrls": [
                            "https://s3.amazonaws.com/rld-operator/7fb67da3-7829-41fe-a431-aae5cd1fa46b-size-3.png",
                            "https://s3.amazonaws.com/rld-operator/7fb67da3-7829-41fe-a431-aae5cd1fa46b-size-2.png",
                            "https://s3.amazonaws.com/rld-operator/7fb67da3-7829-41fe-a431-aae5cd1fa46b-size-1.png"
                        ],
                        "fixedAmounts": [
                            0.13,
                            0.28,
                            0.44,
                            ..........
                        ],
                        "fixedAmountsDescriptions": {
                            "0.13": "20MB",
                            "0.28": "40MB",
                            "0.44": "50MB",
                            ..........
                        },
                        "localFixedAmounts": [
                            8,
                            17,
                            26,
                            29,
                            ............
                        ],
                        "localFixedAmountsDescriptions": {
                            "8.00": "20MB",
                            "17.00": "40MB",
                            "26.00": "50MB",
                            ............
                        },
                        "suggestedAmounts": [],
                        "suggestedAmountsMap": {
                            "0.13": 8,
                            "0.28": 17,
                            "0.44": 26,
                            "0.49": 29,
                            .........
                        },
                        "fees": {
                            "international": 0,
                            "local": 0,
                            "localPercentage": 0,
                            "internationalPercentage": 0
                        },
                        "geographicalRechargePlans": [],
                        "promotions": [],
                        "status": "ACTIVE"
                    }
                },
                "prodId": null,
                "gasFeeToken": {
                    "id": 214,
                    "symbol": "sol",
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "address": "0x0000000000dead"
                }
            }
        ]
    },
    "status": 200
}
```