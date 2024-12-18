# Esim Purchase Bundles    
We currently support Esim purchase bundles exclusively for **data-only**, as this was previously the only option provided by Glosim. However, with Glosim now offering support for **data-voice-sms**, we are expanding our offerings to include both **data-only** bundles and **data-voice-sms** bundles. These **data-voice-sms** bundles are currently available in limited quantities for specific regions and globally.    
The following APIs are utilized for Esim bundle purchases:   
## Fetch Esim supported countries   
**API:**
```
{{baseUrl}}/esim/countries
```
**Method:** GET  
**Response:**  
```
{
    "message": "Countries",
    "data": {
        "countries": [
            {
                "id": 4,
                "name": "Andorra",
                "isoCode": "ad",
                "flagUrl": "https://flagcdn.com/w80/ad.png"
            },
            {
                "id": 39,
                "name": "Egypt",
                "isoCode": "eg",
                "flagUrl": "https://flagcdn.com/w80/eg.png"
            },
            ..................
        ]
    }
}  
```
## Fetch Esim supported regions   
**API:**
```
{{baseUrl}}/esim/regions
```
**Method:** GET  
**Params:**
```
id: number, //optional
glosimId: string, //optional
glosim: boolean, //optional
search: : string, //optional
pageSize: number // optional and default: 10
pageNum : number // optional and default: 0
```
**Response:**  
```
{
    "message": "Regions",
    "data": {
        "total": 1,
        "regions": [
            {
                "id": 1,
                "name": "africa",
                "imageUrl": "https://gloesim.com/assets/images/continents/Africa.svg",
                "glosimId": 3,
                "createdAt": "2024-01-31T12:26:28.947Z",
                "updatedAt": "2024-12-08T01:00:00.698Z"
            },
            ...............
        ]
    },
    "status": 200
}
```
## Fetch Esim supported packages   
**API:**
```
{{baseUrl}}/esim/packages
```
**Method:** GET  
**Params:**
```
coverage: enum // required and possible enums are (LOCAL,REGIONAL,GLOBAL)
id: number // optional
countryId: number // optional
regionId: number // optional
pkgValidityUnit: enum // optional and possible enums are (DAY,MONTH,YEAR)
pkgType: enum // optional and possible enums are (DATA ONLY, DATA VOICE SMS)
search: string // optional
rank: number // optional
pageSize: number // optional and default: 10
pageNum : number // optional and default: 0
```
**Response:**  
```
{
    "message": "Packages",
    "data": {
        "packages": [
            {
                "id": 517592,
                "name": "50GB & Unlimited Minutes",
                "price": 33.3615,
                "dataQuantity": 50,
                "dataUnit": "GB",
                "voiceQuantity": -0.0167,
                "voiceUnit": "MINUTES",
                "smsQuantity": -99,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA VOICE SMS",
                "platformFee": 0,
                "platformFeePercentage": 0,
                "coverage": "GLOBAL",
                "rank": 0,
                "discountPercentage": 0,
                "updatedAt": "2024-12-08T00:00:09.736Z",
                "regionId": null,
                "countries": [
                    {
                        "id": 32,
                        "name": "Croatia",
                        "isoCode": "hr",
                        "flagUrl": "https://flagcdn.com/w80/hr.png"
                    },
                    ........................
                ]
            },
            ..................
        ]
    },
    "status": 200
}
```
## Purchase package  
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
**Response:**   
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 1030,
            "convenienceFee": 0,
            "conversionRate": 1,
            "orderCost": 4.9565,
            "totalAmount": 4.9565,
            "orderCostInUsd": 4.9565,
            "itemCost": 4.9565,
            "discountedItemCost": 4.9565,
            "totalDiscountInUsd": 0,
            "discountPercentage": 0,
            "originalOrderCost": 4.9565,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "orderType": null,
            "blockChain": 60,
            "locationCode": null,
            "tokenId": {
                "id": 131,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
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
## Apply promo code   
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
**Response:**
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        "order": {
            "id": 1030,
            "convenienceFee": 0,
            "conversionRate": 1,
            "orderCost": 4.6343275,
            "totalAmount": 4.6343275,
            "orderCostInUsd": 4.6343275,
            "itemCost": 4.9565,
            "discountedItemCost": 4.6343275,
            "totalDiscountInUsd": 0.3221725,
            "discountPercentage": 6.5,
            "originalOrderCost": 4.9565,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "userApp": "SAHAL",
            "orderStatus": "PRE ORDER",
            "orderType": null,
            "blockChain": 60,
            "orderExpiredAt": null,
            "locationCode": null,
            "tokenId": {
                "id": 131,
                "name": "tether",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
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
## Payment confirmation     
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
**Response:**
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 1030,
            "orderStatus": "AWAITING CONFIRMATION",
            "txHash": "0x0a64107119c9e8185e216882a7ee4e36d4aa05d8799205300ef11b39acef0c22"
        }
    },
    "status": 200
}
```
## Order history  
**API:**
```
{{baseUrl}}/esim/orders/history
```
**Method:** GET    
**Params:**  
```
id: number //optional
walletAddr: string[] //optional
blockChain: enum //optional and possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
orderStatus: enum //optional and possible enums are (PRE ORDER, AWAITING CONFIRMATION, INPROGRESS, PENDING, SUCCESS, FAILED, REFUND INPROGRESS, REFUNDED, REFUND FAILED)
userApp: enum //optional and possible enums are (SAHAL, GATE)
pageSize: number // optional and default: 10
pageNum : number // optional and default: 0
```
**Responsees:**  
**Response for data-only pkg**   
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
**Response for data-voice-sms** 
```
{
    "message": "Esims order history",
    "data": {
        "ordersHistory": {
            "id": 1024,
            "txHash": "0xee9eca067b6530826239aae029f289dbaad39531ded3e46d328baca3368eb7e9",
            "blockChain": 60,
            "itemCost": 33.3615,
            "totalAmount": 33.3615,
            "convenienceFee": 0,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "orderStatus": "SUCCESS",
            "gasFee": "119375472903536",
            "amountReceived": "33361500000000000000",
            "refundHash": null,
            "userApp": "SAHAL",
            "bundleId": "01a51d73-70b0-45b7-a227-2d4e3ec2ccd2",
            "conversionRate": 1,
            "orderCost": 33.3615,
            "discountPercentage": 0,
            "orderCostInUsd": 33.3615,
            "createdAt": "2024-12-06T04:57:36.655Z",
            "pkgId": {
                "id": 517592,
                "name": "50GB & Unlimited Minutes",
                "price": 33.3615,
                "pkgType": "DATA VOICE SMS",
                "coverage": "GLOBAL",
                "countryId": null,
                "countries": [
                    {
                        "id": 32,
                        "name": "Croatia",
                        "isoCode": "hr",
                        "flagUrl": "https://flagcdn.com/w80/hr.png"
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
                "id": 375,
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
                "status": "Installed",
                "initialVoiceQuantity": "Unlimited",
                "remVoiceQuantity": "Unlimited",
                "initialVoiceUnit": "MINUTES",
                "remVoiceUnit": "MINUTES",
                "initialSmsQuantity": "Unlimited",
                "remSmsQuantity": "Unlimited"
            }
        }
    },
    "status": 200
}
```
## Device compatibility 
This endpoint is used to verify whether a device is compatible with Esim        
**API:**
```
{{baseUrl}}/esim/device/compatible
```
**Method:** GET    
**Params:**  
```
imei: string //required
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "deviceCompatible": {
            "imei": "356303489131464",
            "physicalSimCompatible": true,
            "esimCompatible": true
        }
    },
    "status": 200
}
```
## Network coverage 
This endpoint is used to check the Esim-supported networks available in different countries.        
**API:**
```
{{baseUrl}}/esim/network/coverage
```
**Method:** GET    
**Params:**  
```
id: number //optional
countryId: number //optional
pageSize: number // optional and default: 10
pageNum : number // optional and default: 0
```
**Response:**
```
{
    "message": "Supported networks",
    "data": {
        "networks": [
            {
                "id": 70,
                "networkCoverage": [
                    {
                        "twoG": true,
                        "fiveG": false,
                        "fourG": true,
                        "threeG": true,
                        "networkCode": "PAKMK",
                        "networkName": "Jazz"
                    }
                ],
                "provider": "GLOESIM",
                "countryId": {
                    "id": 106,
                    "name": "Pakistan",
                    "isoCode": "pk",
                    "flagUrl": "https://flagcdn.com/w80/pk.png",
                    "glosimId": "92",
                    "isEnabled": true
                }
            },
            ......................
        ]
    },
    "status": 200
}
```