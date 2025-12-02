We are introducing **accountId** for users to consolidate all wallet-related data, such as portfolios, at a single place. To support this, we have updated some existing backend APIs and created new ones, reducing the need for multiple API calls for the same process. With this enhancement, user registration along with wallet and address creation can now be achieved through a single API.   

**NOTE:**       
`This document covers only the endpoints affected by accountId. For information about all other endpoints, please refer to their respective documentation.`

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

`isForUpdate Flag in the payload:`   
* We assign a default **accountId** to existing users based on their **deviceId** and **deviceType**.
* A flag named `isForUpdate` has been added to the payload to prevent syncing data for existing users.

* The **frontend** must ensure that when updating existing users to assign an **accountId** according to our latest release (using the API shown below), the `isForUpdate` flag should be passed without `userAccountId` in the payload if the user did not previously have an **accountId**.

* There is no need to pass the `isForUpdate` flag for users who already have an **accountId**.

* If both `isForUpdate` and `userAccountId` are passed in the payload, then `userAccountId` will be considered.

* If the `isForUpdate` flag is not passed or is passed as **false** for existing users, they will lose their revenue, portfolio, and other related data.

* There is also no need to pass the `isForUpdate` flag for new users or for users who have never had an **accountId**.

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
    isForUpdate: boolean // optional, Set the required flag to true to ensure the default accountId is assigned to the existing user, preventing any loss of synced data.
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
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_enableToken)]. 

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
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_disableToken)]. 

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
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_enableBulkToken)]. 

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
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_favouriteToken)]. 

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

* **callSecret**  will be removed in the next release from the **walletsInfo** array of object. 
 
* Use the call secret against the userDeviceId provided in the registration API.

* For the registration API, the call secret received with version 2 should be used in the header.

* It is no longer necessary to use it individually with each wallet in version 4.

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
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_getUserTokens)].

### User Custom Tokens
**API:**  
```
{{baseUrl}}/user/token/custom
```
**Method:** GET  
`Note:`

**Version** and **walletInfo** attributes added in the payload

**Version** and **walletAddresses** are deprecated and will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Params:**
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
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Tokens/UserTokenController_getUserCustomTokens)]. 


## Ambassador APIs for User 

### Submit Ambassador Request
**API:**  
```
{{baseUrl}}/user/ambassador/request
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Payload:**
```json
 {
  "fullName": "waqar",
  "email": "waqar@yopmail.com",
  "walletAddress": "0x43e76d71d64c25692F02659D5808EdD5F7B678CD",
  "countryId": 137,
  "ambassadorReason": "referral more user and earn",
  "ambassadorExperience": "No",
  "communityExperience": "No community experience",
  "totalAudience": 230000000,
  "avgEngagementRate": "77%",
  "audienceTopCountries": [137],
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
  "version": 2 // required to retrieve latest response
}
```

**Response With Version 2:**
```
{
    "message": "Ambassador request submitted",
    "data": {
        "ambReq": {
            "fullName": "waqar",
            "email": "waqar@yopmail.com",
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
                "createdAt": "2025-02-17T17:41:04.893Z",
                "updatedAt": "2025-11-14T00:00:04.100Z"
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
                    "createdAt": "2025-02-17T17:41:04.893Z",
                    "updatedAt": "2025-11-14T00:00:04.100Z"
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
            "personalValuesConnection": "personal values connection",
            "ambassadorRecognition": [
                "exclusive_rewards"
            ],
            "requiredSupport": "Hhhhs jsssss hd",
            "version": 2,
            "userAccountId": {
                "id": 1041,
                "referralCode": "kiqruj2hi722",
                "referralExpiryTime": "1794486588769",
                "referralType": "SIMPLE",
                "commissionRate": 10,
                "orgId": null,
                "createdAt": "2025-11-12T12:29:48.426Z",
                "updatedAt": "2025-11-12T12:29:48.426Z"
            },
            "id": 45,
            "status": "PENDING",
            "createdAt": "2025-11-14T11:11:58.063Z",
            "updatedAt": "2025-11-14T11:11:58.063Z"
        }
    },
    "status": 200
}
```

**Deprecated Response Without Version**
```json
{
    "message": "Ambassador request submitted",
    "data": {
        "ambReq": {
            "firstName": "Zaigham",
            "lastName": "Javed",
            "email": "zaigham.javed@tacticminds.com",
            "phoneNumber": "+923464960368",
            "country": "Pakisan",
            "preferredContactMethod": "Email or WhatsApp",
            "socialLinks": "youtube, linkedIn",
            "promotionMethodDescription": "dummy description",
            "userWallet": {
                "id": 84,
                "masterPubKey": "c038a99f4c667bfe8a8d526aaf857a2f6efeff6f3bd5c9c2568",
                "legacyMasterPubKey": "c038a99f4c667bfe8a8d526aaf857a2f6efeff6f3bd5c9c2568",
                "referralCode": "1lcerbf7sbga",
                "walletType": "AMBASSADOR",
                "commissionRate": 10,
                "createdAt": "2025-05-30T01:45:30.591Z",
                "updatedAt": "2025-07-22T07:28:35.270Z"
            },
            "id": 3,
            "status": "PENDING",
            "createdAt": "2025-07-25T01:13:21.415Z",
            "updatedAt": "2025-07-25T01:13:21.415Z"
        }
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_submitAmbassadorRequest)].

### Get Ambassador Requests
**API:**  
```
{{baseUrl}}/user/ambassador/request
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId. 

**Params**
```
id: number // Optional
version: number // Optional and required to retrieve latest response with account detail
pageNum: number // Optional
pageSize: number // Optional

