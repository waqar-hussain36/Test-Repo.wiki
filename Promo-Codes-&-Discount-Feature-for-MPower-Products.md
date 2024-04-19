To make the order placement simple and easy from the frontend apps, we also need to introduce the **pre-order** feature for the reloadly orders. It will make the order placement much easier. All the calculations will be done on the backend and frontend apps will get the final cost of the order that the user has to pay to proceed with the order.  
In the existing implemented flow we are getting different parameters from frontend based on the order type (GIFT CARD & AIRTIME), but to make it easy & simple we will get the same attributes for both types and manage on the backend.  
We added four new attributes in response orderCostInUsd, totalDiscountInUsd, originalOrderCost, and itemCost, item cost will be the original price of the product and operator.    
**NOTE:** In the Gate & Sahal preorder response **totalAmount** attribute is deprecated and removed in the future release so use the **orderCost** attribute for reloadly pre-order.  
**promo code**  
To apply promo code needs to pass promo code in params
# Initiate Order (preorder) for both sahal & gate user app  
## AIRTIME  
**API**  
```
{{baseUrl}}/reloadly/request/order
```  
**Method:** POST  
**Payload**  
```
{
	"orderType":"AIRTIME",
	"itemId":3,
	"amount":2.4,
	"recipientPhone":"+923464960368",
	"walletAddr":"0x30aD323136e7Bd732cdbD7662E0bb9ff430C4aFC",
	"userApp":"SAHAL" || "GATE",
	"tokenId":133, // required if userApp is SAHAL
	"currency":"usdt" // required if userApp is GATE
}
```  
**Response**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "id": 1102,
        "convenienceFee": 0.5,
        "conversionRate": 1,
        "orderCost": 2.625,
        "totalAmount": 2.625,
        "orderCostInUsd": 2.625,
        "itemCost": 2.5,
        "totalDiscountInUsd": 0.375,
        "originalOrderCost": 3,
        "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
        "userApp": "SAHAL",
        "orderStatus": "PRE ORDER",
        "orderType": "AIRTIME",
        "blockChain": 966,
        "tokenId": {
            "id": 133,
            "name": "usd coin",
            "symbol": "usdc",
            "blockChain": 966,
            "decimals": 18,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
            "address": "0xa8ce8aee21bc2a48a5ef670afcc9274c7bbbc035"
        },
        "item": {
            "id": 3,
            "name": "Etisalat Afghanistan",
            "discountPercentage": 5,
            "countryCode": "af",
            "platformFee": 0.5,
            "platformFeePercentage": 0,
            "category": "TOPUP"
        }
    },
    "status": 200
}
```  
## GIFT CARD  
**API**  
```
{{baseUrl}}/reloadly/request/order
```  
**Method:** POST  
**Payload**  
```
{
	"orderType":"GIFT CARD",
	"itemId":3,
	"amount":2.4,
	"walletAddr":"0x30aD323136e7Bd732cdbD7662E0bb9ff430C4aFC",
        "quantity":2,
	"userApp":"SAHAL" || "GATE",
	"tokenId":133, // required if userApp is SAHAL
	"currency":"usdt" // required if userApp is GATE
}
```  
**Response**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
       "id": 1103,
        "convenienceFee": 0.5,
        "conversionRate": 1,
        "orderCost": 2.625,
        "totalAmount": 2.625,
        "orderCostInUsd": 2.625,
        "itemCost": 2.5,
        "totalDiscountInUsd": 0.375,
        "originalOrderCost": 3,
        "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
        "userApp": "GATE",
        "orderStatus": "PRE ORDER",
        "orderType": "GIFT CARD",
        "tokenId": {
            "id": 161,
            "name": "tether",
            "symbol": "usdt",
            "blockChain": 10000025,
            "decimals": 18,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
            "address": "0x66e428c3f67a68878562e79a0234c1f83c208770"
        },
        "item": {
            "id": 3,
            "name": "Amazon France",
            "discountPercentage": 2.3,
            "countryCode": "fr",
            "platformFee": 0.5,
            "platformFeePercentage": 0,
            "category": "GIFT CARD"
        },
        "gate": {
            "prepayId": "202829972959662080",
            "terminalType": "MINIAPP",
            "expireTime": 1710320328533,
            "gateTradeNo": 2153280784,
            "currency": "USDT"
        }
    },
    "status": 200
}
```  
### GATE User App  
In the case of the GATE user app order will be initiated from the backend to the GATE service so the initial status of the order will be **AWAITING CONFIRMATION** frontend has to popup the payment confirmation to proceed with the payment.  
### SAHAL User App  
In the case of the SAHAL user app order registered on our backend, the initial status of the order will be **PRE ORDER** frontend needs to charge the user wallet & submit the tx hash to the backend for verification & order execution.  
**API**  
```
{{baseUrl}}/reloadly/order/update
```  
**Method:** PUT  
**Payload**  
```
{
    "orderId":680,
    "txHash":"0x52704ed0ae01c72bdaf8c0ad953ecb054857442645fe3eee524894b9bd88621f"
}
```  
**Response**  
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
# Initiate esim Order (preorder) for both sahal & gate user app   
To make the esim order placement simple and easy from the frontend apps, we ensure that most of the responses are consistent for both eSIM and Reloadly orders.   
We added three new attributes in the response of pree order orderCostInUsd, totalDiscountInUsd, and originalOrderCost.     
**NOTE:1** In the Gate & Sahal preorder response **pkgId** object and **totalAmount** attribute are deprecated and removed in the future release so use the **item** object and **orderCost** attribute for esim pre-order.   
**NOTE:2** In the Sahal preorder payload **tokenAddress & blockChain** attributes are deprecated and removed in the future release so use the **tokenId** for esim pre-order.  

