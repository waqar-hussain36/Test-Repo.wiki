# Categories  
Categories are updated at the backend using the list provided by Nadeem Sha
## Admin Portal  
At the admin portal categories for reloadly products can be fetched using the following API.  
**Name:** Get Reloadly Product Categories  
**Method:** Get  
**URL**  
```
{{baseUrl}}/admin/reloadly/product/categories
```
**Payload:** 
 
None  

**Response:**
```
{
    "message": "Reloadly product categories",
    "data": {
        "PAYMENT_CARD": "PAYMENT CARD",
        "GIFT_CARD": "GIFT CARD",
        "TRAVEL_ENTERTAINMENT": "TRAVEL & ENTERTAINMENT",
        "SUBSCRIPTIONS": "SUBSCRIPTIONS",
        "SOFTWARE": "SOFTWARE",
        "READING_LEARNING": "READING & LEARNING",
        "HOME_LIVING": "HOME & LIVING",
        "GROCERY": "GROCERY",
        "GOLD_JEWELRY": "GOLD & JEWELRY",
        "GAMING": "GAMING",
        "FOOD_RESTAURANT": "FOOD & RESTAURANT",
        "FASHION_LIFESTYLE": "FASHION & LIFESTYLE",
        "ELECTRONICS": "ELECTRONICS",
        "CHARITY_DONATIONS": "CHARITY & DONATIONS",
        "CASH_PREPAID_CARD": "CASH & PREPAID CARD",
        "BABY_KIDS": "BABY & KIDS",
        "AUTOMOBILES_ACCESSORIES": "AUTOMOBILES & ACCESSORIES",
        "WELLNESS_SPORTS": "WELLNESS & SPORTS"
    },
    "status": 200
}
```  
### Set Product Categories  
admin can set the category for the product using the existing API  
**Name:** update product   
**Method:** Put    
**URL**  
```
{{baseUrl}}/admin/reloadly/product
```
**Payload:**
```
{
    "productId":3128,
    "category":"SUBSCRIPTIONS"
}
```
 **Response:**
```
{
    "message": "Success",
    "data": {
        "product": {
            "productId": 3128,
            "name": "Free Fire 100 + 10 Diamond PK",
            "countryCode": "pk",
            "isEnabled": true,
            "platformFee": 2,
            "platformFeePercentage": 0,
            "category": "SUBSCRIPTIONS",
            "product": {
                "productId": 3128,
                "productName": "Free Fire 100 + 10 Diamond PK",
                ....
            },
            "allowedCountries": "Pakistan",
            "restrictedCountries": "USA,India,Israe",
            "rank": 1,
            "createdAt": "2023-09-20T19:00:15.668Z",
            "updatedAt": "2024-02-28T02:26:50.604Z"
        }
    },
    "status": 200
}
```  

