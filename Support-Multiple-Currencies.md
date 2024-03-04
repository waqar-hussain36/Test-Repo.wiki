# Support Multiple Currencies  
Mpower admin can add add supported token  
'enabledForMpower' flag. This flag grants Mpower administrators the ability to toggle the token's availability, enabling or disabling it as necessary.  

Name: Enable & disable token  
Method: post  
URL 
```
https://shariah-staging.mrhb.network/graphql
```
**Payload:**
```
query: "mutation ToggleSahalWalletStatus($id: Int!) {\n  ToggleSahalWalletStatus(id: $id) {\n    name\n    cmcRank\n    __typename\n  }\n}"
 ```
**Response:**
```
cmcRank: 3255
name: "mrhb defi network"
__typename\: "ShariahToken"
.....
```
# Get mpower-supported tokens
We will update the Get Supported token API and add a new attribute to find supported tokens.  

Name: Get supported tokens  
Method: Get  
URL 
```
{{baseUrl}}/supported/tokens
```
**Params:**
```
enabledForMpower  
```  
**Response:**  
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

 # For Gate Order  

Mpower admin can add gate-supported currencies in sahalInfo.  
Name: Update Sahal Info   
Method: put    
URL 
```
{{baseUrl}}/sahalinfo
```
**Payload:**  
```
{
"gateCurrencies":"USDT,USDC"
}
```  
**Response:**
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
**Get sahal info for user**   
Name: Get Sahal Info     
Method: Get     
URL 
```
{{baseUrl}}/sahalinfo
```
**Payload:**  
```
{
"gateCurrencies":"USDT,USDC"
}
```
**Response:**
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

We'll utilize the coins_manager API to fetch current prices for non-stable tokens. For Reloadly orders, we'll record the details of non-stable token amounts and prices utilized in specific transactions. 

We will add two new attributes to store the conversionRate(current token rat) and convertedAmount in the Reloadly_Order. We set the Gate order expiration time to 5 minutes 




