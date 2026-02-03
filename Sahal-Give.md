## Sahal Info   
### Get sahal info    

**Note:** The **zakatCalc** object is deprecated and no longer in use. Please use **sahalGiveConfig** instead.    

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

* Response if onlyAppVersion : false  
```
{
    "message": "sahal info",
    "data": {
        "sahalInfo": {
            "id": 1,
            "iosVersion": "4.10.31",
            "androidVersion": "4.10.25",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920",
            "referralBaseLink": "https://mrhb.network/",
            "tokenDisableDays": "0",
            "privacyPolicy": "",
            "termsAndConditions": "",
            "platformSwapFee": "0.8",
            "gateCurrencies": "USDT,ETH",
            "gateMerchantId": "1447615",
            "bitcoinBlockHash": "000000000000000000026e6af5efe06ed6f0571c0aac4d9b55cbbe22b4f1ec09",
            "lifiSwapFee": "0.8",
            "changeNowSwapFee": "0",
            "stonfiSwapFee": "1",
            "isUnderMaintenance": false,
            "maintenanceDescription": "Sahal Wallet will be under maintenance for 30 to 60 minutes today at 6 P.M ",
            "emplifaiUrl": "https://api.studio.thegraph.com/query/49464/lh-subgraph/version/latest",
            "appsStatus": {
                "mpower": true,
                "tijarx": true,
                "miro": true,
                "emplifai": false
            },
            "solConfig": {
                "feeReceiver": "cEcuxaa9DByv3WKfaRiMEyqJTMFYuSJChsDrQB95dwh",
                "feePayer": "7jQ6JoHeWxvXncorS2HYNJdA5ud1yT9bBh23XuRF3WUQ",
                "platformFee": 1,
                "gasRelayerFee": 1
            },
            "screeningConfig": {
                "screeningFee": 20,
                "walletAddresses": [
                    {
                        "chainType": "svm",
                        "walletAddress": "F5D6gtmZ5ApRTRVKycj5HcQAjR4dv7EoXViwQGNCerNV"
                    },
                    {
                        "chainType": "btc",
                        "walletAddress": "tb1qurwcnfyp7tf55h2le8qzk04qy0lrc6jvu54wqd"
                    },
                    {
                        "chainType": "evm",
                        "walletAddress": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a"
                    }
                ]
            },
            "zakatCalc": {
                "feeReceiverWallets": {
                    "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff",
                    "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
                    "btc": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0"
                },
                "zakatOrgs": [
                    {
                        "name": "National Zakat Foundation",
                        "description": "National Zakat Foundation is a ground-breaking initiative which aims to utilise Zakat funds and voluntary donations collected in Australia for the benefit of local, deserving recipients.",
                        "link": "https://www.nzf.org.au/",
                        "logoUrl": "https://www.nzf.org.au/favicon-32x32.png",
                        "walletAddresses": {
                            "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                            "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                            "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                        }
                    }
                ]
            },
            "sahalGiveConfig": {
                "feeReceiverWallets": {
                    "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                    "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                    "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                },
                "sahalGiveOrgs": [
                    {
                        "name": "National Zakat Foundation",
                        "description": "National Zakat Foundation is a ground-breaking initiative which aims to utilise Zakat funds and voluntary donations collected in Australia for the benefit of local, deserving recipients",
                        "logoUrl": "https://www.nzf.org.au/favicon-32x32.png",
                        "link": "https://www.nzf.org.au/",
                        "walletAddresses": {
                            "zakat": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "sadaqah": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "waqf": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "aqeeqa": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "fidya": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "zakat-al-fitr": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            }
                        }
                    }
                ]
            },
            "referralCommission": 10,
            "coinformanceConfig": {
                "apiPass": "cointrade",
                "ipv4": "62.72.33.230",
                "ipv6": "2a02:4780:c:bb0b::1"
            },
            "sahalSocialUrls": null,
            "providerUrls": null,
            "sahalDocUrls": null,
            "createdAt": "2022-06-24T02:45:46.305Z",
            "updatedAt": "2026-02-03T06:03:55.537Z"
        }
    },
    "status": 200
}
```  
 
