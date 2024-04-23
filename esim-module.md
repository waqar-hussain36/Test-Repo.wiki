# Sahal Esim Module
Development & integration of e-sim module for Sahal. We will use other providers as a white-label solution in Sahal Wallet.
## Proposed Solution
Following is the proposed solution to integrate this module into Sahal
* We will manage supported countries, available e-sims & packages, user purchased e-sims & bundles in our system
* We will fetch available e-sims & package information from the provider and store them in our system to facilitate the end user.

### Sequence overview to fetch details from the provider
![Screenshot 2024-01-10 at 1 07 49 PM](https://github.com/Marhaba-DeFi/sahal_wallet_be/assets/43530508/6f57e185-a1ea-4f55-a411-d248945fe8ce)  

The following APIs will be used to get data from the Provider(Glosim)  

**Base Url:** https://gloesim.com/api  

### Authorization Code
**Request Access Token - Post**  

`{{url}}/developer/dealer/login`  

**Payload** 
```
{
   "email":"example@example.com",
   "password":"Password"

}
```
**Response**  
```
{
    "status": true,
    "access_token": "11|KDT*****46o",
    "token_type": "Bearer",
    "user": {
        "id": "9ac4***a2",
        "name": "Sahal Wallet",
        "email": "azizbek@marhabadefi.com",
        "balance": 2.8
    }
}
```
### Countries
**Request supported countries - Get**
```
{{url}}/developer/dealer/packages/country
```
**Payload**  

None  

**Response**
```
{
    "status": true,
    "data": [
        {
            "id": 213,
            "name": "Aland Islands",
            "image_url": "https://flagcdn.com/w80/ax.png"
        },
        {
            "id": 156,
            "name": "Albania",
            "image_url": "https://flagcdn.com/w80/al.png"
        },
        .....
     ]
}
```
### Available Packages  

**Request package by country ID - Get**  
```
{{url}}/developer/dealer/packages/country/{countryId}
```  
**Response**  
```
{
    "status": true,
    "meta": {
        "total": 5,
        "perPage": 15,
        "currentPage": 1,
        "lastPage": 1
    },
    "data": [
        {
            "id": "9af0eeb8-41f8-4361-a0f6-b39ed35528f8",
            "name": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
            "price": "3.11",
            "data_quantity": 1,
            "data_unit": "GB",
            "voice_quantity": 0,
            "voice_unit": "Minutes",
            "sms_quantity": 0,
            "package_validity": 7,
            "package_validity_unit": "Day",
            "package_type": "DATA-ONLY"
        },
        {
            "id": "9af0eed6-b4ba-459c-a771-5af073c395f0",
            "name": "eSIM, 3GB, 30 Days, Pakistan, Unthrottled",
            "price": "7.37",
            "data_quantity": 3,
            "data_unit": "GB",
            "voice_quantity": 0,
            "voice_unit": "Minutes",
            "sms_quantity": 0,
            "package_validity": 30,
            "package_validity_unit": "Day",
            "package_type": "DATA-ONLY"
        }
    ]
}
```  
### Global Packages  

**Request global packages - Get**  
```
{{url}}/developer/dealer/packages/global
```  
**Response**  
```
{
    "status": true,
    "meta": {
        "total": 5,
        "perPage": 15,
        "currentPage": 1,
        "lastPage": 1
    },
    "data": [
        {
            "id": "9a69e0f0-0d25-4896-84c0-6716e6b3aee0",
            "name": "eSimCard 1GB Global",
            "price": "4.48",
            "data_quantity": 1,
            "data_unit": "GB",
            "voice_quantity": 0,
            "voice_unit": "Minutes",
            "sms_quantity": 0,
            "package_validity": 7,
            "package_validity_unit": "Day",
            "package_type": "DATA-ONLY",
            "countries": [
                {
                    "id": 213,
                    "name": "Aland Islands",
                    "image_url": "https://flagcdn.com/w80/ax.png",
                    "network_coverage": []
                },
                {
                    "id": 170,
                    "name": "Australia",
                    "image_url": "https://flagcdn.com/w80/au.png",
                    "network_coverage": []
                }
                ....
            ]
        }
        ...
}
```  
### Purchase Package  

**Request to buy Data only package - POST**  
```
{{url}}/developer/dealer/package/purchase
```  
**Payload - form-data**  
```
package_type_id:'9af0eeb8-41f8-4361-a0f6-b39ed35528f8'
```  
**Response**  
```
{
    "status": true,
    "data": {
        "sim_applied": true,
        "qr_code_text": "LPA:1$dummy$dummy",
        "smdp_address": "consumer.rsp.dummy",
        "matching_id": "dummy",
        "packageId": "376649e5-003d-413c-95ff-811d4d48c48d",
        "simIccid": "8910300000003003227",
        "dateCreated": "2024-01-11 07:41:44",
        "dateExpiry": "2024-01-11 13:41:44",
        "windowActivationStart": "2024-01-11 07:41:44",
        "windowActivationEnd": "2024-01-11 13:41:44",
        "status": "NOT_ACTIVE",
        "voiceUsageRemainingInSeconds": 0,
        "dataUsageRemaining": 0.9537,
        "dataUsageRemainingUnit": "GB",
        "smsUsageRemainingInNums": 0,
        "packageTypeId": 257307,
        "timeAllowanceInSeconds": 2419200
    }
}
```  
### User Bundles & e-sims  
**Request e-sim details by ID - Get**  
```
{{url}}/developer/dealer/my-esims/{esimId}
```  
**Response**  
```
{
            "id": "9b04f176-97b1-4972-8ccb-926a3a82a6ed",
            "iccid": "8943108160001465307",
            "qr_code_text": "LPA:1$rsp.truphone.com$JQ-1WE4Z6-1MP7ZNO",
            "smdp_address": "rsp.truphone.com",
            "matching_id": "JQ-1WE4Z6-1MP7ZNO",
            "created_at": "2024-01-05T11:48:52.000000Z",
            "last_bundle": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
            "status": "Released",
            "total_bundles": 1
}
```  
**Request bundle details by ID - Get**  
```
{{url}}/developer/dealer/bundles/{packageId}
```  
**Response**  
```
{
    "status": true,
    "data": [
        {
            "id": "44108985-60e1-4238-877f-36f0408f2036",
            "package_type_id": "9af0eeb8-41f8-4361-a0f6-b39ed35528f8",
            "sim_id": "9b04f176-97b1-4972-8ccb-926a3a82a6ed",
            "package": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
            "initial_data_quantity": 1,
            "initial_data_unit": "GB",
            "rem_data_quantity": 1,
            "rem_data_unit": "GB",
            "date_created": "2024-01-05 11:48:52",
            "date_activated": null,
            "date_expiry": null,
            "activated": false,
            "status": "Released",
            "sim": {
                "id": "9b04f176-97b1-4972-8ccb-926a3a82a6ed",
                "iccid": "8943108160001465307",
                "qr_code_text": "LPA:1$rsp.truphone.com$JQ-1WE4Z6-1MP7ZNO",
                "smdp_address": "rsp.truphone.com",
                "matching_id": "JQ-1WE4Z6-1MP7ZNO",
                "created_at": "2024-01-05T11:48:52.000000Z",
                "last_bundle": "eSIM, 1GB, 7 Days, Pakistan, Unthrottled",
                "status": "Released",
                "total_bundles": 1
            }
        }
    ]
}
```  


### Sequence overview of the end-user interaction
![Screenshot 2024-01-10 at 1 10 37 PM](https://github.com/Marhaba-DeFi/sahal_wallet_be/assets/43530508/43279342-63d8-4680-869c-1bb4c972d583)  

The following APIs will be used to integrate the frontend with Sahal backend  
### Request e-sim supported countries
**Request to get esim supported countries - Get**  
```
{{baseUrl}}/mpower/esim/countries
```
**Response**
```
{
    "message": "Supported countries",
    "data": {
        "countries":[
            {
                "id":1,
                "name":"Pakistan",
                "isoCode":"pk",
                "flagUrl":"flagUrl"
            },
             {
                "id":2,
                "name":"India",
                "isoCode":"in",
                "flagUrl":"flagUrl"
            }
        ]
    },
    "status": 200
}
```  
### Request available packages  
Request to get available packages by country ID  
To access eSIM packages, **coverage** is essential     
* LOCAL  
* GLOBAL  
* REGIONAL    
**API**
```
{{baseUrl}}/esim/packages?pageSize=20&pageNum=0&countryId=1&coverage=LOCAL
```  
**Response**  
```
{
    "message": "Packages",
    "data": {
        "packages": [
            {
                "id": 56277,
                "name": "eSIM, 1GB, 7 Days, Aaland Islands, Unthrottled",
                "price": 3.634,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 7,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "platformFee": 0,
                "platformFeePercentage": 0,
                "coverage": "LOCAL",
                "rank": 0,
                "countryIds": null,
                "discountPercentage": 0,
                "updatedAt": "2024-04-23T00:00:59.668Z",
                "countryId": {
                    "id": 1,
                    "name": "Aland Islands",
                    "isoCode": "ax",
                    "flagUrl": "https://flagcdn.com/w80/ax.png"
                }
            },
            {
                "id": 56278,
                "name": "eSIM, 2GB, 15 Days, Aaland Islands, Unthrottled",
                "price": 6.0835,
                "dataQuantity": 2,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 15,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "platformFee": 0,
                "platformFeePercentage": 0,
                "coverage": "LOCAL",
                "rank": 0,
                "countryIds": null,
                "discountPercentage": 0,
                "updatedAt": "2024-04-23T00:00:59.668Z",
                "countryId": {
                    "id": 1,
                    "name": "Aland Islands",
                    "isoCode": "ax",
                    "flagUrl": "https://flagcdn.com/w80/ax.png"
                }
            }
            ..................
        ]
    },
    "status": 200
}
```   
# Initiate Esim Order (preorder) for both sahal & gate user app
To make the order placement simple and easy from the frontend apps, we introduced the pre-order feature for the esim orders. It makes the order placement much easier. All the calculations will be done on the backend and frontend apps will get the final cost of the order that the user has to pay to proceed with the order. 
**Important Notes:**    
* We added three new attributes in the response of pree order **orderCostInUsd**, **totalDiscountInUsd**, and **originalOrderCost**.     
* In the Sahal preorder payload **tokenAddress & blockChain** attributes are deprecated and removed in the future release so use the **tokenId** for esim pre-order.
* If the user app is GATE, **currency** information will be required.
* Additionally, note that the **totalAmount** attribute in Sahal pre-order responses is deprecated and will be removed in future releases. Please use the **orderCost** attribute for eSIM pre-orders.  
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
### GATE User App  
In the case of the GATE user app order will be initiated from the backend to the GATE service so the initial status of the order will be **AWAITING CONFIRMATION** frontend has to popup the payment confirmation to proceed with the payment.  
### SAHAL User App  
In the case of the SAHAL user app order registered on our backend, the initial status of the order will be **PRE ORDER** frontend needs to charge the user wallet & submit the tx hash to the backend for verification & order execution.  
**API**  
```
{{baseUrl}}/esim/order/update
```  
**Method:** PUT  
**Payload**  
```
{
    "orderId":671,
    "txHash":"8089a8af38a258e9cfd60965f910954b606e330f9e656ed2a9859bb7c702ed17"
}
```  
**Response**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 671,
            "orderStatus": "AWAITING CONFIRMATOIN",
            "txHash": "0x52704ed0ae01c72bdaf8c0ad953ecb054857442645fe3eee524894b9bd88621f"
        }
    },
    "status": 200
}
```    

### ERD of the e-sim module
![Screenshot 2024-01-10 at 1 13 47 PM](https://github.com/Marhaba-DeFi/sahal_wallet_be/assets/43530508/4c1fc4dd-802d-4aa9-818c-92d97d2dd45a)  