```
**Response With Version 2:**
```
{
    "message": "Ambassador requests listed",
    "data": {
        "ambReqs": [
            {
                "id": 44,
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
                "status": "APPROVED",
                "commissionRate": 20,
                "adminNote": "approve with custom note",
                "createdAt": "2025-11-11T07:56:25.035Z",
                "updatedAt": "2025-11-11T07:56:25.035Z",
                "userAccountId": {
                    "id": 860,
                    "referralCode": "59zyczmgqds4",
                    "referralExpiryTime": null,
                    "referralType": "AMBASSADOR",
                    "commissionRate": 20,
                    "orgId": null,
                    "createdAt": "2025-11-03T13:37:51.706Z",
                    "updatedAt": "2025-11-06T05:58:24.001Z"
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
                    "createdAt": "2025-02-17T17:41:04.893Z",
                    "updatedAt": "2025-11-14T00:00:04.100Z"
                }
            }
        ]
    },
    "status": 200
}
```
**Deprecated Response Without version:**
```
{
    "message": "Ambassador requests listed",
    "data": {
        "ambReqs": [
            {
                "id": 44,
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
                "status": "APPROVED",
                "commissionRate": 20,
                "adminNote": "approve with custom note",
                "createdAt": "2025-11-11T07:56:25.035Z",
                "updatedAt": "2025-11-11T07:56:25.035Z",
                "userWallet": {
                    "id": 84,
                    "referralCode": "waqar_referr",
                    "referralExpiryTime": null,
                    "walletType": "AMBASSADOR",
                    "commissionRate": 20,
                    "orgId": null,
                    "createdAt": "2025-05-30T06:45:30.591Z",
                    "updatedAt": "2025-11-06T07:49:44.864Z"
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
                    "createdAt": "2025-02-17T17:41:04.893Z",
                    "updatedAt": "2025-11-14T00:00:04.100Z"
                }
            }
        ]
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_getAmbassadorRequest)].


## Ambassador APIs For Admin

### Get Ambassador Requests
**API:**  
```
{{baseUrl}}/admin/ambassador/request
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId. 

**Params**
```
id: number // Optional
version: number // Optional and required to retrieve latest response with account detail
pageNum: number // Optional
pageSize: number // Optional

```
**Response With Version 2:**
```
{
    "message": "Ambassador requests listed",
    "data": {
        "ambReqs": [
            {
                "id": 45,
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
                "createdAt": "2025-11-14T11:11:58.063Z",
                "updatedAt": "2025-11-14T11:11:58.063Z",
                "userAccountId": {
                    "id": 1041,
                    "referralCode": "kiqruj2hi722",
                    "referralExpiryTime": "1794486588769",
                    "referralType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": null,
                    "createdAt": "2025-11-12T12:29:48.426Z",
                    "updatedAt": "2025-11-12T12:29:48.426Z"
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
                    "createdAt": "2025-02-17T17:41:04.893Z",
                    "updatedAt": "2025-11-14T00:00:04.100Z"
                }
            }
        ]
    },
    "status": 200
}
```
**Deprecated Response Without version:**
```
{
    "message": "Ambassador requests listed",
    "data": {
        "ambReqs": [
            {
                "id": 45,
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
                "createdAt": "2025-11-14T11:11:58.063Z",
                "updatedAt": "2025-11-14T11:11:58.063Z",
                "userWallet": {
                    "id": 408,
                    "referralCode": "q7816jecg22h",
                    "referralExpiryTime": null,
                    "walletType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": 1,
                    "createdAt": "2025-11-12T09:23:18.425Z",
                    "updatedAt": "2025-11-12T09:23:18.425Z"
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
                    "createdAt": "2025-02-17T17:41:04.893Z",
                    "updatedAt": "2025-11-14T00:00:04.100Z"
                }
            }
        ]
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_listAmbassadorRequests)].

### Update Ambassador Request
**API:**  
```
{{baseUrl}}/admin/ambassador/request
```
**Method:** PUT  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId. 

**Payload**
```json
{
    "id":44,
    "commissionRate":20,
    "status":"APPROVED",
    "adminNote":"approve with custom note",
    "version": 2
}

```
**Response With Version 2:**
```
{
    "message": "Ambassador request updated",
    "data": {
        "ambReq": {
            "id": 44,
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
            "status": "APPROVED",
            "commissionRate": 20,
            "adminNote": "approve with custom note",
            "createdAt": "2025-11-11T07:56:25.035Z",
            "updatedAt": "2025-11-11T07:56:25.035Z",
            "userAccountId": {
                "id": 860,
                "referralCode": "59zyczmgqds4",
                "referralExpiryTime": null,
                "referralType": "AMBASSADOR",
                "commissionRate": 20,
                "orgId": null,
                "createdAt": "2025-11-03T13:37:51.706Z",
                "updatedAt": "2025-11-06T05:58:24.001Z"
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
                "createdAt": "2025-02-17T17:41:04.893Z",
                "updatedAt": "2025-11-14T00:00:04.100Z"
            }
        }
    },
    "status": 200
}
```
**Deprecated Response Without Version:**
```
{
    "message": "Ambassador request updated",
    "data": {
        "ambReq": {
            "id": 44,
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
            "status": "APPROVED",
            "commissionRate": 20,
            "adminNote": "approve with custom note",
            "createdAt": "2025-11-11T07:56:25.035Z",
            "updatedAt": "2025-11-11T07:56:25.035Z",
            "userWallet": {
                "id": 84,
                "referralCode": "waqar_referr",
                "referralExpiryTime": null,
                "walletType": "AMBASSADOR",
                "commissionRate": 20,
                "orgId": null,
                "createdAt": "2025-05-30T06:45:30.591Z",
                "updatedAt": "2025-11-06T07:49:44.864Z"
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
                "createdAt": "2025-02-17T17:41:04.893Z",
                "updatedAt": "2025-11-14T00:00:04.100Z"
            }
        }
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_updateAmbassadorRequest)].

### Mark Referral As Ambassador
We previously marked wallets as ambassadors, but that endpoint is now deprecated and will be removed in the next release. Ambassador status is now applied at the user account level. Please use the endpoint provided below for this purpose.  

**Deprecated endpoint:** `{{baseUrl}}/admin/wallet/ambassador`, please use the endpoint mentioned below going forward.  
**API:**             
```
{{baseUrl}}/admin/account/ambassador     
```
**Method:** PUT  

**Payload**
```json
{
    "id": 1041, // user accountId
    "referralCode": "Waqar-Referl",
    "commissionRate": 45
}

