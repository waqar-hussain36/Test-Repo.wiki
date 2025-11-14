We are introducing **accountId** for users to consolidate all wallet-related data, such as portfolios, at a single place. To support this, we have updated some existing backend APIs and created new ones, reducing the need for multiple API calls for the same process. With this enhancement, user registration along with wallet and address creation can now be achieved through a single API.   

## User. 
### Register User. 
This endpoint is deprecated and will be removed once the frontend has fully migrated to the `{{baseUrl}}/user/bulk/register` endpoint for registering users with addresses.    

**API:** {{baseUrl}}/user/register.  
**Method:** POST.  

**Payload:** 
```
{
    deviceId: string // required
    masterPubKey: string // required
    legacyMasterPubKey: string // optional
    deviceType: string // required
    userApp: enum // optional and possible enum values are(SAHAL,GATE)
    socialLoginId: number // optional
    referralCode: string // optional
    fcmToken: string // optional
    countryId: number // optional
}
```

**Response:** 
```json
{
    "message": "Success",
    "data": {
        "deviceId": "sjbc65y6hb",
        "masterPubKey": "02d8312c32322157cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
        "legacyMasterPubKey": "02d83c232512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
        "deviceType": "ANDROID",
        "fcmToken": "fnQYyUunRziJfH0jcWWREf:APA91bG2eDD2A9mRYuzdgpMjQONVa6WrWXbuh-Nl5fhVV1AQVQUXHTW7jfK1pWGfEirKeZkUIy7mMe4Gp0NpDFMCE3S_atj4LwqwGBxKaSQYVXb2HDSC12g",
        "countryId": 137,
        "callSecret": "VtLq414oWZsT",
        "userWalletId": {
            "masterPubKey": "02d8312c32322157cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
            "legacyMasterPubKey": "02d83c232512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
            "commissionRate": 10,
            "referredBy": {
                "id": 203049,
                "masterPubKey": "02d8312c323221512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
                "legacyMasterPubKey": "02d83c232321512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
                "referralCode": "iqqn7rrbgfwh",
                "referralExpiryTime": null,
                "walletType": "SIMPLE",
                "commissionRate": 10,
                "orgId": null,
                "createdAt": "2025-11-04T13:09:05.546Z",
                "updatedAt": "2025-11-04T13:09:05.546Z"
            },
            "referralExpiryTime": 1793797772533,
            "countryId": {
                "id": 137,
                "name": "Pakistan",
                "isoCode2": "pk",
                "isoCode3": "pak",
                "flagUrl": "https://s3.amazonaws.com/rld-flags/pk.svg",
                "currencySymbol": "PKR",
                "phoneCode": "+92",
                "isEnabled": true,
                "createdAt": "2025-03-28T07:34:51.472Z",
                "updatedAt": "2025-11-04T00:00:02.286Z"
            },
            "referralCode": "4gixwfr4du4v",
            "id": 203050,
            "walletType": "SIMPLE",
            "createdAt": "2025-11-04T13:09:32.535Z",
            "updatedAt": "2025-11-04T13:09:32.535Z"
        },
        "lastActiveTimestamp": "1762261772587",
        "id": "1326297057",
        "isBlocked": false,
        "pushNotification": true,
        "isPhoneNumVerified": false,
        "isEmailVerified": false,
        "isEmail2faEnabled": false,
        "isPhone2faEnabled": false,
        "userApp": "SAHAL",
        "createdAt": "2025-11-04T13:09:32.588Z",
        "updatedAt": "2025-11-04T13:09:32.588Z"
    },
    "status": 200

```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_register)

### Bulk Register User and wallets with addresses. 
Register user along with their corresponding wallet addresses in a single request. Each entry must contain valid user information and an associated wallet address. Upon successful processing, user will be created and linked to their respective wallets.    
`Note:`
* Use the bulk register API only once when a new user is registering.

* If a user already has an accountId (for example, when restoring wallets through a Sahal backup), you must include the accountId in the payload.

* If you do not provide it, a new account will be created, and the user will lose their existing history, portfolios, and other linked data.

