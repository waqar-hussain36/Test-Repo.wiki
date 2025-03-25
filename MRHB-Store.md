**Gift Card, Operators, and eSIM API Documentation**     

This module provides APIs for managing gift cards, operators, and eSIM packages. It includes endpoints for purchasing, activating, and tracking transactions. Each API follows RESTful principles and returns structured responses with relevant metadata.  
**Features:**    

* **Gift Cards:** API endpoints for listing, purchasing, and redeeming gift cards.
* **Operators:** Management of operators, including plan offerings and recharge options.
* **eSIM Packages:** Provisioning, activation, and status tracking of eSIM plans.   

**Note:** To view the detailed response, schema and payload, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api)        

**Authentication is required for all endpoints.**    

# Change Log    
# 24-03-2025    
## Gift Card Listing   
 **Method:** GET            
**API:**   
```
{{baseUrl}}/store/admin/gift/card
```
**Added**  
**Following attributes have been added to the gift card listing response**       
* total   
Please see the details here [Gift Card Listing](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#gift-card-listing-2)  

## Operator Listing   
 **Method:** GET            
**API:**   
```
{{baseUrl}}/store/admin/operator
```
**Added**  
**Following attributes have been added to the operator listing response**       
* total   
Please see the details here [Operator Listing](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#operator-listing-1)  

## Category Listing   
 **Method:** GET            
**API:**   
```
{{baseUrl}}/store/admin/gift/card/category
```
**Added**  
**Following attributes have been added to the category listing response**       
* total   
Please see the details here [Category Listing](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#category-listing-1)  

## Order Listing   
 **Method:** GET            
**API:**   
```
{{baseUrl}}/admin/store/order
```
**Added**  
**Following attributes have been added to the order listing response**       
* total   
Please see the details here [Order Listing](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#operator-listing-1)

## Update Sahal Info   
 **Method:** PUT            
**API:**   
```
{{baseUrl}}/sahalinfo
```
**Removed**  
**Following attributes have been removed from the sahal info payload**       
* **feeReceiver** and **feePayer** from the solConfig object
* **walletAddresses** from the screeningConfig object     
Please see the details here [Update Sahal Info](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#update-sahal-info)

# MRHB Store
## Admin Portal     
**Following endpoints have been added to the mrhb store module**   
### Country Listing     
**Method:** GET            
**API:**   
```
{{baseUrl}}/admin/store/country
```   
Please see the details here [Country Listing](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#country-listing-2)     

### Enable/Dsiable Country Toggle         
**Method:** Put            
**API:**   
```
{{baseUrl}}/admin/store/country/toggle
```
Please see the details here [Enable/Dsiable Country Toggle](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#enabledisable-country-toggle)

### Region Listing     
**Method:** GET            
**API:**   
```
{{baseUrl}}/admin/store/region
```
Please see the details here [Region Listing](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#region-listing-2)

# 20-03-2025    
## Gift Card Order Request   
 **Method:** POST            
**API:**   
```
{{baseUrl}}/store/gift/card/order
```
**Replaced**    
**Following attributes have been replaced to the gift card order response**    
* Replaced **logoUri** with **logoURI** (updated inside the paymentTokenId object

Please see the details here [Gift Card Order Request](https://github.com/waqar-hussain36/Test-Repo/wiki/MRHB-Store#order-request)  

## Operator Order Request           
 **Method:** POST            
**API:**   
```
{{baseUrl}}/store/operator/order
```
**Replaced**    
**Following attributes have been replaced to the operator order response**    
* Replaced **logoUri** with **logoURI** (updated inside the paymentTokenId object

Please see the details here [Operator Order Request ](https://github.com/waqar-hussain36/Test-Repo/wiki/MRHB-Store#order-request-1)  

## Esim Order Request        
 **Method:** POST            
**API:**   
```
{{baseUrl}}/store/esim/order
```
**Replaced**    
**Following attributes have been replaced to the eSIM order response**    
* Replaced **logoUri** with **logoURI** (updated inside the paymentTokenId object

Please see the details here [Esim Order Request ](https://github.com/waqar-hussain36/Test-Repo/wiki/MRHB-Store#order-request-2)  

## Update pre-Order Request    
 **Method:** PUT            
**API:**   
```
{{baseUrl}}/mrhb/store/order
```
**Replaced**    
**Following attributes have been replaced to the update pre-order response**    
* Replaced **logoUri** with **logoURI** (updated inside the paymentTokenId object

Please see the details here [Update pre-Order Request ](https://github.com/waqar-hussain36/Test-Repo/wiki/MRHB-Store#update-pre-order-request-1)  

# 18-03-2025   
## Redeem Gift Card 
 **Method:** GET         
**API:**   
```
{{baseUrl}}/store/gift/card/redeem
```
**Following attributes have been added to the gift card redeem response**    
* url
* expiredAt    

Please see the details here [Redeem Gift Card ](https://github.com/waqar-hussain36/Test-Repo/wiki/MRHB-Store#redeem-gift-card-1)   
 
## Gift Card Listing
 **Method:** GET         
**API:**   
```
{{baseUrl}}/store/gift/card   
```
**Following attributes have been updated to the gift card listing payload**    
* categoryId // Comma-separated values are accepted to search for multiple categories  

Please see the details here [Gift Card Listing](https://github.com/waqar-hussain36/Test-Repo/wiki/MRHB-Store#gift-card-listing-1)

# 07-03-2025 
## Sahal Info  
**Added**   
**Following attributes have been added to the sahal info response**       
* zakatCalc  
Added an object for Zakat payment info           
Please see the details here [Sahal Info](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#sahal-info-1)
## Insert bulk Txns    
**Added**   
**The following enums are added in **type** of the payload**   
ZAKAT, HALAL SCREENER, MRHB STORE  
Please check the details here [Insert Bulk txns](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#insert-bulk-txns-1)     

# 05-03-2025    
## Category   

**Added**   
* Added a new section with the name **Category** in the MRHB store. Please check the details in the wiki documentation section [Category](https://github.com/Marhaba-DeFi/sahal_wallet_be/wiki/MRHB-Store#category-1) or visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api)

## MRHB Store   
### Uer Portal  

**Update Pre_order**    
**Method:** GET      
**Api:**   
```
{{baseUrl}}/mrhb/store/order
```
**Added**   
**Following attributes have been added to the gift card response**
* categoryId // added for gift card order
 
**Removed**   
**Following attributes have been removed from the gift card response**
* category  

**Order Listing**    
**Method:** GET      
**Api:**   
```
{{baseUrl}}/mrhb/store/order
```
**Added**   
**Following attributes have been added to the gift card response**
* categoryId
* itemCostUSD
* imageUrl
**Removed**   
**Following attributes have been removed from the gift card response**
* category 

### Admin Portal  
**Order Listing**     
**Method:** GET      
**Api:**   
```
{{baseUrl}}/admin/store/order
```
**Added**   
**Following attributes have been added to the gift card payload**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card payload**
* category 

## Gift Card    
### User Portal  
**Gift Card Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/gift/card/
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category 

**Order Request**      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/gift/card/order
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category  // added in the giftCardId object

**Order Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/gift/card/order
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId // added in the giftCardId object
* countryId // added in the giftCardId object
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category  // added in the giftCardId object

### Admin Portal   
**Gift Card Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/admin/gift/card/
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category 

**Update Gift Card**    
**Method:** POST    
**Api:**   
```
{{baseUrl}}/store/admin/gift/card
```
**Added**   
**Following attributes have been added to the gift card payload**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card payload**
* category 

## Operator   
**User Portal**   
**Order Listing**      
**Method:** GET    
**API:**       
```
{{baseUrl}}/store/operator/order
```
**Added**   
**Following attributes have been added to the order listing response**
* countryId  // added in the operatorId object    
* imageUrl  // added in the operatorId object 
# 04-03-2025    
## MRHB Store   
### Uer Portal  
**Validate Phone Number**  
**Method:** POST    
**Api:**   
```
{{baseUrl}}/mrhb/store/validate/phone/number
```
**Added**   
* Above API is added in the mrhb store section to validate the phone number  

**Update Payment**  
**Method:** PUT      
**Api:**   
```
{{baseUrl}}/mrhb/store/payment/update
```
**Added**   
**Following attributes have been added to the update payment api payload**
* gasFee
* gasFeeTokenId

**Order Listing**    
**Method:** GET      
**Api:**   
```
{{baseUrl}}/mrhb/store/order
```
**Added**   
**Following attributes have been added to the order listing response**
* gasFee
* paymentTokenId
* gasFeeTokenId

### Admin Portal  
**Order Listing**     
**Method:** GET      
**Api:**   
```
{{baseUrl}}/admin/store/order
```
**Added**   
**Following attributes have been added to the order listing response**
* gasFee
* paymentTokenId
* gasFeeTokenId

## Gift Card    
### User Portal  
**Gift Card Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/gift/card/
```
**Added**   
**Following attributes have been added to the gift card listing response**
* restrictedCountries
* allowedCountries 

**Order Request**      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/gift/card/order
```
**Added**   
**Following attributes have been added to the order request response**
* countryId  

**Order Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/gift/card/order
```
**Added**   
**Following attributes have been added to the order listing response**
* gasFee
* paymentTokenId
* gasFeeTokenId

### Admin Portal   
**Update Gift Card**    
**Method:** POST    
**Api:**   
```
{{baseUrl}}/store/admin/gift/card
```
**Added**   
**Following attributes have been added to the update gift card payload**
* restrictedCountries
* allowedCountries

## Operator   
**User Portal**   
**Order Request**      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/operator/order
```
**Added**   
**Following attributes have been added to the order request response**
* countryId  

## Esim   
**User Portal**   
**Order Request**      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/esim/order
```
**Added**   
**Following attributes have been added to the order request response**
* countryId // for local packages
* regionId  // for regional packages
* countries // for regional and global packages

**Order Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/esim/order
```
**Added**   
**Following attributes have been added to the order listing response**
* gasFee
* paymentTokenId
* gasFeeTokenId

# MRHB Store      
## User Portal  
### Country Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/mrhb/store/countries
```
**Params:**
```
id: number // optional
search: string // optional
```
**Response:**  
```
{
    "message": "Countries",
    "data": {
        "total": 1,
        "countries": [
            {
                "id": 1,
                "name": "Germany",
                "isoCode2": "de",
                "flagUrl": "https://flagcdn.com/w320/de.png",
                "currencySymbol": "EUR",
                "phoneCode": "+49",
            }
        ]
    },
    "status": 200
}
```
### Region Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/mrhb/store/regions
```
**Params:**
```
id: number // optional
search: string // optional
```
**Response:**  
```
{
    "message": "Regions",
    "data": {
        "total": 1,
        "regions": [
            {
                "id": 16,
                "name": "caribbean",
                "flagUrl": "https://gloesim.com/assets/images/continents/caribbean.svg",
            }
        ]
    },
    "status": 200
}
```
### Receiver Wallets   
This endpoint retrieves the MRHB Store receiver wallet addresses for receiving payments for all MRHB Store orders, including Gift Card, Operator, and eSIM orders.

**Method:** GET   
**API:**   
```
{{baseUrl}}/mrhb/store/receiver/wallets
```
**Response:**  
```
{
    "message": "Mpower receiver wallets",
    "data": {
        "receiverWallets": {
            "evm": "0xc9b874cc735793b7dbec07fbc047e6810cd731c7",
            "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
            "btc": "tb1qcp2p78sufn9u0sjw7wznzgyu9mhxkz04nzlp0n"
        }
    },
    "status": 200
}
```   

### Fetch Currency Rate    
**Method:** GET    
**API:**       
```
{{baseUrl}}/mrhb/store/fx
```
**Params:**
```
id: number // required, id of the operator or gift card
type: enum // required, possible enum values are (GIFT CARD, OPERATOR)
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "recipientCurrency": "ILS",
        "rate": 2
    },
    "status": 200
}
```
### Update Pre-Order Request      
* This endpoint updates the details of a pre-order request including promoCode and paymentTokenId with walletAddr.      
* User can apply promoCode and change paymentTokenId and walletAddr after placing a pre-order   
* **Note:** This endpoint remains the same for all MRHB Store orders, including Gift Card, Operator, and eSIM orders     

**Method:** PUT    
**API:**       
```
{{baseUrl}}/mrhb/store/order
```
**Body Params:**
```
orderId: number // required and can be obtained from Gift Card, Operator, or eSIM order requests
promoCode: string // optional and will be required if paymentTokenId and walletAddr not provided
paymentTokenId: number // optional and will be required if promoCode not provided
walletAddr: string // optional and will be required with the paymentTokenId
```
**Response to update gift card pre-order:**
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        "id": 182,
        "blockChain": 60,
        "discountUSD": 2.0271,
        "processingFeeUSD": 1.3495,
        "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
        "itemCostUSD": 6.99,
        "originalOrderCostUSD": 6.99,
        "orderCostUSD": 6.3124,
        "orderCost": 0.00278217,
        "orderExpiredAt": 1741171430937,
        "conversionRate": 2268.87809597,
        "status": "PAYMENT PENDING",
        "discount": [
            {
                "name": "DISCOUNT",
                "type": "PERCENTAGE",
                "value": 29
            }
        ],
        "quantity": 1,
        "paymentTokenId": {
            "id": 51,
            "name": "ethereum",
            "symbol": "eth",
            "blockChain": 60,
            "decimals": 18,
            "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1027.png",
            "address": "0x0dead"
        },
        "giftCardId": {
            "id": 17081,
            "name": "TIS-100 PL",
            "categoryId": {
                "id": 5,
                "name": "gaming"
            },
            "imageUrl": "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg",
            "rank": 0,
            "validity": null,
            "redeemInstructions": {
                "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
            },
            "countryId": {
                "id": 8,
                "name": "Poland",
                "isoCode2": "pl",
                "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                "currencySymbol": "PLN",
                "phoneCode": "+48"
            }
        }
    },
    "status": 200
}
```

**Response to update operator pre-order:**  
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        ...........,
        "operatorId": {
            "id": 789,
            "name": "Zong Pakistan",
            "category": "TOPUP",
            "rank": 0
        }
    },
    "status": 200
}
```
**Response to update esim pre-order:**  
```
{
    "message": "Your pre order request updated successfully",
    "data": {
        ...........,
       "esimPkgId": {
            "id": 1,
            "name": "eSIM, 1GB, 7 Days, Cameroon, Unthrottled",
            "price": 10.835999999999999,
            "dataQuantity": 1,
            "dataUnit": "GB",
            "voiceQuantity": 0,
            "voiceUnit": null,
            "smsQuantity": 0,
            "pkgValidity": 7,
            "pkgValidityUnit": "DAY",
            "pkgType": "DATA ONLY",
            "coverage": "LOCAL"
        }
    },
    "status": 200
}
```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api)    

### Update Payment          
* This endpoint updates the payment details for a MRHB Store order, updating the order status. It also sends notifications to users regarding the order status.       
* The user must submit the transaction hash after placing a pre-order to proceed with the order.
* **Notre:** This endpoint remains the same for all MRHB Store orders, including Gift Card, Operator, and eSIM orders     

**Method:** PUT    
**API:**       
```
{{baseUrl}}/mrhb/store/payment/update
```
**Body Params:**
```
orderId: number // required and can be obtained from Gift Card, Operator, or eSIM order requests
txHash: string // required
gasFeeTokenId: number // optional
gasFee: string // optional and will be required with the gasFeeTokenId
```
**Response:**  
```
{
    "message": "Your order is placed successfully, will proceed with the order once your transaction is confirmed",
    "data": {
        "order": {
            "id": 52,
            "orderStatus": "AWAITING PAYMENT CONFIRMATION",
            "txHash": "0x49b28d990da1402558eabf65c254b89e713e633ab42ce347e58e2386c5a132a8"
        }
    },
    "status": 200
}
```

### Order Listing      
This is the common endpoint for listing all MRHB store orders, including Gift Cards, Operators, and eSIMs.

**Method:** Get   
**API:**    
```
{{baseUrl}}/mrhb/store/order
```
**Params:**
```
id: number // optional
blockChain: enum //optional, possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
walletAddresses:// optional, example: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....], Possible values for chainType enums are (evm, svm, btc)
pageNum: number // optional
pageSize: number // optional
type: enum // optional, possible enum values are (GIFT CARD, OPERATOR, ESIM)
```
**Response for the GIFT CARD type:**  
```
{
    "message": "Order transactions",
    "data": {
        "orders": [
            {
                "id": 193,
                "txHash": "0x8acfca4e027ff92be71606329f9144020a58e1979d05519d1417aa62d159b7c8",
                "blockChain": 20000714,
                "discountUSD": 0,
                "processingFeeUSD": 0.4915,
                "walletAddr": "0xfd45742d17eef5fa754364253807989c675b6e17",
                "itemCostUSD": 12.9335,
                "orderCostUSD": 13.425,
                "orderCost": 13.425,
                "conversionRate": 1,
                "failedReason": null,
                "masterPubKey": "ea761482e9fd6f0d9165154cde2c3da6a36869848153ef3ff63a674c916e9e23",
                "refundHash": null,
                "status": "SUCCESS",
                "type": "GIFT CARD",
                "gasFee": "105783000000000",
                "createdAt": "2025-03-11T06:25:48.265Z",
                "esimOrderId": null,
                "giftCardOrderId": {
                    "id": 75,
                    "quantity": 1,
                    "giftCardId": {
                        "id": 17280,
                        "name": "Xbox PL",
                        "brand": "Xbox",
                        "imageUrl": "https://cdn.reloadly.com/giftcards/4b54a713-3d88-482f-9cfc-b5ac174363f2.jpg",
                        "description": null,
                        "fulfillmentTypes": [
                            "Online"
                        ],
                        "validity": null,
                        "isGlobal": false,
                        "redeemInstructions": {
                            "concise": "Redeem at https://www.microsoft.com/redeem",
                            "verbose": "Redeem at https://www.microsoft.com/redeem To play on PC: after redeeming, follow instructions at https://www.xbox.com/pcgamesplan. Game titles and number vary overtime and by country. If your membership terminates or a game is removed, you must reactivate your membership or buy the game to continue using any add-ons or items purchased for a game. ISP fees and age restrictions apply. Except as required by law, codes are nonrefundable."
                        },
                        "rank": 0,
                        "allowedCountries": null,
                        "restrictedCountries": null,
                        "categoryId": {
                            "id": 1,
                            "name": "gift card"
                        },
                        "countryId": {
                            "id": 8,
                            "name": "Poland",
                            "isoCode2": "pl",
                            "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                            "currencySymbol": "PLN",
                            "phoneCode": "+48"
                        }
                    }
                },
                "operatorOrderId": null,
                "paymentTokenId": {
                    "id": 461,
                    "name": "tether usdt",
                    "symbol": "usdt",
                    "blockChain": 20000714,
                    "decimals": 18,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                    "address": "0xccf333f913cc3de37b05de0087489907265ef524"
                },
                "gasFeeTokenId": {
                    "id": 53,
                    "name": "bnb coin",
                    "symbol": "bnb",
                    "blockChain": 20000714,
                    "decimals": 18,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
                    "address": "0x00dead"
                }
            }
        ]
    },
    "status": 200
}
```

**Response for the OPERATOR type:**
```
{
    "message": "Order transactions",
    "data": {
        "orders": [
            {
               .......................,
                "type": "OPERATOR",
                "createdAt": "2025-02-19T08:29:57.592Z",
                "esimOrderId": null,
                "giftCardOrderId": null,
                "operatorOrderId": {
                    "id": 5,
                    "phoneNumber": "+923087510404",
                    "operatorId": {
                        "id": 789,
                        "category": "TOPUP",
                        "name": "Zong Pakistan",
                        "rank": 0
                    }
                }
            }
        ]
    },
    "status": 200
}
```
**Response for the ESIM type:**
```
{
    "message": "Order transactions",
    "data": {
        "orders": [
            {
                ..............,
                "type": "ESIM",
                "createdAt": "2025-02-20T05:26:09.999Z",
                "esimOrderId": {
                    "id": 1,
                    "bundleId": "97f59350-ccd1-49d5-8619-9b8f4d40053b",
                    "esimPkgId": {
                        "id": 789,
                        "name": "eSIM, Unlimited, 7 Days, Brunei, Unthrottled",
                        "price": 94.3115,
                        "pkgType": "DATA ONLY",
                        "coverage": "LOCAL",
                        "countryIds": null,
                        "countryId": {
                            "id": 264,
                            "name": "Brunei Darussalam",
                            "isoCode2": "bn",
                            "flagUrl": "https://flagcdn.com/w320/bn.png",
                            "currencySymbol": "BND",
                            "phoneCode": "+673"
                        }
                    },
                    "esimId": {
                        "id": 1,
                        "simId": "01a51d73-70b0-45b7-a227-2d4e3ec2lprd3",
                        "iccid": "894310816100400000",
                        "qrCode": "",
                        "smdpAddress": "",
                        "activationId": "",
                        "status": "RELEASED"
                    }
                },
                "giftCardOrderId": null,
                "operatorOrderId": null
            }
        ]
    },
    "status": 200
}
```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api)    

### Validate Phone Number             

**Method:** POST    
**API:**       
```
{{baseUrl}}/mrhb/store/validate/phone/number
```
**Body Params:**
```
phoneNum: string // required
```
**Response:**  
```
true
```

## Admin Portal          
### Refund Contracts   
This endpoint retrieves refund contract addresses for processing bulk refunds to multiple users.   

**Method:** GET   
**API:**   
```
{{baseUrl}}/store/admin/store/refund/contract
```
**Params:**
```
blockChain: enum // optional, possible enum values are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501)
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "contract": [
            {
                "address": "0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
                "blockChain": 10009000
            },
            {
                "address": "0x0f0d0541b38bda2c732b77848131e4fed76c306f",
                "blockChain": 20000714
            },
            {
                "address": "0x8E13C049Cd3560a4b5eFaaF46E109b74812B5B32",
                "blockChain": 60
            },
            {
                "address": "0x64Fec72AC3440e2FDe9ed3f6aBa3aE901B40d281",
                "blockChain": 966
            }
        ]
    },
    "status": 200
}
```
### Manual Refund For MRHB Store Orders    
The admin can manually refund multiple users in bulk using a contract and submit the refund hash for multiple orders.   

**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/store/refund
```
**Body Params:**
```
orderIds:number[] // required
blockChain: enum // required, possible enum values are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501)
hash: string // required
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

### Order Listing      
This is the common endpoint for listing all MRHB store orders, including Gift Cards, Operators, and eSIM.

**Method:** Get   
**API:**    
```
{{baseUrl}}/admin/store/order
```
**Params:**
```
id: number // optional
blockChain: enum //optional, possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
walletAddresses:// optional, example: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....], Possible values for chainType enums are (evm, svm, btc)
pageNum: number // optional
pageSize: number // optional
type: enum // optional, possible enum values are (GIFT CARD, OPERATOR, ESIM)
status: enum // optional, possible enum values are (PAYMENT PENDING, AWAITING PAYMENT CONFIRMATION, PAYMENT FAILED, INPROGRESS, PENDING, SUCCESS, FAILED, REFUND INPROGRESS, REFUNDED, REFUND FAILED)
```
**Response for the ESIM type:**  
```
{
    "message": "Order transactions",
    "total": 636,
    "data": {
        "orders": [
            {
                "id": 170,
                "txHash": "4PHQ4f1hHKrryN1ruf4ewkTf9TaKYKCnyMZdUGTHpqeES1SKWXT9FZXkKber2Hpgn8zUGuwr2PhJ3KJzrk6RWzGu",
                "blockChain": 501,
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "providerFeeUSD": 0,
                "providerFee": [
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "discountUSD": 0,
                "processingFeeUSD": 0,
                "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "itemCostUSD": 34.812,
                "orderCostUSD": 34.812,
                "orderCost": 34.812,
                "conversionRate": 1,
                "failedReason": null,
                "remarks": null,
                "isAlertSent": false,
                "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                "reviewRequired": false,
                "refundHash": null,
                "status": "SUCCESS",
                "amountReceived": "34812000",
                "type": "ESIM",
                "gasFee": "80001",
                "createdAt": "2025-03-04T03:01:17.207Z",
                "esimOrderId": {
                    "id": 28,
                    "bundleId": "97f59350-ccd1-49d5-8619-9b8f4d40053b",
                    "esimPkgId": {
                        "id": 2592,
                        "name": "35GB & Unlimited Minutes",
                        "price": 34.812,
                        "pkgType": "DATA VOICE SMS",
                        "coverage": "GLOBAL",
                        "countryIds": [
                            "109",
                            "19",
                            "1",
                           ................
                        ],
                        "countryId": null
                    }
                },
                "giftCardOrderId": null,
                "operatorOrderId": null,
                "paymentTokenId": {
                    "id": 217,
                    "name": "usd coin",
                    "symbol": "usdc",
                    "blockChain": 501,
                    "decimals": 6,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                    "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr"
                },
                "gasFeeTokenId": {
                    "id": 214,
                    "name": "solana",
                    "symbol": "sol",
                    "blockChain": 501,
                    "decimals": 9,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "address": "0x0000000000dead"
                }
            }
        ]
    },
    "status": 200
}
``` 
**Response for the GIFT CARD type:**  
```
{
    "message": "Order transactions",
    "data": {
        "total": 636,
        "orders": [
            {
                ....................,
                "amountReceived": "0",
                "type": "GIFT CARD",
                "createdAt": "2025-02-21T04:38:16.075Z",
                "esimOrderId": null,
                "giftCardOrderId": {
                    "id": 18,
                    "quantity": 1,
                    "giftCardId": {
                        "id": 10064,
                        "category": "CRYPTO",
                        "name": "Binance LB",
                        "brand": "Binance",
                        "imageUrl": "https://cdn.reloadly.com/giftcards/e9333314-918b-4339-b495-854b7f714376.png",
                        "description": null,
                        "fulfillmentTypes": [
                            "Online"
                        ],
                        "validity": null,
                        "isGlobal": false,
                        "redeemInstructions": null,
                        "rank": 0,
                        "countryId": {
                            "id": 8,
                            "name": "Poland",
                            "isoCode2": "pl",
                            "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                            "currencySymbol": "PLN",
                            "phoneCode": "+48"
                        },
                        "categoryId": {
                            "id": 5,
                            "name": "gaming"
                        }
                    }
                },
                "operatorOrderId": null
            }
        ]
    },
    "status": 200
}
```
**Response for the OPERATOR type:** 
```
{
    "message": "Order transactions",
    "total": 636,
    "data": {
        "orders": [
            {
                .........................,
                "type": "OPERATOR",
                "createdAt": "2025-02-19T08:29:57.592Z",
                "esimOrderId": null,
                "giftCardOrderId": null,
                "operatorOrderId": {
                    "id": 5,
                    "phoneNumber": "+923087510404",
                    "operatorId": {
                        "id": 789,
                        "category": "TOPUP",
                        "name": "Zong Pakistan",
                        "rank": 0,
                        "countryId": {
                            "id": 8,
                            "name": "Poland",
                            "isoCode2": "pl",
                            "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                            "currencySymbol": "PLN",
                            "phoneCode": "+48"
                        }
                    }
                }
            }
        ]
    },
    "status": 200
}
```   
### Country Listing   
**Method:** GET   
**API:**   
```
{{baseUrl}}/admin/store/country
```
**Params:**
```
id: number // optional
search: string // optional
isEnabled: boolean // optional
```
**Response:**
```
{
    "message": "Countries",
    "data": {
        "total": 1,
        "countries": [
            {
                "id": 110,
                "name": "Dominica",
                "isoCode2": "dm",
                "isoCode3": "dma",
                "flagUrl": "https://s3.amazonaws.com/rld-flags/dm.svg",
                "currencySymbol": "XCD",
                "phoneCode": "+1767",
                "isEnabled": true,
                "createdAt": "2025-02-17T12:40:57.552Z",
                "updatedAt": "2025-03-24T02:08:03.093Z"
            }
        ]
    },
    "status": 200
}
```

### Region Listing   
**Method:** GET   
**API:**   
```
{{baseUrl}}/admin/store/region
```
**Params:**
```
id: number // optional
search: string // optional
```
**Response:**
```
{
    "message": "Regions",
    "data": {
        "total": 1,
        "regions": [
            {
                "id": 16,
                "name": "caribbean",
                "flagUrl": "https://gloesim.com/assets/images/continents/caribbean.svg",
                "providerInfo": [
                    {
                        "id": 9,
                        "provider": "GLOESIM"
                    }
                ],
                "createdAt": "2025-02-20T03:21:19.971Z",
                "updatedAt": "2025-02-20T03:21:19.971Z"
            }
        ]
    },
    "status": 200
}
```
### Enable/disable Country Toggle      
**Method:** Put   
**API:**   
```
{{baseUrl}}/admin/store/country/toggle
```
**Params:**
```
id: number // required
```
**Response:**
```
{
    "message": "Country has been enabled successfully",
    "data": {
        "country": {
            "id": 110,
            "name": "Dominica",
            "isoCode2": "dm",
            "isoCode3": "dma",
            "flagUrl": "https://s3.amazonaws.com/rld-flags/dm.svg",
            "currencySymbol": "XCD",
            "phoneCode": "+1767",
            "isEnabled": true,
            "createdAt": "2025-02-17T12:40:57.552Z",
            "updatedAt": "2025-03-24T02:07:57.917Z"
        }
    },
    "status": 200
}
```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api)    

# Gift Card  
## User Portal  
### Gift Card Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/gift/card/
```
**Params:**
```
id: number // optional
countryId: number // optional, // Comma-separated values are accepted to search for multiple categories e.g 3,4,10,.... 
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
categoryId: number // optional, 
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "giftCards": [
            {
                "id": 17081,
                "name": "TIS-100 PL",
                "brand": "TIS-100",
                "imageUrl": "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg",
                "denomination": {
                    "type": "FIXED",
                    "fixedRecipient": [
                        6.99
                    ]
                },
                "description": null,
                "fulfillmentTypes": [
                    "Online"
                ],
                "validity": null,
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 29
                },
                "recipientCurrency": "usd",
                "isGlobal": false,
                "redeemInstructions": {
                    "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                    "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
                },
                "rank": 0,
                "allowedCountries": "Pakistan, India",
                "restrictedCountries": "Germany",
                "createdAt": "2025-02-22T11:15:56.381Z",
                "updatedAt": "2025-03-05T05:23:37.218Z",
                "countryId": {
                    "id": 8,
                    "name": "Poland",
                    "isoCode2": "pl",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                    "currencySymbol": "PLN",
                    "phoneCode": "+48"
                },
                "categoryId": {
                    "id": 1,
                    "name": "gift card"
                }
            }
        ]
    },
    "status": 200
}
````
### Order Request      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/gift/card/order
```
**Body Params:**
```
id: number // required
amount: number // required
walletAddr: string // required
paymentTokenId: number // required
quantity: number // required
promoCode: string // optional
```
**Response:**  
```
{
    "message": "Your order has been successfully submitted. We are awaiting your payment to proceed with your order",
    "data": {
        "order": {
            "id": 184,
            "blockChain": 60,
            "discountUSD": 2.0271,
            "processingFeeUSD": 1.3495,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "itemCostUSD": 6.99,
            "originalOrderCostUSD": 6.99,
            "orderCostUSD": 6.3124,
            "orderCost": 0.00282302,
            "orderExpiredAt": 1741168929925,
            "conversionRate": 2236.04823445,
            "status": "PAYMENT PENDING",
            "discount": [
                {
                    "name": "DISCOUNT",
                    "type": "PERCENTAGE",
                    "value": 29
                }
            ],
            "quantity": 1,
            "paymentTokenId": {
                "id": 51,
                "name": "ethereum",
                "symbol": "eth",
                "blockChain": 60,
                "decimals": 18,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1027.png",
                "address": "0x0dead"
            },
            "giftCardId": {
                "id": 17081,
                "name": "TIS-100 PL",
                "categoryId": {
                    "id": 1,
                    "name": "gift card"
                },
                "imageUrl": "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg",
                "rank": 0,
                "validity": null,
                "redeemInstructions": {
                    "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                    "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
                },
                "countryId": {
                    "id": 8,
                    "name": "Poland",
                    "isoCode2": "pl",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                    "currencySymbol": "PLN",
                    "phoneCode": "+48"
                }
            }
        }
    },
    "status": 200
}
```
### Order Listing      
**Method:** Get   
**API:**    
```
{{baseUrl}}/store/gift/card/order
```
**Params:**
```
id: number // optional
blockChain: enum //optional, possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
walletAddresses:// optional, example: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....], Possible values for chainType enums are (evm, svm, btc)
pageNum: number // optional
pageSize: number // optional
```
**Response:**  
```
{
    "message": "Order transactions",
    "data": {
        "orders": [
            {
                "id": 59,
                "quantity": 1,
                "createdAt": "2025-03-04T01:37:09.014Z",
                "giftCardId": {
                    "id": 17081,
                    "name": "TIS-100 PL",
                    "brand": "TIS-100",
                    "imageUrl": "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg",
                    "description": null,
                    "fulfillmentTypes": [
                        "Online"
                    ],
                    "validity": null,
                    "isGlobal": false,
                    "redeemInstructions": {
                        "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                        "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
                    },
                    "rank": 0,
                    "allowedCountries": "Pakistan, India",
                    "restrictedCountries": "Germany",
                    "categoryId": {
                        "id": 1,
                        "name": "gift card"
                    },
                    "countryId": {
                        "id": 8,
                        "name": "Poland",
                        "isoCode2": "pl",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                        "currencySymbol": "PLN",
                        "phoneCode": "+48"
                    }
                },
                "storeOrderId": {
                    "id": 176,
                    "txHash": "3HujEqki8biKn4DzSKeJcYpVvDdbm8CRVtQc68P4WEifY7gRdSEbg5dQFbYPDSumk2j5p2QnLeorwDsGG8ABzTTQ",
                    "blockChain": 501,
                    "discountUSD": 0,
                    "processingFeeUSD": 0,
                    "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                    "itemCostUSD": 0.16,
                    "orderCostUSD": 0.16,
                    "orderCost": 0.16,
                    "conversionRate": 1,
                    "failedReason": null,
                    "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                    "refundHash": null,
                    "status": "SUCCESS",
                    "type": "OPERATOR",
                    "gasFee": "80001",
                    "paymentTokenId": {
                        "id": 217,
                        "name": "usd coin",
                        "symbol": "usdc",
                        "blockChain": 501,
                        "decimals": 6,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr"
                    },
                    "gasFeeTokenId": null
                }
            }
        ]
    },
    "status": 200
}
```
### Redeem Gift Card         
* You can retrieve the **id** from the order listing API in the Gift Card section. The **id** is provided in the "storeOrderId" object.
* You can retrieve the **id** from the common order listing API in the MRHB store section.     
**Method:** GET         
**API:**   
```
{{baseUrl}}/store/gift/card/redeem
```
**Params:**
```
id: number // required
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "giftRedeem": [
            {
                "cardNumber": "20250318-93915497",
                "pinCode": null,
                "url": "https://test.meritincentives.com/giftcards/preview/v2/key_79fea332-1e05-4e3d-93f4-9cbc9480f2b2",
                "expiredAt": "2026-03-18"
            }
        ],
        "description": "1. Amazon.co.uk Gift Cards (”GCs”) may be used only for the purchase of eligible products on Amazon.co.uk and certain of its affiliated websites. \n2. GCs cannot be resold, transferred for value, redeemed for cash or refunded, except as required by law. \n3. The expiration date mentioned on the voucher indicates the date by which you must access your reward. Once the reward is accessed, the voucher code expires in 10 years.\n4. For complete terms and conditions, see amazon.co.uk/gc-legal. 5. No service fees."
    },
    "status": 200
}
```
## Admin Portal    
### Refresh Gift Card   
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/gift/card/refresh
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

### Gift Card Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/admin/gift/card/
```
**Params:**
```
id: number // optional
countryId: number // optional
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
categoryId: number // optional, 
isEnabled: boolean // optional
provider: enum // optional, possible enum values are (RELOADLY,MERIT)
restrictedCountries: string // optional, comma seprated string
allowedCountries: string // optional, comma seprated string
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "total": 14,
        "giftCards": [
            {
                "id": 17081,
                "giftCardId": "12536",
                "name": "TIS-100 PL",
                "brand": "TIS-100",
                "imageUrl": "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg",
                "denomination": {
                    "type": "FIXED",
                    "fixedRecipient": [
                        6.99
                    ]
                },
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 5
                },
                "providerFee": [
                    {
                        "type": "FIXED",
                        "value": 1
                    },
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "description": null,
                "fulfillmentTypes": [
                    "Online"
                ],
                "validity": null,
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 29
                },
                "recipientCurrency": "usd",
                "isGlobal": false,
                "redeemInstructions": {
                    "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                    "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
                },
                "isEnabled": true,
                "rank": 0,
                "giftCard": {
                    "brand": {
                        "brandId": 80,
                        "brandName": "TIS-100"
                    },
                    "global": false,
                    "status": "ACTIVE",
                    "country": {
                        "name": "Poland",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                        "isoName": "PL"
                    },
                    "category": {
                        "id": 3,
                        "name": "Gaming"
                    },
                    "logoUrls": [
                        "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg"
                    ],
                    "metadata": {},
                    "productId": 12536,
                    "senderFee": 1,
                    "productName": "TIS-100 PL",
                    "denominationType": "FIXED",
                    "supportsPreOrder": true,
                    "redeemInstruction": {
                        "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                        "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
                    },
                    "discountPercentage": 29,
                    "senderCurrencyCode": "USD",
                    "senderFeePercentage": 0,
                    "maxSenderDenomination": null,
                    "minSenderDenomination": null,
                    "recipientCurrencyCode": "USD",
                    "additionalRequirements": {
                        "userIdRequired": false
                    },
                    "fixedSenderDenominations": [
                        6.99
                    ],
                    "maxRecipientDenomination": null,
                    "minRecipientDenomination": null,
                    "fixedRecipientDenominations": [
                        6.99
                    ],
                    "fixedRecipientToSenderDenominationsMap": {
                        "6.99": 6.99
                    }
                },
                "provider": "RELOADLY",
                "allowedCountries": "Pakistan, India",
                "restrictedCountries": "Germany",
                "createdAt": "2025-02-22T06:15:56.381Z",
                "updatedAt": "2025-03-05T00:23:37.218Z",
                "deletedAt": null,
                "countryId": {
                    "id": 8,
                    "name": "Poland",
                    "isoCode2": "pl",
                    "isoCode3": "pol",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                    "currencySymbol": "PLN",
                    "phoneCode": "+48",
                    "isEnabled": true,
                    "createdAt": "2025-02-17T12:40:17.953Z",
                    "updatedAt": "2025-03-04T19:00:01.854Z"
                },
                "promoCodeId": {
                    "id": 36,
                    "code": "for testing",
                    "description": null,
                    "startDate": "2025-02-14T00:00:00.000Z",
                    "endDate": "2025-04-30T00:00:00.000Z",
                    "isActive": true,
                    "discountPercentage": 15,
                    "createdAt": "2025-02-15T11:28:49.086Z",
                    "updatedAt": "2025-02-15T12:22:46.987Z"
                },
                "categoryId": {
                    "id": 1,
                    "name": "gift card",
                    "isEnabled": true,
                    "isDefaultCategory": true,
                    "createdAt": "2025-03-04T05:23:22.218Z",
                    "updatedAt": "2025-03-05T03:15:57.772Z"
                }
            }
        ]
    },
    "status": 200
}
```

### Update Gift Card   
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/gift/card/
```
**Body Params:**
```
ids: number[] // required
name: number // optional
isEnabled: boolean // optional
platformFee: object // optional, example: {"type":"PERCENTAGE","value":2} possible types are (FIXED, PERCENTAGE)
rank: number // optional
promoCodeId: number // optional
removePromoCode: boolean // optional
categoryId: number // optional
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "giftCards": [
            {
                "id": 17081,
                "giftCardId": "12536",
                "name": "TIS-100 PL",
                "brand": "TIS-100",
                "imageUrl": "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg",
                "denomination": {
                    "type": "FIXED",
                    "fixedRecipient": [
                        6.99
                    ]
                },
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 5
                },
                "providerFee": [
                    {
                        "type": "FIXED",
                        "value": 1
                    },
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "description": null,
                "fulfillmentTypes": [
                    "Online"
                ],
                "validity": null,
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 29
                },
                "recipientCurrency": "usd",
                "isGlobal": false,
                "redeemInstructions": {
                    "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                    "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
                },
                "isEnabled": true,
                "rank": 0,
                "giftCard": {
                    "brand": {
                        "brandId": 80,
                        "brandName": "TIS-100"
                    },
                    "global": false,
                    "status": "ACTIVE",
                    "country": {
                        "name": "Poland",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/pl.svg",
                        "isoName": "PL"
                    },
                    "category": {
                        "id": 3,
                        "name": "Gaming"
                    },
                    "logoUrls": [
                        "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg"
                    ],
                    "metadata": {},
                    "productId": 12536,
                    "senderFee": 1,
                    "productName": "TIS-100 PL",
                    "denominationType": "FIXED",
                    "supportsPreOrder": true,
                    "redeemInstruction": {
                        "concise": "LOGIN TO YOUR STEAM ACCOUNT, CLICK ON YOUR ACCOUNT NAME -> ACCOUNT DETAILS -> ADD FUNDS TO YOUR STEAM WALLET -> REDEEM A STEAM WALLET CODE",
                        "verbose": "LOGIN TO YOUR STEAM ACCOUNT &#13;2. CLICK ON YOUR ACCOUNT NAME, THEN CLICK ACCOUNT DETAILS &#13;3. CLICK ON &#39;ADD FUNDS TO YOUR STEAM WALLET&#39; &#13;4. CLICK &#39;REDEEM A STEAM WALLET CODE&#39; &#13;5. ENTER YOUR STEAM WALLET GIFT CARD"
                    },
                    "discountPercentage": 29,
                    "senderCurrencyCode": "USD",
                    "senderFeePercentage": 0,
                    "maxSenderDenomination": null,
                    "minSenderDenomination": null,
                    "recipientCurrencyCode": "USD",
                    "additionalRequirements": {
                        "userIdRequired": false
                    },
                    "fixedSenderDenominations": [
                        6.99
                    ],
                    "maxRecipientDenomination": null,
                    "minRecipientDenomination": null,
                    "fixedRecipientDenominations": [
                        6.99
                    ],
                    "fixedRecipientToSenderDenominationsMap": {
                        "6.99": 6.99
                    }
                },
                "provider": "RELOADLY",
                "allowedCountries": "Pakistan, India",
                "restrictedCountries": "Germany",
                "createdAt": "2025-02-22T06:15:56.381Z",
                "updatedAt": "2025-03-05T10:07:36.268Z",
                "deletedAt": null,
                "categoryId": 5
            }
        ]
    },
    "status": 200
}
```

# Operator      
## User Portal  
### Operator Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/operator/
```
**Params:**
```
id: number // optional
countryId: number // optional
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
category: enum // optional, possible enum values are (TOPUP, DATA, BUNDLE)
```
**Response for RANGE type:**  
```
{
    "message": "Success",
    "data": {
        "operators": [
            {
                "id": 789,
                "category": "TOPUP",
                "name": "Zong Pakistan",
                "imageUrl": "https://s3.amazonaws.com/rld-portal-avatar-prd/a5f7fcdc-c017-4b1b-affd-1e66a0a2b7d2.png",
                "denomination": {
                    "type": "RANGE",
                    "minRecipient": 0.37,
                    "maxRecipient": 37.04
                },
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "recipientCurrency": "USD",
                "isEnabled": true,
                "rank": 0,
                "createdAt": "2025-02-19T07:10:38.846Z",
                "updatedAt": "2025-02-23T12:11:19.847Z",
                "countryId": {
                    "id": 167,
                    "name": "Pakistan",
                    "isoCode2": "pk",
                    "flagUrl": "https://flagcdn.com/w320/pk.png",
                    "currencySymbol": "PKR",
                    "phoneCode": "+92"
                }
            }
        ]
    },
    "status": 200
}
```
**Response for FIXED type:**
```
{
    "message": "Success",
    "data": {
        "operators": [
            {
                "id": 791,
                "category": "DATA",
                "name": "Zong Pakistan Data",
                "imageUrl": "https://s3.amazonaws.com/rld-portal-avatar-prd/a5f7fcdc-c017-4b1b-affd-1e66a0a2b7d2.png",
                "denomination": {
                    "type": "FIXED",
     // fixedRecipient are the prices in the user local currency to calculate in USD please use fx rate API given in mrhb store section.
                    "fixedRecipient": [
                        97,
                        100,
                        140,
                        150,
                        250,
                        270,
                        297,
                        500,
                        530,
                        698,
                        920
                    ],
                fixedRecipientDescriptions:{
                        "97.00": "Monthly Social Pack (FB&WA) 30days",
                        "100.00": "Monthly Social Pack Plus 30Days",
                        "140.00": "4G Weekly Super Validity: 7days",
                        "150.00": "Monthly Social Extreme",
                        "250.00": "4G Weekly Ultra-  7-Days",
                        "270.00": "Mega Monthly: 100 GB 11pm-12pm 30days",
                        "297.00": "Weekly Ultra Plus 7 Days",
                        "500.00": "4G Monthly Starter- 30days",
                        "530.00": "Monthly Super 30days",
                        "698.00": "Monthly Ultra (24 GB - *12GB + 12GB off-peak)  30 Days",
                        "920.00": "Monthly Ultra Plus 30days"
                    }
                },
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "recipientCurrency": "USD",
                "isEnabled": true,
                "rank": 0,
                "createdAt": "2025-02-19T07:10:38.846Z",
                "updatedAt": "2025-02-23T12:11:19.847Z",
                "countryId": {
                    "id": 167,
                    "name": "Pakistan",
                    "isoCode2": "pk",
                    "flagUrl": "https://flagcdn.com/w320/pk.png",
                    "currencySymbol": "PKR",
                    "phoneCode": "+92"
                }
            }
        ]
    },
    "status": 200
}
```
**Response for FIXED-type Indian packages:**
```
{
    "message": "Success",
    "data": {
        "operators": [
            {
                "id": 1607,
                "category": "TOPUP",
                "name": "Vodafone-Idea India",
                "denomination": {
                    "type": "FIXED",
                    "geographicalRechargePlans": [
                        {
                            "locationCode": "KER",
                            "locationName": "Kerala",
     // fixedRecipient are the prices in the user local currency to calculate in USD please use fx rate API given in mrhb store section.
                            "fixedRecipient": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "fixedRecipientDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        ......................................
                    ]
                },
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "recipientCurrency": "USD",
                "isEnabled": true,
                "rank": 0,
                "createdAt": "2025-02-23T12:11:05.811Z",
                "updatedAt": "2025-02-23T12:11:05.811Z",
                "countryId": {
                    "id": 131,
                    "name": "India",
                    "isoCode2": "in",
                    "flagUrl": "https://flagcdn.com/w320/in.png",
                    "currencySymbol": "INR",
                    "phoneCode": "+91"
                }
            }
        ]
    },
    "status": 200
}
```
### Order Request      
**Note:** The location code is required for Indian operators if the denomination type is FIXED. Additionally, if geographicalRechargePlans are provided in the denomination, the locationCode will be mandatory, otherwise it will be optional.      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/operator/order
```
**Body Params:**
```
id: number // required
amount: number // required
walletAddr: string // required
paymentTokenId: number // required
phoneNumber: string // required
promoCode: string // optional
locationCode: string // optional
```
**Response:**  
```
{
    "message": "Your order has been successfully submitted. We are awaiting your payment to proceed with your order",
    "data": {
        "order": {
            "id": 157,
            "blockChain": 501,
            "discountUSD": 0,
            "processingFeeUSD": 0,
            "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
            "itemCostUSD": 0.16,
            "originalOrderCostUSD": 0.16,
            "orderCostUSD": 0.16,
            "orderCost": 0.16,
            "orderExpiredAt": 1741071157666,
            "conversionRate": 1,
            "status": "PAYMENT PENDING",
            "discount": [
                {
                    "name": "DISCOUNT",
                    "type": "PERCENTAGE",
                    "value": 0
                }
            ],
            "paymentTokenId": {
                "id": 217,
                "name": "usd coin",
                "symbol": "usdc",
                "blockChain": 501,
                "decimals": 6,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr"
            },
            "operatorId": {
                "id": 790,
                "name": "Zong Pakistan Bundles",
                "category": "BUNDLE",
                "imageUrl": "https://s3.amazonaws.com/rld-operator/b4765265-9038-495a-aeb7-b3403011d510-size-1.png",
                "rank": 0,
                "countryId": {
                    "id": 167,
                    "name": "Pakistan",
                    "isoCode2": "pk",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/pk.svg",
                    "currencySymbol": "PKR",
                    "phoneCode": "+92"
                }
            }
        }
    },
    "status": 200
}
```
### Order Listing      
**Method:** Get   
**API:**    
```
{{baseUrl}}/store/operator/order
```
**Params:**
```
id: number // optional
blockChain: enum //optional, possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
walletAddresses:// optional, example: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....], Possible values for chainType enums are (evm, svm, btc)
pageNum: number // optional
pageSize: number // optional
```
**Response:**  
```
{
    "message": "Order transactions",
    "data": {
        "orders": [
            {
                "id": 59,
                "phoneNumber": "+923126771343",
                "createdAt": "2025-03-04T03:15:02.947Z",
                "operatorId": {
                    "id": 790,
                    "category": "BUNDLE",
                    "name": "Zong Pakistan Bundles",
                    "imageUrl": "https://s3.amazonaws.com/rld-operator/b4765265-9038-495a-aeb7-b3403011d510-size-1.png",
                    "rank": 0,
                    "countryId": {
                    "id": 167,
                    "name": "Pakistan",
                    "isoCode2": "pk",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/pk.svg",
                    "currencySymbol": "PKR",
                    "phoneCode": "+92"
                }
                },
                "storeOrderId": {
                    "id": 176,
                    "txHash": "3HujEqki8biKn4DzSKeJcYpVvDdbm8CRVtQc68P4WEifY7gRdSEbg5dQFbYPDSumk2j5p2QnLeorwDsGG8ABzTTQ",
                    "blockChain": 501,
                    "discountUSD": 0,
                    "processingFeeUSD": 0,
                    "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                    "itemCostUSD": 0.16,
                    "orderCostUSD": 0.16,
                    "orderCost": 0.16,
                    "conversionRate": 1,
                    "failedReason": null,
                    "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                    "refundHash": null,
                    "status": "PENDING",
                    "type": "OPERATOR",
                    "gasFee": "80001",
                    "paymentTokenId": {
                        "id": 217,
                        "name": "usd coin",
                        "symbol": "usdc",
                        "blockChain": 501,
                        "decimals": 6,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr"
                    },
                    "gasFeeTokenId": {
                        "id": 214,
                        "name": "solana",
                        "symbol": "sol",
                        "blockChain": 501,
                        "decimals": 9,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "address": "0x0000000000dead"
                    }
                }
            }
        ]
    },
    "status": 200
}
```

## Admin Portal  
### Refresh Operator     
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/operator/refresh
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

### Operator Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/admin/operator/
```
**Params:**
```
id: number // optional
countryId: number // optional
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
category: enum // optional, possible enum values are (TOPUP, DATA, BUNDLE)
isEnabled: boolean // optional
provider: enum // optional, possible enum values are (RELOADLY)
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "total": 802,
        "giftCards": [
            {
                "id": 1607,
                "operatorId": "716",
                "category": "TOPUP",
                "name": "Vodafone-Idea India",
                "denomination": {
                    "type": "FIXED",
                    "geographicalRechargePlans": [
                        {
                            "locationCode": "KER",
                            "locationName": "Kerala",
                            "fixedRecipient": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "fixedRecipientDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        ...........................
                    ],
                    "localFixedAmountsDescriptions": {},
                    "supportsGeographicalRechargePlans": true
                },
                "provider": "RELOADLY",
                "createdAt": "2025-02-23T12:11:05.811Z",
                "updatedAt": "2025-02-23T12:11:05.811Z",
                "deletedAt": null,
                "countryId": {
                    "id": 131,
                    "name": "India",
                    "isoCode2": "in",
                    "isoCode3": "ind",
                    "flagUrl": "https://flagcdn.com/w320/in.png",
                    "currencySymbol": "INR",
                    "phoneCode": "+91",
                    "isEnabled": true,
                    "createdAt": "2025-02-17T12:41:03.723Z",
                    "updatedAt": "2025-02-17T12:41:03.723Z"
                },
                "promoCodeId": null
            }
        ]
    },
    "status": 200
}
```

### Update Operator   
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/operator/
```
**Body Params:**
```
ids: number[] // required
name: number // optional
isEnabled: boolean // optional
platformFee: object // optional, example: {"type":"PERCENTAGE","value":2} possible types are (FIXED, PERCENTAGE)
rank: number // optional
promoCodeId: number // optional
removePromoCode: boolean // optional
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "giftCards": [
            {
                "id": 8435,
                "giftCardId": "product_7e13a1c48fd61ff750",
                "category": "FASHION & LIFESTYLE",
                "name": "Adidas",
                "brand": "Adidas",
                "imageUrl": "https://catalogue-api.meritincentives.com/media/products/images/ADIDAS_GERMANY.png",
                "denomination": {
                    "type": "FIXED",
                    "fixedRecipient": [
                        5,
                        10,
                        20,
                        25,
                        50,
                        100
                    ]
                },
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 2
                },
                "providerFee": [
                    {
                        "type": "FIXED",
                        "value": 0
                    },
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "description": "adidas hat als die Marke mit den drei Streifen Geschichte geschrieben. Vom Stadion auf die Straßen. Vom Court auf die Laufstege dieser Welt. Ihre lange Tradition und die Leidenschaft für den Sport treiben die Marke zu ständigem Fortschritt an. In Zusammenarbeit mit Top-Athleten und Influencern aus allen Bereichen vereint adidas innovative Technologien und modernstes Design.",
                "fulfillmentTypes": [
                    "In-Store",
                    "Online"
                ],
                "validity": "36 Months",
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "recipientCurrency": "eur",
                "isGlobal": false,
                "redeemInstructions": {
                    "concise": "\"Diese Geschenkkarte kann nur in teilnehmenden adidas Retail Stores in Deutschland oder auf adidas.de eingelöst werden. Die Nutzungsbedingungen, Hinweise zur Einlösung, eine Liste teilnehmender Stores und dein aktuelles Guthaben findest du unter adidas.de/redemptionfinder. Nicht eingelöste Geschenkkarten verfallen drei Jahre nach Kaufdatum. Mit Ausnahme von geltenden gesetzlichen Bestimmungen sind Rückgabe, Rückerstattung und Barauszahlung der Geschenkkarte nicht möglich, noch kann sie zum Kauf einer weiteren Geschenkkarte verwendet werden.\""
                },
                "isEnabled": true,
                "rank": 0,
                "giftCard": {
                    "id": "45902",
                    "fee": [
                        {
                            "name": "handling_fee",
                            "type": "FIXED",
                            "value": 0
                        },
                        {
                            "name": "discount",
                            "type": "PERCENTAGE",
                            "value": 0
                        },
                        {
                            "name": "processing_fee",
                            "type": "PERCENTAGE",
                            "value": 0
                        },
                        {
                            "name": "activation_fee",
                            "type": "FIXED",
                            "value": 0
                        },
                        {
                            "name": "delivery_fee",
                            "type": "FIXED",
                            "value": 0
                        }
                    ],
                    "sku": "product_7e13a1c48fd61ff750",
                    "name": "Adidas",
                    "brand": "Adidas",
                    "images": [
                        {
                            "url": "https://catalogue-api.meritincentives.com/media/products/images/ADIDAS_GERMANY.png"
                        }
                    ],
                    "category": "Fashion & Lifestyle",
                    "validity": "36 Months",
                    "created_at": 1655896959,
                    "updated_at": 1734615993,
                    "description": "adidas hat als die Marke mit den drei Streifen Geschichte geschrieben. Vom Stadion auf die Straßen. Vom Court auf die Laufstege dieser Welt. Ihre lange Tradition und die Leidenschaft für den Sport treiben die Marke zu ständigem Fortschritt an. In Zusammenarbeit mit Top-Athleten und Influencern aus allen Bereichen vereint adidas innovative Technologien und modernstes Design.",
                    "country_code": "DEU",
                    "denomination": {
                        "type": "FIXED",
                        "allocated": [
                            5,
                            10,
                            20,
                            25,
                            50,
                            100
                        ]
                    },
                    "currency_code": "EUR",
                    "content_language": "en",
                    "fulfillment_types": [
                        "In-Store",
                        "Online"
                    ],
                    "translated_content": [
                        {
                            "language": "de",
                            "description": "adidas hat als die Marke mit den drei Streifen Geschichte geschrieben. Vom Stadion auf die Straßen. Vom Court auf die Laufstege dieser Welt. Ihre lange Tradition und die Leidenschaft für den Sport treiben die Marke zu ständigem Fortschritt an. In Zusammenarbeit mit Top-Athleten und Influencern aus allen Bereichen vereint adidas innovative Technologien und modernstes Design.",
                            "terms_and_conditions": "1. Diese Geschenkkarte kann nur in teilnehmenden adidas Retail Stores in Deutschland oder auf adidas.de eingelöst werden. \n2. Die Nutzungsbedingungen, Hinweise zur Einlösung, eine Liste teilnehmender Stores und dein aktuelles Guthaben findest du unter www.adidas.de/geschenkkarten. 3. Nicht eingelöste Geschenkkarten verfallen drei Jahre nach Kaufdatum. \n4. Mit Ausnahme von geltenden gesetzlichen Bestimmungen sind Rückgabe, Rückerstattung und Barauszahlung der Geschenkkarte nicht möglich, noch kann sie zum Kauf einer weiteren Geschenkkarte verwendet werden.  \n\nRedemption Instructions\nLos geht’s! So verwendest du deine Geschenkkarte. Gib auf der Seite mit den Zahlungsarten einfach die Nummer unterhalb des Barcodes auf deiner Geschenkkarte und die 4-stellige PIN in das dafür vorgesehene Feld ein. Klick dann auf „Anwenden“. \nIm Store: Du kannst die Geschenkkarte in jedem adidas Sport Performance, adidas Originals oder adidas Outlet Store einlösen. Druck dazu einfach diese Seite aus und leg sie an der Kasse vor. adidas.de/storefinder   Du kannst diese Geschenkkarte in Kombination mit einer Kreditkarte verwenden."
                        }
                    ],
                    "terms_and_conditions": "Diese Geschenkkarte kann nur in teilnehmenden adidas Retail Stores in Deutschland oder auf adidas.de eingelöst werden. Die Nutzungsbedingungen, Hinweise zur Einlösung, eine Liste teilnehmender Stores und dein aktuelles Guthaben findest du unter adidas.de/redemptionfinder. Nicht eingelöste Geschenkkarten verfallen drei Jahre nach Kaufdatum. Mit Ausnahme von geltenden gesetzlichen Bestimmungen sind Rückgabe, Rückerstattung und Barauszahlung der Geschenkkarte nicht möglich, noch kann sie zum Kauf einer weiteren Geschenkkarte verwendet werden."
                },
                "provider": "MERIT",
                "createdAt": "2025-02-18T02:31:08.303Z",
                "updatedAt": "2025-02-23T17:33:44.249Z",
                "deletedAt": null
            }
        ]
    },
    "status": 200
}
```
# Esim      
## User Portal  
### Esim Package Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/esim/package/
```
**Params:**
```
id: number // optional
countryId: number // optional
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
coverage: enum // required, possible enum values are (LOCAL, REGIONAL, GLOBAL)
regionId: number
pkgValidityUnit: enum // optional, possible enum values are (DAY, MONTH, YEAR)
pkgType: enum // optional, possible enum values are (DATA ONLY, VOICE ONLY, SMS ONLY, DATA VOICE, DATA SMS, VOICE SMS, DATA VOICE SMS)
```
**Response:**  
```
{
    "message": "Packages",
    "data": {
        "packages": [
            {
                "id": 1,
                "name": "eSIM, 1GB, 7 Days, Cameroon, Unthrottled",
                "price": 10.3845,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 7,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "coverage": "LOCAL",
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "countryIds": null,
                "rank": 0,
                "updatedAt": "2025-02-20T02:37:37.827Z",
                "countryId": {
                    "id": 95,
                    "name": "Cameroon",
                    "isoCode2": "cm",
                    "flagUrl": "https://flagcdn.com/w320/cm.png",
                    "currencySymbol": "XAF",
                    "phoneCode": "+237"
                },
                "regionId": null
            },
          ........................
        ]
    },
    "status": 200
}
```
### Order Request      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/esim/order
```
**Body Params:**
```
id: number // required
walletAddr: string // required
paymentTokenId: number // required
promoCode: string // optional
```
**Response:**  
```
{
    "message": "Your order has been successfully submitted. We are awaiting your payment to proceed with your order",
    "data": {
        "order": {
            "id": 52,
            "blockChain": 60,
            "discountUSD": 0,
            "processingFeeUSD": 0,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "itemCostUSD": 6.99, // single item order cost without applying processing fee and discount
            "originalOrderCostUSD": 6.99, // total order cost without discount
            "orderCostUSD": 4.893, // The discounted order cost
            "orderCost": 0.00174137, // The discounted order cost will be charged to the user in the selected token
            "orderExpiredAt": 1740328572002, // pre-order will be expired after 5 minutes 
            "conversionRate": 2809.86067363, // current token price 
            "status": "PAYMENT PENDING",
            "discount": [
                {
                    "name": "DISCOUNT",
                    "type": "PERCENTAGE",
                    "value": 0
                }
            ],
            "paymentTokenId": {
                "id": 460,
                "name": "tether usdt",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
            },
            "esimPkgId": {
                "id": 1,
                "name": "eSIM, 1GB, 7 Days, Cameroon, Unthrottled",
                "price": 10.3845,
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 7,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "coverage": "LOCAL"
            }
        }
    },
    "status": 200
}
```
### Order Listing      
**Method:** Get   
**API:**    
```
{{baseUrl}}/store/esim/order
```
**Params:**
```
id: number // optional
blockChain: enum //optional, possible enums are (60, 20000714, 966, 10009000, 10000025, 10000250, 0, 10042221, 10000070, 501)
walletAddresses:// optional, example: [{"walletAddress":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd","chainType":"svm"},.....], Possible values for chainType enums are (evm, svm, btc)
pageNum: number // optional
pageSize: number // optional
```
**Response for Local package:**  
```
{
    "message": "Order transactions",
    "data": {
        "orders": [
            {
                "id": 31,
                "bundleId": "97f59350-ccd1-49d5-8619-9b8f4d40053b",
                "createdAt": "2025-03-04T03:56:49.980Z",
                "esimPkgId": {
                    "id": 2592,
                    "name": "35GB & Unlimited Minutes",
                    "price": 34.812,
                    "pkgType": "DATA VOICE SMS",
                    "coverage": "GLOBAL",
                    "countryId": null,
                    "countries": [
                        {
                            "id": 109,
                            "name": "Cyprus",
                            "isoCode2": "cy",
                            "flagUrl": "https://s3.amazonaws.com/rld-flags/cy.svg",
                            "currencySymbol": "EUR",
                            "phoneCode": "+357"
                        },
                        .....................................
                    ]
                },
                "storeOrderId": {
                    "id": 178,
                    "txHash": "2Q1MwoRM46TRHWHxtYy5sN68NnmWpDwjq6eJxzETkRqeb1dQr1bJhj6Awx1z8xc3uaHyXAR2VEnnRPJDQ3sR6FC8",
                    "blockChain": 501,
                    "discountUSD": 0,
                    "processingFeeUSD": 0,
                    "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                    "itemCostUSD": 34.812,
                    "orderCostUSD": 34.812,
                    "orderCost": 34.812,
                    "conversionRate": 1,
                    "failedReason": null,
                    "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                    "refundHash": null,
                    "status": "SUCCESS",
                    "type": "ESIM",
                    "gasFee": "80001",
                    "paymentTokenId": {
                        "id": 217,
                        "name": "usd coin",
                        "symbol": "usdc",
                        "blockChain": 501,
                        "decimals": 6,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr"
                    },
                    "gasFeeTokenId": {
                        "id": 214,
                        "name": "solana",
                        "symbol": "sol",
                        "blockChain": 501,
                        "decimals": 9,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "address": "0x0000000000dead"
                    }
                },
                "esimId": {
                    "id": 17,
                    "simId": "01a51d73-70b0-45b7-a227-2d4e3ec2lprd3",
                    "iccid": "894310816100400000",
                    "qrCode": "",
                    "smdpAddress": "",
                    "activationId": "",
                    "status": "RELEASED"
                },
                "bundleDetails": {
                    "id": "97f59350-ccd1-49d5-8619-9b8f4d40053b",
                    "esimPkgId": 2592,
                    "simId": 17,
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
        ]
    },
    "status": 200
}
```
**Response for Global package:**  
```
{
    "message": "Your order has been successfully submitted. We are awaiting your payment to proceed with your order",
    "data": {
        "order": {
            "id": 159,
            "blockChain": 501,
            "discountUSD": 0,
            "processingFeeUSD": 0,
            "walletAddr": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
            "itemCostUSD": 33.3615,
            "originalOrderCostUSD": 33.3615,
            "orderCostUSD": 33.3615,
            "orderCost": 33.3615,
            "orderExpiredAt": 1741071723736,
            "conversionRate": 1,
            "status": "PAYMENT PENDING",
            "discount": [
                {
                    "name": "DISCOUNT",
                    "type": "PERCENTAGE",
                    "value": 0
                }
            ],
            "paymentTokenId": {
                "id": 217,
                "name": "usd coin",
                "symbol": "usdc",
                "blockChain": 501,
                "decimals": 6,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr"
            },
            "esimPkgId": {
                "id": 2592,
                "name": "35GB & Unlimited Minutes",
                "price": 33.3615,
                "dataQuantity": 35,
                "dataUnit": "GB",
                "voiceQuantity": -0.0167,
                "voiceUnit": "MINUTES",
                "smsQuantity": -99,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA VOICE SMS",
                "coverage": "GLOBAL",
                "countries": [
                    {
                        "id": 109,
                        "name": "Cyprus",
                        "isoCode2": "cy",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/cy.svg",
                        "currencySymbol": "EUR",
                        "phoneCode": "+357"
                    },
                    .....................................
                ]
            }
        }
    },
    "status": 200
}
```
**Response for Regional package:**  
```
{
    "message": "Packages",
    "data": {
        "packages": [
            {
                "id": 5264,
                "name": "35GB & Unlimited Minutes",
                "price": 33.3615,
                "dataQuantity": 35,
                "dataUnit": "GB",
                "voiceQuantity": -0.0167,
                "voiceUnit": "MINUTES",
                "smsQuantity": -99,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA VOICE SMS",
                "coverage": "REGIONAL",
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "rank": 0,
                "updatedAt": "2025-03-04T03:00:40.857Z",
                "regionId": {
                    "id": 10,
                    "name": "europe",
                    "flagUrl": "https://gloesim.com/assets/images/continents/Europe.svg"
                },
                "countries": [
                    {
                        "id": 109,
                        "name": "Cyprus",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/cy.svg",
                        "currencySymbol": "EUR",
                        "phoneCode": "+357"
                    },
                    ...............................
                ]
            }
        ]
    },
    "status": 200
}
```
### Check Device Compatibility            
**Method:** Get   
**API:**    
```
{{baseUrl}}/store/esim/device/compatible
```
**Params:**
```
imei: string // required
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "deviceCompatible": {
            "imei": "3563034891314667",
            "physicalSimCompatible": true,
            "esimCompatible": true
        }
    },
    "status": 200
}
```

### Esim Supported Networks                
**Method:** Get   
**API:**    
```
{{baseUrl}}/store/esim/network/coverage
```
**Params:**
```
id: number // optional
countryId: number // optional
pageNum: number // optional
pageSize: number // optional
```
**Response:**
```
{
    "message": "Supported networks",
    "data": {
        "networks": [
            {
                "id": 194,
                "networkCoverage": [
                    {
                        "twoG": true,
                        "fiveG": false,
                        "fourG": true,
                        "threeG": true,
                        "networkCode": "AIACW",
                        "networkName": "Cable and Wireless (Anguilla) Ltd"
                    },
                    .................................
                ],
                "provider": "GLOESIM",
                "countryId": {
                    "id": 73,
                    "name": "Anguilla",
                    "isoCode2": "ai",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/ai.svg",
                    "currencySymbol": "XCD",
                    "phoneCode": "+1264"
                }
            }
        ]
    },
    "status": 200
}
```
## Admin Portal          
### Refresh Local Packages     
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/esim/refresh/local/pkgs
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```
### Refresh Global Packages     
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/esim/refresh/global/pkgs
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```
### Refresh Regional Packages     
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/esim/refresh/regional/pkgs
```
**Response:**
```
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

### Esim Packag Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/admin/esim/packages
```
**Params:**
```
id: number // optional
countryId: number // optional
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
coverage: optional, possible enum values are (LOCAL, REGIONAL, GLOBAL)
isEnabled: boolean // optional
provider: enum // optional, and possible enum values are (RELOADLY)
```
**Response:**  
```
{
    "message": "Packages",
    "data": {
        "total": 2701,
        "packages": [
            {
                "id": 2592,
                "pkgId": "9c8a01e8-3739-4e3e-821c-37731111389f",
                "name": "35GB & Unlimited Minutes",
                "originalPrice": 29.01,
                "price": 34.812,
                "margin": {
                    "type": "PERCENTAGE",
                    "value": 15
                },
                "dataQuantity": 35,
                "dataUnit": "GB",
                "voiceQuantity": -0.0167,
                "voiceUnit": "MINUTES",
                "smsQuantity": -99,
                "pkgValidity": 30,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA VOICE SMS",
                "coverage": "GLOBAL",
                "provider": "GLOESIM",
                "isEnabled": true,
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "providerFee": [
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "rank": 0,
                "createdAt": "2025-02-20T02:36:44.653Z",
                "updatedAt": "2025-02-21T10:37:37.371Z",
                "deletedAt": null,
                "promoCodeId": null,
                "countries": [
                    {
                        "id": 3,
                        "name": "United Kingdom",
                        "isoCode2": "gb",
                        "isoCode3": "gbr",
                        "flagUrl": "https://flagcdn.com/w320/gb.png",
                        "currencySymbol": "GBP",
                        "phoneCode": "+44",
                        "isEnabled": true,
                        "createdAt": "2025-02-17T12:40:15.909Z",
                        "updatedAt": "2025-02-17T12:41:44.847Z"
                    },
                    ........................................
                ]
            },
         ......................................
        ]
    },
    "status": 200
}
```

### Update Esim Package   
**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/esim/package/update
```
**Body Params:**
```
ids: number[] // required
isEnabled: boolean // optional
platformFee: object // optional, example: {"type":"PERCENTAGE","value":2} possible types are (FIXED, PERCENTAGE)
commission: object // optional, example: {"type":"PERCENTAGE","value":2} possible types are (FIXED, PERCENTAGE)
rank: number // optional
promoCodeId: number // optional
removePromoCode: boolean // optional
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "pakages": [
            {
                "id": 1,
                "pkgId": "9bb48ce0-81fa-45f7-a126-5b64d34b1348",
                "name": "eSIM, 1GB, 7 Days, Cameroon, Unthrottled",
                "originalPrice": 9.03,
                "price": 10.835999999999999,
                "margin": {
                    "type": "PERCENTAGE",
                    "value": 15
                },
                "dataQuantity": 1,
                "dataUnit": "GB",
                "voiceQuantity": 0,
                "voiceUnit": null,
                "smsQuantity": 0,
                "pkgValidity": 7,
                "pkgValidityUnit": "DAY",
                "pkgType": "DATA ONLY",
                "coverage": "LOCAL",
                "provider": "GLOESIM",
                "isEnabled": true,
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "providerFee": [
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "countryIds": null,
                "rank": 0,
                "createdAt": "2025-02-20T01:48:45.423Z",
                "updatedAt": "2025-02-22T17:08:41.446Z",
                "deletedAt": null,
                "commission": {
                    "type": "PERCENTAGE",
                    "value": 20
                }
            },
            ......................................
        ]
    },
    "status": 200
}
```  
# Category
## User Portal  
### Category Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/gift/card/category/
```
**Params:**
```
id: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
```
**Response:**  
```
{
    "message": "Categories",
    "data": {
        "categories": [
            {
                "id": 1,
                "name": "gift card"
            },
         ................
        ]
    },
    "status": 200
}
````

## Admin Portal    
### Add Category  
**Method:** POST    
**API:**   
```
{{baseUrl}}/store/admin/gift/card/category
```
**Body Params:**
```
name: string // required
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "category": {
            "name": "online shopping",
            "id": 9,
            "isEnabled": true,
            "isDefaultCategory": false,
            "createdAt": "2025-03-05T10:20:55.708Z",
            "updatedAt": "2025-03-05T10:20:55.708Z"
        }
    },
    "status": 200
}
```

### Category Listing    
**Method:** GET   
**API:**   
```
{{baseUrl}}/store/admin/gift/card/category
```
**Params:**
```
id: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
isEnabled: boolean // optional
isDefaultCategory: boolean // optional
```
**Response:**  
```
{
    "message": "Categories",
    "data": {
        "total": 9,
        "categories": [
            {
                "id": 1,
                "name": "gift card",
                "isEnabled": true,
                "isDefaultCategory": true,
                "createdAt": "2025-03-04T10:23:22.218Z",
                "updatedAt": "2025-03-05T08:15:57.772Z"
            },
             .............................
        ]
    },
    "status": 200
}
```

### Update Category    
**Note**   
* Only one category can be set as the default at a time, all others will be set to false.
* If a new category is marked as the default, the previously set default category will be updated to false.
* You can set any category as the default using the **isDefaultCategory** parameter.   

**Method:** PUT   
**API:**   
```
{{baseUrl}}/store/admin/gift/card/category
```
**Body Params:**
```
id: number // required
name: string// optional
isEnabled: boolean // optional
isDefaultCategory: boolean // optional
```
**Response:**
```
{
    "message": "Category updated successfully",
    "data": {
        "category": {
            "id": 1,
            "name": "gift card",
            "isEnabled": true,
            "isDefaultCategory": false,
            "createdAt": "2025-03-04T10:23:22.218Z",
            "updatedAt": "2025-03-05T08:15:57.772Z"
        }
    },
    "status": 200
}
```

# Sahal Info   
## Get Sahal Info   
**Method:** GET     
**API:**   
```
{{baseUrl}}/sahalinfo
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
            "bitcoinBlockHash": "000000000000000000016a8369373771aefd233a002be140e57a23c370324de5",
            "lifiSwapFee": "0",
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
                "screeningFee": 6,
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
            "createdAt": "2022-06-24T02:45:46.305Z",
            "updatedAt": "2025-03-07T00:30:51.196Z"
        }
    },
    "status": 200
}
```

## Update Sahal Info   
**Method:** Put     
**API:**   
```
{{baseUrl}}/sahalinfo
```
**Payload:**
```
solConfig: {
platformFee: number // optional,
gasRelayerFee: number // optional
}
screeningConfig:{
screeningFee: number //required
}
...................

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
            "bitcoinBlockHash": "000000000000000000016a8369373771aefd233a002be140e57a23c370324de5",
            "lifiSwapFee": "0",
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
                "screeningFee": 6,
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
            "createdAt": "2022-06-24T02:45:46.305Z",
            "updatedAt": "2025-03-07T00:30:51.196Z"
        }
    },
    "status": 200
}
```
# Insert Bulk txns 
* Added the following enums in **type** in the payload   
ZAKAT, HALAL SCREENER, MRHB STORE   
**Method:** POST   
**API:**   
```
{{baseUrl}}/transaction/history/bulk/insert
```
**Body Params:**
```
{
    "insertionSecret":"Z%4fgm24FDPO&2@",
    "walletAddress":"0xfD45742D17Eef5Fa754364253807989C675b6e17",
  
    "blockChain":60,
   "bulkTxns": [
    {
        "protocol":"lifi",
        "timestamp":"172018922322121",
        "tokenId":53,
      "txHash": "0x3b045c268c443d27da2677d90dffe039a1014822218bb0afea4dccf91da6f0fe",
      "amount": "1.121",
      "fromAddr": "0xfD45742D17Eef5Fa754364253807989C675b6e17",
      "toAddr": "0xc9b874cc735793b7DBeC07fBc047E6810cD731c7",
      "type":"MRHB STORE" // possible enum values are (TRANSFER, RECEIVED, SENT, SWAP, ZAKAT, HALAL SCREENER, MRHB STORE)
    }
  ]
}
```