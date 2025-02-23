**Gift Card, Operators, and eSIM API Documentation**     

This module provides APIs for managing gift cards, operators, and eSIM packages. It includes endpoints for purchasing, activating, and tracking transactions. Each API follows RESTful principles and returns structured responses with relevant metadata.  
**Features:**    

* **Gift Cards:** API endpoints for listing, purchasing, and redeeming gift cards.
* **Operators:** Management of operators, including plan offerings and recharge options.
* **eSIM Packages:** Provisioning, activation, and status tracking of eSIM plans.    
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
                "currensySymbol": "EUR",
                "phoneCode": "+49",
                "createdAt": "2025-02-17T12:40:02.680Z"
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
                "createdAt": "2025-02-20T03:21:19.971Z"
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
{{baseUrl}}/mrhb/store/currency/rate
```
**Params:**
```
id: number // required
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
        "id": 65,
        "blockChain": 60,
        "discountUSD": 2.097,
        "processingFeeUSD": 0,
        "walletAddr": "0xc9b874cc735793b7dbec07fbc047e6810cd731c7",
        "itemCostUSD": 6.99,
        "originalOrderCostUSD": 6.99,
        "orderCostUSD": 4.893,
        "orderCost": 0.00174137,
        "orderExpiredAt": 1740328572002,
        "conversionRate": 2809.86067363,
        "status": "PAYMENT PENDING",
        "discount": [
            {
                "name": "DISCOUNT",
                "type": "PERCENTAGE",
                "value": 30
            }
        ],
        "quantity": 1,
        "paymentTokenId": {
            "id": 51,
            "name": "ethereum",
            "symbol": "eth",
            "blockChain": 60,
            "decimals": 18,
            "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/1027.png",
            "address": "0x0dead"
        },
        "giftCardId": {
            "id": 17073,
            "name": "TIS-100 PK",
            "categoty": "GAMING",
            "imageUrl": "https://cdn.reloadly.com/giftcards/fb8b5ab0-9e96-4828-9965-10b9590b0097.jpg",
            "rank": 0,
            "validity": null,
            "redeemInstructions": null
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
            "categoty": "TOPUP",
            "rank": 0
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
This is the common endpoint for listing all MRHB store orders, including Gift Cards, Operators, and eSs.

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
                .......................,
                "status": "SUCCESS",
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
                        "rank": 0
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
                            "currensySymbol": "BND",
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

## Admin Portal          
### Refund Contracts   
This endpoint retrieves refund contract addresses for processing bulk refunds to multiple users.   

**Method:** GET   
**API:**   
```
{{baseUrl}}/admin/store/refund/contract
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
{{baseUrl}}/admin/store/refund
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
    "data": {
        "orders": [
            {
                "id": 45,
                "txHash": "0x4b186bbc9e68569c79120307df8d55d898bdcf0199872f92f1327b2145d6b035",
                "blockChain": 60,
                "platformFee": null,
                "providerFeeUSD": 0,
                "providerFee": [
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "discountUSD": 0,
                "processingFeeUSD": 0,
                "walletAddr": "0xc9b874cc735793b7dbec07fbc047e6810cd731c7",
                "itemCostUSD": 94.3115,
                "orderCostUSD": 94.3115,
                "orderCost": 0.03439998,
                "conversionRate": 2741.61467816,
                "failedReason": null,
                "remarks": null,
                "isAlertSent": false,
                "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                "reviewRequired": false,
                "refundHash": null,
                "status": "SUCCESS",
                "amountReceived": "0",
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
                            "currensySymbol": "BND",
                            "phoneCode": "+673"
                        }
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
**Response for the GIFT CARD type:**  
```
{
    "message": "Order transactions",
    "data": {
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
                        "rank": 0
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
                        "rank": 0
                    }
                }
            }
        ]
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
{{baseUrl}}/gift/card/
```
**Params:**
```
id: number // optional
countryId: number // optional
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
category: enum // optional, possible enum values are (PAYMENT CARD, TRAVEL, FOOD & RESTAURANT, GAMING, FINANCE, SHOPPING, ENTERTAINMENT, GIFT CARD, BOOKS & STATIONERY, SUPERMARKETS, LEISURE & ENTERTAINMENT, FASHION & LIFESTYLE, ONLINE SHOPPING, TRAVEL & HOTELS, FOOD & BEVERAGE, OTHERS)
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "giftCards": [
            {
                "id": 8435,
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
                "rank": 0,
                "createdAt": "2025-02-18T02:31:08.303Z",
                "updatedAt": "2025-02-23T12:05:45.928Z",
                "countryId": {
                    "id": 1,
                    "name": "Germany",
                    "isoCode2": "de",
                    "flagUrl": "https://flagcdn.com/w320/de.png",
                    "currensySymbol": "EUR",
                    "phoneCode": "+49"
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
{{baseUrl}}/gift/card/order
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
            "id": 49,
            "blockChain": 60,
            "discountUSD": 0,
            "processingFeeUSD": 7.5,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "itemCostUSD": 50,
            "originalOrderCostUSD": 50,
            "orderCostUSD": 57.5,
            "orderCost": 57.5,
            "orderExpiredAt": 1740220223932,
            "conversionRate": 1,
            "status": "PAYMENT PENDING",
            "discount": [
                {
                    "name": "DISCOUNT",
                    "type": "PERCENTAGE",
                    "value": 0
                }
            ],
            "quantity": 1,
            "paymentTokenId": {
                "id": 460,
                "name": "tether usdt",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
            },
            "giftCardId": {
                "id": 10064,
                "name": "Binance LB",
                "categoty": "OTHERS",
                "imageUrl": "https://cdn.reloadly.com/giftcards/e9333314-918b-4339-b495-854b7f714376.png",
                "rank": 0,
                "validity": null,
                "redeemInstructions": {
                    "concise": "To redeem, visit https://www.binance.com/en/gift-card",
                    "verbose": "To redeem, visit https://www.binance.com/en/gift-card or Download the Binance App from https://binance.com/en/download. Create an account, then tap the 'Profile Icon' on top left corner, tap Gift Card: tap Receive, tap Redeem Crypto, enter Gift Card code (16-digit alphanumeric sequence. For more questions, please see Gift Cards FAQaa"
                },
                "termsAndConditions": null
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
{{baseUrl}}/gift/card/order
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
                "id": 18,
                "quantity": 1,
                "createdAt": "2025-02-21T04:38:16.075Z",
                "giftCardId": {
                    "id": 10064,
                    "category": "OTHERS",
                    "name": "Binance LB",
                    "brand": "Binance",
                    "imageUrl": "https://cdn.reloadly.com/giftcards/e9333314-918b-4339-b495-854b7f714376.png",
                    "description": null,
                    "termsAndConditions": null,
                    "fulfillmentTypes": [
                        "Online"
                    ],
                    "validity": null,
                    "isGlobal": false,
                    "redeemInstructions": {
                        "concise": "To redeem, visit https://www.binance.com/en/gift-card",
                        "verbose": "To redeem, visit https://www.binance.com/en/gift-card or Download the Binance App from https://binance.com/en/download. Create an account, then tap the 'Profile Icon' on top left corner, tap Gift Card: tap Receive, tap Redeem Crypto, enter Gift Card code (16-digit alphanumeric sequence. For more questions, please see Gift Cards FAQaa"
                    },
                    "rank": 0
                },
                "storeOrderId": {
                    "id": 48,
                    "txHash": null,
                    "blockChain": 60,
                    "discountUSD": 0,
                    "processingFeeUSD": 7.5,
                    "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
                    "itemCostUSD": 50,
                    "orderCostUSD": 57.5,
                    "orderCost": 57.5,
                    "conversionRate": 1,
                    "failedReason": null,
                    "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                    "refundHash": null,
                    "status": "SUCCESS"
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
{{baseUrl}}/gift/card/redeem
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
                "cardNumber": "gA2VHtest",
                "pinCode": "72523test",
                "description": "To redeem, visit https://www.binance.com/en/gift-card"
            }
        ]
    },
    "status": 200
}
```
## Admin Portal    
### Refresh Gift Card   
**Method:** PUT   
**API:**   
```
{{baseUrl}}/admin/gift/card/refresh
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
{{baseUrl}}/admin/gift/card/
```
**Params:**
```
id: number // optional
countryId: number // optional
rank: number // optional
search: string // optional
pageNum: number // optional
pageSize: number // optional
category: enum // optional, possible enum values are (PAYMENT CARD, TRAVEL, FOOD & RESTAURANT, GAMING, FINANCE, SHOPPING, ENTERTAINMENT, GIFT CARD, BOOKS & STATIONERY, SUPERMARKETS, LEISURE & ENTERTAINMENT, FASHION & LIFESTYLE, ONLINE SHOPPING, TRAVEL & HOTELS, FOOD & BEVERAGE, OTHERS)
isEnabled: boolean // optional
provider: enum // optional, possible enum values are (RELOADLY,MERIT)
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
                    "value": 0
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
                "updatedAt": "2025-02-23T12:05:45.928Z",
                "deletedAt": null,
                "countryId": {
                    "id": 1,
                    "name": "Germany",
                    "isoCode2": "de",
                    "isoCode3": "deu",
                    "flagUrl": "https://flagcdn.com/w320/de.png",
                    "currensySymbol": "EUR",
                    "phoneCode": "+49",
                    "isEnabled": true,
                    "createdAt": "2025-02-17T12:40:02.680Z",
                    "updatedAt": "2025-02-17T12:41:45.019Z"
                },
                "promoCodeId": null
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
{{baseUrl}}/admin/gift/card/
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
                "id": 10064,
                "giftCardId": "16172",
                "category": "OTHERS",
                "name": "Binance LB",
                "brand": "Binance",
                "imageUrl": "https://cdn.reloadly.com/giftcards/e9333314-918b-4339-b495-854b7f714376.png",
                "denomination": {
                    "type": "FIXED",
                    "fixedRecipient": [
                        50,
                        100,
                        500
                    ],
                    "fixedSender": [
                        50,
                        100,
                        500
                    ]
                },
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 2
                },
                "providerFee": [
                    {
                        "type": "FIXED",
                        "value": 6.5
                    },
                    {
                        "type": "PERCENTAGE",
                        "value": 0
                    }
                ],
                "description": null,
                "termsAndConditions": null,
                "fulfillmentTypes": [
                    "Online"
                ],
                "validity": null,
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "recipientCurrency": "usd",
                "isGlobal": false,
                "redeemInstructions": {
                    "concise": "To redeem, visit https://www.binance.com/en/gift-card",
                    "verbose": "To redeem, visit https://www.binance.com/en/gift-card or Download the Binance App from https://binance.com/en/download. Create an account, then tap the 'Profile Icon' on top left corner, tap Gift Card: tap Receive, tap Redeem Crypto, enter Gift Card code (16-digit alphanumeric sequence. For more questions, please see Gift Cards FAQaa"
                },
                "isEnabled": true,
                "rank": 0,
                "giftCard": {
                    "brand": {
                        "brandId": 320,
                        "brandName": "Binance"
                    },
                    "global": false,
                    "status": "ACTIVE",
                    "country": {
                        "name": "Lebanon",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/lb.svg",
                        "isoName": "LB"
                    },
                    "category": {
                        "id": 6,
                        "name": "Crypto"
                    },
                    "logoUrls": [
                        "https://cdn.reloadly.com/giftcards/e9333314-918b-4339-b495-854b7f714376.png"
                    ],
                    "metadata": {},
                    "productId": 16172,
                    "senderFee": 6.5,
                    "productName": "Binance LB",
                    "denominationType": "FIXED",
                    "supportsPreOrder": true,
                    "redeemInstruction": {
                        "concise": "To redeem, visit https://www.binance.com/en/gift-card",
                        "verbose": "To redeem, visit https://www.binance.com/en/gift-card or Download the Binance App from https://binance.com/en/download. Create an account, then tap the 'Profile Icon' on top left corner, tap Gift Card: tap Receive, tap Redeem Crypto, enter Gift Card code (16-digit alphanumeric sequence. For more questions, please see Gift Cards FAQaa"
                    },
                    "discountPercentage": 0,
                    "senderCurrencyCode": "USD",
                    "senderFeePercentage": 0,
                    "maxSenderDenomination": null,
                    "minSenderDenomination": null,
                    "recipientCurrencyCode": "USD",
                    "additionalRequirements": {
                        "userIdRequired": false
                    },
                    "fixedSenderDenominations": [
                        50,
                        100,
                        500
                    ],
                    "maxRecipientDenomination": null,
                    "minRecipientDenomination": null,
                    "fixedRecipientDenominations": [
                        50,
                        100,
                        500
                    ],
                    "fixedRecipientToSenderDenominationsMap": {
                        "50.0": 50,
                        "100.0": 100,
                        "500.0": 500
                    }
                },
                "provider": "RELOADLY",
                "createdAt": "2025-02-18T02:49:01.733Z",
                "updatedAt": "2025-02-22T11:05:23.973Z",
                "deletedAt": null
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
{{baseUrl}}/operator/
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
                    "currensySymbol": "PKR",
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
                "denomination": {
                    "type": "FIXED",
                    "fixedRecipient": [
                        120,
                        150,
                        200,
                        220,
                        250,
                        800,
                        1000,
                        1649,
                        2749,
                        3848,
                        4535
                    ]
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
                    "currensySymbol": "PKR",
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
                    "currensySymbol": "INR",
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
{{baseUrl}}/operator/order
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
            "id": 50,
            "blockChain": 60,
            "discountUSD": 0,
            "processingFeeUSD": 0,
            "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
            "itemCostUSD": 0.37,
            "originalOrderCostUSD": 0.37,
            "orderCostUSD": 0.37,
            "orderCost": 0.37,
            "orderExpiredAt": 1740223326562,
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
                "id": 460,
                "name": "tether usdt",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
            },
            "operatorId": {
                "id": 789,
                "name": "Zong Pakistan",
                "categoty": "TOPUP",
                "rank": 0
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
{{baseUrl}}/operator/order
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
                "id": 5,
                "phoneNumber": "+923087510404",
                "createdAt": "2025-02-19T08:29:57.592Z",
                "operatorId": {
                    "id": 789,
                    "category": "TOPUP",
                    "name": "Zong Pakistan",
                    "rank": 0
                },
                "storeOrderId": {
                    "id": 41,
                    "txHash": "0x4b146bbc4e68569c79120307df8d55d898bdcf0199872f92f1327b2145d6b035",
                    "blockChain": 60,
                    "discountUSD": 0,
                    "processingFeeUSD": 0,
                    "walletAddr": "0x30ad323136e7bd732cdbd7662e0bb9ff430c4afc",
                    "itemCostUSD": 0.37,
                    "orderCostUSD": 0.37,
                    "orderCost": 0.37,
                    "conversionRate": 1,
                    "failedReason": "order not found",
                    "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                    "refundHash": null,
                    "status": "SUCCESS"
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
{{baseUrl}}/admin/operator/refresh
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
{{baseUrl}}/admin/operator/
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
                        {
                            "locationCode": "HP",
                            "locationName": "Himachal Pradesh",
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
                        {
                            "locationCode": "DEL",
                            "locationName": "Delhi",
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
                        {
                            "locationCode": "MUM",
                            "locationName": "Mumbai",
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
                        {
                            "locationCode": "UPW",
                            "locationName": "Uttaranchal",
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
                        {
                            "locationCode": "RAJ",
                            "locationName": "Rajasthan",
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
                        {
                            "locationCode": "JK",
                            "locationName": "Jammu & Kashmir",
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
                        {
                            "locationCode": "ASM",
                            "locationName": "Assam",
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
                        {
                            "locationCode": "HAR",
                            "locationName": "Haryana",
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
                        {
                            "locationCode": "NE",
                            "locationName": "North East",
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
                        {
                            "locationCode": "KOL",
                            "locationName": "Kolkata",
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
                        {
                            "locationCode": "TN",
                            "locationName": "Tamilnadu",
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
                        {
                            "locationCode": "MAH",
                            "locationName": "Maharashtra",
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
                        {
                            "locationCode": "WB",
                            "locationName": "West Bengal",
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
                        {
                            "locationCode": "GUJ",
                            "locationName": "Gujrat",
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
                        {
                            "locationCode": "MP",
                            "locationName": "Madhya Pradesh",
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
                        {
                            "locationCode": "CHE",
                            "locationName": "Chennai",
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
                        {
                            "locationCode": "AP",
                            "locationName": "Andhra Pradesh",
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
                        {
                            "locationCode": "UPE",
                            "locationName": "Uttar Pradesh East",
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
                        {
                            "locationCode": "ORI",
                            "locationName": "Orissa",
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
                        {
                            "locationCode": "PUN",
                            "locationName": "Punjab",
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
                        {
                            "locationCode": "BIH",
                            "locationName": "Bihar & Jharkhand",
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
                        {
                            "locationCode": "KK",
                            "locationName": "Karnataka",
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
                        }
                    ]
                },
                "platformFee": {
                    "type": "PERCENTAGE",
                    "value": 0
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
                "discount": {
                    "type": "PERCENTAGE",
                    "value": 0
                },
                "recipientCurrency": "USD",
                "isEnabled": true,
                "rank": 0,
                "operator": {
                    "fx": {
                        "rate": 60,
                        "currencyCode": "INR"
                    },
                    "id": 716,
                    "pin": false,
                    "data": false,
                    "fees": {
                        "local": 0,
                        "international": 0,
                        "localPercentage": 0,
                        "internationalPercentage": 0
                    },
                    "name": "Vodafone-Idea India",
                    "bundle": false,
                    "status": "ACTIVE",
                    "country": {
                        "name": "India",
                        "isoName": "IN"
                    },
                    "logoUrls": [
                        "https://s3.amazonaws.com/rld-operator/f0312f42-b9a3-49b6-9066-fbd83018972f-size-2.png",
                        "https://s3.amazonaws.com/rld-operator/f0312f42-b9a3-49b6-9066-fbd83018972f-size-3.png",
                        "https://s3.amazonaws.com/rld-operator/f0312f42-b9a3-49b6-9066-fbd83018972f-size-1.png"
                    ],
                    "maxAmount": null,
                    "minAmount": null,
                    "commission": 17,
                    "operatorId": 716,
                    "promotions": [],
                    "comboProduct": false,
                    "fixedAmounts": [],
                    "localDiscount": 2,
                    "localMaxAmount": null,
                    "localMinAmount": null,
                    "denominationType": "FIXED",
                    "suggestedAmounts": [],
                    "localFixedAmounts": [],
                    "mostPopularAmount": null,
                    "senderCurrencyCode": "USD",
                    "suggestedAmountsMap": {},
                    "senderCurrencySymbol": "$",
                    "supportsLocalAmounts": true,
                    "internationalDiscount": 17,
                    "mostPopularLocalAmount": null,
                    "destinationCurrencyCode": "INR",
                    "fixedAmountsDescriptions": {},
                    "destinationCurrencySymbol": "₹",
                    "geographicalRechargePlans": [
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "KER",
                            "locationName": "Kerala",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "HP",
                            "locationName": "Himachal Pradesh",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "DEL",
                            "locationName": "Delhi",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "MUM",
                            "locationName": "Mumbai",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "UPW",
                            "locationName": "Uttaranchal",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "RAJ",
                            "locationName": "Rajasthan",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "JK",
                            "locationName": "Jammu & Kashmir",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "ASM",
                            "locationName": "Assam",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "HAR",
                            "locationName": "Haryana",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "NE",
                            "locationName": "North East",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "KOL",
                            "locationName": "Kolkata",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "TN",
                            "locationName": "Tamilnadu",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "MAH",
                            "locationName": "Maharashtra",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "WB",
                            "locationName": "West Bengal",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "GUJ",
                            "locationName": "Gujrat",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "MP",
                            "locationName": "Madhya Pradesh",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "CHE",
                            "locationName": "Chennai",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "AP",
                            "locationName": "Andhra Pradesh",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "UPE",
                            "locationName": "Uttar Pradesh East",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "ORI",
                            "locationName": "Orissa",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "PUN",
                            "locationName": "Punjab",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "BIH",
                            "locationName": "Bihar & Jharkhand",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        },
                        {
                            "fixedAmounts": [
                                0.17,
                                0.33,
                                1.67,
                                8.33,
                                16.67,
                                83.33
                            ],
                            "localAmounts": [
                                10,
                                20,
                                100,
                                500,
                                1000,
                                5000
                            ],
                            "locationCode": "KK",
                            "locationName": "Karnataka",
                            "fixedAmountsPlanNames": {},
                            "fixedAmountsDescriptions": {
                                "0.17": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "0.33": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "1.67": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "8.33": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "16.67": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "83.33": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            },
                            "localFixedAmountsPlanNames": {
                                "10.00": "Topup Plan",
                                "20.00": "Topup Plan",
                                "100.00": "Topup Plan",
                                "500.00": "Topup Plan",
                                "1000.00": "Topup Plan",
                                "5000.00": "Topup Plan"
                            },
                            "localFixedAmountsDescriptions": {
                                "10.00": "Get Talktime of Rs. 7.47. Validity : NA. Talk time : 7.47",
                                "20.00": "Get Talktime of Rs. 14.95. Validity : NA. Talk time : 14.95",
                                "100.00": "Get Talktime of Rs. 81.75. Validity : NA. Talk time : 81.75",
                                "500.00": "Get Talktime of Rs. 423.73. Validity : NA. Talk time : 423.73",
                                "1000.00": "Get Talktime of Rs. 847.46. Validity : NA. Talk time : 847.46",
                                "5000.00": "Get Talktime of Rs. 4237.29. Validity : NA. Talk time : 4237.29"
                            }
                        }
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
                    "currensySymbol": "INR",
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
{{baseUrl}}/admin/operator/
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
        "operators": [
            {
                "operatorId": "1160",
                "category": "TOPUP",
                "name": "012Talk Israel",
                "denomination": {
                    "type": "FIXED",
                    "fixedRecipient": [
                        27.5
                    ],
                    "fixedSender": [
                        27.5
                    ],
                    "fixedLocal": [
                        55
                    ]
                },
                "platformFee": "{\"type\":\"PERCENTAGE\",\"value\":2}",
                "providerFee": "[{\"type\":\"FIXED\",\"value\":0},{\"type\":\"PERCENTAGE\",\"value\":0}]",
                "discount": "{\"type\":\"PERCENTAGE\",\"value\":0}",
                "recipientCurrency": "USD",
                "isEnabled": true,
                "rank": 0,
                "operator": {
                    "fx": {
                        "rate": 2,
                        "currencyCode": "ILS"
                    },
                    "id": 1160,
                    "pin": false,
                    "data": false,
                    "fees": {
                        "local": 0,
                        "international": 0,
                        "localPercentage": 0,
                        "internationalPercentage": 0
                    },
                    "name": "012Talk Israel",
                    "bundle": false,
                    "status": "ACTIVE",
                    "country": {
                        "name": "Israel",
                        "isoName": "IL"
                    },
                    "logoUrls": [
                        "https://s3.amazonaws.com/rld-portal-avatar-prd/a5f7fcdc-c017-4b1b-affd-1e66a0a2b7d2.png",
                        "https://s3.amazonaws.com/rld-portal-avatar-prd/4ec4f04f-12a1-41d7-841d-581d449f4c6d.png",
                        "https://s3.amazonaws.com/rld-portal-avatar-prd/fcfbd6dd-859b-464a-835a-a4d952c72fde.png"
                    ],
                    "maxAmount": null,
                    "minAmount": null,
                    "commission": 4,
                    "operatorId": 1160,
                    "promotions": [],
                    "comboProduct": false,
                    "fixedAmounts": [
                        27.5
                    ],
                    "localDiscount": 0,
                    "localMaxAmount": null,
                    "localMinAmount": null,
                    "denominationType": "FIXED",
                    "suggestedAmounts": [],
                    "localFixedAmounts": [
                        55
                    ],
                    "mostPopularAmount": 27.5,
                    "senderCurrencyCode": "USD",
                    "suggestedAmountsMap": {
                        "27.50": 55
                    },
                    "senderCurrencySymbol": "$",
                    "supportsLocalAmounts": true,
                    "internationalDiscount": 4,
                    "mostPopularLocalAmount": 55,
                    "destinationCurrencyCode": "ILS",
                    "fixedAmountsDescriptions": {
                        "27.50": "55.00 ILS"
                    },
                    "destinationCurrencySymbol": "₪",
                    "geographicalRechargePlans": [],
                    "localFixedAmountsDescriptions": {
                        "55.00": "55.00 ILS"
                    },
                    "supportsGeographicalRechargePlans": false
                },
                "provider": "RELOADLY",
                "createdAt": "2025-02-19T07:09:35.156Z",
                "updatedAt": "2025-02-22T11:30:55.999Z",
                "id": 1,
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
{{baseUrl}}/esim/package/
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
                    "currensySymbol": "XAF",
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
{{baseUrl}}/esim/order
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
            "itemCostUSD": 10.3845,
            "originalOrderCostUSD": 10.3845,
            "orderCostUSD": 10.3845,
            "orderCost": 10.3845,
            "orderExpiredAt": 1740242985493,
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
                "id": 460,
                "name": "tether usdt",
                "symbol": "usdt",
                "blockChain": 60,
                "decimals": 18,
                "logoUri": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3"
            },
            "pkgId": {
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
{{baseUrl}}/esim/order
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
                "id": 1,
                "bundleId": "97f59350-ccd1-49d5-8619-9b8f4d40053b",
                "createdAt": "2025-02-20T05:26:09.999Z",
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
                        "currensySymbol": "BND",
                        "phoneCode": "+673"
                    }
                },
                "storeOrderId": {
                    "id": 45,
                    "txHash": "0x4b186bbc9e68569c79120307df8d55d898bdcf0199872f92f1327b2145d6b035",
                    "blockChain": 60,
                    "discountUSD": 0,
                    "processingFeeUSD": 0,
                    "walletAddr": "0xc9b874cc735793b7dbec07fbc047e6810cd731c7",
                    "itemCostUSD": 94.3115,
                    "orderCostUSD": 94.3115,
                    "orderCost": 0.03439998,
                    "conversionRate": 2741.61467816,
                    "failedReason": null,
                    "masterPubKey": "0b6f07c81173e5b4bd431f83e989c3601f33d0b30be2cfe558b8f7a97dc18270",
                    "refundHash": null,
                    "status": "SUCCESS"
                }
            },
            ..............................
        ]
    },
    "status": 200
}
```

### Check Device Compatibility            
**Method:** Get   
**API:**    
```
{{baseUrl}}/esim/device/compatible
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
{{baseUrl}}/esim/network/coverage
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
                        "fiveG": true,
                        "fourG": true,
                        "threeG": true,
                        "networkCode": "ESPTE",
                        "networkName": "Telefonica Moviles Espana S.A."
                    },
                    {
                        "twoG": true,
                        "fiveG": true,
                        "fourG": true,
                        "threeG": true,
                        "networkCode": "ESPRT",
                        "networkName": "Orange Espagne, S.A., sociedad unipersonal"
                    },
                    .........................
                ],
                "provider": "GLOESIM",
                "countryId": {
                    "id": 23,
                    "name": "ic",
                    "isoCode": "ic",
                    "flagUrl": "https://flagcdn.com/w80/ic.png",
                    "glosimId": "254",
                    "isEnabled": false
                }
            },
           ................................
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
{{baseUrl}}/admin/esim/refresh/local/pkgs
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
{{baseUrl}}/admin/esim/refresh/global/pkgs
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
{{baseUrl}}/admin/esim/refresh/regional/pkgs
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
{{baseUrl}}/admin/esim/packages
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
                        "currensySymbol": "GBP",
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
{{baseUrl}}/admin/esim/package/update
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