```
**Response**
```
{
    "message": "Referral code updated",
    "data": {
        "userAccount": {
            "id": 1041,
            "referralCode": "waqar-referl",
            "referralExpiryTime": "1794486588769",
            "referralType": "AMBASSADOR",
            "commissionRate": 45,
            "orgId": null,
            "createdAt": "2025-11-12T12:29:48.426Z",
            "updatedAt": "2025-11-12T12:29:48.426Z"
        }
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_markReferralAsAmbassador)].

## Revenue APIs For User

### Get Earning History
**API:**  
```
{{baseUrl}}/revenue/earning/history
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Params:**
```
supportedTokenId: number // optional
startDate: Date // optional
endDate: Date // optional
balanceStatus: enum // optional
version: 2 // required to retrieve latest response
```
**Response With Version2:**
```json
{
    "message": "Success",
    "data": {
        "userAccountId": {
            "id": 1041,
            "referralCode": "waqar-referl",
            "referralExpiryTime": "1794486588769",
            "referralType": "AMBASSADOR",
            "commissionRate": 45,
            "orgId": null,
            "createdAt": "2025-11-12T12:29:48.426Z",
            "updatedAt": "2025-11-14T11:32:32.238Z"
        },
        "earningHistory": [
            {
                "id": 255,
                "amount": "40",
                "balanceStatus": "Pending Conversion",
                "conversionRate": null,
                "usdAmount": null,
                "createdAt": "2025-11-13T08:29:00.211Z",
                "updatedAt": "2025-11-13T08:29:00.211Z",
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
            },
            ```........................```
        ]
    },
    "status": 200
}
```

**Deprecated Response Without Version:**
```json
{
    "message": "Success",
    "data": {
        "earningHistory": [
            {
                "id": 83,
                "amount": "0.0023272659",
                "balanceStatus": "EARNED",
                "supportedTokenId": {
                    "name": "solana",
                    "symbol": "sol",
                    "unit": null,
                    "blockChain": 501,
                    "decimals": 9,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "address": "0x0000000000dead"
                }
            },
            ```...........................```
        ]
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_getWalletEarningHistory)].

### Referral Leaderboard.  
**API:**  
```
{{baseUrl}}/revenue/leaderboard
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Params:**
```
month: dateString // optional, default: current month
version: 2
```
**Response With Version 2:**
```
{
    "message": "Referral leaderboard",
    "data": {
        "month": "2025-09",
        "simpleReferrals": [
            {
                "userAccountId": "83...834",
                "totalEarningsUSD": 370.74004274361073,
                "totalEarningsByToken": [
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "202",
                        "amountUSD": 202.6530612244898
                    },
                    {
                        "tokenId": 214,
                        "tokenName": "solana",
                        "tokenSymbol": "sol",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "amount": "0.18137048",
                        "amountUSD": 38.20365385667037
                    },
                    {
                        "tokenId": 461,
                        "tokenName": "tether usdt",
                        "tokenSymbol": "usdt",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                        "amount": "129.912470117",
                        "amountUSD": 129.88332766245054
                    }
                ],
                "referredUsersCount": 1
            },
            {
                "userAccountId": "83...835",
                "totalEarningsUSD": 168.3469387755102,
                "totalEarningsByToken": [
                    {
                        "tokenId": 461,
                        "tokenName": "tether usdt",
                        "tokenSymbol": "usdt",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                        "amount": "37.500280182",
                        "amountUSD": 38
                    },
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "115.51100000000001",
                        "amountUSD": 130.3469387755102
                    }
                ],
                "referredUsersCount": 0
            },
            {
                "userAccountId": "82...823",
                "totalEarningsUSD": 4.501,
                "totalEarningsByToken": [
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "4.501",
                        "amountUSD": 4.501
                    }
                ],
                "referredUsersCount": 0
            },
            {
                "userAccountId": "75...757",
                "totalEarningsUSD": 4.03490560154673,
                "totalEarningsByToken": [
                    {
                        "tokenId": 214,
                        "tokenName": "solana",
                        "tokenSymbol": "sol",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "amount": "0.01915557",
                        "amountUSD": 4.03490560154673
                    }
                ],
                "referredUsersCount": 0
            }
        ],
        "ambassadors": [
            {
                "userAccountId": "82...825",
                "totalEarningsUSD": 324.2139142595502,
                "totalEarningsByToken": [
                    {
                        "tokenId": 461,
                        "tokenName": "tether usdt",
                        "tokenSymbol": "usdt",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                        "amount": "82.266027837",
                        "amountUSD": 82.2475736118202
                    },
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "182.05634064773005",
                        "amountUSD": 182.05634064773005
                    },
                    {
                        "tokenId": 214,
                        "tokenName": "solana",
                        "tokenSymbol": "sol",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "amount": "0.01914766",
                        "amountUSD": 59.91
                    }
                ],
                "referredUsersCount": 1
            }
        ]
    },
    "status": 200
}
```
**Deprecated Response Without Version:**
```
{
    "message": "Referral leaderboard",
    "data": {
        "month": "2025-09",
        "simpleReferrals": [
            {
                "masterPubKey": "user...-key5",
                "totalEarningsUSD": 4.501,
                "totalEarningsByToken": [
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "4.501",
                        "amountUSD": 4.501
                    }
                ],
                "referredUsersCount": 2
            },
            {
                "masterPubKey": "mast...-key7",
                "totalEarningsUSD": 4.03490560154673,
                "totalEarningsByToken": [
                    {
                        "tokenId": 214,
                        "tokenName": "solana",
                        "tokenSymbol": "sol",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "amount": "0.01915557",
                        "amountUSD": 4.03490560154673
                    }
                ],
                "referredUsersCount": 10
            }
        ],
        "ambassadors": [
            {
                "masterPubKey": "user...key15",
                "totalEarningsUSD": 370.74004274361073,
                "totalEarningsByToken": [
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "202",
                        "amountUSD": 202.6530612244898
                    },
                    {
                        "tokenId": 461,
                        "tokenName": "tether usdt",
                        "tokenSymbol": "usdt",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                        "amount": "129.912470117",
                        "amountUSD": 129.88332766245054
                    },
                    {
                        "tokenId": 214,
                        "tokenName": "solana",
                        "tokenSymbol": "sol",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "amount": "0.18137048",
                        "amountUSD": 38.20365385667037
                    }
                ],
                "referredUsersCount": 15
            },
            {
                "masterPubKey": "user...-key7",
                "totalEarningsUSD": 324.2139142595502,
                "totalEarningsByToken": [
                    {
                        "tokenId": 461,
                        "tokenName": "tether usdt",
                        "tokenSymbol": "usdt",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                        "amount": "82.266027837",
                        "amountUSD": 82.24757361182021
                    },
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "182.05634064773008",
                        "amountUSD": 182.05634064773008
                    },
                    {
                        "tokenId": 214,
                        "tokenName": "solana",
                        "tokenSymbol": "sol",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                        "amount": "0.01914766",
                        "amountUSD": 59.91
                    }
                ],
                "referredUsersCount": 6
            },
            {
                "masterPubKey": "user...key20",
                "totalEarningsUSD": 168.3469387755102,
                "totalEarningsByToken": [
                    {
                        "tokenId": 217,
                        "tokenName": "usd coin",
                        "tokenSymbol": "usdc",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                        "amount": "115.511",
                        "amountUSD": 130.3469387755102
                    },
                    {
                        "tokenId": 461,
                        "tokenName": "tether usdt",
                        "tokenSymbol": "usdt",
                        "tokenLogoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                        "amount": "37.500280182",
                        "amountUSD": 38
                    }
                ],
                "referredUsersCount": 10
            }
        ]
    },
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Revenue/RevenueController_getReferralLeaderboard)].


