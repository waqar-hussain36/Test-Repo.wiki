**Changelog — Removal of Deprecated Code (Module-Wise)**

All deprecated and unused code segments have been identified and removed to improve project maintainability, reduce technical debt, and ensure cleaner, more efficient future development. This update includes the removal of outdated methods, unused modules, and legacy logic that is no longer required.  

# 12-12-2025.  
## User.  
### User Registration.  
 
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/user/bulk/register`.       
**Method:** POST        
**API:** `{{baseUrl}}/user/register`.   

### Bulk User Register     
This endpoint is used to register users in bulk with addresses.         

**Method:** POST   
**API:** `{{baseUrl}}/user/bulk/register`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the bulk register payload**  
* version

**Always returns the latest response:**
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

**The API response format has not been modified**.   

### Notification Toggle.                

**Method:** PUT   
**API:** `{{baseUrl}}/user/toggleNotification`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response:**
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

**Always returns the latest response:**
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

**Always returns the latest response:**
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

**Always returns the latest response:**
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

## Admin.  
### List Ambassador Requests.                

**Method:** GET   
**API:** `{{baseUrl}}/admin/ambassador/request`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response:**
```json
{
    "message": "Ambassador requests listed",
    "data": {
        "ambReqs": [
            {
                "id": 49,
                "fullName": "waqar",
                "email": "waqar@gmail.com",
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
                "personalValuesConnection": "Hhhhhhh hhhhhhhhh",
                "ambassadorRecognition": [
                    "exclusive_rewards"
                ],
                "requiredSupport": "Hhhhs jsssss hd",
                "status": "PENDING",
                "commissionRate": null,
                "adminNote": null,
                "createdAt": "2025-12-11T00:44:23.344Z",
                "updatedAt": "2025-12-11T00:44:23.344Z",
                "userAccountId": {
                    "id": 3889,
                    "referralCode": "jynm75abvigf",
                    "referralExpiryTime": null,
                    "referralType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": 1,
                    "createdAt": "2025-12-11T00:43:59.644Z",
                    "updatedAt": "2025-12-11T00:43:59.644Z"
                },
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

### Update Ambassador Request.                

**Method:** PUT   
**API:** `{{baseUrl}}/admin/ambassador/request`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response:**
```json
{
    "message": "Ambassador request updated",
    "data": {
        "ambReq": {
            "id": 49,
            "fullName": "waqar",
            "email": "awaqar@gmail.com",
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
            "personalValuesConnection": "Hhhhhhh hhhhhhhhh",
            "ambassadorRecognition": [
                "exclusive_rewards"
            ],
            "requiredSupport": "Hhhhs jsssss hd",
            "status": "APPROVED",
            "commissionRate": 20,
            "adminNote": "approve with custom note",
            "createdAt": "2025-12-11T00:44:23.344Z",
            "updatedAt": "2025-12-11T00:44:23.344Z",
            "userAccountId": {
                "id": 3889,
                "referralCode": "jynm75abvigf",
                "referralExpiryTime": null,
                "referralType": "AMBASSADOR",
                "commissionRate": 20,
                "orgId": 1,
                "createdAt": "2025-12-11T00:43:59.644Z",
                "updatedAt": "2025-12-11T00:43:59.644Z"
            },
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
    },
    "status": 200
}
```

### List User Wallets.     
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/user/accounts`.      
**Method:** GET        
**API:** `{{baseUrl}}/admin/user/wallets`.   // Removed          

### Mark Referral As Ambassador.     
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/account/ambassador`.      
**Method:** PUT        
**API:** `{{baseUrl}}/admin/wallet/ambassador`.  // Removed    

### Get Active Users.     
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/active/users/account`.      
**Method:** GET        
**API:** `{{baseUrl}}/admin/active/users`.  // Removed        

  
## User Token.      

### Enable Token.                

**Method:** POST   
**API:** `{{baseUrl}}/user/token/enable`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.   

### Enable Bulk Token.                

**Method:** POST   
**API:** `{{baseUrl}}/user/token/bulk/enable`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.


### Disable Token.                

**Method:** PUT   
**API:** `{{baseUrl}}/user/token/disable`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.      

### Toggle Favorite Token.                

**Method:** PUT   
**API:** `{{baseUrl}}/user/token/favourite`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.     

### Get User Enabled Tokens.                

**Method:** GET   
**API:** `{{baseUrl}}/user/token`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* walletAddress
* walletAddresses
* callSecret from the walletsInfo array of objects  

**Always returns the latest response:**. 
```json
{
    "message": "User enabled tokens grouped by wallets",
    "data": {
        "allWalletsWorthInUsd": 17223.30464,
        "userWalletsTokens": [
            {
                "walletInfo": {
                    "evm": "0xfd45742d17eef5fa754364253807989c675b6e17"
                },
                "totalWorthInUsd": 17223.30464,
                "userEnabledTokens": [
                    {
                        "id": 133,
                        "name": "USD COIN",
                        "symbol": "USDC",
                        "unit": null,
                        "blockChain": 966,
                        "chainId": 80002,
                        "ercType": null,
                        "decimals": 18,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "address": "0x559abc72c6f18eea58a8e963e483c921c47d39d3",
                        "isNativeToken": false,
                        "isEnabled": true,
                        "isCommodityToken": false,
                        "isStableToken": true,
                        "isDefaultEnabled": false,
                        "isMoonPayEnabled": false,
                        "shariahTokenId": 178,
                        "disableDate": null,
                        "enabledForReloadly": true,
                        "enabledForMpower": false,
                        "isEnabledForMrhbStore": false,
                        "changeNowSupported": false,
                        "enabledForScreening": false,
                        "screeningDiscount": 0,
                        "tokenType": "SYSTEM",
                        "createdAt": "2022-07-04T13:18:04.61",
                        "updatedAt": "2025-09-08T00:00:15.898",
                        "graph": [
                            "0.9997342266931285",
                            "0.9997342266931285",
                            "0.9997342266931285",
                            "0.9997342266931285",
                            "0.9997342266931285",
                            "0.9997342266931285",
                            "0.9997342266931285"
                        ],
                        "historicalPrices24h": [
                            [
                                1765365180008,
                                "0.9997342266931285"
                            ],
                            ......................
                        ],
                        "price": 0.9997342266931285,
                        "percentChange24h": -0.00739199,
                        "bal": "7754.787159999999999488",
                        "balance": 7754.78715999,
                        "usdValue": 7752.6933674668
                    },
                    .........................
                 ]
             },
             ...................
        ]
    },
    "status": 200
}
```

### Get User Custom Tokens.                

**Method:** GET   
**API:** `{{baseUrl}}/user/token/custom`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* walletAddresses 

**The API response format has not been modified**.      


## Supported Token.      

### Get System Supported Tokens.                

**Method:** GET   
**API:** `{{baseUrl}}/supported/tokens`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* blockChain
* enabledForReloadly
* enabledForMpower
* version

**The API response format has not been modified**.  

## Supported Addresses.  
### Add Public Addresses.  
 
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/user/bulk/register`.       
**Method:** POST        
**API:** `{{baseUrl}}/supported/addresses/add`.    // Removed

### Get NFTs.                

**Method:** GET   
**API:** `{{baseUrl}}/supported/addresses/nfts`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* walletAddresses
* address


## Transaction History.    
### Insert Btc Transaction History.  
 
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/transaction/history/bulk/insert`.        
**Method:** POST        
**API:** `{{baseUrl}}/transaction/history/btc/insert`. 

### Insert Transaction History.  
 
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/transaction/history/bulk/insert`.        
**Method:** POST        
**API:** `{{baseUrl}}/transaction/history/insert`.

### Get Transaction History.                

**Method:** PUT   
**API:** `{{baseUrl}}/transaction/history`.  
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* tokenAddress
* walletAddress
* contactAddresses

**The API response format has not been modified**.   

## Notifications.         

### Get Notifications.                

**Method:** GET   
**API:** `{{baseUrl}}/notifications`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.   

### Update Notification.                

**Method:** PUT   
**API:** `{{baseUrl}}/notifications`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response:**.  
```json
{
    "message": "Notifications status updated successfully",
    "data": {
        "notifications": [
            {
                "id": 1131804,
                "title": "send again to see long links",
                "content": "Sending to test long links",
                "notificationHash": "b112164a2cba5c2b0bf255bf4bd7e1fb5369581ce6d2d3d6fd154ffd7b0d45d3",
                "isRead": true,
                "scope": "Global",
                "masterPubKey": null,
                "userDeviceIds": [
                    934,
                    935
                ],
                "rawContent": "<p>Sending to test long links</p><p><a target=\"_blank\" rel=\"noopener noreferrer\" href=\"https://staging.d7uuv6n2949a7.amplifyapp.com/dashboard/marketing/notifications\">https://staging.d7uuv6n2949a7.amplifyapp.com/dashboard/marketing/notifications</a></p>",
                "createdAt": "2025-12-10T03:36:26.076Z",
                "updatedAt": "2025-12-11T07:55:50.868Z"
            }
        ]
    },
    "status": 200
}
```

## Swap.      

### Get Transaction Data.                

**Method:** GET   
**API:** `{{baseUrl}}/swap/transactions`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* payload

**The API response format has not been modified**.    

## Coinformance.      

### Update Portfolio.                

**Method:** PUT   
**API:** `{{baseUrl}}/coinformance/portfolios/update`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.    

### Delete Portfolio.                

**Method:** DELETE   
**API:** `{{baseUrl}}/coinformance/portfolios/delete`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.    

### Get All Portfolios.                

**Method:** GET   
**API:** `{{baseUrl}}/coinformance/portfolios/all`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.    

### Portfolio Trades.                

**Method:** GET   
**API:** `{{baseUrl}}/coinformance/portfolios/trades`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.    

### Portfolio API.                

**Method:** POST   
**API:** `{{baseUrl}}/coinformance/portfolios/api`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.    

### Portfolio Pay txs.                

**Method:** POST   
**API:** `{{baseUrl}}/coinformance/portfolios/pay/txs`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

### Portfolio Pay.                

**Method:** POST   
**API:** `{{baseUrl}}/coinformance/portfolios/pay`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

### Portfolio Pay Done.                

**Method:** POST   
**API:** `{{baseUrl}}/coinformance/portfolios/pay/done`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

## Revenue APIs For User.      

### Get wallet earning history.                

**Method:** GET   
**API:** `{{baseUrl}}/revenue/earning/history`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* userWalletId and replaced with **userAccountId**

**Always returns the latest response:**.   
```json
{
    "message": "Success",
    "data": {
        "userAccountId": {
            "id": 3823,
            "referralCode": "dlkx4ezxjvrn",
            "referralExpiryTime": null,
            "referralType": "SIMPLE",
            "commissionRate": 10,
            "orgId": null,
            "lastActiveTimestamp": "1764229090180",
            "createdAt": "2025-12-02T02:21:09.345Z",
            "updatedAt": "2025-12-11T03:01:15.405Z"
        },
        "earningHistory": [
            {
                "id": 320,
                "amount": "0",
                "balanceStatus": "Earned",
                "conversionRate": 1,
                "usdAmount": 0,
                "createdAt": "2025-12-01T01:53:00.328Z",
                "updatedAt": "2025-12-09T09:19:24.345Z",
                "supportedTokenId": {
                    "id": 461,
                    "name": "tether usdt",
                    "symbol": "usdt",
                    "unit": null,
                    "blockChain": 20000714,
                    "decimals": 18,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                    "address": "0xccf333f913cc3de37b05de0087489907265ef524"
                }
            }
        ]
    },
    "status": 200
}
``` 

### Earning Withdrawal Request.                

**Method:** POST   
**API:** `{{baseUrl}}/revenue/earning/withdrawal/request`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**The API response format has not been modified**.      

### Get Referral Leaderboard.                

**Method:** GET   
**API:** `{{baseUrl}}/revenue/leaderboard`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version

**Always returns the latest response:**.   
```json
{
    "message": "Referral leaderboard",
    "data": {
        "month": "2025-12",
        "simpleReferrals": [
            {
                "userAccountId": "36***686",
                "totalEarningsUSD": 4.5,
                "totalEarningsByToken": [
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "4.501",
                        "amountUSD": 4.5
                    }
                ],
                "referredUsersCount": 1
            },
            {
                "userAccountId": "38***823",
                "totalEarningsUSD": 0,
                "totalEarningsByToken": [
                    {
                        "tokenId": 170,
                        "tokenName": "btc",
                        "tokenSymbol": "btc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1.png",
                        "amount": "0",
                        "amountUSD": 0
                    },
                    {
                        "tokenId": 461,
                        "tokenName": "tether usdt",
                        "tokenSymbol": "usdt",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                        "amount": "0",
                        "amountUSD": 0
                    }
                ],
                "referredUsersCount": 0
            }
        ],
        "ambassadors": []
    },
    "status": 200
}
```   

## Revenue APIs For Admin.      

### List Revenue Entries.                

**Method:** GET   
**API:** `{{baseUrl}}/admin/revenue/list`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* userWalletId and replaced with **userAccountId**

**Always returns the latest response:**.   
```json
{
    "message": "Success",
    "data": {
        "totalCount": 306,
        "revenues": [
            {
                "id": 430,
                "walletAddress": "0xfd45742d17eef5fa754364253807989c675b6e17",
                "revenueUSD": 0,
                "revenueInToken": "0",
                "tokenPrice": "1",
                "revenueModule": "MRHB STORE",
                "txHash": "0xd3d4fe96b65c5ed31b9858cbc3854f85d775859c068697bd6bea09d5542b5ead",
                "syncedWithEarning": true,
                "createdAt": "2025-12-02T01:08:15.146Z",
                "updatedAt": "2025-12-02T02:45:22.406Z",
                "userAccountId": {
                    "id": "37***729",
                    "commissionRate": 10,
                    "orgId": null,
                    "referralCode": "s3f9amwhyga8",
                    "referralType": "SIMPLE"
                },
                "swapRevenueId": null,
                "storeOrderId": {
                    "id": 8594,
                    "blockChain": 20000714
                },
                "supportedTokenId": {
                    "id": 461,
                    "name": "tether usdt",
                    "symbol": "usdt",
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                    "blockChain": 20000714,
                    "address": "0xccf333f913cc3de37b05de0087489907265ef524"
                }
            }
        ]
    },
    "status": 200
}
``` 

### Get Revenue Statistics.                

**Method:** GET   
**API:** `{{baseUrl}}/admin/revenue/stats`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* userWalletId and replaced with **userAccountId**

**Always returns the latest response:**.   
```json
{
    "message": "Success",
    "data": {
        "overall": {
            "totalGeneratedRevenueUSD": 7031.069000000002,
            "totalReferralRevenueUSD": 1734.2621496767722,
            "totalSubOrgRevenueUSD": 0.5625,
            "mrhbRevenueUSD": 5296.24435032323
        },
        "byToken": [
            {
                "tokenId": 461,
                "tokenName": "tether usdt",
                "tokenSymbol": "usdt",
                "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "blockChain": "20000714",
                "tokenAddress": "0xccf333f913cc3de37b05de0087489907265ef524",
                "totalGeneratedRevenue": {
                    "amount": "3151.03520936",
                    "amountUSD": 3151.7089999919044
                },
                "totalReferralRevenue": {
                    "amount": "624.750737128",
                    "amountUSD": 624.9201499985883
                },
                "totalSubOrgRevenue": {
                    "amount": "0",
                    "amountUSD": 0
                },
                "mrhbRevenue": {
                    "amount": "2526.284472232",
                    "amountUSD": 2526.788849993316
                }
            },
            .......................
        ],
        "byModule": [
            {
                "revenueModule": "MRHB STORE",
                "totalGeneratedRevenueUSD": 6273.039000000002,
                "totalReferralRevenueUSD": 1534.0591496767722,
                "totalSubOrgRevenueUSD": 0.5625,
                "mrhbRevenueUSD": 4738.41735032323
            },
            ....................
        ]
    },
    "status": 200
}
``` 

### List Withdrawal Requests.                

**Method:** GET   
**API:** `{{baseUrl}}/admin/revenue/withdrawal/requests`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* userWalletId and replaced with **userAccountId**

**Always returns the latest response:**.   
```json
{
    "message": "Success",
    "data": {
        "total": 3,
        "withdrawalRequests": [
            {
                "id": 52,
                "payoutAmountUSD": 11,
                "payoutTokenAmount": "11",
                "status": "COMPLETED",
                "payoutTxHash": "0xb2a951133e46b95bede945708776fd4afda78875631c56c0e437cf08b702c3b5",
                "walletAddress": "0xcd567c7f896cd2d80d51a496f3aac9a817ed13a9",
                "remarks": "Irrelevant withdrawal wallet address",
                "manualReview": true,
                "failedReason": null,
                "createdAt": "2025-12-01T00:35:37.771Z",
                "updatedAt": "2025-12-02T02:45:42.248Z",
                "earningBalances": [
                    {
                        "id": 318,
                        "referralCommission": 10,
                        "amount": "10",
                        "balanceStatus": "Withdrawn",
                        "conversionRate": 1.1,
                        "usdAmount": 11,
                        "convertedAt": "2025-12-01T00:35:09.599Z",
                        "createdAt": "2025-12-01T00:33:00.234Z",
                        "supportedTokenId": {
                            "id": 217,
                            "name": "usd coin",
                            "symbol": "usdc",
                            "unit": null,
                            "blockChain": 501,
                            "decimals": 6,
                            "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                            "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr",
                            "chainId": 103
                        },
                        "revenueId": {
                            "id": 415,
                            "walletAddress": "98bEa6H6LKAntkwp14h5b2G3XaW2cUU9fppehKEGemGb",
                            "revenueUSD": 100,
                            "revenueInToken": "100",
                            "tokenPrice": "1",
                            "revenueModule": "MRHB STORE",
                            "createdAt": "2025-12-01T00:32:56.043Z",
                            "txHash": "2HMJaq5r1uE7sN1STuhonJwAyC3ViNcoqjH2XvTwDG1H4iNgYgNsEDPEfb7foMzFHJ9xoNJuo2SECY9JyfqxY7Zn",
                            "syncedWithEarning": true
                        },
                        "treasuryConversionId": {
                            "id": 32,
                            "tokenAmount": null,
                            "usdAmount": 11,
                            "conversionRate": 1.1,
                            "createdAt": "2025-12-01T00:35:09.587Z",
                            "tokenId": {
                                "id": 217,
                                "name": "usd coin",
                                "symbol": "usdc",
                                "unit": null,
                                "blockChain": 501,
                                "decimals": 6,
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                                "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr",
                                "chainId": 103
                            }
                        }
                    },
                    ..............................
                ],
                "payoutTokenId": {
                    "id": 461,
                    "name": "tether usdt",
                    "symbol": "usdt",
                    "unit": null,
                    "blockChain": 20000714,
                    "decimals": 18,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                    "address": "0xccf333f913cc3de37b05de0087489907265ef524",
                    "chainId": 97
                },
                "userAccountId": {
                    "id": 3686,
                    "referralCode": "cptgc9jegh9c",
                    "referralExpiryTime": "1796196512639",
                    "referralType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": null,
                    "createdAt": "2025-12-02T02:21:08.786Z"
                }
            }
        ]
    },
    "status": 200
}
``` 


## Sub-Organizations.     
### Get Sub-Organizations User Wallets.    
              
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/sub/orgs/user/accounts`   
**Method:** GET   
**API:** `{{baseUrl}}/sub/orgs/user/wallets`.   // removed.        

### Get Sub-Organization Revenue List.    
                
**Method:** GET   
**API:** `{{baseUrl}}/sub/orgs/revenue`.   // removed. 

**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* version
* userWalletId

**Always returns the latest response:**
```json
 {
    "message": "Success",
    "data": {
        "totalEarnedRevenue": 0.5625,
        "total": 61,
        "revenues": [
            {
                "amount": "0.5625",
                "referralCommission": 10,
                "commission": 50,
                "balanceStatus": "Earned",
                "createdAt": "2025-08-18T06:33:59.674Z",
                "userAccountId": 748,
                "token": {
                    "id": 217,
                    "name": "usd coin",
                    "symbol": "usdc",
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                    "decimals": 6,
                    "blockChain": "501",
                    "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJrrrrr"
                },
                "revenue": {
                    "walletAddress": "F5D6gtmZ5ApRTRVKycj5HcQAjR4dv7EoXViwQGNCerNV",
                    "revenueUSD": 1.25,
                    "revenueInToken": "1.25",
                    "tokenPrice": "1",
                    "revenueModule": "MRHB STORE",
                    "createdAt": "2025-08-13T00:58:05.189Z"
                }
            }
        ]
    },
    "status": 200
}
```

### Get Sub-Organization Earnings Graph Data.    
                
**Method:** GET   
**API:** `{{baseUrl}}/sub/orgs/earnings/graph`.   // removed. 

**Removed**.    
**Following deprecated attributes have been removed from the payload**  
* userWalletId

**The API response format has not been modified**. 



## MRHB-Store APIs For User.     
### Get Supported Countries.    
              
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/geo/countries`. 
**Method:** GET   
**API:** `{{baseUrl}}/mrhb/store/countries`.   // removed.    
  
### Get Supported Regions.    
              
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/geo/regions`. 
**Method:** GET   
**API:** `{{baseUrl}}/mrhb/store/regions`.   // removed.  

### Get Esim Orders History.                  

**Method:** GET   
**API:** `{{baseUrl}}/store/esim/order`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**  
* masterPubKey 

### Get Gift Card Orders History.                  

**Method:** GET   
**API:** `{{baseUrl}}/store/gift/card/order`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**  
* masterPubKey  

### Get Operator Orders History.                  

**Method:** GET   
**API:** `{{baseUrl}}/store/operator/order`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**  
* masterPubKey 

### Get Order Transactions.                  

**Method:** GET   
**API:** `{{baseUrl}}/mrhb/store/order`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**  
* masterPubKey
  
## MRHB-Store APIs For Admin.     
### Get Supported Countries.    
              
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/geo/countries`. 
**Method:** GET   
**API:** `{{baseUrl}}/admin/store/country`.     // removed.    
  
### Get Supported Regions.    
              
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/geo/regions`. 
**Method:** GET   
**API:** `{{baseUrl}}/admin/store/region`.     // removed.  

### Enable/Disable Country.    
              
**Removed**.     
This endpoint was deprecated and is not further available. Please use the alternative endpoint: `{{baseUrl}}/admin/geo/country/enable/toggle`.   
 
**Method:** PUT   
**API:** `{{baseUrl}}/admin/store/country/toggle`.     // removed.  

### Get Order Transactions.                  

**Method:** GET   
**API:** `{{baseUrl}}/admin/store/order`.   
  
**Removed**.    
**Following deprecated attributes have been removed from the response, all other fields remain unchanged.**  
* masterPubKey


## Esim APIs For User.     
### Get Esim Supported Countries.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/esim/countries`.   // removed.         
  
### Get Esim Supported Regions.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** GET   
**API:** `{{baseUrl}}/esim/regions`.   // removed.  

### Get Esim Packages.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** GET   
**API:** `{{baseUrl}}/esim/packages`.   // removed.  

### Get Esim Orders History.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** GET   
**API:** `{{baseUrl}}/esim/orders/history`.   // removed. 

### Place a Pre-Order for Esim.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** POST   
**API:** `{{baseUrl}}/esim/purchase/package`.   // removed. 

### Update Order Payment Info.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** PUT   
**API:** `{{baseUrl}}/esim/order/update`.   // removed. 

### Update Pre-Order Request.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** PUT   
**API:** `{{baseUrl}}/esim/preorder`.   // removed. 

### Check Device Compatibility.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** GET        
**API:** `{{baseUrl}}/esim/device/compatible`.   // removed. 

### Get Esim Supported Networks.    
              
**Removed**.     
This endpoint was deprecated and is not further available.        
**Method:** GET   
**API:** `{{baseUrl}}/esim/network/coverage`.   // removed. 

## Esim APIs For Admin.     
### Get Esim Supported Countries.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/esim/countries`.   // removed.         

### Get Esim Supported Regions.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/esim/regions`.   // removed.  

### Get Esim Packages.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/esim/packages`.   // removed.  

### Get Esims.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/esim/esims`.   // removed.  

### Get Esim Orders History.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/esim/orders`.   // removed.  

### Country Enable/Disable Toggle.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/country/enable/toggle`.   // removed.     

### Update Esim Package.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/package`.   // removed.  

### Resolve Esim Orders.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/resolve/order`.   // removed.  

### Set Refund Hash for Esim Orders.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/sahal/refund`.   // removed.  

### Refresh Glosim Countries.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/countries`.   // removed.  

### Refresh Glosim Regions.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/regions`.   // removed.  

### Refresh Glosim Local Packages.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/local/packages`.   // removed.  

### Refresh Glosim Global Packages.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/global/packages`.   // removed.  

### Refresh Glosim Regional Packages.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/refresh/glosim/regional/packages`.   // removed.  

### Retry Order.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/esim/retry/order`.   // removed.  

### Miniapp Refund.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/admin/esim/miniapp/refund`.   // removed.  


## Reloadly APIs For User.     
### Get Receiver Wallets.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/reloadly/receiver/wallets`.   // removed.         

### Get Countries.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/countries`.   // removed.         
  
### Get Order Transactions.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/reloadly/order/txs`.   // removed.         

### Get Reloadly Products.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/products`.   // removed.         
  
### Get Reloadly Operators.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/operators`.   // removed.         
  
### Redeem Gift Card.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/gift/redeem`.   // removed.         

### Place Order.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/place/order`.   // removed.         
  
### Place a Pre-Order for Airtime or Gift Cards.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/request/order`.   // removed.         
  
### Update Sahal Order Payment Info.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/reloadly/order/update`.   // removed.         
  
### Update Pre-Order Request.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/reloadly/preorder`.   // removed.         
  
### Validate Phone Number.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/validate/phone/number`.   // removed.         
  
### Reloadly Webhook to Update Order Status.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/reloadly/order/webhook`.   // removed.         
  
### Get Product Categories for Gift Cards.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/reloadly/product/categories`.   // removed.         
  
## Reloadly APIs For Admin.     
### Get Reloadly Products.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/reloadly/products`.   // removed.         

### Get Reloadly Operators.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/reloadly/operators`.   // removed.         

### Get Reloadly orders.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/reloadly/orders`.   // removed.         

### Update Reloadly Products.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/product`.   // removed.         

### Update Reloadly Operator.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/operator`.   // removed.         

### Resolve Reloadly Orders.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/resolve/order`.   // removed.         

### Set Refund Hash for Reloadly Orders.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/refund`.   // removed.         

### Refresh Reloadly Products.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/refresh/products`.   // removed.         

### Refresh Reloadly Operators.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/refresh/operators`.   // removed.         

### Refresh Reloadly Countries.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/refresh/countries`.   // removed.         

### Items Enable/Disable Toggle.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/resouces/enable/toggle`.   // removed.         

### Get Refund Contracts.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/reloadly/refund/contract`.   // removed.         

### Retry Order.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** PUT   
**API:** `{{baseUrl}}/admin/reloadly/retry/order`.   // removed.         

### Miniapp Refund.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/admin/reloadly/miniapp/refund`.   // removed.         

### Get Product Categories for Gift Cards.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/reloadly/product/categories`.   // removed.         

### Redeem Gift Card.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** GET   
**API:** `{{baseUrl}}/admin/reloadly/gift/redeem`.   // removed.         


## Gate APIs For User.     
### Gate Order Status.    
              
**Removed**.     
This endpoint was deprecated and is not further available.      
**Method:** POST   
**API:** `{{baseUrl}}/mpower/gate/order/status`.   // removed. 