* Avoid using the bulk register API as a fallback. Always ensure that accountId is included when you want to associate the user with their existing history.

* If you call the bulk register API without an accountId, a new account will be created and the user’s existing data will not be preserved

* Use this authorized API when creating or importing a new wallet for a user:`{{baseUrl}}/user/bulk/register/wallet`

`Validation and constraints:`
- Request duplication checks:
  - No duplicate `masterPubKey` entries across `usersWalletsInfo`
  - No duplicate wallet addresses across items
  - Each item must include at least one wallet address
- Addresses are normalized/validated per chain

**API:** {{baseUrl}}/user/bulk/register.  
**Method:** POST.  

**Payload:** 
```
{
    deviceId: string // required
    deviceType: string // required
    userApp: enum // optional and possible enum values are(SAHAL,GATE)
    socialLoginId: number // optional
    referralCode: string // optional
    fcmToken: string // optional
    countryId: number // optional
    version: number // Optional. Required to be 2 if you want the user account to be created and returned in the response.
    userAccountId: string // Optional. Used to bind the user to an existing account; otherwise, a new account will be created and linked by default. 
    usersWalletsInfo: [
        {
            masterPubKey: string // required
            legacyMasterPubKey: string // optional
            evm: string // optional
            svm: string // optional
            btc: string // optional
            tvm: string // optional
        },
        .......................
    ]
}
```
**Note:** The old response will be returned when the version parameter is not passed.  
**Deprecated Response:**
```json
{
    "message": "Users registered successfully with their wallet addresses",
    "data": {
        "users": [
            {
                "deviceId": "02f23d8806843",
                "deviceType": "ANDROID",
                "referralCode": "jkvpgvquloy7",
                "fcmToken": "dummy",
                "countryId": 137,
                "callSecret": "BAzKKd09Rfee",
                "userWalletId": {
                    "masterPubKey": "xpub03dd3a0823716adb588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a08337dd1236ad89b8fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "commissionRate": 10,
                    "referredBy": {
                        "id": 203063,
                        "masterPubKey": "xpub0333a0823716adb588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                        "legacyMasterPubKey": "03a083371236ad89b8fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                        "referralCode": "jkvpgvquloy7",
                        "referralExpiryTime": null,
                        "walletType": "SIMPLE",
                        "commissionRate": 10,
                        "orgId": null,
                        "createdAt": "2025-11-04T18:31:49.215Z",
                        "updatedAt": "2025-11-04T18:31:49.215Z"
                    },
                    "referralExpiryTime": 1793817142013,
                    "countryId": {
                        "id": 137,
                        "name": "Pakistan",
                        "isoCode2": "pk",
                        "isoCode3": "pak",
                        "flagUrl": "https://s3.amazonaws.com/rld-flags/pk.svg",
                        "currencySymbol": "PKR",
                        "phoneCode": "+92",
                        "isEnabled": true,
                        "createdAt": "2025-03-28T07:34:51.472Z",
                        "updatedAt": "2025-11-04T00:00:02.286Z"
                    },
                    "referralCode": "gnk0wmgycth3",
                    "id": 203064,
                    "walletType": "SIMPLE",
                    "createdAt": "2025-11-04T18:32:21.904Z",
                    "updatedAt": "2025-11-04T18:32:21.904Z"
                },
                "lastActiveTimestamp": "1762281142017",
                "id": "5372308033",
                "masterPubKey": null,
                "phoneNum": null,
                "email": null,
                "isBlocked": false,
                "pushNotification": true,
                "isPhoneNumVerified": false,
                "isEmailVerified": false,
                "isEmail2faEnabled": false,
                "isPhone2faEnabled": false,
                "userApp": "SAHAL",
                "createdAt": "2025-11-04T18:32:21.904Z",
                "updatedAt": "2025-11-04T18:32:21.904Z",
                "walletAddresses": {
                    "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
                    "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
                    "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH"
                }
            }
        ]
    },
    "status": 200
}
```

**Note:**

* This response will replace the deprecated one, which will be removed after the upcoming minor release.

