**Changelog — Deprecated Code Removal**

All deprecated and unused code segments have been identified and removed to improve project maintainability, reduce technical debt, and ensure cleaner, more efficient future development. This update includes the removal of outdated methods, unused modules, and legacy logic that is no longer required.  

# 09-12-2025.  
## User Module.  
### User Registration.  
### Change in the APIs.    
**Removed**.     
This endpoint was deprecated and is not further available      
**Method:** POST        
**API:** `{{baseUrl}}/user/register`.   

**Added**    
**The above endpoint `{{baseUrl}}/user/register` is replaced with this API**     
This endpoint is used to register users in bulk with addresses.         
**Method:** POST   
**API:** `{{baseUrl}}/user/bulk/register`.   

### Change in the payload.     
**Following deprecated attributes have been removed from the bulk register payload**  
* version

### Change in the response    
**Removed**     
**The deprecated response has been removed from the bulk registration response:**.  
```json
{
    "message": "User registered successfully with their wallet addresses",
    "data": {
        "users": [
            {
                "id": "3838372657",
                "deviceId": "4B98F665-3752-45F2-935E-C5765D99DB24",
                "masterPubKey": "xpub0555a08716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                "deviceType": "IOS",
                "fcmToken": "dummy",
                "isBlocked": false,
                "pushNotification": true,
                "callSecret": "N6zhNeKnHWCd",
                "phoneNum": null,
                "email": null,
                "isPhoneNumVerified": false,
                "isEmailVerified": false,
                "isEmail2faEnabled": false,
                "isPhone2faEnabled": false,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1765262747561",
                "createdAt": "2025-12-08T07:47:12.397Z",
                "updatedAt": "2025-12-09T06:45:47.475Z",
                "userWalletId": {
                    "id": 354,
                    "masterPubKey": "xpub0555a08716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a08716ad89b588fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "referralCode": "zuof6rtxr54o",
                    "referralExpiryTime": null,
                    "walletType": "AMBASSADOR",
                    "commissionRate": 20,
                    "orgId": null,
                    "createdAt": "2025-10-29T18:50:04.285Z",
                    "updatedAt": "2025-10-30T13:48:54.710Z",
                    "countryId": {
                        "id": 167,
                        "name": "Pakistan",
                        "isoCode2": "pk",
                        "isoCode3": "pak",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/pk.svg",
                        "currencySymbol": "PKR",
                        "phoneCode": "+92",
                        "isEnabled": true,
                        "createdAt": "2025-02-17T17:41:13.874Z",
                        "updatedAt": "2025-12-09T00:00:01.948Z"
                    }
                },
                "walletAddresses": {
                    "evm": "0xfd45742d17eef5fa754364253807989c675b6e17"
                }
            }
        ]
    },
    "status": 200
}
```
**Added**.      
**The removed response has been replaced with the following updated response:**
```json
{
    "message": "User registered successfully with their wallet addresses",
    "data": {
        "user": {
            "id": "3838372657",
            "createdAt": "2025-12-08T07:47:12.397Z",
            "updatedAt": "2025-12-09T06:46:34.135Z",
            "userDeviceId": {
                "id": 1190,
                "callSecret": "lIMH7FKXxdLk",
                "deviceId": "4B98F665-3752-45F2-935E-C5765D99DB24",
                "deviceType": "IOS",
                "fcmToken": "dummy",
                "isBlocked": false,
                "pushNotification": true,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1764834416654",
                "createdAt": "2025-12-08T07:42:20.998Z",
                "updatedAt": "2025-12-08T07:42:20.998Z",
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
                        "createdAt": "2025-02-17T17:41:13.874Z",
                        "updatedAt": "2025-12-09T00:00:01.948Z"
                    },
                    "accountId": "P07sxmcWAkHd",
                    "referralCode": "9citmviidwxi",
                    "id": 3880,
                    "referralType": "SIMPLE",
                    "lastActiveTimestamp": "1765181678469",
                    "createdAt": "2025-12-09T06:46:34.135Z",
                    "updatedAt": "2025-12-09T06:46:34.135Z"
                }
            },
            "userWalletId": [
                {
                    "id": 354,
                    "masterPubKey": "xpub0555a08716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a08716ad89b588fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "createdAt": "2025-10-29T18:50:04.285Z",
                    "updatedAt": "2025-10-30T13:48:54.710Z",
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