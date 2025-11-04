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
            "id": "6486530255",
            "createdAt": "2025-11-04T13:39:55.070Z",
            "updatedAt": "2025-11-04T13:39:55.070Z",
            "userDeviceId": {
                "deviceId": "02f1rd8806843",
                "deviceType": "ANDROID",
                "referralCode": "gbs68f6dhdbt",
                "fcmToken": "dummy",
                "socialLoginId": {
                    "id": 9,
                    "socialId": "1862115887316369408",
                    "displayName": "zaigham_mrhb",
                    "username": "zaigham_mrhb",
                    "email": null,
                    "secretKey": "fae812bc1619",
                    "socialProvider": "Twitter",
                    "createdAt": "2024-11-28T08:39:14.990Z",
                    "updatedAt": "2024-11-28T08:39:14.990Z"
                },
                "countryId": 137,
                "userAccountId": {
                    "commissionRate": 10,
                    "referredBy": {
                        "id": 1000,
                        "referralCode": "gbs68f6dhdbt",
                        "referralType": "SIMPLE",
                        "orgId": null
                    },
                    "referralExpiryTime": 1793817595118,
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
                        "updatedAt": "2025-11-03T19:00:03.132Z"
                    },
                    "accountId": "UzEnCacRWaMV",
                    "referralCode": "vo6wjndvfkbq",
                    "id": 1001,
                    "referralType": "SIMPLE",
                    "createdAt": "2025-11-04T13:39:55.070Z",
                    "updatedAt": "2025-11-04T13:39:55.070Z"
                },
                "callSecret": "BvvoywXiE0Ef",
                "id": 835,
                "isBlocked": false,
                "pushNotification": true,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1762252369281",
                "createdAt": "2025-11-04T13:39:55.070Z",
                "updatedAt": "2025-11-04T13:39:55.070Z"
            },
            "userWalletId": [
                {
                    "id": 402,
                    "masterPubKey": "xpub03dd3a082r371226adb588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a08337dd1236ad8r922b8fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "createdAt": "2025-11-04T13:39:55.070Z",
                    "updatedAt": "2025-11-04T13:39:55.070Z",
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
            "id": "7788855874",
            "createdAt": "2025-11-04T13:02:22.398Z",
            "updatedAt": "2025-11-04T13:22:56.328Z",
            "userDeviceId": {
                "id": 833,
                "callSecret": "gOKykxvekoQB",
                "deviceId": "02f235228806843",
                "deviceType": "ANDROID",
                "fcmToken": "dummy",
                "isBlocked": false,
                "pushNotification": true,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1762252369281",
                "createdAt": "2025-11-04T12:09:16.234Z",
                "updatedAt": "2025-11-04T12:09:16.234Z",
                "userAccountId": {
                    "id": 999,
                    "accountId": "aDTcpWeTGIRT",
                    "referralCode": "ipjlrgsktjwh",
                    "referralExpiryTime": "1793814974982",
                    "referralType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": null,
                    "createdAt": "2025-11-04T12:56:14.544Z",
                    "updatedAt": "2025-11-04T12:56:14.544Z",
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
                        "updatedAt": "2025-11-03T19:00:03.132Z"
                    },
                    "referredBy": {
                        "id": 991,
                        "referralCode": "qygo3zxuzkeg",
                        "referralType": "SIMPLE",
                        "orgId": null
                    }
                },
                "socialLoginId": null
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
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_bulkRegisterWalletsWithAddresses)