### Set Product rank  
admin can set product rank using the existing API  
**Name:** update product   
**Method:** Put    
**URL**  
```
{{baseUrl}}/admin/reloadly/product
```  
**Payload:**
```
{
    "productId":3128,
    "rank":3
}
```
**Response**
```
{
    "message": "Success",
    "data": {
        "product": {
            "productId": 3128,
            "name": "Free Fire 100 + 10 Diamond PK",
            "countryCode": "pk",
            "isEnabled": true,
            "platformFee": 2,
            "platformFeePercentage": 0,
            "category": "SUBSCRIPTIONS",
            "product": {
                "productId": 3128,
                "productName": "Free Fire 100 + 10 Diamond PK",
                ....
            },
            "allowedCountries": "Pakistan",
            "restrictedCountries": "USA,India,Israe",
            "rank": 3,
            "createdAt": "2023-09-20T19:00:15.668Z",
            "updatedAt": "2024-02-28T02:26:50.604Z"
        }
    },
    "status": 200
}
```  
### Set operator rank   
admin can set operator rank using the existing API  
**Name:** update operator   
**Method:** Put    
**URL**  
```
{{baseUrl}}/admin/reloadly/operator
```  
**Payload:**
```
{
    "operatorId":193,
    "rank":2
}
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "operator": {
            "operatorId": 193,
            "name": "BSNL India",
            "countryCode": "in",
            "isEnabled": true,
            "platformFee": 0.7,
            "platformFeePercentage": 0,
            "category": "TOPUP",
            "operator": {
                "id": 193,
                "operatorId": 193,
                "name": "BSNL India",
                .......
            },
            "allowedCountries": "Pakistan",
            "restrictedCountries": "USA,India,Israeel",
            "rank": 2,
            "createdAt": "2023-08-29T03:22:38.816Z",
            "updatedAt": "2023-08-29T03:22:38.816Z"
        }
    },
    "status": 200
}
```  
### Set esim packages rank
admin can set esim packages rank using the existing API  
**Name:** update package   
**Method:** Put    
**URL**  
```
{{baseUrl}}/admin/reloadly/package
```  
**Payload:**
```
{
    "id":3,
    "rank":4
}
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "package": {
            "id": 3,
            "pkgId": "9af0eec2-5f27-4911-950b-baecfdb583ea",
            "name": "eSIM, 3GB, 30 Days, Andorra, Unthrottled",
            "originalPrice": 25.87,
            "commission": 5,
            "price": 27.1635,
            "dataQuantity": 3,
            "dataUnit": "GB",
            "voiceQuantity": 0,
            "voiceUnit": null,
            "smsQuantity": 0,
            "pkgValidity": 30,
            "pkgValidityUnit": "DAY",
            "pkgType": "DATA ONLY",
            "provider": "GLOESIM",
            "isEnabled": true,
            "platformFee": 1.123,
            "platformFeePercentage": 0.45,
            "coverage": "LOCAL",
            "rank": 4,
            "countryIds": null,
            "createdAt": "2024-01-24T03:41:43.950Z",
            "updatedAt": "2024-02-27T19:00:15.388Z"
        }
    },
    "status": 200
}
```
## User Apps 
The user app categories for Reloadly products can be fetched using the following API.  
**Name:** Get Reloadly Product Categories  
**Method:** Get  
**URL**  
```
{{baseUrl}}/reloadly/product/categories
```
**Payload:**  
None  
**Response:**  
```
{
    "message": "Reloadly product categories",
    "data": {
        "PAYMENT_CARD": "PAYMENT CARD",
        "GIFT_CARD": "GIFT CARD",
        "TRAVEL_ENTERTAINMENT": "TRAVEL & ENTERTAINMENT",
        "SUBSCRIPTIONS": "SUBSCRIPTIONS",
        "SOFTWARE": "SOFTWARE",
        "READING_LEARNING": "READING & LEARNING",
        "HOME_LIVING": "HOME & LIVING",
        "GROCERY": "GROCERY",
        "GOLD_JEWELRY": "GOLD & JEWELRY",
        "GAMING": "GAMING",
        "FOOD_RESTAURANT": "FOOD & RESTAURANT",
        "FASHION_LIFESTYLE": "FASHION & LIFESTYLE",
        "ELECTRONICS": "ELECTRONICS",
        "CHARITY_DONATIONS": "CHARITY & DONATIONS",
        "CASH_PREPAID_CARD": "CASH & PREPAID CARD",
        "BABY_KIDS": "BABY & KIDS",
        "AUTOMOBILES_ACCESSORIES": "AUTOMOBILES & ACCESSORIES",
        "WELLNESS_SPORTS": "WELLNESS & SPORTS"
    },
    "status": 200
}
```  
# Product Listing For user  
**With the PAYMENT CARD filter in the card category**  
**Name:** Get Reloadly Product  
**Method:** Put  
**URL**  
```
{{baseUrl}}/reloadly/products/
```
**Payload:**  
```
{
    "cardCategory":"PAYMENT CARD"
}
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "products": [
                {
                "productId": 16921,
                "name": "Visa® Prepaid Card USD US",
                "countryCode": "us",
                "isEnabled": true,
                "platformFee": 0,
                "platformFeePercentage": 1.5,
                "category": "PAYMENT CARD",
                "product": {
                    "productId": 16921,
                    "productName": "Visa® Prepaid Card USD US",
                    "global": false,
                    "supportsPreOrder": true,
                    "senderFee": 0,
                    "senderFeePercentage": 0,
                    "discountPercentage": 1,
                    "denominationType": "RANGE",
                    "recipientCurrencyCode": "USD",
                    "minRecipientDenomination": 1,
                    "maxRecipientDenomination": 1000,
                    "senderCurrencyCode": "USD",
                   .............
                },
                "allowedCountries": "Canada,United Kingdom,South Sudan",
                "restrictedCountries": "",
                "rank": 0,
                "createdAt": "2023-11-28T19:06:36.404Z",
                "updatedAt": "2023-11-28T19:06:36.404Z"
            },
        ]
    },
    "status": 200
}
```
**With the GIFT CARD filter in the card category**  