* Please use version 2 for now to retrieve the latest response format.

* After the minor release, the version parameter will be removed and the latest response format will become the default.    

**Response:**
```json
{
    "message": "User registered successfully with their wallet addresses",
    "data": {
        "user": {
            "id": "9923673548",
            "createdAt": "2025-11-04T23:22:29.731Z",
            "updatedAt": "2025-11-04T23:22:29.731Z",
            "userDeviceId": {
                "deviceId": "02f1rd88t06843",
                "deviceType": "ANDROID",
                "fcmToken": "dummy",
                "userApp": "SAHAL",
                "userAccountId": {
                    "commissionRate": 10,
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
                        "updatedAt": "2025-11-04T19:00:03.500Z"
                    },
                    "accountId": "7gpQWoJ1U3CH",
                    "referralCode": "owrn2olmcgzs",
                    "id": 1003,
                    "referralType": "SIMPLE",
                    "createdAt": "2025-11-04T23:22:29.731Z",
                    "updatedAt": "2025-11-04T23:22:29.731Z"
                },
                "socialLoginId": {
                    "id": 9,
                    "socialId": "1862115887316369408",
                    "displayName": "zaigham_mrhb",
                    "username": "zaigham_mrhb",
                    "email": null,
                    "socialProvider": "Twitter",
                    "createdAt": "2024-11-28T08:39:14.990Z",
                    "updatedAt": "2024-11-28T08:39:14.990Z"
                },
                "callSecret": "QZy3cxScko8V",
                "id": 836,
                "isBlocked": false,
                "pushNotification": true,
                "lastActiveTimestamp": "1762252369281",
                "createdAt": "2025-11-04T23:22:29.731Z",
                "updatedAt": "2025-11-04T23:22:29.731Z"
            },
            "userWalletId": [
                {
                    "id": 403,
                    "masterPubKey": "xpub03dd3at82r371226adb588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a083t37dd1236ad8r922b8fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "createdAt": "2025-11-04T23:22:29.731Z",
                    "updatedAt": "2025-11-04T23:22:29.731Z",
                    "walletAddresses": {
                        "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
                        "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
                        "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH"
                    }
                }
            ]
        }
    },
    "status": 200
}
```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_bulkRegisterUsersWithAddresses)

### Bulk Register wallets with addresses. 
Register multiple wallets (with addresses) against an existing(authorized) user/device. This is optimized for adding new wallets to a device that already has at least one registered wallet.    
  
`Validation and constraints:`
- Request duplication checks:
  - No duplicate `masterPubKey` entries across `usersWalletsInfo`
  - No duplicate wallet addresses across items
  - Each item must include at least one wallet address
- Addresses are normalized/validated per chain.  

**API:** {{baseUrl}}/user/bulk/register/wallet.  
**Method:** POST.  

**Payload:** 
```
{
    usersWalletsInfo: [
        {
        masterPubKey: string // required
        legacyMasterPubKey: string // optional
        evm: string // optional
        svm: string // optional
        btc: string // optional
        tvm: string // optional
        },
        .......................
  ]
}
```