## Revenue APIs For Admin.  
### List Revenue Entries
**API:**  
```
{{baseUrl}}/admin/revenue
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Params:**
```
id: number // optional
revenueModule: enum // optional
userAccountId: number // optional
userWalletId: number // optional
supportedTokenId: number // optional
storeOrderId: number // optional
syncedWithEarning: boolean // optional
minRevenueUSD: number // optional
maxRevenueUSD: number // optional
minRevenueInToken: string // optional
maxRevenueInToken: string // optional
startDate: dateString // optional
endDate: dateString // optional
search: string // optional
version: 2 // optional

```

**Response With Version 2:**
```
{
    "message": "Success",
    "data": {
        "revenues": [
            {
                "id": 292,
                "walletAddress": "HPLvKb8pJRU3Vsd1Xgh5spYT6bJXPGHN4we44pA5Usf7",
                "revenueUSD": 100,
                "revenueInToken": "0.44828127",
                "tokenPrice": "223.07423228",
                "revenueModule": "MRHB STORE",
                "txHash": null,
                "syncedWithEarning": true,
                "createdAt": "2025-10-09T07:38:09.951Z",
                "updatedAt": "2025-11-11T02:35:11.836Z",
                "userAccountId": {
                    "id": "10...018",
                    "commissionRate": 10,
                    "orgId": null,
                    "referralCode": "3mecmm6htetz",
                    "referralType": "SIMPLE"
                },
                "swapRevenueId": null,
                "storeOrderId": {
                    "id": 8382,
                    "blockChain": 501
                },
                "supportedTokenId": {
                    "id": 214,
                    "name": "solana",
                    "symbol": "sol",
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "blockChain": 501,
                    "address": "0x0000000000dead"
                },
                "earningBalance": {
                    "id": 250,
                    "referralCommission": 40,
                    "amount": "0.179312508",
                    "balanceStatus": "Pending Conversion",
                    "createdAt": "2025-10-09T07:39:00.220Z",
                    "updatedAt": "2025-11-05T13:58:28.006Z",
                    "userAccountId": {
                        "id": "83...835",
                        "commissionRate": 10,
                        "orgId": null,
                        "referralCode": "tnpjuhi0a6hm",
                        "referralType": "SIMPLE"
                    }
                },
                "subOrgBalance": {
                    "id": 61,
                    "referralCommission": 40,
                    "commission": 0,
                    "amount": "0",
                    "balanceStatus": "Earned",
                    "subOrgId": 1,
                    "createdAt": "2025-10-09T07:39:00.220Z",
                    "updatedAt": "2025-11-05T09:34:04.682Z",
                    "userAccountId": {
                        "id": "83...835",
                        "commissionRate": 10,
                        "orgId": null,
                        "referralCode": "tnpjuhi0a6hm",
                        "referralType": "SIMPLE"
                    }
                },
                "mrhbRevenue": {
                    "amount": "0.268968762",
                    "amountUSD": 60.00000009045204
                }
            }
        ],
        "totalCount": 1
    },
    "status": 200
}
```

**Deprecated Response Without Version**
```
{
    "message": "Success",
    "data": {
        "revenues": [
            {
                "id": 292,
                "walletAddress": "HPLvKb8pJRU3Vsd1Xgh5spYT6bJXPGHN4we44pA5Usf7",
                "revenueUSD": 100,
                "revenueInToken": "0.44828127",
                "tokenPrice": "223.07423228",
                "revenueModule": "MRHB STORE",
                "txHash": null,
                "syncedWithEarning": true,
                "createdAt": "2025-10-09T12:38:09.951Z",
                "updatedAt": "2025-11-11T07:35:11.836Z",
                "userWalletId": {
                    "id": 217,
                    "masterPubKey": "0367...94a7b",
                    "commissionRate": 10,
                    "orgId": null,
                    "walletType": "SIMPLE"
                },
                "swapRevenueId": null,
                "storeOrderId": {
                    "id": 8382,
                    "blockChain": 501
                },
                "supportedTokenId": {
                    "id": 214,
                    "name": "solana",
                    "symbol": "sol",
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "blockChain": 501,
                    "address": "0x0000000000dead"
                },
                "earningBalance": {
                    "id": 250,
                    "referralCommission": 40,
                    "amount": "0.179312508",
                    "balanceStatus": "Pending Conversion",
                    "createdAt": "2025-10-09T12:39:00.220Z",
                    "updatedAt": "2025-11-05T18:58:28.006Z",
                    "userWalletId": {
                        "id": 271,
                        "masterPubKey": "user...key20",
                        "commissionRate": 40,
                        "orgId": 1,
                        "walletType": "AMBASSADOR"
                    }
                },
                "subOrgBalance": {
                    "id": 61,
                    "referralCommission": 40,
                    "commission": 0,
                    "amount": "0",
                    "balanceStatus": "Earned",
                    "subOrgId": 1,
                    "createdAt": "2025-10-09T12:39:00.220Z",
                    "updatedAt": "2025-11-05T14:34:04.682Z",
                    "userWalletId": {
                        "id": 276,
                        "masterPubKey": "user...key22",
                        "commissionRate": 10,
                        "orgId": 1,
                        "walletType": "SIMPLE"
                    }
                },
                "mrhbRevenue": {
                    "amount": "0.268968762",
                    "amountUSD": 60.00000009045204
                }
            }
        ],
        "totalCount": 1
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listRevenue)].