## SAHAL  
**API**  
```
{{baseUrl}}/esim/purchase/package
```  
**Method:** POST  
**Payload** 
```
{
   {
    "pkgId":10,
    "userApp":"SAHAL",
    "walletAddr":"0x7746ccf58C633514cBBe6CA1302C180d1F2E2a5A",
    "tokenAddress":"0xdac17f958d2ee523a2206206994597c13d831ec7",  //deprecated
    "blockChain":60, // deprecated
    "tokenId":138
}
}
```
## Response:
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 677,
            "convenienceFee": 0,
            "itemCost": 45.172,
            "totalAmount": 42.68754,
            "orderCost": 42.68754,
            "orderCostInUsd": 42.68754,
            "totalDiscountInUsd": 2.48446,
            "originalOrderCost": 45.172,
            "conversionRate": 1,
            "walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "blockChain": 60,
            "pkgId": {
                "id": 10,
                "name": "eSIM, 20GB, 30 Days, United Arab Emirates, Unthrottled",
                "price": 45.172,
                "dataQuantity": 20,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "LOCAL",
                "discount": 0,
                "discountPercentage": 5.5
            },
            "item": {
                "id": 10,
                "name": "eSIM, 20GB, 30 Days, United Arab Emirates, Unthrottled",
                "price": 45.172,
                "dataQuantity": 20,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "LOCAL",
                "discountPercentage": 5.5,
                "platformFee": 0,
                "platformFeePercentage": 0
            },
            "tokenId": {
                "id": 138,
                "name": "usd coin",
                "symbol": "usdc",
                "blockChain": 10009000,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                "address": "0x9b1f84ffc341ad7a8f8fd679b0a69ee178c2613f"
            }
        }
    },
    "status": 200
}
```  
## GATE  
**API**  
```
{{baseUrl}}/esim/purchase/package
```   
**Method:** POST   
**Payload** 
```
{
    "pkgId":10,
    "userApp":"GATE",
    "walletAddr":"0x7746ccf58C633514cBBe6CA1302C180d1F2E2a5A",
    "currency":"usdt"
}
```
## Response:
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 671,
            "convenienceFee": 0,
            "itemCost": 45.172,
            "totalAmount": 45.172,
            "orderCost": 45.172,
            "orderCostInUsd": 45.172,
            "totalDiscountInUsd": 0,
            "originalOrderCost": 45.172,
            "conversionRate": 1,
            "walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
            "userApp": "GATE",
            "orderStatus": "AWAITING CONFIRMATOIN",
            "pkgId": {
                "id": 10,
                "name": "eSIM, 20GB, 30 Days, United Arab Emirates, Unthrottled",
                "price": 45.172,
                "dataQuantity": 20,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "LOCAL",
                "discountPercentage": 0
            },
            "item": {
                "id": 10,
                "name": "eSIM, 20GB, 30 Days, United Arab Emirates, Unthrottled",
                "price": 45.172,
                "dataQuantity": 20,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "provider": "GLOESIM",
                "coverage": "LOCAL",
                "discountPercentage": 0,
                "platformFee": 0,
                "platformFeePercentage": 0
            },
            "tokenId": {
                "id": 169,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 966,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0xc2132d05d31c914a87c6611c10748aeb04b58e8f"
            },
            "gate": {
                "prepayId": "205302952604209152",
                "terminalType": "MINIAPP",
                "expireTime": 1710909935754,
                "gateTradeNo": 3956771932,
                "currency": "USDT"
            }
        }
    },
    "status": 200
}
```
#Update products and operators in bulk and add discount percentage    
## Admin Portal   
Admin will be able to set the discount percentage for any product, operator or esim pakage using the admin portal. Default value will be 0.  
Admin can update items (products/operators) in bulk without the item's name. the item name will not be updated in bulk, it's updated one by one. 
### Products  
**API**  
```
{{baseUrl}}/admin/reloadly/product
```  
**Method:** PUT  
**Payload**  
```
{
    "productIds":[3,4,3128],
    "discountPercentage":2.5,
    "rank":3
}
```  
**Response**  
```
{
    "message": "Success",
    "data": {
        "products": [
            {
                "productId": 3128,
                "name": "Free Fire 100 + 10 Diamond PK",
                "countryCode": "pk",
                "isEnabled": true,
                "platformFee": 2,
                "platformFeePercentage": 0,
                "category": "GIFT CARD",
                "product": {
                    "productId": 3128,
                    "productName": "Free Fire 100 + 10 Diamond PK",
                  ......
                },
                "allowedCountries": "Pakistan",
                "restrictedCountries": "USA,India,Israeel",
                "rank": 3,
                "discountPercentage": 2.5,
                "createdAt": "2023-09-20T19:00:15.668Z",
                "updatedAt": "2024-03-20T08:52:24.585Z"
            },
            {
                "productId": 3,
                "name": "Amazon France",
                "countryCode": "fr",
                "isEnabled": true,
                "platformFee": 0.5,
                "platformFeePercentage": 0,
                "category": "GIFT CARD",
                "product": {
                    "productId": 3,
                    "productName": "Amazon France",
                .......
                },
                "allowedCountries": null,
                "restrictedCountries": null,
                "rank": 3,
                "discountPercentage": 2.5,
                "createdAt": "2023-09-20T09:29:29.594Z",
                "updatedAt": "2024-03-20T08:52:24.585Z"
            },
            {
                "productId": 4,
                "name": "Amazon Spain",
                "countryCode": "es",
                "isEnabled": true,
                .......
                },
                "allowedCountries": null,
                "restrictedCountries": null,
                "rank": 3,
                "discountPercentage": 2.5,
                "createdAt": "2023-09-20T09:29:29.594Z",
                "updatedAt": "2024-03-20T08:52:24.585Z"
            }
        ]
    },
    "status": 200
}
```  
### Operators  
**API**  
```
{{baseUrl}}/admin/reloadly/operator
```  
**Method:** PUT  
**Payload**  
```
{
    "operatorIds":[3,4,6,7],
    "rank":2,
    "discountPercentage":2.5
}
```  
**Response**  
```
{
    "message": "Success",
    "data": {
        "operators": [
            {
                "operatorId": 3,
                "name": "Etisalat Afghanistan",
                "countryCode": "af",
                "isEnabled": true,
                "platformFee": 0.5,
                "platformFeePercentage": 0,
                "category": "TOPUP",
                "operator": {
                    "id": 3,
                    "operatorId": 3,
                    "name": "Etisalat Afghanistan",
                   .......
                    "status": "ACTIVE"
                },
                "allowedCountries": "Pakistan",
                "restrictedCountries": "USA,India,Israeel",
                "rank": 2,
                "discountPercentage": 2.5,
                "createdAt": "2023-08-29T03:24:19.854Z",
                "updatedAt": "2024-03-20T08:54:45.602Z"
            },
            {
                "operatorId": 4,
                "name": "Roshan Afghanistan",
                "countryCode": "af",
                "isEnabled": true,
                "platformFee": 0.5,
                "platformFeePercentage": 0,
                "category": "TOPUP",
                "operator": {
                    "id": 4,
                    "operatorId": 4,
                    "name": "Roshan Afghanistan",
                 .......
                    "status": "ACTIVE"
                },
                "allowedCountries": null,
                "restrictedCountries": null,
                "rank": 2,
                "discountPercentage": 2.5,
                "createdAt": "2023-08-29T03:25:00.608Z",
                "updatedAt": "2024-03-20T08:54:45.602Z"
            },
            {
                "operatorId": 7,
                "name": "Ooredoo Algeria",
                "countryCode": "dz",
                "isEnabled": true,
                "platformFee": 0.5,
                "platformFeePercentage": 0,
                "category": "TOPUP",
                "operator": {
                    "id": 7,
                    "operatorId": 7,
                    "name": "Ooredoo Algeria",
                   ........
                    "status": "ACTIVE"
                },
                "allowedCountries": null,
                "restrictedCountries": null,
                "rank": 2,
                "discountPercentage": 2.5,
                "createdAt": "2023-08-29T03:25:00.608Z",
                "updatedAt": "2024-03-20T08:54:45.602Z"
            },
            {
                "operatorId": 6,
                "name": "Mobilis Algeria",
                "countryCode": "dz",
                "isEnabled": true,
                "platformFee": 0.5,
                "platformFeePercentage": 0,
                "category": "TOPUP",
                "operator": {
                    "id": 6,
                    "operatorId": 6,
                    "name": "Mobilis Algeria",
                   ........
                    "status": "ACTIVE"
                },
                "allowedCountries": null,
                "restrictedCountries": null,
                "rank": 2,
                "discountPercentage": 2.5,
                "createdAt": "2023-08-29T03:24:19.854Z",
                "updatedAt": "2024-03-20T08:54:45.602Z"
            }
        ]
    },
    "status": 200
}
```  
### Sahal eSims  
**API**  
```
{{baseUrl}}/admin/esim/package
```  
**Method:** PUT  
**Payload**  
```
{
    "ids":[4, 5,10],
    "discountPercentage":5.5,
    "rank": 6
}
```  
**Response**  
```
{
    "message": "Success",
    "data": {
        "pakages": [
            {
                "id": 4,
                "pkgId": "9af0eee3-98ff-41c5-9646-e1f506938db9",
                "name": "eSIM, 5GB, 30 Days, Andorra, Unthrottled",
                "originalPrice": 37.85,
                "commission": 5,
                "price": 43.5275,
                "dataQuantity": 5,
                "dataUnit": "GB",
                .......
                "coverage": "LOCAL",
                "rank": 6,
                "countryIds": null,
                "discountPercentage": 5.5,
                "createdAt": "2024-01-24T03:41:43.950Z",
                "updatedAt": "2024-03-20T08:58:59.206Z"
            },
            {
                "id": 5,
                "pkgId": "9af0ef03-6682-4c32-b7ae-ea929ff8e9ea",
                "name": "eSIM, 10GB, 30 Days, Andorra, Unthrottled",
                "originalPrice": 67.8,
                "commission": 15,
                "price": 77.97,
                "dataQuantity": 10,
                "dataUnit": "GB",
              .......
                "coverage": "LOCAL",
                "rank": 6,
                "countryIds": null,
                "discountPercentage": 5.5,
                "createdAt": "2024-01-24T03:41:43.950Z",
                "updatedAt": "2024-03-20T08:58:59.206Z"
            },
            {
                "id": 10,
                "pkgId": "9af0ef21-c35d-4c8f-84e7-30c720ad0d0a",
                "name": "eSIM, 20GB, 30 Days, United Arab Emirates, Unthrottled",
                "originalPrice": 39.28,
                "commission": 15,
                "price": 45.172,
                "dataQuantity": 20,
                "dataUnit": "GB",
               ......
                "coverage": "LOCAL",
                "rank": 6,
                "countryIds": null,
                "discountPercentage": 5.5,
                "createdAt": "2024-01-24T03:41:49.382Z",
                "updatedAt": "2024-03-20T08:58:59.206Z"
            }
        ]
    },
    "status": 200
}
``` 
## User Portal  
user apps will get information on discount percentages with product listing. discounted price will be computed at backend and sent in response to the pre-order   
**Product Listing Response**   
```
{
	"message": "Success",
	"data": {
        "products": [
            {
                "productId": 17628,
                "discountPercentage": 0,
                ............
                "product": {
                    "productId": 17628,
                    "productName": "Fortnite (Standard Edition) 1000-V-Bucks PK",
                    ...........
                },
                .............
                "createdAt": "2023-09-20T14:08:10.138Z",
                "updatedAt": "2023-09-20T14:08:10.138Z"
            }
            .............
        ]
	},
	"status": 200
}
```  
**Operator Listing Response**  
```
{
    "message": "Success",
    "data": {
        "operators": [
            {
                "operatorId": 1010,
                "name": "Zong Pakistan Data",
                "discountPercentage": 0,
                .................
                "operator": {
                    "id": 1010,
                    "operatorId": 1010,
                    "name": "Zong Pakistan Data",
                    .................
                },
                .................
            }
        ]
    },
    "status": 200
}
```
**eSim Packages Listing Response**  
```
{
    "message": "Packages",
    "data": {
        "packages": [
            {
                "id": 488,
                "name": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
                "discountPercentage": 0,
                ..........
                "countryId": {
                    "id": 106,
                    "name": "Pakistan",
                    ...........
                }
            },
            ..............
        ]
    },
    "status": 200
}
```  
# Promo Codes  
## Admin Portal  
Admin can create, activate/deactivate promo codes and then assign them to products, operators & esims.  
### Create Promo Code  
**API**  
```
{{baseUrl}}/admin/mpower/promo/code
```  
**Method:** POST  
**Payload**  
```
{
    "code":"zgm", // unique for every promo
    "description":"description about the promo code", // optional
    "startDate":"2024-03-10",
    "endDate":"2024-03-20",
    "isActive":true,
    "discountPercentage":5
}
```  
**Response**  
```
{
    "message": "Promo code created successfully",
    "data": {
        "promoCode":{
            "id":4,
            "code":"zgm", // unique for every promo
            "description":"description about the promo code", // optional
            "startDate":"2024-03-10",
            "endDate":"2024-03-20",
            "isActive":true,
            "discountPercentage":5,
            "createdAt": "2023-09-20T14:08:10.138Z",
            "updatedAt": "2023-09-20T14:08:10.138Z"
        }
    },
    "status": 200
}  
```  
### Update Promo Code  
**API**  
```
{{baseUrl}}/admin/mpower/promo/code
```  
**Method:** PUT  
**Payload**  
```
{
    "id":4,
    "description":"description about the promo code", // optional
    "startDate":"2024-03-10",
    "endDate":"2024-03-20",
    "isActive":true,
    "discountPercentage":5
}
```  
**Response**  
```
{
    "message": "Promo code updated successfully",
    "data": {
        "promoCode":{
            "id":4,
            "code":"zgm", // unique for every promo
            "description":"description about the promo code", // optional
            "startDate":"2024-03-10",
            "endDate":"2024-03-20",
            "isActive":true,
            "discountPercentage":5,
            "createdAt": "2023-09-20T14:08:10.138Z",
            "updatedAt": "2023-09-20T14:08:10.138Z"
        }
    },
    "status": 200
}  
``` 
### Promo Codes listing  
**API**  
```
{{baseUrl}}/admin/mpower/promo/code
```  
**Method:** GET  
**Params**  
```
{
    "search":"zgm", // search applied to promo codes & their description
    "startDate":"2024-03-10",
    "endDate":"2024-03-20",
    "isActive":true,
    "discountPercentage":5
}
```  
**Response**  
```
{
    "message": "Promo codes",
    "data": {
        "promoCodes":[
            {
                "id":4,
                "code":"zgm", // unique for every promo
                "description":"description about the promo code", // optional
                "startDate":"2024-03-10",
                "endDate":"2024-03-20",
                "isActive":true,
                "discountPercentage":5,
                "createdAt": "2023-09-20T14:08:10.138Z",
                "updatedAt": "2023-09-20T14:08:10.138Z"
            }
            ...............
        ]
    },
    "status": 200
}
``` 
### Assign Promo Code to Products/Operators/eSims  
Update API (of products/operators/packages) will used to assign the promo codes  
### Products  
**API**  
```
{{baseUrl}}/admin/reloadly/product
```  
**Method:** PUT  
**param**
```
{
    "productIds":[3,4,3128],
    "promoCodeId":11
}
```  
**Response**
```
{
    "message": "Success",
    "data": {
        "products": [
            {
                "productId": 4,
                "name": "Amazon Spain",
                "countryCode": "es",
                "isEnabled": true,
                "promoCodeId": 11
                ...........
            },
            {
                "productId": 3128,
                "name": "Free Fire 100 + 10 Diamond PK",
                "countryCode": "pk",
                "isEnabled": true,
                "promoCodeId": 11
                ..........
            },
            {
                "productId": 3,
                "name": "Amazon France",
                "countryCode": "fr",
                "isEnabled": true,
                "promoCodeId": 11
                ...........
            }
        ]
    },
    "status": 200
}
```
### Operators  
**API**  
```
{{baseUrl}}/admin/reloadly/operator
```  
**Method:** PUT  
**param**
```
{
    "operatorIds":[3,4],
    "promoCodeId":16
}
```  
**Response**
```
{
    "message": "Success",
    "data": {
        "operators": [
            {
                "operatorId": 4,
                "name": "Roshan Afghanistan",
                "countryCode": "af",
                "isEnabled": true,
               ..........
                "promoCodeId": 16
            },
            {
                "operatorId": 3,
                "name": "Etisalat Afghanistan",
                "countryCode": "af",
                "isEnabled": true,
              .............
                "promoCodeId": 16
            }
        ]
    },
    "status": 200
}
```
### Esims  
**API**  
```
{{baseUrl}}/admin/esim/package
```  
**Method:** PUT  
**param**
```
{
    "ids":[88,408],
    "promoCodeId":16
}
```  
**Response**
```
{
    "message": "Success",
    "data": {
        "pakages": [
            {
                "id": 88,
                "pkgId": "9af0ef04-47f9-4731-891e-3ee7a7f449f4",
                "name": "eSIM, 10GB, 30 Days, Belarus, Unthrottled",
               ............
                "promoCodeId": 16
            },
            {
                "id": 408,
                "pkgId": "9af0eed5-d6c6-40a0-ba49-7318a2fedbb2",
                "name": "eSIM, 3GB, 30 Days, Myanmar, Unthrottled",
                ..........
                "promoCodeId": 16
            }
        ]
    },
    "status": 200
}
```
# User Portal  
When a user submits a pre-order request, they can include a promo code in the parameters. If the promo code is valid and offers a higher discount percentage than the item's existing discount, it will be applied. Otherwise, the item's default discount will be applied.   
### Reloadly Order
**API**  
```
{{baseUrl}}/reloadly/request/order
```  
**Method** POST  
**Params**  
```
{
    "orderType":"AIRTIME",
    "walletAddr":"0x30aD323136e7Bd732cdbD7662E0bb9ff430C4aFC",
    "amount":5,
    "userApp":"SAHAL",
    "itemId":3,
    "tokenId": 192,
    "recipientPhone":"+923357510404",
    "currency":"usdt",
    "promoCode":" happy eid"
}
```  
**Response**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "id": 1678,
        "convenienceFee": 0.2,
        "conversionRate": 1,
        "orderCost": 4.875,
        "totalAmount": 4.875,
        "orderCostInUsd": 4.875,
        "itemCost": 5,
        "discountedItemCost": 4.675,
        "totalDiscountInUsd": 0.325,
        "discountPercentage": 6.5,
        "originalOrderCost": 5.2,
        "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
        "userApp": "SAHAL",
        "orderStatus": "PRE ORDER",
        "orderType": "AIRTIME",
        "blockChain": 20000714,
        "tokenId": {
            "id": 192,
            "name": "tether",
            ........
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
            "address": "0xccf333f913cc3de37b05de0087489907265ef524"
        },
        "item": {
            "id": 3,
            "name": "Etisalat Afghanistan",
            .......
        },
        "promoCode": {
            "id": 16,
            "promoCode": "happy eid",
            "discountPercentage": 6.5
        }
    },
    "status": 200
}
```  
### Esim Order
**API**  
```
{{baseUrl}}/esim/purchase/package
```  
**Method** POST  
**Params**  
```
{
    "pkgId":88,
    "userApp":"SAHAL",
    "walletAddr":"0xc9b874cc735793b7DBeC07fBc047E6810cD731c7",
    "tokenAddress":"0xdac17f958d2ee523a2206206994597c13d831ec7",
    "blockChain":20000714,
    "tokenId":140,
    "currency":"btc",
    "promoCode":"happy eid"
}
```  
**Response**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 795,
            "convenienceFee": 0,
            "itemCost": 74.6005,
            "discountedItemCost": 69.7514675,
            "totalAmount": 69.75146749999999,
            "orderCost": 69.7514675,
            "orderCostInUsd": 69.75146749999999,
            "totalDiscountInUsd": 4.8490325,
            "discountPercentage": 6.5,
            "originalOrderCost": 74.6005,
            "conversionRate": 1,
            "walletAddr": "0xc9b874cc735793b7dbec07fbc047e6810cd731c7",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "blockChain": 20000714,
            "pkgId": {
                "id": 88,
                "name": "eSIM, 10GB, 30 Days, Belarus, Unthrottled",
                "price": 74.6005,
                ............
            },
            "item": {
                "id": 88,
                "name": "eSIM, 10GB, 30 Days, Belarus, Unthrottled",
                "price": 74.6005,
                ..............
            },
            "tokenId": {
                "id": 140,
                "name": "usd coin",
               .............
                "address": "0xcbce63206e25077c8903cbb1ab76b10ebcecf595"
            },
            "promoCode": {
                "id": 16,
                "promoCode": "happy eid",
                "discountPercentage": 6.5
            }
        }
    },
    "status": 200
}
``` 
## Update Pre-Order Request 
We offer an API for applying promo codes on the summary screen. When users enter a valid promo code, they receive an updated response.  
## Update pre-orders  
* **Reloadly Order**  
**API**  
```
{{baseUrl}}/reloadly/pre/order/update
```  
**Method** PUT  
**Params**  
```
{
    "orderId":"1709",
    "promoCode":"happy eid"
}
```  
**Response**  
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        "orderResponse": {
            "id": 1709,
            "convenienceFee": 0.4448,
            "conversionRate": 1,
            "orderCost": 10.1192,
            "totalAmount": 10.1192,
            "orderCostInUsd": 10.1192,
            "itemCost": 11.12,
            "discountedItemCost": 10.3972,
            "totalDiscountInUsd": 1.4456,
            "discountPercentage": 6.5,
            "originalOrderCost": 11.5648,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "orderType": "AIRTIME",
            "blockChain": 20000714,
            "orderExpiredAt": null,
            "tokenId": {
                .........
            },
            "promoCode": {
                "id": 16,
                "promoCode": "happy eid",
                "discountPercentage": 6.5
            },
            "item": {
               ......
            }
        }
    },
    "status": 200
}
```
* **Esim Order**  
**API**  
```
{{baseUrl}}/esim/pre/order/update
```  
**Method** PUT  
**Params**  
```
{
    "orderId":"817",
    "promoCode":"happy eid"
}
```  
**Response**  
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        "orderResponse": {
            "id": 817,
            "convenienceFee": 0,
            "conversionRate": 1,
            "orderCost": 69.7514675,
            "totalAmount": 69.7514675,
            "orderCostInUsd": 69.7514675,
            "itemCost": 74.6005,
            "discountedItemCost": 69.7514675,
            "totalDiscountInUsd": 4.8490325,
            "discountPercentage": 6.5,
            "originalOrderCost": 74.6005,
            "walletAddr": "0xc9b874cc735793b7dbec07fbc047e6810cd731c7",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "blockChain": 20000714,
            "orderExpiredAt": null,
            "tokenId": {
                .........
            },
            "promoCode": {
                "id": 16,
                "promoCode": "happy eid",
                "discountPercentage": 6.5
            },
            "item": {
               ......
            }
        }
    },
    "status": 200
}
```