# Custom Referral Code Management

## Overview
The Sahal Wallet platform now supports **Custom Referral Codes**, allowing users to personalize their referral identity. This feature coexists with the system-generated random referral codes to provide flexibility while maintaining robust tracking.

### Coexistence of Referral Codes
A critical design aspect of this feature is that **both the system-generated `referralCode` and the user-defined `customReferralCode` are valid identifiers for the platform's referral system.** 
- **Legacy Support:** The original, randomly assigned `referralCode` remains active and can still be used to refer new users.
- **Personalization:** Once a `customReferralCode` is set, users can share this more memorable string. The platform's logic seamlessly recognizes both codes during the registration of new referees.
- **One-Time Assignment:** To ensure stability in the referral network, a user can set their `customReferralCode` **only once**. It cannot be modified after successful assignment.

---

## Set Custom Referral Code API

### Endpoint Specification
API Endpoint: `{{baseUrl}}/user/custom/referral/code`  
**Method:** `PUT`  
**Authentication:** Required (User CallSecret)

### Description
This endpoint assigns a personalized referral code to the user's account. The system validates that the proposed code is unique across all existing standard and custom referral codes in the platform.

### Attributes and Validation
| Attribute | Type | Description | Validation Rules |
| :--- | :--- | :--- | :--- |
| `customReferralCode` | `string` | The personalized referral string desired by the user. | • Required<br>• 12 to 20 characters<br>• Alphanumeric and special characters<br>• No spaces allowed |

---

### Request Payload Example
```json
{
  "customReferralCode": "Satoshi_2024"
}
```

---

**Mock Response:**
```json
{
  "message": "Custom referral code set successfully",
  "data": {
    "userAccount": {
      "id": 21,
      "accountId": "uHdf9mh2coMR",
      "referralCode": "tgapiyndlh7g",
      "customReferralCode": "Satoshi_2024",
      "referralExpiryTime": "1805245102603",
      "referralType": "SIMPLE",
      "commissionRate": 10,
      "referralLevels": {
        "level_1": 10,
        "level_2": 5,
        "level_3": 2
      },
      "ambassadorTier": null,
      "orgId": null,
      "lastActiveTimestamp": "1773709102608",
      "isPortfolioCreated": false,
      "createdAt": "2026-03-17T00:58:22.586Z",
      "updatedAt": "2026-03-17T00:58:22.586Z"
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_setCustomReferralCode)