### List Withdrawal Requests
**API:**  
```
{{baseUrl}}/admin/withdrawal/requests
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Params:**
```
id: number // optional
pageNum: number // optional
pageSize: number // optional
startDate: dateString //optional
endDate: dateString //optional
search: string //optional
userWalletId: number // optional
payoutTokenId: number // optional
minPayoutAmount: number // optional
maxPayoutAmount: number // optional
version: 2
```
**Response With Version 2:**
```
{
    "message": "Success",
    "data": {
        "total": 1,
        "withdrawalRequests": [
            {
                "id": 44,
                "payoutAmountUSD": 81,
                "payoutTokenAmount": "55025.48718334584",
                "status": "COMPLETED",
                "payoutTxHash": "0x7f92abbd76e00c8afd0589f6fba250e98d6833c7f3bcf27eebdc1750beca3dfd",
                "walletAddress": "0xcd567c7f896cd2d80d51a496f3aac9a817ed13a9",
                "remarks": null,
                "manualReview": false,
                "failedReason": null,
                "createdAt": "2025-10-08T14:13:00.918Z",
                "updatedAt": "2025-11-05T14:33:26.182Z",
                "earningBalances": [
                    {
                        "id": 245,
                        "referralCommission": 40,
                        "amount": "40",
                        "balanceStatus": "Withdrawn",
                        "conversionRate": 1.025,
                        "usdAmount": 41,
                        "convertedAt": "2025-10-08T14:08:09.927Z",
                        "createdAt": "2025-10-08T14:07:00.250Z",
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
                            "id": 284,
                            "walletAddress": "HPLvKb8pJRU3Vsd1Xgh5spYT6bJXPGHN4we44pA5Usf7",
                            "revenueUSD": 100,
                            "revenueInToken": "100",
                            "tokenPrice": "1",
                            "revenueModule": "MRHB STORE",
                            "createdAt": "2025-10-08T14:06:11.169Z",
                            "txHash": null,
                            "syncedWithEarning": true
                        },
                        "treasuryConversionId": {
                            "id": 15,
                            "tokenAmount": 40,
                            "usdAmount": 41,
                            "conversionRate": 1.025,
                            "createdAt": "2025-10-08T14:08:09.911Z",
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
                    {
                        "id": 246,
                        "referralCommission": 40,
                        "amount": "39.981495364",
                        "balanceStatus": "Withdrawn",
                        "conversionRate": 1.000462830012523,
                        "usdAmount": 40,
                        "convertedAt": "2025-10-08T14:12:33.325Z",
                        "createdAt": "2025-10-08T14:11:00.208Z",
                        "supportedTokenId": {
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
                        "revenueId": {
                            "id": 285,
                            "walletAddress": "0x70bfe307276e150b5858ab7e0418544f98028701",
                            "revenueUSD": 100,
                            "revenueInToken": "99.95373841",
                            "tokenPrice": "1.00046283",
                            "revenueModule": "MRHB STORE",
                            "createdAt": "2025-10-08T14:10:46.776Z",
                            "txHash": null,
                            "syncedWithEarning": true
                        },
                        "treasuryConversionId": {
                            "id": 16,
                            "tokenAmount": 39.981495364,
                            "usdAmount": 40,
                            "conversionRate": 1.000462830012523,
                            "createdAt": "2025-10-08T14:12:33.320Z",
                            "tokenId": {
                                "id": 461,
                                "name": "tether usdt",
                                "symbol": "usdt",
                                "unit": null,
                                "blockChain": 20000714,
                                "decimals": 18,
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                                "address": "0xccf333f913cc3de37b05de0087489907265ef524",
                                "chainId": 97
                            }
                        }
                    }
                ],
                "payoutTokenId": {
                    "id": 58342,
                    "name": "tmrhb",
                    "symbol": "tmrhb",
                    "unit": null,
                    "blockChain": 20000714,
                    "decimals": 18,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/12414.png",
                    "address": "0x5d1508be70e32f3d3384a83409a69efc5c466ec3",
                    "chainId": 97
                },
                "userAccountId": {
                    "id": 835,
                    "accountId": "IuYFVeNakEyJ",
                    "referralCode": "tnpjuhi0a6hm",
                    "referralExpiryTime": null,
                    "referralType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": null,
                    "createdAt": "2025-11-03T13:37:51.706Z",
                    "updatedAt": "2025-11-03T13:37:51.706Z"
                }
            }
        ]
    },
    "status": 200
}
```

**Deprecated Response Without Version:**
```
{
    "message": "Success",
    "data": {
        "total": 1,
        "withdrawalRequests": [
            {
                "id": 44,
                "payoutAmountUSD": 81,
                "payoutTokenAmount": "55025.48718334584",
                "status": "COMPLETED",
                "payoutTxHash": "0x7f92abbd76e00c8afd0589f6fba250e98d6833c7f3bcf27eebdc1750beca3dfd",
                "walletAddress": "0xcd567c7f896cd2d80d51a496f3aac9a817ed13a9",
                "remarks": null,
                "manualReview": false,
                "failedReason": null,
                "createdAt": "2025-10-08T14:13:00.918Z",
                "updatedAt": "2025-11-05T14:33:26.182Z",
                "earningBalances": [
                    {
                        "id": 245,
                        "referralCommission": 40,
                        "amount": "40",
                        "balanceStatus": "Withdrawn",
                        "conversionRate": 1.025,
                        "usdAmount": 41,
                        "convertedAt": "2025-10-08T14:08:09.927Z",
                        "createdAt": "2025-10-08T14:07:00.250Z",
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
                            "id": 284,
                            "walletAddress": "HPLvKb8pJRU3Vsd1Xgh5spYT6bJXPGHN4we44pA5Usf7",
                            "revenueUSD": 100,
                            "revenueInToken": "100",
                            "tokenPrice": "1",
                            "revenueModule": "MRHB STORE",
                            "createdAt": "2025-10-08T14:06:11.169Z",
                            "txHash": null,
                            "syncedWithEarning": true
                        },
                        "treasuryConversionId": {
                            "id": 15,
                            "tokenAmount": 40,
                            "usdAmount": 41,
                            "conversionRate": 1.025,
                            "createdAt": "2025-10-08T14:08:09.911Z",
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
                    {
                        "id": 246,
                        "referralCommission": 40,
                        "amount": "39.981495364",
                        "balanceStatus": "Withdrawn",
                        "conversionRate": 1.000462830012523,
                        "usdAmount": 40,
                        "convertedAt": "2025-10-08T14:12:33.325Z",
                        "createdAt": "2025-10-08T14:11:00.208Z",
                        "supportedTokenId": {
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
                        "revenueId": {
                            "id": 285,
                            "walletAddress": "0x70bfe307276e150b5858ab7e0418544f98028701",
                            "revenueUSD": 100,
                            "revenueInToken": "99.95373841",
                            "tokenPrice": "1.00046283",
                            "revenueModule": "MRHB STORE",
                            "createdAt": "2025-10-08T14:10:46.776Z",
                            "txHash": null,
                            "syncedWithEarning": true
                        },
                        "treasuryConversionId": {
                            "id": 16,
                            "tokenAmount": 39.981495364,
                            "usdAmount": 40,
                            "conversionRate": 1.000462830012523,
                            "createdAt": "2025-10-08T14:12:33.320Z",
                            "tokenId": {
                                "id": 461,
                                "name": "tether usdt",
                                "symbol": "usdt",
                                "unit": null,
                                "blockChain": 20000714,
                                "decimals": 18,
                                "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/825.png",
                                "address": "0xccf333f913cc3de37b05de0087489907265ef524",
                                "chainId": 97
                            }
                        }
                    }
                ],
                "payoutTokenId": {
                    "id": 58342,
                    "name": "tmrhb",
                    "symbol": "tmrhb",
                    "unit": null,
                    "blockChain": 20000714,
                    "decimals": 18,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/12414.png",
                    "address": "0x5d1508be70e32f3d3384a83409a69efc5c466ec3",
                    "chainId": 97
                },
                "userWalletId": {
                    "id": 271,
                    "masterPubKey": "user-master-pub-key20",
                    "legacyMasterPubKey": "user-master-pub-key20",
                    "referralCode": "9b9cpc8kntbs",
                    "referralExpiryTime": "1790317995959",
                    "walletType": "AMBASSADOR",
                    "commissionRate": 40,
                    "orgId": 1,
                    "createdAt": "2025-09-25T06:33:15.998Z",
                    "updatedAt": "2025-09-25T06:33:15.998Z"
                }
            }
        ]
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Admin%20Revenue/AdminRevenueController_listWithdrawalRequests)].


## Referrals

### Referrals Stats
**API:**  
```
{{baseUrl}}/user/referral/stats
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Params:**
```
version: 2 // optional
```
**Response With Version 2:**
```
{
    "message": "Referral stats",
    "data": {
        "referralType": "SIMPLE",
        "referralCode": "psdqc0rg4kmf",
        "allowAmbReq": true,
        "earningSummary": {
            "totalEarnedUSD": 0,
            "totalWithdrawnUSD": 0,
            "totalInProcessWithdrawalUSD": 0,
            "withdrawableUSD": 0,
            "pendingConversionsByToken": []
        },
        "referredUsers": {
            "total": 3,
            "users": [
                {
                    "userAccountId": "11***143",
                    "createdAt": "2025-11-20T07:47:26.906Z"
                },
                {
                    "userAccountId": "11***144",
                    "createdAt": "2025-11-20T07:55:16.544Z"
                },
                {
                    "userAccountId": "11***157",
                    "createdAt": "2025-11-21T07:12:14.397Z"
                }
            ]
        }
    },
    "status": 200
}
```

**Deprecated Response Without Version:**
```
{
    "message": "Referral stats",
    "data": {
        "referralType": "SIMPLE",
        "referralCode": "psdqc0rg4kmf",
        "allowAmbReq": true,
        "earningSummary": {
            "totalEarnedUSD": 0,
            "totalWithdrawnUSD": 0,
            "totalInProcessWithdrawalUSD": 0,
            "withdrawableUSD": 0,
            "pendingConversionsByToken": []
        },
        "referredUsers": {
            "total": 6,
            "users": [
                {
                    "masterPubKey": "****11121",
                    "createdAt": "2025-11-20T02:47:26.906Z"
                },
                {
                    "masterPubKey": "****33998",
                    "createdAt": "2025-11-20T02:55:16.544Z"
                },
                {
                    "masterPubKey": "****9dww8",
                    "createdAt": "2025-11-21T02:12:14.397Z"
                },
                {
                    "masterPubKey": "****sdsff",
                    "createdAt": "2025-11-21T02:12:57.358Z"
                },
                {
                    "masterPubKey": "****e4sff",
                    "createdAt": "2025-11-21T02:15:10.585Z"
                },
                {
                    "masterPubKey": "****e4sff",
                    "createdAt": "2025-11-21T03:01:45.946Z"
                }
            ]
        }
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_getReferralStats)].

## Notifications APIs for User.  
### Get Notifications 
**API:**  
```
{{baseUrl}}/notifications
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but notifications will be retrieved based on the accountId when using version 2, and based on the walletId when no version is provided.

**Params:**
```
id: number // optional
isRead: boolean // optional
scope: enum // optional
pageNum: number // optional
pageSize: number // optional
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Notifications",
    "data": {
        "notifications": [
            {
                "id": 1064006,
                "title": "MRHB Store Order Alert",
                "content": "Your order has been completed successfully. You can visit MRHB store history for further details",
                "isRead": false,
                "scope": "Individual",
                "rawContent": null,
                "createdAt": "2025-11-27T13:23:40.636Z"
            },
            ``` ..................................```
        ]
    },
    "status": 200
}
```
**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Notifications/NotificationsController_getNotifications)].

### Update Notifications 
**API:**  
```
{{baseUrl}}/notifications
```
**Method:** PUT  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will remain the same in both cases, but notifications will be updated based on the accountId when using version 2, and based on the walletId when no version is provided.    

**Params:**
```
ids: number[] // required
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Notifications status updated successfully",
    "data": {
        "notifications": [
            {
                "id": 96108,
                "title": "Transaction notification",
                "content": "You have received 0.01 TON with transaction status FAILED on chain undefined to 0QAm5...ENEOv wallet",
                "notificationHash": "23e6f6d7a3d75be0bc114ed36e5d7d994523c3a0a8e1b86bda4f8f6d6922e26b",
                "isRead": true,
                "scope": "Individual",
                "masterPubKey": "c038a99f4c667bfe8a8d526aaf857a2f6efeff6f3bd5c9c2568",
                "userIds": null,
                "userDeviceIds": null,
                "rawContent": null,
                "createdAt": "2025-11-02T07:19:02.426Z",
                "updatedAt": "2025-11-20T04:49:27.724Z"
            },
             ```.........................```
        ]
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/Notifications/NotificationsController_updateNotificationsStatus)].

### Toggle Push Notifications 
**API:**  
```
{{baseUrl}}/user/toggleNotification
```
**Method:** PUT  
`Note:`
**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.

**Previously**, notifications were managed based on user wallets. We have now shifted this to a device-based approach, meaning a single notification toggle will apply to all wallets associated with that device. One device will now manage notifications for all linked wallets.
  
The **pushNotification** flag will now be taken from the **userDeviceId** object in the response moving forward.   

**Payload:**
```
{
  version: 2 // optional
}
```  

**Response With Version 2:**
```json
{
    "message": "Success",
    "data": {
        "id": "6060952118",
        "deviceId": "sahal_wallet2",
        "masterPubKey": "c038a99f4c667bfe8a8d526aaf857a2f6efeff6f3bd5c9c2568",
        "deviceType": "ANDROID",
        "fcmToken": "sahal",
        "isBlocked": false,
        "pushNotification": true,
        "callSecret": "huE2UOebpiEU",
        "phoneNum": null,
        "email": null,
        "isPhoneNumVerified": false,
        "isEmailVerified": false,
        "isEmail2faEnabled": false,
        "isPhone2faEnabled": false,
        "userApp": "SAHAL",
        "lastActiveTimestamp": null,
        "createdAt": "2025-05-29T07:46:24.989Z",
        "updatedAt": "2025-11-28T06:49:27.729Z",
        "userDeviceId": {
            "id": 819,
            "callSecret": "9Rqx4hSFTTe0",
            "deviceId": "sahal_wallet2",
            "deviceType": "ANDROID",
            "fcmToken": "sahal",
            "isBlocked": false,
            "pushNotification": true,
            "userApp": "SAHAL",
            "lastActiveTimestamp": "1762176222280",
            "createdAt": "2025-11-03T08:37:51.706Z",
            "updatedAt": "2025-11-28T06:49:27.880Z"
        }
    },
    "status": 200
}
```

**Deprecated Response Without Version:**
```json
{
    "message": "Success",
    "data": {
        "id": "6060952118",
        "deviceId": "sahal_wallet2",
        "masterPubKey": "c038a99f4c667bfe8a8d526aaf857a2f6efeff6f3bd5c9c2568",
        "deviceType": "ANDROID",
        "fcmToken": "sahal",
        "isBlocked": false,
        "pushNotification": false,
        "callSecret": "huE2UOebpiEU",
        "phoneNum": null,
        "email": null,
        "isPhoneNumVerified": false,
        "isEmailVerified": false,
        "isEmail2faEnabled": false,
        "isPhone2faEnabled": false,
        "userApp": "SAHAL",
        "lastActiveTimestamp": null,
        "createdAt": "2025-05-29T07:46:24.989Z",
        "updatedAt": "2025-11-28T06:56:12.151Z"
    },
    "status": 200
}
```

**For more detail please visit** [[SWAGGER-DOC](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_getAddresses)].

## Coinformance APIs for User.    

### Get All Portfolios.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/all
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but portfolios will be retrieved based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": {
        "PBNFWOQ": "{\"rb\":0,\"lst\":[\"BNB\",\"BTC\",\"FTM\"],\"paid\":0,\"keyIds\":{}}",
        "HRXG43A": "{\"rb\":0,\"lst\":[\"BNB\",\"BTC\"],\"paid\":0,\"keyIds\":{}}",
        .....................
    },
    "status": 200
}
```

### Update Portfolio.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/update
```
**Method:** PUT  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but portfolio will be updated based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
portId: string // required
lst: string[] // required
rb: number // required
lst: string[] // required
wal: { [key: string]: number } // optional
man: { [key: string]: number } // optional
coinSetId: string // optional
exchId: string // optional
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": {
        "success": true,
        "portId": "EYYHCNY"
    },
    "status": 200
}
```

### Delete Portfolio.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/delete
```
**Method:** DELETE  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but portfolio will be deleted based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
portId: string // required
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": {
        "success": true,
        "portId": "PVIUGOQ"
    },
    "status": 200
}
```

### Get Portfolio Trades.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/trades
```
**Method:** GET  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but trades will be retrieved based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": {},
    "status": 200
}
```

### Portfolio Api.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/api
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but portfolio exchange APIs will be authorized based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
exchId: string // required
k1: string // required
k2: string // required
portId: string // required
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": {
        "success": false,
        "e": "api_invalid"
    },
    "status": 200
}
```

