We are introducing a new feature in the Sahal App called Screening Requests. With this feature, users can request screening for Crypto tokens from Halal Screener.    
# Crypto Coin Manager Changes (Admin-panel)
### Update Sahal Info
* MRHB Admin can add/update **screeningFee** that the users will have to pay when submitting screening/rescreening requests.  
* MRHB Admin can add/update **walletAddresses** in which users will have to send **screeningFee** blockChain wise   
**API:** `{{baseUrl}}/sahalinfo`     
**Type**: PUT    
**Payload example:**  
```
{
   "screeningConfig":{
    "screeningFee":7,
    "walletAddresses":[
        {
        "chainType":"svm",
        "walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
        },
        {
        "chainType":"evm",
        "walletAddress":"0x57acB29702Ed629A9e81a0936E5428FF84a5c278"
        }
   ]
   }
}
```
**Response:**    
```
{
    "message": "sahal info",
    "data": {
        "sahalInfo": {
            "id": 1,
            "iosVersion": "3.11.34",
            "androidVersion": "3.11.34",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920",
            "referralBaseLink": "https://mrhb.network/",
            "referralUriPrefix": "https://sahal.mrhb.network/",
            "sahalReferralDescription": "<ol><li>Copy and share your unique Referral Link.</li><li>Your friend creates a new Sahal Wallet using your Referral Link.</li><li>Your friend deposits at least 300 MRHB and keep this balance for a minimum of 7 days in their wallet.</li><li>Both you and your friend receive a reward of 50 MRHB which will be deposited at the end of the calendar month.</li></ol>",
            "minBalanceForReferral": "10000",
            "referralBalanceHoldingDays": "14",
            "tokenDisableDays": "14",
            "privacyPolicy": "",
            "termsAndConditions": "",
            "platformSwapFee": "0.8",
            "gateCurrencies": "USDT,BTC,ETH",
            "gateMerchantId": "1447615",
            "bitcoinBlockHash": "0000000000000000000285451dc17b97c53e397b39a6ef9760f72352e7dd6b64",
            "lifiSwapFee": "0.8",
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
                "feePayer": "7jQ6JoHeWxvXncorS2HYNJdA5ud1yT9bBh23XuRF3WUQ",
                "feeReceiver": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "platformFee": 0.01,
                "gasRelayerFee": 0.01
            },
            "screeningConfig": {
                "screeningFee": 7,
                "walletAddresses": [
                    {
                        "chainType": "svm",
                        "walletAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                    },
                    {
                        "chainType": "evm",
                        "walletAddress": "0x57acb29702ed629a9e81a0936e5428ff84a5c278"
                    }
                ]
            },
            "createdAt": "2022-06-24T02:45:46.305Z",
            "updatedAt": "2025-01-24T09:42:34.474Z"
        }
    },
    "status": 200
}
```

### Add New Shariah Token   
* Admin can enable sahal-supported tokens for screening request payment.     
* When enabling tokens on blockchains the admin will have to mark **enabledForScreening** as true/false and add set **screeningDiscount**, it will be in the percentage. 
* It will be for that specific blockchain and token only.  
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
        }
      ],
      ...............................
    }
  }
}
```
### Update Shariah Token   
* Admin can enable sahal-supported tokens for screening request payment.      
* When enabling tokens on blockchains the admin will have to mark **enabledForScreening** as true/false and add screeningDiscount, it will be in the percentage.  
* It will be for that specific blockchain and token only.      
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
        }
      ],
      ...............................
    }
  }
}
```

### Update Screening Request        
**Request:** mutation          
**API:** ScreeningRequestPaymentUpdate()   
**Payload example:**   
```
requestIds:[41,42,...], // required
status:INREVIEW, // required, enum values are INREVIEW, REVIEWED
adminRemarks:"adminRemarks" // optional

```
**Response:**
```
{
  "data": {
    "UpdateScreeningRequests": {
      "message": "success",
      "status": 200
    }
  }
}
```

