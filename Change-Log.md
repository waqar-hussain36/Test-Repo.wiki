**Changelog — Deprecated Code Removal**

All deprecated and unused code segments have been identified and removed to improve project maintainability, reduce technical debt, and ensure cleaner, more efficient future development. This update includes the removal of outdated methods, unused modules, and legacy logic that is no longer required.  

# 09-12-2025.  
## User Module.  
### User Registration.  
 
**Removed**.     
This endpoint was deprecated and is not further available      
**Method:** POST        
**API:** `{{baseUrl}}/user/register`.   

### Bulk User Register     
This endpoint is used to register users in bulk with addresses.         

**Method:** POST   
**API:** `{{baseUrl}}/user/bulk/register`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the bulk register payload**  
* version

**Always returns the latest response Response:**
```
{
    "message": "User registered successfully with their wallet addresses",
    "data": {
        "user": {
            "id": "8729697182",
            "createdAt": "2025-12-09T02:51:08.258Z",
            "updatedAt": "2025-12-10T07:59:05.457Z",
            "userDeviceId": {
                "id": 1191,
                "callSecret": "pCRgvNaIkrEF",
                "deviceId": "4B98F665-37522-45F2-935E-C5765D99DB24",
                "deviceType": "IOS",
                "fcmToken": "dummy",
                "isBlocked": false,
                "pushNotification": true,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1765371547551",
                "createdAt": "2025-12-09T02:51:08.258Z",
                "updatedAt": "2025-12-10T01:39:18.341Z",
                "socialLoginId": null,
                "userAccountId": {
                    "commissionRate": 10,
                    "orgId": 1,
                    "countryId": {
                        "id": 167,
                        "name": "Pakistan",
                        "isoCode2": "pk",
                        "isoCode3": "pak",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/pk.svg",
                        "currencySymbol": "PKR",
                        "phoneCode": "+92",
                        "isEnabled": true,
                        "createdAt": "2025-02-17T12:41:13.874Z",
                        "updatedAt": "2025-12-09T19:00:10.594Z"
                    },
                    "lastActiveTimestamp": "1765371547091",
                    "accountId": "JRfOEy5jhe2g",
                    "referralCode": "wvz6pbvuh7v7",
                    "id": 3885,
                    "referralType": "SIMPLE",
                    "createdAt": "2025-12-10T07:59:05.457Z",
                    "updatedAt": "2025-12-10T07:59:05.457Z"
                }
            },
            "userWalletId": [
                {
                    "id": 593,
                    "masterPubKey": "xpub0555a0823716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "xpub0555a0823716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "createdAt": "2025-12-09T02:51:08.258Z",
                    "updatedAt": "2025-12-09T02:51:08.258Z",
                    "walletAddresses": {
                        "evm": "0xfd45742d17eef5fa754364253807989c675b6e17"
                    }
                }
            ]
        }
    },
    "status": 200
}
```

### Logout User     
This endpoint is used to register users in bulk with addresses.         

**Method:** POST   
**API:** `{{baseUrl}}/user/logout`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* walletAddresses

### Logout User     
This endpoint is used to register users in bulk with addresses.         

**Method:** PUT   
**API:** `{{baseUrl}}/user/toggleNotification`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response Response:**
```
{
    "message": "Success",
    "data": {
        "id": "4735440332",
        "createdAt": "2025-12-02T00:28:22.768Z",
        "updatedAt": "2025-12-04T00:59:21.410Z",
        "userDeviceId": {
            "id": 935,
            "callSecret": "o6jH9IxUMmVw",
            "deviceId": "bmmba1234567",
            "deviceType": "ANDROID",
            "fcmToken": "f3xaADwGT9GL9Jyti:aAPA91bGLqLjs8ZboLQ5U4CPcpX-vplJyhM9wkOKEmvUS2GckUB6eJtsRV-mjAnzETcbCuk7jxStj0IGDhwZH8M959TLT9EgCDNzAM7Ft6rzNBUvEHIv1Y20",
            "isBlocked": false,
            "pushNotification": true,
            "userApp": "SAHAL",
            "lastActiveTimestamp": "1764827842988",
            "createdAt": "2025-12-02T00:28:22.768Z",
            "updatedAt": "2025-12-10T08:25:13.202Z"
        }
    },
    "status": 200
}
```