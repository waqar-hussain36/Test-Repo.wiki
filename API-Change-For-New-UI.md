## User-Token
### Get user enabled tokens   
**API:**  
```
{{baseUrl}}/user/token
```
**Method:** GET  

**Note:** 
* **Version**, **walletAddress** and **walletAddresses** will be removed after Minor release.    
* **walletsInfo** is a newly added attribute in the payload that provides information about enabled tokens and balances across multiple wallets.     
* **walletsInfo** is an attribute that accepts an array of objects, where each object contains wallet addresses along with the corresponding wallet call secret    
* **userId** represents each wallet associated with a call secret, as shown in the response (e.g., "9539423922" and "0482291044").
* **percentChange24h** is included in the response to represent the price change over the last 24 hours      

**Params:**
```
version: number // optional and possible values are(2,3)
walletAddress: string[] // deprecated and currently required if version is not passed in the payload
walletAddresses: [{"walletAddress":"UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY","chainType":"tvm"},......] //deprecated and currently required if version = 2
walletsInfo: [{
  "evm": "0x5B38Da6a701c568545dCfcB03FcB875f56beddC4",
  "btc": "bc1qx4cawtq39z49nkzqut29djeuqclt0aca7y8ru4",
  "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff",
  "tvm": "UQDszfA-rrhjibWRIycFL7-KzQ6R2ExgvljzYsIHRP7LkLCY",
  "callSecret": "2c9c2e3d3c91"
},....................] required if version is 3, and will become mandatory after versioning is removed in the next release
commodityTokens: boolean //optional
onlyFavourite: boolean //optional
blockChain: enum //optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607)
```
**Response:** 
```
{
    "message": "User enabled tokens grouped by wallets",
    "data": {
        "userWalletsTokens": {
            "allWalletsWorthInUsd": 84734.68624000001,
            "9539423922": {
                "totalWorthInUsd": 2476.53195,
                "userEnabledTokens": [
                    {
                        "id": 214,
                        "name": "SOLANA",
                        "symbol": "SOL",
                        "unit": null,
                        "blockChain": 501,
                        "chainId": 103,
                        "ercType": null,
                        "decimals": 9,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "address": "0x0000000000dead",
                        "isNativeToken": true,
                        "isEnabled": true,
                        "isCommodityToken": false,
                        "isStableToken": false,
                        "isDefaultEnabled": true,
                        "isMoonPayEnabled": false,
                        "shariahTokenId": 183,
                        "disableDate": null,
                        "enabledForReloadly": false,
                        "enabledForMpower": true,
                        "isEnabledForMrhbStore": true,
                        "changeNowSupported": true,
                        "enabledForScreening": true,
                        "screeningDiscount": 50,
                        "tokenType": "SYSTEM",
                        "createdAt": "2022-07-04T13:18:04.61",
                        "updatedAt": "2025-01-29T08:34:20.396",
                        "graph": [
                            "184.8305083618624",
                            "184.88136171214316",
                            "184.7511660068697",
                            "184.5941457510552",
                            "184.63316425624154",
                            "184.63624012823217",
                            "184.62427773303867"
                        ],
                        "historicalPrices24h": [
                            [
                                1753696960329,
                                "193.22494018583146"
                            ],
                           .....................
                        ],
                        "price": 184.62427773303867,
                        "percentChange24h": -4.26103956,
                        "bal": "5.672993846",
                        "balance": 5.67299384,
                        "usdValue": 1047.3723914017232
                    },
                    ....................
                ]
            },
            "0482291044": {
                "totalWorthInUsd": 82258.15429,
                "userEnabledTokens": [
                    {
                        "id": 53,
                        "name": "BNB COIN",
                        "symbol": "BNB",
                        "unit": null,
                        "blockChain": 20000714,
                        "chainId": 97,
                        "ercType": null,
                        "decimals": 18,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
                        "address": "0x00dead",
                        "isNativeToken": true,
                        "isEnabled": true,
                        "isCommodityToken": false,
                        "isStableToken": false,
                        "isDefaultEnabled": true,
                        "isMoonPayEnabled": false,
                        "shariahTokenId": 179,
                        "disableDate": null,
                        "enabledForReloadly": true,
                        "enabledForMpower": true,
                        "isEnabledForMrhbStore": true,
                        "changeNowSupported": true,
                        "enabledForScreening": true,
                        "screeningDiscount": 20,
                        "tokenType": "SYSTEM",
                        "createdAt": "2022-07-04T13:18:04.61",
                        "updatedAt": "2025-05-30T00:00:02.801652",
                        "graph": [
                            "826.5486612710854",
                            "828.9804673838834",
                            "828.3074427637687",
                            "827.9022369048078",
                            "829.3277740134835",
                            "830.3411397939285",
                            "831.1063438653941"
                        ],
                        "historicalPrices24h": [
                            [
                                1753696960329,
                                "854.4392327958866"
                            ],
                           ......................
                        ],
                        "price": 831.1063438653941,
                        "percentChange24h": -3.08608427,
                        "bal": "0.195961010162556801",
                        "balance": 0.19596101,
                        "usdValue": 162.86443793890538
                    },
                    ....................
                ]
            }
        }
    },
    "status": 200
}
``` 
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_getUserTokens))

## Transaction History  
### Get transactions history         
**API:**  
```
{{baseUrl}}/transaction/history
```
**Method:** GET    
**Payload Change:** The **transferType** enum has been updated to include the SWAP type, which can be used to filter swapped transactions.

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
transferType: enum // optional and possible enums are (INCOMING,OUTGOING,SWAP)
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
                "id": 45292,
                "toAddr": "0x1231deb6f5749ef6ce6943a275a1d3e7486f4eae",
                "fromAddr": "0xfd45742d17eef5fa754364253807989c675b6e17",
                "amount": "5.4439548285774135",
                "status": "PENDING",
                "txHash": "0x01209e126298e7b2b5db5272743486cfc14c9953c3f2d3a64f939acb2341971d",
                "timestamp": "1751436",
                "blockChain": 20000714,
                "chainId": 97,
                "blockNum": 0,
                "tokenAddress": "0xccf333f913cc3de37b05de0087489907265ef524",
                "symbol": "USDT",
                "createdAt": "2025-07-08T13:32:13.059Z",
                "tokenIcon": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "unit": null,
                "letsExcSwapId": null,
                "swapId": null,
                "confirmations": null,
                "gasFee": null,
                "type": "SWAP",
                "protocol": "lifi",
                "gasFeeTokenId": null
            }
        ]
    },
    "status": 200
}
```   
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/transaction-history/TransactionHistoryController_history))  