### Portfolios Pay Transactions.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/pay/txs
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but portfolio pay transactions user will be authorized based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
quantity: number //optional 
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": "unknown",
    "status": 200
}
```


### Portfolios Pay.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/pay
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but portfolio pay transactions user will be authorized based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
payingWallet: string // required
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": "",
    "status": 200
}
```

### Portfolios Pay Transaction Done.   
**API:**  
```
{{baseUrl}}/coinformance/portfolios/pay/done
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but portfolio pay transactions user will be authorized based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
payingWallet: string // required
portId: string // required
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Success",
    "data": "",
    "status": 200
}
```
## Earning Withdrawal Request 
### Submit Request for Earning Wthdrawal.   
**API:**  
```
{{baseUrl}}/revenue/earning/withdrawal/request
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 2 has been introduced to support accountId.
**Response** will be the same in both cases, but earning balances will be calculated based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
evm: string // required
version: 2 // optional
```  
**Response:**
```json
{
    "message": "Referral earning withdrawal request submitted successfully",
    "data": {},
    "status": 200
}
```

## NFT 
### Get NFTs.   
**API:**  
```
{{baseUrl}}/supported/addresses/nfts
```
**Method:** POST  
`Note:`

**Version** attribute added in the payload

**Version** will be removed after the upcoming minor release.