**Response:**. 
```json
{
    "message": "Wallets registered successfully with their wallet addresses",
    "data": {
        "user": {
            "id": "5049461283",
            "createdAt": "2025-11-04T23:25:21.102Z",
            "updatedAt": "2025-11-04T23:25:21.102Z",
            "userDeviceId": {
                "id": 836,
                "callSecret": "QZy3cxScko8V",
                "deviceId": "02f1rd88t06843",
                "deviceType": "ANDROID",
                "fcmToken": "dummy",
                "isBlocked": false,
                "pushNotification": true,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1762252369281",
                "createdAt": "2025-11-04T23:22:29.731Z",
                "updatedAt": "2025-11-04T23:22:29.731Z",
                "userAccountId": {
                    "id": 1003,
                    "accountId": "7gpQWoJ1U3CH",
                    "referralCode": "owrn2olmcgzs",
                    "referralType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": null,
                    "createdAt": "2025-11-04T23:22:29.731Z",
                    "updatedAt": "2025-11-04T23:22:29.731Z",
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
                        "updatedAt": "2025-11-04T19:00:03.500Z"
                    }
                },
                "socialLoginId": {
                    "id": 9,
                    "socialId": "1862115887316369408",
                    "displayName": "zaigham_mrhb",
                    "username": "zaigham_mrhb",
                    "email": null,
                    "socialProvider": "Twitter",
                    "createdAt": "2024-11-28T08:39:14.990Z",
                    "updatedAt": "2024-11-28T08:39:14.990Z"
                }
            },
            "userWalletId": [
                {
                    "id": 400,
                    "masterPubKey": "xpu12b0a08716a11ed1289b588fqwbfd0247920745fe3fd2cf535fecc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a08q71216adqw89b5821811fbfd0790qw75fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "createdAt": "2025-11-04T13:02:22.398Z",
                    "updatedAt": "2025-11-04T13:02:22.398Z",
                    "walletAddresses": {
                        "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
                        "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
                        "btc": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0",
                        "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH"
                    }
                }
            ]
        }
    },
    "status": 200
}
```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_bulkRegisterWalletsWithAddresses). 

## User Token.  

### Enabled User Token
**API:**  
```
{{baseUrl}}/user/token/enable
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Payload:**
```
{
    "walletAddress":"0xcd567c7f896cd2d80d51a496f3aac9a817ed13a9",
    "tokenAddress":"0x000000000dead",
    "blockChain":10000070,
    "version": 2 
}
```

**Response:**
```
{
    "message": "Token enabled successfully",
    "data": {},
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_enableToken)). 

### Disable User Token
**API:**  
```
{{baseUrl}}/user/token/disable
```
**Method:** PUT  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Payload:**
```
{
    "walletAddress":"0xcd567c7f896cd2d80d51a496f3aac9a817ed13a9",
    "tokenAddress":"0x000000000dead",
    "blockChain":10000070,
    "version": 2 
}
```

**Response:**
```
{
    "message": "Token disabled successfully",
    "data": {},
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_disableToken)). 

### Bulk Enable User Tokens
**API:**  
```
{{baseUrl}}/user/token/bulk/enable
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Payload:**
```
{
    "version": 2,
    "tokens":[
        {
            "walletAddress":"0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
            "tokenAddress":"0x1b589fe7f47ac363be70f244ae6d2ced35418f1b",
            "blockChain":60
        }
    ]
}
```

**Response:**
```json
{
    "message": "Success",
    "data": {},
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_enableBulkToken)). 

### User Favourite Token
**API:**  
```
{{baseUrl}}/user/token/bulk/favourite
```
**Method:** PUT  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Payload:**
```
{
    "tokenId":139,
    "walletAddress":"0x7746ccf58c633514cbbe6ca1302c180d1f2e2a5a",
    "blockChain":60,
    "version": 2
}
```

**Response:**
```json
{
    "message": "Success",
    "data": {},
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_favouriteToken)). 

### Get User Enabled Tokens   
**API:**  
```
{{baseUrl}}/user/token
```
**Method:** GET  
**Note:** 
* **Version** will be removed after Minor release.    

* **Version** 4 is added for accountId 

* **walletsInfo** is an attribute that accepts an array of objects, where each object contains wallet addresses along with the corresponding wallet call secret    
* **callSecret **  will be removed in the next release from the **walletsInfo** array of object.  

**Params:**
```
version: number // optional and possible values are(3, 4) 
walletsInfo: [{
  "evm": "0x5B38Da6a701c568545dCfcB03FcB875f56beddC4",
  "btc": "bc1qx4cawtq39z49nkzqut29djeuqclt0aca7y8ru4",
  "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff",
  "callSecret": "2c9c2e3d3c91" // Deprecated and will be removed in the next release, currently required with old version 3 
},....................]
commodityTokens: boolean //optional
onlyFavourite: boolean //optional
blockChain: enum //optional and possible enums are (60,20000714,966,10009000,10000025,10000250,0,10042221,10000070,501,607)
```

