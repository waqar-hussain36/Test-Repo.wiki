To make the order placement simple and easy from the frontend apps, we also need to introduce the **pre-order** feature for the reloadly orders. It will make the order placement much easier. All the calculations will be done on the backend and frontend apps will get the final cost of the order that the user has to pay to proceed with the order.  
In the existing implemented flow we are getting different parameters from frontend based on the order type (GIFT CARD & AIRTIME), but to make it easy & simple we will get the same attributes for both types and manage on the backend.  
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
        "id": 852,
        "convenienceFee": 0.5,
        "conversionRate": 1,
        "orderCost": 2.9,
        "totalAmount": 2.9,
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
            "address": "0x56ed240d2857192846c299c4036dbc54769cf8f8"
        },
        "item": {
            "id": 3,
            "name": "Etisalat Afghanistan",
            "discount": 0,
            "discountPercentage": 0,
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
        "id": 854,
        "convenienceFee": 1.2,
        "conversionRate": 1,
        "orderCost": 1.8896,
        "totalAmount": 1.8896,
        "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
        "userApp": "GATE",
        "orderStatus": "AWAITING CONFIRMATOIN",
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
            "discount": 2,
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
**NOTE:** In the Gate & Sahal preorder response **pkgId** object is deprecated and removed in the future release so use the **item** object for package, operator and product details.
## SAHAL  
**API**  
```
{{baseUrl}}/esim/purchase/package
```  
**Method:** POST  
**Payload** 
```
{
    "pkgId":10,
    "userApp":"SAHAL",
    "walletAddr":"0x7746ccf58C633514cBBe6CA1302C180d1F2E2a5A",
    "currency":"usdt",
    "tokenAddress":"0xdac17f958d2ee523a2206206994597c13d831ec7",
    "blockChain":60
}
```
## Response:
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "convenienceFee": 0,
            "itemCost": 45.172,
            "totalAmount": 45.172,
            "conversionRate": 1,
            "orderCost": 45.172,
            "walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "blockChain": 60,
            "id": 639,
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
                "discount": 0,
                "discountPercentage": 0
            },
            "tokenId": {
                "id": 131,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0xdac17f958d2ee523a2206206994597c13d831ec7"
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
    "currency":"usdt",
    "tokenAddress":"0xdac17f958d2ee523a2206206994597c13d831ec7",
    "blockChain":60
}
```
## Response:
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "convenienceFee": 0,
            "itemCost": 45.172,
            "totalAmount": 45.172,
            "conversionRate": 1,
            "orderCost": 45.172,
            "walletAddr": "0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
            "userApp": "GATE",
            "orderStatus": "AWAITING CONFIRMATOIN",
            "id": 642,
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
                "discount": 0,
                "discountPercentage": 0
            },
            "tokenId": {
                "id": 161,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 10000025,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x66e428c3f67a68878562e79a0234c1f83c208770"
            },
            "gate": {
                "prepayId": "202837924693151744",
                "terminalType": "MINIAPP",
                "expireTime": 1710322228971,
                "gateTradeNo": 3721353448,
                "currency": "USDT"
            }
        }
    },
    "status": 200
}
```
# Discount  
## Admin Portal  
Admin will be able to set the discount & discount percentage for any product or operator using the admin portal. Default value for both will be 0.  
### Products  
**API**  
```
{{baseUrl}}/admin/reloadly/product
```  
**Method:** PUT  
**Payload**  
```
{
    "productId":3128,
    "discount":2, // discount in USD
    "discountPercentage":2.5, // discount percentage i.e. 2.5%
}
```  
**Response**  
```
will update here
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
    "operatorId":357,
    "discount":2, // discount in USD
    "discountPercentage":2.5, // discount percentage i.e. 2.5%
}
```  
**Response**  
```
will update here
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
    "id":4,
    "discount":2, // discount in USD
    "discountPercentage":2.5, // discount percentage i.e. 2.5%
}
```  
**Response**  
```
will update here
``` 
## User Portal  
user apps will get information on discounts & discount percentages with product listing. discounted price will be computed at backend and sent in response to the pre-order   
**Product Listing Response**  
```
{
	"message": "Success",
	"data": {
        "products": [
            {
                "productId": 17628,
                "discount": 1,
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
                "discount": 0,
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
                "discount": 0,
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
Admin will be able to create, activate/deactivate promo codes and then assign to products, operators & esims.  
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
**param**
```
promoCodeId:4
```  
## User Portal  
There will be an API to validate the promo code and promo code will be sent with the order details to get a discount.  
### Validate Promo Code  
**API**  
```
{{baseUrl}}/mpower/validate/promo/code
```  
**Method** GET  
**Params**  
```
{
  "promoCode":"zgm"
}
```  
**Response**  
```
{
    "message": "Promo code",
    "data": {
        "promoCode":{
                "code":"zgm",
                "isValid":true
            }
    },
    "status": 200
}
```  

