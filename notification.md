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

**Params:**
```
version: 2 // optional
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
    "message": "Referral earning withdrawal request submitted successfully",
    "data": "",
    "status": 200
}
```