**Response With Version 4:**
```json
{
    "message": "User enabled tokens grouped by wallets",
    "data": {
        "allWalletsWorthInUsd": 4043.626,
        "userWalletsTokens": [
            {
                "walletAddresses": {
                    "evm": "0xcd567c7f896cd2d80d51a496f3aac9a817ed13a9",
                    "svm": "F5D6gtmZ5ApRTRVKycj5HcQAjR4dv7EoXViwQGNCerNV",
                    "btc": "tb1qyusn8sf9dqfntxpwzjhtek5u94xcehsq5fpkqf"
                },
                "totalWorthInUsd": 4043.626,
                "userEnabledTokens": [
                    {
                        "id": 189,
                        "name": "ETHEREUM",
                        "symbol": "ETH",
                        "unit": null,
                        "blockChain": 10042221,
                        "chainId": 421614,
                        "ercType": null,
                        "decimals": 18,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1027.png",
                        "address": "0x00000000dead",
                        "isNativeToken": true,
                        "isEnabled": true,
                        "isCommodityToken": false,
                        "isStableToken": false,
                        "isDefaultEnabled": true,
                        "isMoonPayEnabled": false,
                        "shariahTokenId": 176,
                        "disableDate": null,
                        "enabledForReloadly": false,
                        "enabledForMpower": false,
                        "isEnabledForMrhbStore": false,
                        "changeNowSupported": false,
                        "enabledForScreening": false,
                        "screeningDiscount": 0,
                        "tokenType": "SYSTEM",
                        "createdAt": "2022-07-04T13:18:04.61",
                        "updatedAt": "2025-09-08T00:00:15.891",
                        "graph": [
                            "3946.44581290031",
                            "3966.654914847311",
                            "3554.08",
                            "3554.71",
                            "3567.01",
                            "3579.29",
                            "3577.58"
                        ],
                        "historicalPrices24h": [
                            [
                                1758748554962,
                                "4171.79746931049"
                            ],
                            .............................
                        ],
                        "price": 3200.1352108875567,
                        "percentChange24h": -9.54396416,
                        "bal": "0.0209947023",
                        "balance": 0.0209947,
                        "usdValue": 67.18588605369798
                    },
                    .........................
                ]
            },
            ........................................
        ]
    },
    "status": 200
}
```
**Deprecated Response With Version 3:** 
```json
{
    "message": "User enabled tokens grouped by wallets",
    "data": {
        "userWalletsTokens": {
            "allWalletsWorthInUsd": 84734.68624000001,
            "9539423922": {
                "totalWorthInUsd": 2476.53195,
                "userEnabledTokens": [
                    {
                        "id": 214,
                        "name": "SOLANA",
                        "symbol": "SOL",
                        "unit": null,
                        "blockChain": 501,
                        "chainId": 103,
                        "ercType": null,
                        "decimals": 9,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "address": "0x0000000000dead",
                        "isNativeToken": true,
                        "isEnabled": true,
                        "isCommodityToken": false,
                        "isStableToken": false,
                        "isDefaultEnabled": true,
                        "isMoonPayEnabled": false,
                        "shariahTokenId": 183,
                        "disableDate": null,
                        "enabledForReloadly": false,
                        "enabledForMpower": true,
                        "isEnabledForMrhbStore": true,
                        "changeNowSupported": true,
                        "enabledForScreening": true,
                        "screeningDiscount": 50,
                        "tokenType": "SYSTEM",
                        "createdAt": "2022-07-04T13:18:04.61",
                        "updatedAt": "2025-01-29T08:34:20.396",
                        "graph": [
                            "184.8305083618624",
                            "184.88136171214316",
                            "184.7511660068697",
                            "184.5941457510552",
                            "184.63316425624154",
                            "184.63624012823217",
                            "184.62427773303867"
                        ],
                        "historicalPrices24h": [
                            [
                                1753696960329,
                                "193.22494018583146"
                            ],
                           .....................
                        ],
                        "price": 184.62427773303867,
                        "percentChange24h": -4.26103956,
                        "bal": "5.672993846",
                        "balance": 5.67299384,
                        "usdValue": 1047.3723914017232
                    },
                    ....................
                ]
            },
            "0482291044": {
                "totalWorthInUsd": 82258.15429,
                "userEnabledTokens": [
                    {
                        "id": 53,
                        "name": "BNB COIN",
                        "symbol": "BNB",
                        "unit": null,
                        "blockChain": 20000714,
                        "chainId": 97,
                        "ercType": null,
                        "decimals": 18,
                        "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
                        "address": "0x00dead",
                        "isNativeToken": true,
                        "isEnabled": true,
                        "isCommodityToken": false,
                        "isStableToken": false,
                        "isDefaultEnabled": true,
                        "isMoonPayEnabled": false,
                        "shariahTokenId": 179,
                        "disableDate": null,
                        "enabledForReloadly": true,
                        "enabledForMpower": true,
                        "isEnabledForMrhbStore": true,
                        "changeNowSupported": true,
                        "enabledForScreening": true,
                        "screeningDiscount": 20,
                        "tokenType": "SYSTEM",
                        "createdAt": "2022-07-04T13:18:04.61",
                        "updatedAt": "2025-05-30T00:00:02.801652",
                        "graph": [
                            "826.5486612710854",
                            "828.9804673838834",
                            "828.3074427637687",
                            "827.9022369048078",
                            "829.3277740134835",
                            "830.3411397939285",
                            "831.1063438653941"
                        ],
                        "historicalPrices24h": [
                            [
                                1753696960329,
                                "854.4392327958866"
                            ],
                           ......................
                        ],
                        "price": 831.1063438653941,
                        "percentChange24h": -3.08608427,
                        "bal": "0.195961010162556801",
                        "balance": 0.19596101,
                        "usdValue": 162.86443793890538
                    },
                    ....................
                ]
            }
        }
    },
    "status": 200
}
``` 
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_getUserTokens)).