* Response if onlyAppVersion : true    
```
{
    "message": "sahal info",
    "data": {
        "sahalInfo": {
            "iosVersion": "4.10.31",
            "androidVersion": "4.10.25",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920"
        }
    },
    "status": 200
}
```

### Update SahalInfo (API for admin) 
**API:**   
```
{{baseUrl}}/sahalinfo
```
**Method:** PUT

**Payload Example: **   
```json
{
    "sahalGiveConfig":{
        "feeReceiverWallets": {
                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
            },
        "sahalGiveOrgs": [{
        "name": "National Zakat Foundation",
        "description": "National Zakat Foundation is a ground-breaking initiative which aims to utilise Zakat funds and voluntary donations collected in Australia for the benefit of local, deserving recipients",
        "link":"https://www.nzf.org.au/",
        "logoUrl": "https://www.nzf.org.au/favicon-32x32.png",
        "walletAddresses": {
            "zakat": {
                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
            },
            "sadaqah":{
                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
            },
            "zakatAlFitr":{
                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
            },
            "waqf":{
                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
            },
            "aqeeqa":{
                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
            },
            "fidya":{
                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
            },
            *......................*
        }
        },
        *........................*
        ]
    }
    *...............(
}
```

**Response:**
```
{
    "message": "sahal info updated",
    "data": {
        "sahalInfo": {
            "id": 1,
            "iosVersion": "4.10.31",
            "androidVersion": "4.10.25",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920",
            "referralBaseLink": "https://mrhb.network/",
            "tokenDisableDays": "0",
            "privacyPolicy": "",
            "termsAndConditions": "",
            "platformSwapFee": "0.8",
            "gateCurrencies": "USDT,ETH",
            "gateMerchantId": "1447615",
            "bitcoinBlockHash": "000000000000000000026e6af5efe06ed6f0571c0aac4d9b55cbbe22b4f1ec09",
            "lifiSwapFee": "0.8",
            "changeNowSwapFee": "0",
            "stonfiSwapFee": "1",
            "isUnderMaintenance": false,
            "maintenanceDescription": "Sahal Wallet will be under maintenance for 30 to 60 minutes today at 6 P.M ",
            "emplifaiUrl": "https://api.studio.thegraph.com/query/49464/lh-subgraph/version/latest",
            "appsStatus": {
                "mpower": true,
                "tijarx": true,
                "miro": true,
                "emplifai": false
            },
            "solConfig": {
                "feeReceiver": "cEcuxaa9DByv3WKfaRiMEyqJTMFYuSJChsDrQB95dwh",
                "feePayer": "7jQ6JoHeWxvXncorS2HYNJdA5ud1yT9bBh23XuRF3WUQ",
                "platformFee": 1,
                "gasRelayerFee": 1
            },
            "screeningConfig": {
                "screeningFee": 20,
                "walletAddresses": [
                    {
                        "chainType": "svm",
                        "walletAddress": "F5D6gtmZ5ApRTRVKycj5HcQAjR4dv7EoXViwQGNCerNV"
                    },
                    {
                        "chainType": "btc",
                        "walletAddress": "tb1qurwcnfyp7tf55h2le8qzk04qy0lrc6jvu54wqd"
                    },
                    {
                        "chainType": "evm",
                        "walletAddress": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a"
                    }
                ]
            },
            "zakatCalc": {
                "feeReceiverWallets": {
                    "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff",
                    "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
                    "btc": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0"
                },
                "zakatOrgs": [
                    {
                        "name": "National Zakat Foundation",
                        "description": "National Zakat Foundation is a ground-breaking initiative which aims to utilise Zakat funds and voluntary donations collected in Australia for the benefit of local, deserving recipients.",
                        "link": "https://www.nzf.org.au/",
                        "logoUrl": "https://www.nzf.org.au/favicon-32x32.png",
                        "walletAddresses": {
                            "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                            "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                            "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                        }
                    }
                ]
            },
            "sahalGiveConfig": {
                "feeReceiverWallets": {
                    "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                    "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                    "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                },
                "sahalGiveOrgs": [
                    {
                        "name": "National Zakat Foundation",
                        "description": "National Zakat Foundation is a ground-breaking initiative which aims to utilise Zakat funds and voluntary donations collected in Australia for the benefit of local, deserving recipients",
                        "logoUrl": "https://www.nzf.org.au/favicon-32x32.png",
                        "link": "https://www.nzf.org.au/",
                        "walletAddresses": {
                            "zakat": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "sadaqah": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "waqf": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "aqeeqa": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "fidya": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            },
                            "zakat-al-fitr": {
                                "evm": "0x57acb29702ed629a9e81a0936e5428ff84a5c278",
                                "svm": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                                "btc": "tb1qu4t00dewfs4ag2n5qqkgzpe5hx9h7dfqapnhn2"
                            }
                        }
                    }
                ]
            },
            "referralCommission": 10,
            "coinformanceConfig": {
                "apiPass": "cointrade",
                "ipv4": "62.72.33.230",
                "ipv6": "2a02:4780:c:bb0b::1"
            },
            "sahalSocialUrls": null,
            "providerUrls": null,
            "sahalDocUrls": null,
            "createdAt": "2022-06-24T02:45:46.305Z",
            "updatedAt": "2026-02-03T06:03:55.537Z"
        }
    },
    "status": 200
}
```

