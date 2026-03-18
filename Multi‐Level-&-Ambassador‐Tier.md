# Sahal Config

Sahal configurations manage global settings for the platform, including referral levels, ambassador tiers, and eligibility criteria.

## Admin APIs
### Get Sahal Config
**Description:** Retrieves the global Sahal configurations such as referral levels, ambassador tiers, and the ambassador eligibility criteria.

**API Endpoint:** `{{baseUrl}}/sahal/config`  
**Method:** `GET`  
**Auth:** AdminAuthGuard (Authorization header required).        

**Payload (Query):**  
No filters applied.

**Response:**
```json
{
    "message": "sahal config",
    "data": {
        "sahalConfig": {
            "id": 1,
            "referralConfig": {
                "ambassadorTiers": {
                    "tier_1": {
                        "commission": 10,
                        "maxTierLimitUsd": 1000
                    },
                    "tier_2": {
                        "commission": 20,
                        "maxTierLimitUsd": 2000
                    },
                    "tier_3": {
                        "commission": 30,
                        "maxTierLimitUsd": 3000
                    },
                    "tier_4": {
                        "commission": 40,
                        "maxTierLimitUsd": 4000
                    },
                    "elite": {
                        "commission": 50,
                        "maxTierLimitUsd": 5000
                    }
                },
                "ambassadorEligibilityCriteria": {
                    "minReferrals": 500
                },
                "referralLevels": {
                    "level_1": 10,
                    "level_2": 5,
                    "level_3": 2
                }
            },
            "createdAt": "2026-03-11T05:42:27.759Z",
            "updatedAt": "2026-03-15T16:46:17.748Z"
        }
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Config/SahalConfigController_getSahalConfig)

---
### Update Sahal Config
**Description:** Updates the global Sahal configurations, including Ambassador tier rules (`ambassadorTiers`), criteria required to become an Ambassador (`ambassadorEligibilityCriteria`), and regular referral commission structure (`referralLevels`). Only administrators can access this endpoint.

**API Endpoint:** `{{baseUrl}}/sahal/config`  
**Method:** `PUT`  
**Auth:** AdminAuthGuard (Authorization header required).

**Payload (JSON Body):**
- `referralConfig` *(object, required)*: Container for referral configuration settings.
  - `ambassadorTiers` *(object, required)*: Configuration for each tier (`tier_1`, `tier_2`, `tier_3`, `tier_4`, `elite`).
    - `commission` *(number, required)*: Commission percentage awarded to an Ambassador in this tier.
    - `maxTierLimitUsd` *(number, required)*: The cumulative revenue limit required to progress *out* of this tier.
  - `ambassadorEligibilityCriteria` *(object, required)*: Rules governing how regular users become Ambassadors.
    - `minReferrals` *(number, required)*: Minimum number of revenue-generating referred users required.
  - `referralLevels` *(object, required)*: System-wide commission rates for multi-level simple referrers.
    - `level_1` *(number, required)*: Commission percentage for direct referrals.
    - `level_2` *(number, required)*: Commission percentage for 2nd-degree referrals.
    - `level_3` *(number, required)*: Commission percentage for 3rd-degree referrals.

**Example Payload:**
```json
{
    "referralConfig": {
        "ambassadorTiers": {
            "tier_1": {
                "commission": 10,
                "maxTierLimitUsd": 1000
            },
            "tier_2": {
                "commission": 20,
                "maxTierLimitUsd": 2000
            },
            "tier_3": {
                "commission": 30,
                "maxTierLimitUsd": 3000
            },
            "tier_4": {
                "commission": 40,
                "maxTierLimitUsd": 4000
            },
            "elite": {
                "commission": 50,
                "maxTierLimitUsd": 5000
            }
        },
        "ambassadorEligibilityCriteria": {
            "minReferrals": 500
        },
        "referralLevels": {
            "level_1": 10,
            "level_2": 5,
            "level_3": 2
        }
    }
}
```

**Response:**
```json
{
    "message": "sahal config updated",
    "data": {
        "sahalConfig": {
            "id": 1,
            "referralConfig": { ... },
            "createdAt": "2026-03-11T05:42:27.759Z",
            "updatedAt": "2026-03-15T16:46:17.748Z"
        }
    },
    "status": 200
}
```
To view the detailed response schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Config/SahalConfigController_updateSahalConfig)         

---

# User     
## User APIs         
### Get Referral Stats
- **Description:** Returns the current user's referral statistics (e.g., number of referred users, total earnings).        
**NOTE:**         
`ambassadorTier` is returned for `AMBASSADOR` referral types; otherwise, `referralLevels` info is returned in the response.”.            

API: `{{baseUrl}}/user/referral/stats`              
Method: `GET`                         
Auth: `UserAuthGuard` (Authorization header)           

**Response:**
```json
{
    "message": "Referral stats",
    "data": {
        "referralType": "AMBASSADOR",
        "referralCode": "fzmihpbenv4b",
        "successfulReferrals": 2,
        "customReferralCode": "customReferralCode",
        "referralLevels": { // Returned when referralType is SIMPLE
            "level_1": 10
            "level_2": 5
            "level_3": 2
        }
        "ambassadorTier": { // Returned when referralType is AMBASSADOR
            "currentTier": {
                "tierName": "tier_1",
                "commission": 10,
                "maxTierLimitUsd": 1000
            },
            "nextTier": {
                "tierName": "tier_2",
                "commission": 20,
                "maxTierLimitUsd": 2
            }
        },
        "allowAmbReq": false,
        "earningSummary": {
            "totalEarnedUSD": 0,
            "totalWithdrawnUSD": 0,
            "totalInProcessWithdrawalUSD": 0,
            "withdrawableUSD": 0,
            "pendingConversionsByToken": []
        },
        "referredUsers": {
            "total": 13,
            "users": [
                {
                    "userAccountId": "Iy***Uly",
                    "createdAt": "2026-03-16T10:23:49.312Z"
                },
                 ......
            ]
        }
    },
    "status": 200
}
```     
To view the detailed response schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_getReferralStats)

### Set Custom Referral Code API

**Overview**         
The Sahal Wallet platform now supports **Custom Referral Codes**, allowing users to personalize their referral identity. This feature coexists with the system-generated random referral codes to provide flexibility while maintaining robust tracking.

**Coexistence of Referral Codes**          
A critical design aspect of this feature is that **both the system-generated `referralCode` and the user-defined `customReferralCode` are valid identifiers for the platform's referral system.** 
- **Legacy Support:** The original, randomly assigned `referralCode` remains active and can still be used to refer new users.
- **Personalization:** Once a `customReferralCode` is set, users can share this more memorable string. The platform's logic seamlessly recognizes both codes during the registration of new referees.
- **One-Time Assignment:** To ensure stability in the referral network, a user can set their `customReferralCode` **only once**. It cannot be modified after successful assignment.

**Note:**
* The `referralCode` field will contain a system-generated value.

* The `customReferralCode` field will initially be null.

* The frontend may allow users to set a custom referral code only if the `customReferralCode` is null.

* Once a custom referral code has been set, it cannot be modified again.

* The frontend should display the `customReferralCode` if it is available, otherwise it should display the `referralCode`.

---
**Endpoint Specification**        
API Endpoint: `{{baseUrl}}/user/custom/referral/code`  
**Method:** `PUT`  
**Authentication:** Required (User CallSecret)

**Description**         
This endpoint assigns a personalized referral code to the user's account. The system validates that the proposed code is unique across all existing standard and custom referral codes in the platform.

**Attributes and Validation**            
| Attribute | Type | Description | Validation Rules |
| :--- | :--- | :--- | :--- |
| `customReferralCode` | `string` | The personalized referral string desired by the user. | • Required<br>• 3 to 20 characters<br>• Alphanumeric and special characters<br>• No spaces allowed |

---

**Request Payload Example**           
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

## Admin APIs

### Update Ambassador Request
**Description:** Allows administrators to evaluate (Approve/Reject) a pending Ambassador request. Through this endpoint, an admin assigns the ambassador a specific operating tier (`ambassadorTier`) and optionally attaches an admin note concerning the decision.

**API Endpoint:** `{{baseUrl}}/admin/ambassador/request`  
**Method:** `PUT`  
**Auth:** AdminAuthGuard (Authorization header required).

**Payload (JSON Body):**
- `ambassadorTier` *(enum, required)*: Defines the specific tier an approved Ambassador is placed in.
  - Accepted values: `tier_1`, `tier_2`, `tier_3`, `tier_4`, `elite`
- `status` *(enum, required)*: The new status of the user's Ambassador request.
  - Accepted values: `PENDING`, `APPROVED`, `REJECTED`, `DEBATABLE`
- `adminNote` *(string, optional)*: A custom note or reason left by the administrator regarding the status update.

**Example Payload:**
```json
{
    "ambassadorTier": "tier_1",
    "status": "APPROVED",
    "adminNote": "approve with custom note"
}
```

**Response:**
```json
{
    "message": "Ambassador request updated",
    "data": {
        "ambReq": {
            "id": 39,
            "fullName": "maha",
            "email": "a@gamilc.com",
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
            "createdAt": "2025-11-06T00:53:18.454Z",
            "updatedAt": "2025-12-02T02:45:58.135Z",
            "userAccountId": {
                "id": 3854,
                "referralCode": "vkpwkdlodjj4",
                "referralExpiryTime": "1796196512639",
                "referralType": "AMBASSADOR",
                "commissionRate": 10,
                "orgId": null,
                "createdAt": "2025-05-29T07:46:24.989Z",
                "updatedAt": "2025-12-12T08:12:51.643Z",
                "ambassadorTier": {
                    "tierName": "tier_1",
                    "commission": 10,
                    "maxTierLimitUsd": 1000
                }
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
                "updatedAt": "2026-03-14T19:00:32.989Z"
            }
        }
    },
    "status": 200
}
```

To view the detailed response schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_updateAmbassadorRequest)   

---

### Mark Referral Account As Ambassador                 
**Description:** Manually overrides standard rules to immediately promote an existing User Account to an Ambassador status. Using this endpoint, the admin directly assigns an `ambassadorTier` rather than evaluating an external application request.

**API Endpoint:** `{{baseUrl}}/admin/account/ambassador`  
**Method:** `PUT`  
**Auth:** AdminAuthGuard (Authorization header required).

**Payload (JSON Body):**
- `id` *(number, required)*: The unique database `id` of the UserAccount entity being promoted.
- `ambassadorTier` *(enum, required)*: The specific tier the user is being assigned to. 
  - Accepted values: `tier_1`, `tier_2`, `tier_3`, `tier_4`, `elite`

**Example Payload:**
```json
{
    "id": 3624,
    "ambassadorTier": "tier_2"
}
```

**Response:**
```json
{
    "userAccount": {
        "id": 3624,
        "referralCode": "i3fw0luzlr8i",
        "referralExpiryTime": null,
        "referralType": "AMBASSADOR",
        "referralLevels": null,
        "ambassadorTier": {
            "tierName": "tier_2",
            "commission": 20,
            "maxTierLimitUsd": 2000
        },
        "orgId": null,
        "lastActiveTimestamp": "1772150413777",
        "isPortfolioCreated": true,
        "createdAt": "2025-12-02T00:28:22.768Z",
        "updatedAt": "2026-02-26T19:00:13.777Z"
    }
}
```

To view the detailed response schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User%20Admin/AdminController_markReferralAccountAsAmbassador)  