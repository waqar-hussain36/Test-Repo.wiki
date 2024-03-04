# Support Multiple Currencies  
Add a new attribute in sahal_be & coins_manager repos in the supported_tokens entity.  
**Attribute name is this:**  
```
enabledForMpower  
```  
After the mobile APP relies we deprecate this attribute
```
enabledForReloadly  
```

Admin will be able to enable & disable the currencies for mpower using the admin portal.  
# Get supported tokens
We will update the Get Supported API and add two more attributes to find supported tokens.  
**Attributes names are these:**  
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
**Params:**
``` 
enabledForMpowerInGate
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
 # For Gate user app  

We will use the coins_manager API to get the updated price of non-stable tokens In reloadly orders we will save the information of non-stable token amount & price that we used for particular orders.  

**We will add two new attributes to store the conversion rate and converted amount in the Reloadly_Order entity**  

**Attributes names are these:** 
```
conversionRate
convertedAmount
```  
**We set the Gate order expiration time to 5 minutes**  