### User Custom Tokens
**API:**  
```
{{baseUrl}}/user/token/custom
```
**Method:** GET  
`Note:`

**Version** and **walletInfo** attributes added in the payload

**walletAddresses** is deprecated and will be removed after the upcoming minor release.

**Version**, **walletAddresses** and **walletInfo** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Payload:**
```
blockChain: enum // optional
tokenId: number // optional
pageNumber: number // optional, default 0
pageSize: number // optional, default 10
walletAddresses: [{  // Deprecated and will be removed after the upcoming minor release.
  "chainType": "evm",
  "walletAddress": "0x5B38Da6a701c568545dCfcB03FcB875f56beddC4"
}, 
............
]
walletInfo: {
  "evm": "0x5B38Da6a701c568545dCfcB03FcB875f56beddC4",
  "btc": "bc1qx4cawtq39z49nkzqut29djeuqclt0aca7y8ru4",
  "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff"
}
```

**Response:**
```json
{
    "message": "User custom tokens",
    "data": {
        "userCustomTokens": [
            {
                "id": 1308,
                "name": "tether usdt",
                "symbol": "usdt",
                "unit": null,
                "blockChain": 10009000,
                "chainId": 43113,
                "ercType": null,
                "decimals": 6,
                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                "address": "0x9702230a8ea53601f5cd2dc00fdbc13d4df4a8c7",
                "isNativeToken": false,
                "isEnabled": true,
                "isCommodityToken": false,
                "isStableToken": true,
                "isDefaultEnabled": false,
                "isMoonPayEnabled": false,
                "shariahTokenId": 2773,
                "disableDate": 1756366622,
                "enabledForReloadly": false,
                "enabledForMpower": false,
                "isEnabledForMrhbStore": false,
                "changeNowSupported": false,
                "enabledForScreening": false,
                "screeningDiscount": 0,
                "tokenType": "CUSTOM",
                "createdAt": "2024-12-10T11:58:23.933Z",
                "updatedAt": "2025-08-27T14:42:02.705Z",
                "price": 0.9997638748270559
            }
        ]
    },
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_getUserCustomTokens)). 
