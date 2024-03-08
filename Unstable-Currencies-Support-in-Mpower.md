After this update, the admin can enable/disable tokens(native & erc20) from the admin portal for MPower for both the SAHAL & GATE.IO mini app.   
## BASE URLs  
### GraphQL APIs  
**Base URL**  
**Production**
```
https://shariah.mrhb.network/graphql
```  
**Staging**
```
https://shariah-staging.mrhb.network/graphql
```  
### REST APIs  
**Base URL**  
**Production**
```
https://api-sahal.mrhb.network/
```  
**Staging**
```
https://api-sahal-v2-staging.mrhb.network/
```  
# Admin Portal 
## SAHAL APP   
In the following section of the admin portal, the admin can enable/disable tokens for MPower for any chain.  
![image](https://github.com/Marhaba-DeFi/sahal_wallet_be/assets/43530508/9c50cd72-a710-476b-af32-6aca1caf9f13)    
### Mutation  
```
mutation {
  UpdateShariahToken(args:{id:363,sahalSupportedChains:[{chainId:1, decimals:18, address:"0x00..." isMoonPayEnabled:false,enabledForMpower:true}]}){
    name
    sahalSupportedChains
    ....
  }
}
```  
**Param**  
```
enabledForMpower: boolean
```  
**Response**  
```
{
  "data": {
    "UpdateShariahToken": {
      "name": "stride",
      "sahalSupportedChains": [
        {
          "chainId": 60,
          "address": "0x00...",
          "decimals": 18,
          "isMoonPayEnabled": false,
          "enabledForMpower": true
        }
      ]
    }
  }
}
```  
NOTE: By default, all tokens will be disabled for MPower on all chains.  
## GATE MINI APP   
In the following section of the admin portal, the admin can enable/disable tokens for MPower for the gate mini app.  
![image](https://github.com/Marhaba-DeFi/sahal_wallet_be/assets/43530508/e82081cc-39ff-498e-8654-0034ba0c666b)  
### API  
```
{{baseUrl}}/sahalinfo
```  
**Method**  
POST  
**Payload**  
```
gateCurrencies:'USDT,BTC,ETH'
```  
**Response**  
```
{
    "message": "sahal info updated",
    "data": {
        "sahalInfo": {
            "id": 1,
            "iosVersion": "2.13.2",
            "androidVersion": "2.13.2",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920",
            "referralBaseLink": "https://mrhb.network/",
            "referralUriPrefix": "https://mrhb.network/",
            "sahalReferralDescription": "saha referal description",
           "gateCurrencies": "USDT,USDC",
            ......
        }
    },
    "status": 200
}
```  
# USER PORTAL  
using rest APIs we can fetch the MPower-enabled tokens for SAHAL & GATE Mini app  
## MPower enabled tokens for Sahal  
**API**  
```
{{baseUrl}}/supported/tokens
```  
**Method**  
GET  
**Param**  
```
enabledForMpower:boolean
```  
**Response**  
```
{
    "message": "Success",
    "data": {
        "tokens": [
            {
                "id": 117,
                "name": "WRAPPED BNB",
                "symbol": "WBNB",
                "unit": null,
                "blockChain": 10009000,
                "ercType": null,
                "decimals": 18,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/7192.png",
                "address": "0x442f7f22b1ee2c842beaff52880d4573e9201158",
                "isSystemToken": true,
                "isNativeToken": false,
                "isEnabled": true,
                "enabledForMpower":true
                .....
            }
        ]
    },
    "status": 200
}
```  
## MPower enabled tokens for Gate mini app  
**API**  
```
{{baseUrl}}/sahalinfo
```  
**Method**  
GET  
**Response**  
```
{
    "message": "sahal info",
    "data": {
        "sahalInfo": {
            "id": 1,
            "iosVersion": "2.13.2",
            "androidVersion": "2.13.2",
            "androidStoreUrl": "https://play.google.com/store/apps/details?id=sahal.wallet.app",
            "iosStoreUrl": "https://apps.apple.com/us/app/sahal-wallet/id1602366920",
            "referralBaseLink": "https://mrhb.network/",
            "referralUriPrefix": "https://mrhb.network/",
            "sahalReferralDescription": "saha referal description",
            "minBalanceForReferral": "0.1",
            "referralBalanceHoldingDays": "0.0104",
            "tokenDisableDays": "0",
            "privacyPolicy": "privacy policy for sahal wallet.",
            "termsAndConditions": "termsAndConditions",
            "platformSwapFee": "0",
            "maxPlatformSwapFee": "5",
            "gateCurrencies": "USDT,USDC",
            "gateMerchantId": "14476815",
            "createdAt": "2022-06-24T07:45:46.305Z",
            "updatedAt": "2024-03-04T14:41:44.559Z"
        }
    },
    "status": 200
}
```  
## MPower Order Response  
**Pre-Order Response**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        ......
        "conversionRate": "MINIAPP",
        "orderCost": 0.1,
        ......
    },
    "status": 200
}
```  
**Order History Response**  
```
{
"message": "Order transactions",
"data": {
"orderTxs": [
{
"id": 718,
"txHash": "200623776815124480",
"blockChain": null,
"operatorId": 353,
"amount": 1,
"countryCode": "pk",
"recipientPhone": "+923464960368",
"productId": null,
"unitPrice": null,
"quantity": null,
"totalAmount": 1.5,
"convenienceFee": 0.5,
"reloadlyTransactionId": null,
"pinDetail": null,
"orderStatus": "FAILED",
"orderType": "AIRTIME",
"category": null,
"gasFee": "0",
"amountReceived": "0",
"localCurrencyRate": "270",
"userApp": "GATE",
"gateTradeNo": "3308196832",
"conversionRate": 1,
"orderCost": 1.5,
"createdAt": "2024-03-07T01:47:16.008Z",
"tokenId": {
"name": "tether",
"symbol": "usdt",
"decimals": 18,
"logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png"
},
"oprId": {
"name": "Telenor Pakistan",
"operator": {
"id": 353,
"operatorId": 353,
"name": "Telenor Pakistan",

}
},
{
"id": 717,
"txHash": "200622168710582272",
"blockChain": null,
"operatorId": 353,
"amount": 1,
"countryCode": "pk",
"recipientPhone": "+923464960368",
"productId": null,
"unitPrice": null,
"quantity": null,
"totalAmount": 1.5,
"convenienceFee": 0.5,
"reloadlyTransactionId": null,
"pinDetail": null,
"orderStatus": "FAILED",
"orderType": "AIRTIME",
"category": null,
"gasFee": "0",
"amountReceived": "0",
"localCurrencyRate": "270",
"userApp": "GATE",
"gateTradeNo": "3272656659",
"conversionRate": 1,
"orderCost": 1.5,
"createdAt": "2024-03-07T01:40:52.589Z",
"tokenId": {
"name": "tether",
"symbol": "usdt",
"decimals": 18,
"logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png"
},
"oprId": {
"name": "Telenor Pakistan",
"operator": {
"id": 353,
"operatorId": 353,
"name": "Telenor Pakistan",
"bundle": false,
"data": false,
"pin": false,
"supportsLocalAmounts": true,
"supportsGeographicalRechargePlans": false,
"denominationType": "RANGE",
"senderCurrencyCode": "USD",
}
}
]
},
"status": 200
}

```  
# Price of Tokens  
we will use coins manager API to get the latest price of tokens and we store the price conversion rate (conversionRate) and converted amount (token amount as orderCost) in the database for each MPower order entry.  
### GraphQL API     
**Base URL**  
**Staging**
```
https://shariah-staging.mrhb.network/graphql
```  
**Query**  
```
query { CryptoTokens(symbol:"BNB"){
    price
    symbol
  }
}
```
**Response:**  
```
{
  "data": {
    "CryptoTokens": [
      {
        "price": 388.848315609702,
        "symbol": "bnb"
      }
    ]
  }
}
``` 

# GATE MINI APP ORDER SETTINGS  
Gate mini app order will be valid for 5 minutes after the initiation of the order. If the user doesn’t pay within 5 minutes, the order will expire and the user must re-initiate the order.  
As we are now supporting multiple currencies you will get the selected token details dynamically from the backend  
after initiating the order for Gate you will get the following response  
### Gift Cards & Topups  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "prepayId": "200625946595692544",
        "terminalType": "MINIAPP",
        "expireTime": 1709794851429,
        "gateTradeNo": 2718087783,
        "conversionRate": 1,
        "orderCost": 1.5,
        "convenienceFee": 0.5,
        "totalAmount": 1.5,
        "currency": "USDT",
        "tokenId": {
            "name": "tether",
            "symbol": "usdt",
            "decimals": 6,
            "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
            "isStableToken": true
        }
    },
    "status": 200
}
```  
there is a new object added with currency details named as tokenId to show the currency details, coversionRate is added and orderCost is added to show the worth of the order in the selected currency and the previous totalAmount attribute will have the worth in USD.  
**NOTE:** In the Gate preorder response **currency** attribute is deprecated and removed in the future release so use the tokenId to show currency details.  
Reloadly order history will have the following response for the Gate order  
```
{
    "message": "Order transactions",
    "data": {
        "orderTxs": [
            {
                "id": 719,
                "txHash": "200625946595692544",
                "blockChain": null,
                "operatorId": 353,
                "amount": 1,
                "countryCode": "pk",
                "recipientPhone": "+923464960368",
                "productId": null,
                "unitPrice": null,
                "quantity": null,
                "totalAmount": 1.5,
                "convenienceFee": 0.5,
                "reloadlyTransactionId": null,
                "pinDetail": null,
                "orderStatus": "AWAITING CONFIRMATOIN",
                "orderType": "AIRTIME",
                "category": null,
                "gasFee": "0",
                "amountReceived": "0",
                "localCurrencyRate": "270",
                "userApp": "GATE",
                "gateTradeNo": "2718087783",
                "conversionRate": 1,
                "orderCost": 1.5,
                "createdAt": "2024-03-07T01:55:53.302Z",
                "tokenId": {
                    "name": "tether",
                    "symbol": "usdt",
                    "decimals": 6,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png"
                },
                "oprId": {
                    "name": "Telenor Pakistan",
                    "operator": {
                        "id": 353,
                        "operatorId": 353,
                        "name": "Telenor Pakistan",
                        "bundle": false,
                        "data": false,
                        "pin": false,
                        "supportsLocalAmounts": true,
                        "supportsGeographicalRechargePlans": false,
                        "denominationType": "RANGE",
                        "senderCurrencyCode": "USD",
                        "senderCurrencySymbol": "$",
                        "destinationCurrencyCode": "PKR",
                        "destinationCurrencySymbol": "₨",
                        "commission": 4,
                        "internationalDiscount": 4,
                        "localDiscount": 0,
                        "mostPopularAmount": 15,
                        "mostPopularLocalAmount": null,
                        "minAmount": 0.61,
                        "maxAmount": 30,
                        "localMinAmount": 100,
                        "localMaxAmount": 5000,
                        "country": {
                            "isoName": "PK",
                            "name": "Pakistan"
                        },
                        "fx": {
                            "rate": 270,
                            "currencyCode": "PKR"
                        },
                        "logoUrls": [
                            "https://s3.amazonaws.com/rld-operator/f4e48433-f54b-4821-9640-fb93e2d77a33-size-2.png",
                            "https://s3.amazonaws.com/rld-operator/f4e48433-f54b-4821-9640-fb93e2d77a33-size-1.png",
                            "https://s3.amazonaws.com/rld-operator/f4e48433-f54b-4821-9640-fb93e2d77a33-size-3.png"
                        ],
                        "fixedAmounts": [],
                        "fixedAmountsDescriptions": {},
                        "localFixedAmounts": [],
                        "localFixedAmountsDescriptions": {},
                        "suggestedAmounts": [
                            1,
                            5,
                            10,
                            15,
                            20,
                            25,
                            30
                        ],
                        "suggestedAmountsMap": {
                            "1": 270,
                            "5": 1350,
                            "10": 2700,
                            "15": 4050,
                            "20": 5400,
                            "25": 6750,
                            "30": 8100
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
                "prodId": null
            }
          ]
    }
}
```   
### Sahal eSim  
**Initiate order API response**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "convenienceFee": 0,
            "itemCost": 4.14,
            "totalAmount": 4.14,
            "conversionRate": 1,
            "orderCost": 4.14,
            "walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
            "userApp": "GATE",
            "orderStatus": "AWAITING CONFIRMATOIN",
            "id": 560,
            "gasFee": "0",
            "pkgId": {
                "id": 489,
                "name": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
                "price": 4.14,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 7,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "LOCAL"
            },
            "tokenId": {
                "id": 131,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 6,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x32c79f4bbe6aff6c733c8ed1d36b44d6f0aaac1e"
            },
            "gate": {
                "prepayId": "200655822761496576",
                "terminalType": "MINIAPP",
                "expireTime": 1709801974591,
                "gateTradeNo": 1972872516,
                "currency": "USDT"
            }
        }
    },
    "status": 200
}
```  
**History response**  
```
{
    "message": "Esims order history",
    "data": {
        "ordersHistory": {
            "id": 560,
            "txHash": "200655822761496576",
            "blockChain": null,
            "itemCost": 4.14,
            "totalAmount": 4.14,
            "convenienceFee": 0,
            "walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
            "orderStatus": "AWAITING CONFIRMATOIN",
            "gasFee": "0",
            "amountReceived": "0",
            "refundHash": null,
            "userApp": "GATE",
            "bundleId": null,
            "conversionRate": 1,
            "orderCost": 4.14,
            "createdAt": "2024-03-07T03:54:36.335Z",
            "pkgId": {
                "id": 489,
                "name": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
                "price": 4.14,
                "coverage": "LOCAL",
                "countryIds": null,
                "countryId": {
                    "name": "Pakistan",
                    "isoCode": "pk",
                    "flagUrl": "https://flagcdn.com/w80/pk.png"
                }
            },
            "tokenId": {
                "id": 131,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 6,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x32c79f4bbe6aff6c733c8ed1d36b44d6f0aaac1e"
            },
            "esimId": null
        }
    },
    "status": 200
}
```
# SAHAL MINI APP  
We need to implement the pre-order feature in the SAHAL user app to support multi-currencies effectively. This functionality will enable users to place orders in advance.  
A new attribute added itemId, now no need to pass operatorId and productId separately in the case of AIRTIME and GIFT CARD.  
## Placed a pre-order on SAHAL and the order type is AIRTIME  

In the case of AIRTIME, no quantity is required, it is considered default as 1.  
**Method:**  
PUT  
**API**  
```
{{baseUrl}}/reloadly/place/pre/order
```  
**Param**  
```
{
    "orderType":"AIRTIME",
    "amount":1,
    "userApp":"SAHAL",
    "blockChain":60,
    "itemId":353,
    "tokenId":131,
    "currency":"usdt"
}

