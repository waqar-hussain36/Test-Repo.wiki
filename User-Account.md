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
    userAccountId: string // Optional. Used to bind the user to an existing account; otherwise, a new account will be created and linked by default.
}
```

**Response:** 
```json
{
    "message": "Success",
    "data": {
        "deviceId": "sjbc656hb",
        "masterPubKey": "02d8312c323221512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
        "legacyMasterPubKey": "02d83c232321512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
        "deviceType": "ANDROID",
        "fcmToken": "fnQYyUunRziJfH0jcWWREf:APA91bG2eDD2A9mRYuzdgpMjQONVa6WrWXbuh-Nl5fhVV1AQVQUXHTW7jfK1pWGfEirKeZkUIy7mMe4Gp0NpDFMCE3S_atj4LwqwGBxKaSQYVXb2HDSC12g",
        "countryId": 167,
        "callSecret": "uMPgXlS1PAh0",
        "userWalletId": {
            "id": 378,
            "masterPubKey": "02d8312c323221512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
            "legacyMasterPubKey": "02d83c232321512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
            "referralCode": "7z1wisdnok76",
            "referralExpiryTime": null,
            "walletType": "SIMPLE",
            "commissionRate": 10,
            "orgId": 1,
            "createdAt": "2025-11-04T05:49:53.938Z",
            "updatedAt": "2025-11-04T05:49:53.938Z",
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
                "updatedAt": "2025-11-04T00:00:03.132Z"
            }
        },
        "lastActiveTimestamp": "1762250372060",
        "userDeviceId": {
            "deviceId": "sjbc656hb",
            "masterPubKey": "02d8312c323221512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
            "legacyMasterPubKey": "02d83c232321512b7cd63b91fea2aa67efb59852e891fe881c76361d06e955284f3afbdb2",
            "deviceType": "ANDROID",
            "referralCode": "lbwo02dgyled",
            "fcmToken": "fnQYyUunRziJfH0jcWWREf:APA91bG2eDD2A9mRYuzdgpMjQONVa6WrWXbuh-Nl5fhVV1AQVQUXHTW7jfK1pWGfEirKeZkUIy7mMe4Gp0NpDFMCE3S_atj4LwqwGBxKaSQYVXb2HDSC12g",
            "countryId": 167,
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
                    "updatedAt": "2025-11-04T00:00:03.132Z"
                },
                "accountId": "iPrishGm1NLq",
                "referralCode": "jgbbcvyj1jp0",
                "id": 890,
                "referralType": "SIMPLE",
                "createdAt": "2025-11-04T09:59:32.041Z",
                "updatedAt": "2025-11-04T09:59:32.041Z"
            },
            "callSecret": "n7BqmGmEpmOD",
            "id": 828,
            "isBlocked": false,
            "pushNotification": true,
            "userApp": "SAHAL",
            "lastActiveTimestamp": "1762227581888",
            "createdAt": "2025-11-04T09:59:32.049Z",
            "updatedAt": "2025-11-04T09:59:32.049Z"
        },
        "id": "9338306412",
        "isBlocked": null,
        "pushNotification": null,
        "isPhoneNumVerified": null,
        "isEmailVerified": null,
        "isEmail2faEnabled": null,
        "isPhone2faEnabled": null,
        "userApp": "SAHAL",
        "createdAt": "2025-11-04T09:59:32.061Z",
        "updatedAt": "2025-11-04T09:59:32.061Z"
    },
    "status": 200
}
```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_register)

### Bulk Register User and wallets with addresses. 
Registers multiple users along with their corresponding wallet addresses in a single request. Each entry must contain valid user information and an associated wallet address. Upon successful processing, all users will be created and linked to their respective wallets.    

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

**Response:**
```json
{
    "message": "Users registered successfully with their wallet addresses",
    "data": {
        "users": [
            {
                "deviceId": "02f235232388806843",
                "deviceType": "ANDROID",
                "referralCode": "anh2oowewvz2",
                "fcmToken": "dummy",
                "countryId": 167,
                "callSecret": "SYFLeT7X781h",
                "masterPubKey": "xpub03a0823716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                "userWalletId": {
                    "id": 377,
                    "masterPubKey": "xpub03a0823716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a0871236ad89b588fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "referralCode": "nwcxsnmulx8m",
                    "referralExpiryTime": "1793771375472",
                    "walletType": "SIMPLE",
                    "commissionRate": 10,
                    "orgId": 1,
                    "createdAt": "2025-11-04T05:49:33.440Z",
                    "updatedAt": "2025-11-04T05:49:33.440Z",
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
                        "updatedAt": "2025-11-04T00:00:03.132Z"
                    }
                },
                "lastActiveTimestamp": "1762251215589",
                "userDeviceId": {
                    "deviceId": "02f235232388806843",
                    "deviceType": "ANDROID",
                    "referralCode": "anh2oowewvz2",
                    "fcmToken": "dummy",
                    "countryId": 167,
                    "userAccountId": {
                        "commissionRate": 10,
                        "referredBy": {
                            "id": 733,
                            "referralCode": "anh2oowewvz2",
                            "referralType": "SIMPLE",
                            "orgId": null
                        },
                        "referralExpiryTime": 1793787215572,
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
                            "updatedAt": "2025-11-04T00:00:03.132Z"
                        },
                        "accountId": "mCJXVhlCLNs4",
                        "referralCode": "7cavxfxvb9a6",
                        "id": 891,
                        "referralType": "SIMPLE",
                        "createdAt": "2025-11-04T10:13:35.566Z",
                        "updatedAt": "2025-11-04T10:13:35.566Z"
                    },
                    "callSecret": "vIa7mU2rb3QZ",
                    "id": 829,
                    "isBlocked": false,
                    "pushNotification": true,
                    "userApp": "SAHAL",
                    "lastActiveTimestamp": "1762227581888",
                    "createdAt": "2025-11-04T10:13:35.566Z",
                    "updatedAt": "2025-11-04T10:13:35.566Z"
                },
                "id": "6582044145",
                "phoneNum": null,
                "email": null,
                "isBlocked": null,
                "pushNotification": null,
                "isPhoneNumVerified": null,
                "isEmailVerified": null,
                "isEmail2faEnabled": null,
                "isPhone2faEnabled": null,
                "userApp": "SAHAL",
                "createdAt": "2025-11-04T10:13:35.566Z",
                "updatedAt": "2025-11-04T10:13:35.566Z",
                "walletAddresses": {
                    "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
                    "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
                    "btc": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0",
                    "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH"
                }
            }
        ]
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
    "users": [
      {
        "userWalletId": {
          "masterPubKey": "xpu12b03a08716a11d89b588fqwbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
          "legacyMasterPubKey": "03a0871216ad89b58811fbfd0e4790qw75fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
          "referralCode": "r8ahoyjbi4ah",
          "id": 374,
          "walletType": "SIMPLE",
          "createdAt": "2025-11-03T22:43:06.317Z",
          "updatedAt": "2025-11-03T22:43:06.317Z"
        },
        "lastActiveTimestamp": "1762227786559",
        "userDeviceId": {
          "id": 683,
          "callSecret": "KGULPa3nvRdf",
          "deviceId": "02f5f56b05232388806843",
          "deviceType": "ANDROID",
          "fcmToken": "dummy",
          "isBlocked": false,
          "pushNotification": true,
          "userApp": "SAHAL",
          "lastActiveTimestamp": "1762176222280",
          "createdAt": "2025-11-03T08:35:18.559Z",
          "updatedAt": "2025-11-03T08:35:18.559Z",
          "userAccountId": {
            "id": 879,
            "accountId": "QBOe91eKbDHP",
            "referralCode": "zwgpyql6roou",
            "referralExpiryTime": "1793763128926",
            "referralType": "SIMPLE",
            "commissionRate": 10,
            "orgId": 1,
            "createdAt": "2025-11-03T22:32:07.662Z",
            "updatedAt": "2025-11-03T22:32:07.662Z"
          }
        },
        "id": "3611552587",
        "createdAt": "2025-11-03T22:43:06.317Z",
        "updatedAt": "2025-11-03T22:43:06.317Z",
        "walletAddresses": {
          "evm": "0xfd45742d17eef5fa754364253807989c675b6e17",
          "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
          "btc": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0",
          "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH"
        }
      }
    ]
  },
  "status": 200
}
```
To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_bulkRegisterWalletsWithAddresses)
