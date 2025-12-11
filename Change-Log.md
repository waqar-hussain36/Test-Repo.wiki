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
```json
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

**Method:** POST   
**API:** `{{baseUrl}}/user/logout`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* walletAddresses

### Notification Toggle.                

**Method:** PUT   
**API:** `{{baseUrl}}/user/toggleNotification`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response Response:**
```json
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

### Submit Ambassador Request.                

**Method:** POST   
**API:** `{{baseUrl}}/user/ambassador/request`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response Response:**
```json
{
    "message": "Ambassador request submitted",
    "data": {
        "ambReq": {
            "fullName": "maha",
            "email": "a@gamilc.com",
            "walletAddress": "0x43e76d71d64c25692f02659d5808edd5f7b678cd",
            "countryId": {
                "id": 137,
                "name": "Jordan",
                "isoCode2": "jo",
                "isoCode3": "jor",
                "flagUrl": "https://s3.amazonaws.com/rld-flags/jo.svg",
                "currencySymbol": "JOD",
                "phoneCode": "+962",
                "isEnabled": true,
                "createdAt": "2025-02-17T12:41:04.893Z",
                "updatedAt": "2025-12-10T19:00:06.228Z"
            },
            "ambassadorReason": "referral more user and earn",
            "ambassadorExperience": "No",
            "communityExperience": "No community experience",
            "totalAudience": 230000000,
            "avgEngagementRate": "77%",
            "audienceTopCountries": [
                {
                    "id": 137,
                    "name": "Jordan",
                    "isoCode2": "jo",
                    "isoCode3": "jor",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/jo.svg",
                    "currencySymbol": "JOD",
                    "phoneCode": "+962",
                    "isEnabled": true,
                    "createdAt": "2025-02-17T12:41:04.893Z",
                    "updatedAt": "2025-12-10T19:00:06.228Z"
                }
            ],
            "socialLinks": {
                "telegram": "Http://user.com"
            },
            "availabilityPerWeek": "more_than_10",
            "interestedActivities": [
                "content_creation",
                "community_building",
                "translation"
            ],
            "personalValuesConnection": "Hhhhhhh hhhhhhhhh",
            "ambassadorRecognition": [
                "exclusive_rewards"
            ],
            "requiredSupport": "Hhhhs jsssss hd",
            "userAccountId": {
                "id": 3889,
                "referralCode": "jynm75abvigf",
                "referralExpiryTime": null,
                "referralType": "SIMPLE",
                "commissionRate": 10,
                "orgId": 1,
                "lastActiveTimestamp": "1765431841789",
                "createdAt": "2025-12-11T00:43:59.644Z",
                "updatedAt": "2025-12-11T00:43:59.644Z"
            },
            "id": 49,
            "status": "PENDING",
            "createdAt": "2025-12-11T00:44:23.344Z",
            "updatedAt": "2025-12-11T00:44:23.344Z"
        }
    },
    "status": 200
}
```

### Get Ambassador Request.                

**Method:** GET   
**API:** `{{baseUrl}}/user/ambassador/request`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response Response:**
```json
{
    "message": "Ambassador requests listed",
    "data": {
        "userAccountId": {
            "id": 3624,
            "referralCode": "i3fw0luzlr8i",
            "referralExpiryTime": null,
            "referralType": "SIMPLE",
            "commissionRate": 10,
            "orgId": null,
            "lastActiveTimestamp": "1764827842988",
            "createdAt": "2025-12-02T00:28:22.768Z",
            "updatedAt": "2025-12-10T02:10:41.335Z"
        },
        "ambReqs": [
            {
                "id": 48,
                "fullName": "waqar",
                "email": "waqar@yopmail.com",
                "walletAddress": "0x43e76d71d64c25692f02659d5808edd5f7b678cd",
                "ambassadorReason": "referral more user and earn",
                "ambassadorExperience": "No",
                "communityExperience": "No community experience",
                "totalAudience": 230000000,
                "avgEngagementRate": "77%",
                "audienceTopCountries": [
                    137
                ],
                "socialLinks": {
                    "telegram": "Http://user.com"
                },
                "availabilityPerWeek": "more_than_10",
                "interestedActivities": [
                    "content_creation",
                    "community_building",
                    "translation"
                ],
                "personalValuesConnection": "personal values connection",
                "ambassadorRecognition": [
                    "exclusive_rewards"
                ],
                "requiredSupport": "Hhhhs jsssss hd",
                "status": "PENDING",
                "commissionRate": null,
                "adminNote": null,
                "createdAt": "2025-12-02T00:57:03.631Z",
                "updatedAt": "2025-12-02T00:57:03.631Z",
                "countryId": {
                    "id": 137,
                    "name": "Jordan",
                    "isoCode2": "jo",
                    "isoCode3": "jor",
                    "flagUrl": "https://s3.amazonaws.com/rld-flags/jo.svg",
                    "currencySymbol": "JOD",
                    "phoneCode": "+962",
                    "isEnabled": true,
                    "createdAt": "2025-02-17T12:41:04.893Z",
                    "updatedAt": "2025-12-10T19:00:06.228Z"
                }
            }
        ]
    },
    "status": 200
}
```

### Get Referral Stats.                

**Method:** GET   
**API:** `{{baseUrl}}/user/referral/stats`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response Response:**
```json
{
    "message": "Referral stats",
    "data": {
        "referralType": "SIMPLE",
        "referralCode": "ngrhqhnrnmnq",
        "allowAmbReq": true,
        "earningSummary": {
            "totalEarnedUSD": 395.2665458384976,
            "totalWithdrawnUSD": 0,
            "totalInProcessWithdrawalUSD": 241.96634064773008,
            "withdrawableUSD": 153.30020519076754,
            "pendingConversionsByToken": []
        },
        "referredUsers": {
            "total": 8,
            "users": [
                {
                    "userAccountId": "38***803",
                    "createdAt": "2025-12-02T02:21:09.345Z"
                },
                ..............
            ]
        }
    },
    "status": 200
}
```