```  
**Response**  
```
{
"message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
"data": {
"reloadlyOrder": {
"orderId": 683,
"convenienceFee": 0.5,
"orderCost": "1.4998924",
"totalAmount": 1.5,
"walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
"userApp": "SAHAL",
"orderStatus": "PRE ORDER",
"orderType": "AIRTIME",
"blockChain": 60,
"item": {
"operatorId": 353,
"name": "Telenor Pakistan",
"countryCode": "pk",
"isEnabled": true,
"platformFee": 0.5,
"platformFeePercentage": 0,
"category": "TOPUP",
…….
"tokenId": {
"id": 131,
"name": "tether",
"symbol": "usdt",
"blockChain": 60,
"decimals": 6,
"logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
"address": "0x32c79f4bbe6aff6c733c8ed1d36b44d6f0aaac1e"
}
}
},
"status": 200
}
```
## Placed a pre-order on SAHAL and the order type is GIFT CARD  
In the case of gift cards, quantity will be required   
**Method**  
PUT  
**API**  
```
{{baseUrl}}/reloadly/place/pre/order
```  
**Param**  
```
{
    "orderType":"GIFT CARD",
    "amount":1,
    "userApp":"SAHAL",
    "blockChain":60,
    "itemId":3,
    "tokenId":131,
    "countryCode":"pk",
    "currency":"usdt",
    "quantity":2
}

```  
**Response**  
```
{
"message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
"data": {
"reloadlyOrder": {
"orderId": 686,
"convenienceFee": 1.2,
"orderCost": "3.19943904",
"totalAmount": 3.2,
"walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
"userApp": "SAHAL",
"orderStatus": "PRE ORDER",
"orderType": "GIFT CARD",
"blockChain": 60,
"item": {
"productId": 3,
"name": "Amazon France",
"countryCode": "fr",
"isEnabled": true,
"platformFee": 0.5,
"platformFeePercentage": 0,
"category": "GIFT CARD",
……...
},
"tokenId": {
"id": 131,
"name": "tether",
"symbol": "usdt",
"blockChain": 60,
"decimals": 6,
"logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
"address": "0x32c79f4bbe6aff6c733c8ed1d36b44d6f0aaac1e"
}
}
},
"status": 200
}
```  
When a pre-order is placed successfully, in response user gets the above calculated values and by using them user can proceed to order. 
 
**After completing the transaction, the user will confirm it using this API.**  
**Method**  
PUT  
**API**  
```
{{baseUrl}}/reloadly/order/update
```  
**Param**  
```
{
    "orderId":680,
    "txHash":"0x52704ed0ae01c72bdaf8c0ad953ecb054857442645fe3eee524894b9bd88621f"
}
```
**Response:**
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 680,
            "orderStatus": "AWAITING CONFIRMATOIN",
            "txHash": "0x52704ed0ae01c72bdaf8c0ad953ecb054857442645fe3eee524894b9bd88621f"
        }
    },
    "status": 200
}
```
## For unstable token  
Sahal mini app order will be valid for 5 minutes after the initiation of the order. If the user doesn’t pay within 5 minutes then the order will be expired and the user have to re-initiate the order. If user pay us after 5 mins then will we refund to the user immediately.  
## For stable token  
For stable tokens, there will be no expiry. Once the user initiates the transaction, we will wait for 1 hour to receive confirmation of the transaction. If the transaction is not confirmed within 1 hour, we will initiate a refund to the user.  