### Screening Request Listing        
**Request:** query      
**API:** ScreeningRequestsForAdmin()   
**Payload example:** 
``` 
args:{
walletAddr:"0x30aD323136e7Bd732cdbD7662E0bb9ff430C4aFC", // optional
status:INREVIEW, // optional
paymentTokenId:131, // optional
tokenId:7623871, // optional
pageNum:1, // optional
pageSize:20 // optional
}
```
**Response:**  
```
{
  "data": {
    "ScreeningRequests": {
      "total": 3,
      "screeningRequests": [
        {
          "totalTokenRequests": 3,
          "tokenId": {
            "id": 7623871,
            "price": "3156.0838770466994",
            "name": "ethereum",
            "symbol": "eth",
            "category": "coin",
            "reviewStatus": "APPROVED",
            "shariahComments": "",
            "description": "Ethereum (ETH) is a cryptocurrency . Ethereum has a current supply of 120,494,933.98191226. The last known price of Ethereum is 3,203.52678 USD and is up 5.86 over the last 24 hours. It is currently trading on 9820 active market(s) with $27,631,916,818.44 traded over the last 24 hours. More information can be found at https://www.ethereum.org/."
          },
          "paymentTokenId": {
            "id": 131,
            "name": "tether",
            "symbol": "usdt",
            "blockChain": 60,
            "decimals": 18,
            "logoUri": null,
            "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
          },
          "id": 50,
          "createdAt": "1737904847989",
          "txHash": "0x17214eb3723ce89b6cbff43d7f77ee7027d76624929db6f63f24c4dc2924fe76",
          "walletAddr": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
          "status": "INREVIEW",
          "remarks": "rem",
          "adminRemarks": null,
          "failedReason": null,
          "amountReceived": "7001525019162780000",
          "amountInUsd": 7
        }
      ]
    }
  }
}
```

# User Panel
### Sahal Info
* Users can get **screeningFee** from the sahalInfo API from the object **screeningConfig**   
* Users can get the **walletAddresses** according to blockchain selected to which they will have to send **screeningFee**   
**API:**`{{baseUrl}}/sahalinfo`   
**type:** GET   
**Response example:**  
```
{
    "message": "sahal info",
    "data": {
        "sahalInfo": {
            "id": 1,
            "iosVersion": "3.11.34",
            "androidVersion": "3.11.34",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920",
            "referralBaseLink": "https://mrhb.network/",
            "referralUriPrefix": "https://sahal.mrhb.network/",
            "sahalReferralDescription": "<ol><li>Copy and share your unique Referral Link.</li><li>Your friend creates a new Sahal Wallet using your Referral Link.</li><li>Your friend deposits at least 300 MRHB and keep this balance for a minimum of 7 days in their wallet.</li><li>Both you and your friend receive a reward of 50 MRHB which will be deposited at the end of the calendar month.</li></ol>",
            "minBalanceForReferral": "10000",
            "referralBalanceHoldingDays": "14",
            "tokenDisableDays": "14",
            "privacyPolicy": "",
            "termsAndConditions": "",
            "platformSwapFee": "0.8",
            "gateCurrencies": "USDT,BTC,ETH",
            "gateMerchantId": "1447615",
            "bitcoinBlockHash": "0000000000000000000285451dc17b97c53e397b39a6ef9760f72352e7dd6b64",
            "lifiSwapFee": "0.8",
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
                "feePayer": "7jQ6JoHeWxvXncorS2HYNJdA5ud1yT9bBh23XuRF3WUQ",
                "feeReceiver": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "platformFee": 0.01,
                "gasRelayerFee": 0.01
            },
            "screeningConfig": {
                "screeningFee": 7,
                "walletAddresses": [
                    {
                        "chainType": "svm",
                        "walletAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd"
                    },
                    {
                        "chainType": "evm",
                        "walletAddress": "0x57acb29702ed629a9e81a0936e5428ff84a5c278"
                    }
                ]
            },
            "createdAt": "2022-06-24T02:45:46.305Z",
            "updatedAt": "2025-01-24T09:42:34.474Z"
        }
    },
    "status": 200
}
```
# Sahal BE changes  
### Get system-supported tokens       
* A new flag is added in the system-supported tokens payload **enabledForScreening** to filter the screening payment tokens.    
* **enabledForScreening** and **screeningDiscount**  added in the system-supported tokens response.      
**Method:** GET    
**API:**   
```
{{baseUrl}}/supported/tokens
```
Payload:  
```
blockChains: enum // optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501)
isNativeToken: boolean // optional
isStableToken: boolean // optional
isMoonPayEnabled: boolean // optional
isCommodityToken: boolean // optional
enabledForMpower: boolean // optional
enabledForScreening: boolean // optional
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "tokens": [
            {
                "id": 55,
                "name": "mrhb",
                "symbol": "mrhb",
                "unit": null,
                "blockChain": 20000714,
                "ercType": null,
                "decimals": 18,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/12414.png",
                "address": "0x45202955b5a2770a4dc526b6fb3634ddb275c8df",
                "isSystemToken": true,
                "isNativeToken": false,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": false,
                "isDefaultEnabled": true,
                "isMoonPayEnabled": false,
                "shariahTokenId": 275,
                "disableDate": null,
                "chainId": 97,
                "enabledForReloadly": false,
                "enabledForMpower": false,
                "changeNowSupported": false,
                "enabledForScreening": true,
                "screeningDiscount": 10,
                "createdAt": "2022-07-06T02:37:47.803Z",
                "updatedAt": "2025-01-24T02:53:01.857Z",
                "price": 0.0030300615819463857
            },
            ..........
        ]
    },
    "status": 200
}
```

