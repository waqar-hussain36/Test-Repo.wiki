We are introducing a new feature in the Sahal App called Screening Requests. With this feature, users can request CryptoInsights tokens for screening.    
# Crypto Coin Manager Changes      
### Add New Shariah Token   
* Admin can enable sahal-supported tokens for screening request payment.     
* When enabling tokens on blockchains the admin will have to mark **enabledForScreening** as true/false and add screeningDiscount, it will be in the percentage. 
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