## Transaction History.   
### Get transaction history.      

**API:**   
```
{{baseUrl}}/transaction/history
```
**Method:** GET       
**Params:**  
```json
{
    "type": "DONATION", // Optional and possible enums are(TRANSFER, RECEIVED, SENT, SWAP, HALAL SCREENER, MRHB STORE, COINFORMANCE, TIJARX, MINI APP, DONATION)
    "donationType": "SADAQAH", // Optional and possible enums are(zakat, zakat-al-fitr, sadaqah, waqf, aqeeqa, fidya)
    *..................*
}
```

### Update transaction history.   
**Note:** The **ZAKAT** enum has been deprecated from the **type** of Transaction. Please use **DONATION** instead, and pass **ZAKAT** (or another category) via the **donationType** enum as shown in the payload example below.
**API:**   
```
{{baseUrl}}/transaction/history/bulk/insert
```
**Method:** POST

**Payload Example: **
``` json
{
    "insertionSecret":"**************",
   "bulkTxns": [
    {
      "walletAddress": "0xfD45742D17Eef5Fa754364253807989C675b6e17",
      "timestamp":"1770019675193",
      "txHash": "0x16b2b1c3df9bed6ba05254d6f96b3e1bff7683ae756e4b692b25e2a5a665df81",
      "amount": "10003223.0129050000",
      "fromAddr": "0xfD45742D17Eef5Fa754364253807989C675b6e17",
      "toAddr": "0xfD45742D17Eef5Fa754364253807989C675b6e17",
      "tokenId":57,
      "gasFeeTokenId": 57,
      "swapId": "string",
      "type":"DONATION", // Optional and possible enums are(TRANSFER, RECEIVED, SENT, SWAP, HALAL SCREENER, MRHB STORE, COINFORMANCE, TIJARX, MINI APP, DONATION)
      "donationType": "SADAQAH", // Optional and possible enums are(zakat, zakat-al-fitr, sadaqah, waqf, aqeeqa, fidya)
      "protocol":"lifi" // Optional and will be mandatory eith type SWAP and possible enums are(lifi, letsexchange, socket, change now, stonfi)
    }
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