**Version** 3 has been introduced to support accountId.
**Response** will be the same in both cases, but wallet validations will be applied based on the accountId when using version 2, and based on the walletId when no version is provided.

**Payload:**
```
walletsInfo: {"evm":"0xfd45742d17eef5fa754364253807989c675b6e17", "svm":"5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd", "btc":"tb1q7pvgnyknwpdjaw26y0lx8tyax0ge4v4kpe77s8" } // required with version 3
walletAddresses: [{"walletAddress":"0xfd45742d17eef5fa754364253807989c675b6e17", "chainType":"evm"},............] // Deprecated and currently will be required with version 2
pageNumber: number // optional
pageSize: number // optional
cursor: string // optional
blockChain: enum // optional
version: 2 || 3 // optional
```  
**Response:**
```json
{
    "message": "Nfts",
    "data": {
        "cursor": "eyJhbGciOiJIUzI1NiJ9.eyJwYWdlIjoxLCJrZXkiOnsid2FsbGV0QWRkcmVzcyI6eyJTIjoiMHhmZDQ1NzQyZDE3ZWVmNWZhNzU0MzY0MjUzODA3OTg5YzY3NWI2ZTE3In0sInRva2VuQWRkcmVzc1Rva2VuSWQiOnsiUyI6IjB4ZWE5MTUyZTQ5MzJkNTk3ZWM0NWM3MWU3OWYwNDc3MjhmZjA4YmMzNDoxIn0sImlzWmVyb0JhbGFuY2UiOnsiUyI6IjB4ZmQ0NTc0MmQxN2VlZjVmYTc1NDM2NDI1MzgwNzk4OWM2NzViNmUxNzpmYWxzZSJ9fX0.xc1z4C2C2M9lmMwV-pgPPtD4cejR45PX7Ldk5cifBk8",
        "nfts": [
            {
                "tokenAddress": "0xea9152e4932d597ec45c71e79f047728ff08bc34",
                "tokenId": "1",
                "quantity": "1",
                "tokenType": "ERC1155",
                "name": "10BNB Reward at web3airdrop.lol",
                "symbol": "10BNB Airdrop at web3airdrop.lol",
                "tokenUri": "https://coral-delicate-lobster-984.mypinata.cloud/ipfs/QmSoESGkLEamLfNmatgXsmfB4vTvviHkzpzf6Aye1aS4xC",
                "tokenMetadata": {
                    "tokenId": "1",
                    "imageUrl": "https://ipfs.io/ipfs/bafkreiejxborpni2k5hankivonwmb2hspshpxw4isbn7w5mi4bvxnidwo4",
                    "tokenUri": "https://coral-delicate-lobster-984.mypinata.cloud/ipfs/QmSoESGkLEamLfNmatgXsmfB4vTvviHkzpzf6Aye1aS4xC",
                    "tokenName": "10BNB Reward at web3airdrop.lol",
                    "description": "Owning this badge indicates that the user has received 10BNB Airdrop. Visit official website：web3airdrop.lol",
                    "attributes": [
                        {
                            "trait_type": "Website",
                            "value": "web3airdrop.lol"
                        }
                    ],
                    "blockChain": 20000714,
                    "contractAddress": "0xea9152e4932d597ec45c71e79f047728ff08bc34",
                    "createdAt": "2025-03-21T06:19:00.421Z"
                }
            }
        ],
        "total": 1
    },
    "status": 200
}
```