In response, you will receive all products except those that belong to the PAYMENT_CARD category.  
**Name:** Get Reloadly Product  
**Method:** Put  
**URL**  
```
{{baseUrl}}/reloadly/products/
```
**Payload:**  
```
{
    "cardCategory":"GIFT CARD",
    "countryCode":"us"
}
```
**Response:**  
```  
{
    "message": "Success",
    "data": {
        "products": [
            {
                "productId": 25,
                "name": "Apple Music 12 month US",
                "countryCode": "us",
                "isEnabled": true,
                "platformFee": 0.5,
                "platformFeePercentage": 0,
                "category": "GIFT CARD",
                "product": {
                    "productId": 25,
                    "productName": "Apple Music 12 month US",
                    "global": false,
                    "supportsPreOrder": false,
                    "senderFee": 1,
                    "senderFeePercentage": 0,
                    "discountPercentage": 3.75,
                    "denominationType": "FIXED",
                    "recipientCurrencyCode": "USD",
                    "minRecipientDenomination": null,
                    "maxRecipientDenomination": null,
                    "senderCurrencyCode": "USD",
                   ..........
                },
                "allowedCountries": null,
                "restrictedCountries": null,
                "rank": 0,
                "createdAt": "2023-09-20T09:29:29.594Z",
                "updatedAt": "2024-02-28T02:23:18.792Z"
            }
        ]
    },
    "status": 200
}
```
**For the mobile app, you can apply any categories filter && the version must be equal to 1**  

The user app categories for Reloadly products can be fetched using the following API.  
**Name:** Get Reloadly Product  
**Method:** Put  
**URL**  
```
{{baseUrl}}/reloadly/products/
```
**Payload:**  
```
{
    "cardCategory":"PAYMENT CARD",
    "version":1
}
```
**Response:**  
```
{
    "message": "Success",
    "data": {
        "products": [
            {
                "productId": 16921,
                "name": "Visa® Prepaid Card USD US",
                "countryCode": "us",
                "isEnabled": true,
                "platformFee": 0,
                "platformFeePercentage": 1.5,
                "category": "PAYMENT CARD",
                "product": {
                    "productId": 16921,
                    "productName": "Visa® Prepaid Card USD US",
                    "global": false,
                    "supportsPreOrder": true,
                    "senderFee": 0,
                    "senderFeePercentage": 0,
                    "discountPercentage": 1,
                    "denominationType": "RANGE",
                    "recipientCurrencyCode": "USD",
                    "minRecipientDenomination": 1,
                    "maxRecipientDenomination": 1000,
                    "senderCurrencyCode": "USD",
                    "minSenderDenomination": 1,
                   ............
                },
                "allowedCountries": "Canada,United Kingdom,South Sudan",
                "restrictedCountries": "",
                "rank": 0,
                "createdAt": "2023-11-28T19:06:36.404Z",
                "updatedAt": "2023-11-28T19:06:36.404Z"
            }
        ]
    },
    "status": 200
}
```
# Items Listing With Priority   
A new attribute is added in reloadly_products, reloadly_operators & esim_packages entities named as **rank** to set the priority listing.
## Admin Portal  
Admin can set the priority for reloadly_products, reloadly_operators & esim_packages using following APIs  
### Reloadly Product  
**Method** Put   
**Param**  
```
rank
``` 
**API**  
```
{{baseUrl}}/admin/reloadly/product
```  
### Reloadly Operator 
**Method:** Put   
**Payload:**  
```
rank
``` 
**API**  
```
{{baseUrl}}/admin/reloadly/operator
```  
### Sahal eSim 
**Method:** Put  
**Param:**  
```
rank
``` 
**API**  
```
{{baseUrl}}/admin/esim/package
```  
## User Apps  
All the items will be sorted based on rank for user apps