# Coin manager changes
### Screening Request  
Users can request all cryptoInsights tokens for screening.    
**Request:** mutation     
**API:** ScreeningRequest()   
**Payload example:**   
```
paymentTokenId:127,  // required
walletAddr:"0x57acB29702Ed629A9e81a0936E5428FF84a5c278",  // required
tokenId:7623871, // required, screening token id
remarks:"remarks" // optional
```
**Response:**   
```
{
  "data": {
    "ScreeningRequest": {
      "id": 38,
      "amountInUsd": 6.51,
      "tokenAmount": "2148.4711857962457",
      "conversionRate": "0.0030300615819463857",
      "walletAddr": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
      "status": "PAYMENT PENDING",
      "remarks": "rem",
      "requestExpiredAt": 1737706456697,
      "paymentTokenId": {
        "id": 127,
        "name": "mrhb",
        "symbol": "mrhb",
        "blockChain": 966,
        "decimals": 18,
        "logoUri": null,
        "address": "0x45202955b5a2770a4dc526b6fb3634ddb275c8df"
      },
      "tokenId": {
        "id": 7623871,
        "price": "3378.449513722554",
        "name": "ethereum",
        "symbol": "eth",
        "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/1027.png",
        "category": "coin",
        "reviewStatus": "APPROVED",
        "shariahComments": "",
        "description": "Ethereum (ETH) is a cryptocurrency . Ethereum has a current supply of 120,494,933.98191226. The last known price of Ethereum is 3,203.52678 USD and is up 5.86 over the last 24 hours. It is currently trading on 9820 active market(s) with $27,631,916,818.44 traded over the last 24 hours. More information can be found at https://www.ethereum.org/."
      },
      "discountInfo": {
        "discountInUsd": 0.49,
        "originalAmountInUsd": 7,
        "discountPercentage": 7
      }
    }
  }
}
```
### Update Screening Request  
After the request, the user must pay for screening and submit the transaction hash.       
**Request:** mutation     
**API:** ScreeningRequestPaymentUpdate()   
**Payload example:** 
``` 
requestId:38, // required
txHash:"0xf48f6aed1f18e64465a2d58d4e29abd0b3647d922acfd30fb5a975299e173c87" // required
```
**Response:**  
```
{
  "data": {
    "ScreeningRequestPaymentUpdate": {
      "id": 38,
      "txHash": "0xf48f6aed1f18e64465a2d58d4e29abd0b3647d922acfd30fb5a975299e173c87",
      "status": "AWAITING PAYMENT CONFIRMATION"
    }
  }
}
```
### Screening Request Listing        
**Request:** query      
**API:** ScreeningRequests()     
**Payload example:** 
``` 
args:{
walletAddr:"0x30aD323136e7Bd732cdbD7662E0bb9ff430C4aFC", // optional
status:INREVIEW, // optional
paymentTokenId:131, // optional
tokenId:7623871, // optional
pageNum:1, // optional
pageSize:20 // optional
}
```
**Response:**  
```
{
  "data": {
    "ScreeningRequests": {
      "total": 3,
      "screeningRequests": [
        {
          "totalTokenRequests": 3,
          "tokenId": {
            "id": 7623871,
            "price": "3156.0838770466994",
            "name": "ethereum",
            "symbol": "eth",
            "category": "coin",
            "reviewStatus": "APPROVED",
            "shariahComments": "",
            "description": "Ethereum (ETH) is a cryptocurrency . Ethereum has a current supply of 120,494,933.98191226. The last known price of Ethereum is 3,203.52678 USD and is up 5.86 over the last 24 hours. It is currently trading on 9820 active market(s) with $27,631,916,818.44 traded over the last 24 hours. More information can be found at https://www.ethereum.org/."
          },
          "paymentTokenId": {
            "id": 131,
            "name": "tether",
            "symbol": "usdt",
            "blockChain": 60,
            "decimals": 18,
            "logoUri": null,
            "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
          },
          "id": 50,
          "createdAt": "1737904847989",
          "txHash": "0x17214eb3723ce89b6cbff43d7f77ee7027d76624929db6f63f24c4dc2924fe76",
          "walletAddr": "0x57acB29702Ed629A9e81a0936E5428FF84a5c278",
          "status": "INREVIEW",
          "remarks": "rem",
          "adminRemarks": null,
          "failedReason": null,
          "amountReceived": "7001525019162780000",
          "amountInUsd": 7
        }
      ]
    }
  }
}
```
