# Master Public Key (MPK) Refactor   
**Overview**      

This document describes the recent structural improvements made to how Master Public Keys (MPKs) are managed in the application. The motivation for this refactor is to support multiple wallet addresses across different chains while ensuring centralized and maintainable control over the MPK.      

**Why This Change Was Needed**     

Previously, MPKs were stored directly in the User entity or within individual wallet records. However, this caused several limitations:     

* Multiple wallet addresses (across various chains) often used the same MPK, leading to data duplication.

* If MPK generation logic changed or a user’s MPK needed rotation, updating each wallet manually became error-prone and unscalable.

* As support for more chains and wallet types increased, managing MPKs inside wallet records or the user entity became fragile.    

## New Design Highlights
**1.Dedicated Entity:** `UserWallet`

A new entity has been introduced to manage MPKs independently and centrally.   
```
UserWallet {
  id: number
  masterPubKey: string  // store latest master public key
  legacyMasterPubKey: string  // store legacy master public key
  createdAt: Date
  updatedAt: Date
}
```

**2. Centralized Reference**

* Wallets across chains now reference a single MPK entity instead of storing raw key strings.

* The MPK is only stored once and linked via a foreign key relationship.

**3. Automatic Propagation**

* Any future changes to an MPK (e.g. rotated key, updated logic) will automatically affect all linked wallet addresses.

* This prevents inconsistencies and simplifies operations like recovery, key updates, or auditing.  

## Migration Strategy

**During migration:**

* MPKs were extracted from existing users/wallets.

* A UserWallet record was created per master public key (a single record for duplicate master public keys against different wallet addresses).

* Users were updated to reference the new MPK entity.

* Legacy MPK fields were deprecated.   

* Avoid storing public keys in user entities.

* All MPK-related updates should be made in one place.

## Effected End Points:  
### Register User:   
A new attribute **legacyMasterPubKey** has been added to the payload to update old master public keys with newly generated ones.    
**If a legacyMasterPubKey is provided:**

* The system checks for an existing record for **LegacyMasterPubKeys**.

* If a match is found, it is mapped and updated to reference the new **masterPubKey**.

* If no match is found, the legacy key is saved as a new entry along with the associated new masterPubKey. 
 
**Method:** POST     
**API:** 
```
{{baseUrl}}/user/register
```
**Payload:**
```
deviceId: string // Required — Unique identifier for the device.
masterPubKey: string // Required — Master Public Key generated using the latest method.
legacyMasterPubKey: string // Optional — Legacy Master Public Key generated using an older method. If provided, it will be used to locate existing records, replaced with the latest MPK, and linked to associated users.
deviceType: string // Required — Type of device (e.g., iOS, Android).
fcmToken: string // Required — Firebase Cloud Messaging token for push notifications.
```
**Response:**
```
{
    "message": "Success",
    "data": {
        "deviceId": "device_id",
        "masterPubKey": "xpub6cefu6in9zwwjrydgjke6wyuoaypf1a3q2qw6knncbluaj6x9ylbnvedgh18n1fsslxsg8jz1ywhs94cppzmfspfe9otmlviar1tgfjbumg",
        "deviceType": "ANDROID",
        "fcmToken": "fcm_token",
        "callSecret": "eU29ZUXWPlWq",
        "userWalletId": {
            "masterPubKey": "xpub6cefu6in9zwwjrydgjke6wyuoaypf1a3q2qw6knncbluaj6x9ylbnvedgh18n1fsslxsg8jz1ywhs94cppzmfspfe9otmlviar1tgfjbumg",
            "legacyMasterPubKey": "674cce5eaefd3985e98e8929302c5f843c90fb0166c3fa3e527f17e5cb395d2f",
            "id": 120,
            "createdAt": "2025-06-10T02:12:54.588Z",
            "updatedAt": "2025-06-10T02:12:54.588Z"
        },
        "id": "2626676136",
        "isBlocked": false,
        "pushNotification": true,
        "isPhoneNumVerified": false,
        "isEmailVerified": false,
        "isEmail2faEnabled": false,
        "isPhone2faEnabled": false,
        "userApp": "SAHAL",
        "createdAt": "2025-06-10T02:12:54.894Z",
        "updatedAt": "2025-06-10T02:12:54.894Z"
    },
    "status": 200
}
```

### MRHB Store Orders Request:   
**Note:** No action is needed on the frontend           

Initially, the raw master public key was stored directly. Now, it is linked to the user wallet through a relational reference, and all existing history has been synchronized accordingly.     
**Method:** POST    
**APIs:**
```
{{baseUrl}}/store/gift/card/order
{{baseUrl}}/store/operator/order
{{baseUrl}}/store/esim/order

```
**Response:** The original responses cannot be altered   

### Fetch MRHB Store Orders:   
**Note:** No action is needed on the frontend            

Initially, we filtered MRHB store order history based on the raw master public key. Now, it is linked to the user wallet through a relational reference, and filtering is done using the user wallet id.    

**Method:** GET    
**APIs:**
```
{{baseUrl}}/store/gift/card
{{baseUrl}}/store/operator
{{baseUrl}}/store/esim/order
{{baseUrl}}/mrhb/store/order
```
**Response:** The original responses cannot be altered     

### Fetch User Notifications:   
**Note:** No action is needed on the frontend          

Initially, we filtered notification history based on the raw master public key. Now, it is linked to the user wallet through a relational reference, and filtering is done using the user wallet id.    

**Method:** GET     
**API:**
```
{{baseUrl}}/notifications
```
**Response:** The original responses cannot be altered  

### Add Portfolio:   
**Note:** No action is needed on the frontend           

Initially, we store the raw master public key against each port id. Now, it is linked to the user wallet through a relational reference.

**Method:** POST     
**API:**
```
{{baseUrl}}/coinformance/portfolios/add
```
**Response:** The original responses cannot be altered  

### Fetch Portfolios:   
**Note:** No action is needed on the frontend         

Initially, we filtered portfolios based on the raw master public key. Now, it is linked to the user wallet through a relational reference, and filtering is done using the user wallet id.    

**Method:** GET     
**API:**
```
{{baseUrl}}/coinformance/portfolios/all?
```
**Response:** The original responses cannot be altered  


