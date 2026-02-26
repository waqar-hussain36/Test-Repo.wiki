# Sahal Give

**Module Purpose:**  
Sahal Give is a comprehensive donation management system that enables organizations to receive on-chain donations. It provides APIs to manage donation metadata (donation types, organizations, wallet addresses) and allows users to record and track their blockchain-based donations with automatic transaction verification.

For Swagger details, see: [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/)

---
## Data Integrity & Cascading Deletes

The Sahal Give module implements strict data integrity rules using soft deletes to prevent orphaned records while preserving historical donation data:

### Donation Type Deletion Cascade

When a donation type is soft-deleted:
- ✅ All organization-donation type mappings (`OrgDonationType`) associated with the donation type are soft-deleted
- ✅ All wallet addresses associated with those mappings are soft-deleted
- ✅ User donations remain intact for historical record-keeping
- ✅ This ensures complete cleanup while preserving donation history

### Organization Deletion Cascade

When an organization is soft-deleted:
- ✅ All organization-donation type mappings (`OrgDonationType`) associated with the organization are soft-deleted
- ✅ All wallet addresses associated with those mappings are soft-deleted
- ✅ User donations remain intact for historical record-keeping
- ✅ This ensures complete cleanup while preserving donation history

### Organization Donation Type Deletion Cascade

When an organization-donation type mapping is soft-deleted:
- ✅ All wallet addresses (`WalletAddress`) associated with the mapping are automatically soft-deleted
- ✅ User donations remain intact and retain references for historical purposes
- ✅ This maintains referential integrity while preserving donation records

### Wallet Address Deletion Cascade

When a wallet address is soft-deleted:
- ✅ User donations remain intact and retain references to the wallet address
- ✅ Historical donation records are preserved for audit and reporting purposes
- ✅ This ensures donation history is never lost, even when wallet addresses are removed
---

## Donation Type

Donation types define the categories of charitable giving (e.g., Zakat, Sadaqah). This section provides APIs for users to view available donation types and for administrators to manage them.

### User APIs

#### Get Donation Types

**API:** `{{baseUrl}}/sahal/give/donation/type`  
**Method:** `GET`  
**Auth:** `UserAuthGuard` (Authorization header)

**Payload (Query):**

```json
{
  id: number // optional
  slug: string // optional
  search: string // optional, search by name or slug
  pageNum: number // optional, default 0
  pageSize: number // optional, default 10
}
```

**Response:**

```json
{
  "message": "Donation types listed successfully",
  "data": {
    "donationTypes": [
      {
        "id": 1,
        "slug": "zakat-al-fiter",
        "name": "zakat",
        "description": "description",
        "logoUrl": "https://example.com/logo.png",
        "isActive": false,
        "createdAt": "2026-02-16T14:04:51.001Z",
        "updatedAt": "2026-02-16T14:04:51.001Z"
      }
    ]
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Donation%20Type/DonationTypeController_getDonationTypes)

---

### Admin APIs

#### Create Donation Type

**API:** `{{baseUrl}}/admin/sahal/give/donation/type`  
**Method:** `POST`  
**Auth:** `AdminAuthGuard`

**Payload:**

```json
{
  slug: string // required, lower-case, [a-z-], unique
  name: string // required, 1–150 chars
  description: string // required, 1–500 chars
  isActive: boolean // optional, default true
  logoUrl: string // optional
}
```

**Response:**

```json
{
  "message": "Donation type created successfully",
  "data": {
    "donationType": {
      "slug": "zakat-al-fiter",
      "name": "zakat",
      "description": "description",
      "isActive": false,
      "logoUrl": "https://example.com/logo.png",
      "id": 1,
      "createdAt": "2026-02-16T14:04:51.001Z",
      "updatedAt": "2026-02-16T14:04:51.001Z",
      "deletedAt": null
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Donation%20Type/AdminDonationTypeController_createDonationType)

#### Get Donation Types

**API:** `{{baseUrl}}/admin/sahal/give/donation/type`  
**Method:** `GET`  
**Auth:** `AdminAuthGuard`

**Payload (Query):**

```json
{
  id: number // optional
  slug: string // optional
  isActive: boolean // optional
  search: string // optional, search by name or slug
  pageNum: number // optional, default 0
  pageSize: number // optional, default 10
}
```

**Response:**

```json
{
  "message": "Donation types listed successfully",
  "data": {
    "donationTypes": [
      {
        "id": 1,
        "slug": "zakat-al-fiter",
        "name": "zakat",
        "description": "description",
        "logoUrl": "https://example.com/logo.png",
        "isActive": false,
        "createdAt": "2026-02-16T14:04:51.001Z",
        "updatedAt": "2026-02-16T14:04:51.001Z"
      }
    ]
  },
  "status": 200
}
```
To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Donation%20Type/AdminDonationTypeController_getDonationTypes)

#### Update Donation Type

**API:** `{{baseUrl}}/admin/sahal/give/donation/type`  
**Method:** `PUT`  
**Auth:** `AdminAuthGuard`

**Payload:**

```json
{
  id: number // required
  name: string // optional
  slug: string // optional
  description: string // optional
  isActive: boolean // optional
  logoUrl:  string // optional
}
```

**Response:**

```json
{
  "message": "Donation type updated successfully",
  "data": {
    "donationType": {
      "id": 1,
      "slug": "zakat-fitr",
      "name": "Zakat Fitr",
      "description": "Donation category for Zakat ul Fitr",
      "isActive": true,
      "logoUrl": "https://example.com/logo.png",
      "createdAt": "2026-02-11T12:00:00.000Z",
      "updatedAt": "2026-02-11T12:00:00.000Z"
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Donation%20Type/AdminDonationTypeController_updateDonationType)

#### Delete Donation Type

**API:** `{{baseUrl}}/admin/sahal/give/donation/type`  
**Method:** `DELETE`  
**Auth:** `AdminAuthGuard`

**Payload (Query):**

```json
{
  id: number // required
}
```

**Response:**

```json
{
  "message": "Donation type deleted successfully",
  "data": {},
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Donation%20Type/AdminDonationTypeController_deleteDonationType)

---

## Organization

Organizations represent charitable entities that receive donations. This section allows users to discover organizations and enables administrators to create and manage organization profiles with their contact information and branding.

### User APIs

#### Get Organizations

**API:** `{{baseUrl}}/sahal/give/org`  
**Method:** `GET`  
**Auth:** `UserAuthGuard`

**Payload (Query):**

```json
{
  id: number // optional
  slug: string // optional
  search: string // optional, search by name or slug
  pageNum: number // optional
  pageSize: number // optional
}
```

**Response:**

```json
{
  "message": "Organizations listed successfully",
  "data": {
    "organizations": [
      {
        "id": 1,
        "slug": "sahal-foundation",
        "name": "Sahal Foundation",
        "description": "A nonprofit organization focused on community development and aid.",
        "contactEmail": "contact@sahal.org",
        "isActive": true,
        "logoUrl": "https://example.com/logo.png",
        "link": "https://example.com",
        "createdAt": "2026-02-11T12:00:00.000Z",
        "updatedAt": "2026-02-11T12:00:00.000Z"
      }
    ]
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Organization/OrganizationController_getOrganizations)

---

### Admin APIs

#### Create Organization

**API:** `{{baseUrl}}/admin/sahal/give/org`  
**Method:** `POST`  
**Auth:** `AdminAuthGuard`

**Payload:**

```json
{
  slug: string // required, lower-case, [a-z0-9-], unique
  name: string // required
  description: string // required
  logoUrl: string // optional
  link: string // optional
  contactEmail: string // optional
  isActive: boolean // optional
}
```

**Response:**

```json
{
  "message": "Organization created successfully",
  "data": {
    "organization": {
      "id": 1,
      "slug": "sahal-foundation",
      "name": "Sahal Foundation",
      "description": "A nonprofit organization focused on community development and aid.",
      "logoUrl": "https://example.com/logo.png"
      "link": "https://example.com",
      "contactEmail": "contact@sahal.org",
      "isActive": true,
      "createdAt": "2026-02-11T12:00:00.000Z",
      "updatedAt": "2026-02-11T12:00:00.000Z"
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization/AdminOrganizationController_createOrganization)

#### Get Organizations

**API:** `{{baseUrl}}/admin/sahal/give/org`  
**Method:** `GET`  
**Auth:** `AdminAuthGuard`

**Payload (Query):**

```json
{
  id: number // optional
  slug: string // optional
  contactEmail: string // optional
  isActive: boolean // optional
  search: string // optional, search by name or slug
  pageNum: number // optional
  pageSize: number // optional
}
```

**Response:**

```json
{
  "message": "Organizations listed successfully",
  "data": {
    "organizations": [
      {
        "id": 1,
        "slug": "sahal-foundation",
        "name": "Sahal Foundation",
        "description": "A nonprofit organization focused on community development and aid.",
        "contactEmail": "contact@sahal.org",
        "isActive": true,
        "logoUrl": "https://example.com/logo.png",
        "link": "https://example.com",
        "createdAt": "2026-02-11T12:00:00.000Z",
        "updatedAt": "2026-02-11T12:00:00.000Z"
      }
    ]
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization/AdminOrganizationController_getOrganizations)

#### Update Organization

**API:** `{{baseUrl}}/admin/sahal/give/org`  
**Method:** `PUT`  
**Auth:** `AdminAuthGuard`

**Payload:**

```json
{
  id: number // required
  name: string // optional
  logoUrl: string // optional
  slug: string // optional
  description: string // optional
  contactEmail: string // optional
  isActive: boolean // optional
}
```

**Response:**

```json
{
  "message": "Organization updated successfully",
  "data": {
    "organization": {
      "id": 1,
      "slug": "sahal-foundation",
      "name": "Sahal Foundation",
      "logoUrl": "https://example.com/logo.png"
      "description": "A nonprofit organization focused on community development and aid.",
      "contactEmail": "contact@sahal.org",
      "isActive": true
    }
  },
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization/AdminOrganizationController_updateOrganization)

#### Delete Organization

**API:** `{{baseUrl}}/admin/sahal/give/org`  
**Method:** `DELETE`  
**Auth:** `AdminAuthGuard`

**Payload (Query):**

```json
{
  id: number // required
}
```

**Response:**

```json
{
  "message": "Organization deleted successfully",
  "data": {},
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization/AdminOrganizationController_deleteOrganization)

---

## Organization Donation Type

Organization Donation Type mappings connect organizations with specific donation types and their associated wallet addresses for different blockchain networks. This enables organizations to receive donations for specific causes (e.g., Zakat) across multiple chains (EVM, SVM, BTC).

### User APIs

#### Get Organization Donation Types

**API:** `{{baseUrl}}/sahal/give/org/donation/type`  
**Method:** `GET`  
**Auth:** `UserAuthGuard`

**Payload (Query):**

```json
{
  id: number // optional
  orgId: number // optional
  donationTypeId: number // optional
  chainType: string // optional, enum CHAIN_TYPES
  search: string // optional, by org name/slug, address
  pageNum: number // optional
  pageSize: number // optional
}
```

**Response (simplified):**

```json
{
    "message": "Organization donation types listed successfully",
    "data": {
        "organizations": [
            {
                "id": 1,
                "name": "sahal-foundation",
                "slug": "sahal-foundation",
                "description": "A nonprofit organization focused on community development and aid",
                "contactEmail": null,
                "logoUrl": "https://example.com/logo.png",
                "isActive": true,
                "createdAt": "2026-02-16T14:08:24.846Z",
                "updatedAt": "2026-02-16T14:08:24.846Z",
                "orgDonationTypes": [
                    {
                        "id": 1,
                        "isActive": true,
                        "createdAt": "2026-02-16T14:09:52.986058",
                        "updatedAt": "2026-02-16T14:09:52.986058",
                        "donationTypeId": {
                            "id": 1,
                            "name": "zakat",
                            "slug": "zakat-al-fiter",
                            "description": "description",
                            "isActive": false
                        },
                        "walletAddresses": [
                            {
                                "id": 1,
                                "address": "DAdmbuHd2Viw6bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                                "chainType": "svm",
                                "label": null,
                                "isActive": true,
                                "createdAt": "2026-02-16T14:09:52.986058",
                                "updatedAt": "2026-02-16T14:09:52.986058"
                            }
                        ]
                    }
                ]
            }
        ]
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Organization%20Donation%20Type/OrganizationDonationTypeController_getOrganizationDonationTypes)

---

### Admin APIs

#### Create Organization Donation Type with Wallet Addresses

**API:** `{{baseUrl}}/admin/sahal/give/org/donation/type`  
**Method:** `POST`  
**Auth:** `AdminAuthGuard`

**Payload:**

```json
{
  orgId: number // required
  donationTypeId: number // required
  isActive: boolean // optional, default true
  walletAddresses: [
    {
      chainType: enum // required and possible enums are(evm, svm, btc)
      walletAddress: string // required
      label: string // optional
      walletIsActive: boolean // optional, default true
    }
  ] // required, unique chainType per mapping
}
```

**Response (simplified):**

```json
{
    "message": "Organization donation type with wallet address created successfully",
    "data": {
        "orgDonationType": {
            "id": 1,
            "isActive": true,
            "createdAt": "2026-02-16T14:09:52.986Z",
            "updatedAt": "2026-02-16T14:09:52.986Z",
            "orgId": {
                "id": 1,
                "name": "sahal-foundation",
                "logoUrl": "https://example.com/logo.png",
                "description": "A nonprofit organization focused on community development and aid",
                "slug": "sahal-foundation",
                "contactEmail": null,
                "isActive": true,
                "createdAt": "2026-02-16T14:08:24.846Z",
                "updatedAt": "2026-02-16T14:08:24.846Z"
            },
            "donationTypeId": {
                "id": 1,
                "name": "zakat",
                "slug": "zakat-al-fiter",
                "description": "description",
                "isActive": false,
                "createdAt": "2026-02-16T14:04:51.001Z",
                "updatedAt": "2026-02-16T14:04:51.001Z"
            },
            "walletAddresses": [
                {
                    "id": 1,
                    "address": "DAdmbuHd2Viw6bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                    "chainType": "svm",
                    "label": null,
                    "isActive": true,
                    "createdAt": "2026-02-16T14:09:52.986Z",
                    "updatedAt": "2026-02-16T14:09:52.986Z"
                }
            ]
        }
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization%20Donation%20Type/AdminOrganizationDonationTypeController_createOrganizationDonationType)

#### Get Organization Donation Types

**API:** `{{baseUrl}}/admin/sahal/give/org/donation/type`  
**Method:** `GET`  
**Auth:** `AdminAuthGuard`

**Payload (Query):**

```json
{
  id: number
  orgId: number // optional
  donationTypeId: number // optional
  contactEmail: string // optional
  chainType: enum // optional nd possible enums are(evm, svm, btc)
  isActive: boolean // optional
  walletIsActive: boolean // optional
  orgIsActive: boolean // optional
  search: string // optional, search by name or slug
  pageNum: number // optional
  pageSize: number // optional
}
```

**Response (simplified):**

```json
{
    "message": "Organization donation types listed successfully",
    "data": {
        "organizations": [
            {
                "id": 1,
                "name": "sahal-foundation",
                "slug": "sahal-foundation",
                "description": "A nonprofit organization focused on community development and aid",
                "contactEmail": null,
                "logoUrl": "https://example.com/logo.png",
                "isActive": true,
                "createdAt": "2026-02-16T14:08:24.846Z",
                "updatedAt": "2026-02-16T14:08:24.846Z",
                "orgDonationTypes": [
                    {
                        "id": 1,
                        "isActive": true,
                        "createdAt": "2026-02-16T14:09:52.986058",
                        "updatedAt": "2026-02-16T14:09:52.986058",
                        "donationTypeId": {
                            "id": 1,
                            "name": "zakat",
                            "slug": "zakat-al-fiter",
                            "description": "description",
                            "isActive": false
                        },
                        "walletAddresses": [
                            {
                                "id": 1,
                                "address": "DAdmbuHd2Viw6bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                                "chainType": "svm",
                                "label": null,
                                "isActive": true,
                                "createdAt": "2026-02-16T14:09:52.986058",
                                "updatedAt": "2026-02-16T14:09:52.986058"
                            }
                        ]
                    }
                ]
            }
        ]
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization%20Donation%20Type/AdminOrgDonationTypeController_getOrgDonationTypes)

#### Update Organization Donation Type + Wallet Addresses

**API:** `{{baseUrl}}/admin/sahal/give/org/donation/type`  
**Method:** `PUT`  
**Auth:** `AdminAuthGuard`

**Payload:**

```json
{
  id: number // required
  orgId: number // optional
  donationTypeId: number // optional
  isActive: boolean // optional
  walletAddresses: [
    {
      chainType: string // required
      walletAddress: string // required
      label: string // optional
      walletIsActive: boolean // optional
    }
  ] // optional
}
```


**Response (simplified):**

```json
{
    "message": "Organization donation type with wallet address updated successfully",
    "data": {
        "orgDonationType": {
            "id": 1,
            "isActive": true,
            "createdAt": "2026-02-16T14:09:52.986Z",
            "updatedAt": "2026-02-16T14:09:52.986Z",
            "orgId": {
                "id": 1,
                "name": "sahal-foundation",
                "logoUrl": "https://example.com/logo.png",
                "description": "A nonprofit organization focused on community development and aid",
                "slug": "sahal-foundation",
                "contactEmail": null,
                "isActive": true,
                "createdAt": "2026-02-16T14:08:24.846Z",
                "updatedAt": "2026-02-16T14:08:24.846Z"
            },
            "donationTypeId": {
                "id": 1,
                "name": "zakat",
                "slug": "zakat-al-fiter",
                "description": "description",
                "isActive": false,
                "createdAt": "2026-02-16T14:04:51.001Z",
                "updatedAt": "2026-02-16T14:04:51.001Z"
            },
            "walletAddresses": [
                {
                    "id": 1,
                    "address": "DAdmbuHd2Viw6bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                    "chainType": "svm",
                    "label": null,
                    "isActive": true,
                    "createdAt": "2026-02-16T14:09:52.986Z",
                    "updatedAt": "2026-02-16T14:09:52.986Z"
                }
            ]
        }
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization%20Donation%20Type/AdminOrganizationDonationTypeController_updateOrganizationDonationType)

#### Delete Organization Donation Type

**API:** `{{baseUrl}}/admin/sahal/give/org/donation/type`  
**Method:** `DELETE`  
**Auth:** `AdminAuthGuard`

**Payload (Query):**

```json
{
  id: number // required
}
```

**Response:**

```json
{
  "message": "Organization donation type with wallet address deleted successfully",
  "data": {},
  "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Organization%20Donation%20Type/AdminOrganizationDonationTypeController_deleteOrganizationDonationType)

---

## User Donation

User Donation APIs allow users to record their on-chain donations and track their donation history. The system automatically verifies transactions on the blockchain, validates wallet addresses, and updates donation statuses through background processing.

### User APIs

#### Create User Donation
  
Records a new on-chain donation transaction. The system validates the transaction hash, calculates USD amounts based on token prices, and initiates automatic verification through background processing.

**API:** `{{baseUrl}}/sahal/give/user/donation`  
**Method:** `POST`  
**Auth:** `UserAuthGuard`

**Payload:**

```json
{
  walletAddressId: number // require. Should be retrieved from the walletAddresses.id field in the orgDonationType listing API response.
  tokenId: number // required
  gasFeeTokenId: number // optional
  tokenAmount: string // required, base units, numeric string
  tipTokenAmount: string // optional, base units, numeric string, contribution amount
  tokenPrice: string // required, FE price in USD
  txHash: string // required
  tipAddress: string // required if tipTokenAmount is set, The contribution address is provided by the SahalInfo API in `feeReceivedAddresses` within `sahanGiveConfig`.
  fromAddress: string // required, validated per chain
  remarks: string // optional, 1–500 chars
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

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20User%20Donation/UserDonationController_createUserDonation)

#### List User Donations
  
Retrieves the authenticated user's donation history with filtering and pagination support. Returns detailed information when filtering by specific donation ID, otherwise provides a lightweight response for performance.

**Note:** A relational (detailed) response will be returned only when the `id` filter is applied. Otherwise, a limited response will be provided to ensure API performance and efficiency.       

**API:** `{{baseUrl}}/sahal/give/user/donation`  
**Method:** `GET`  
**Auth:** `UserAuthGuard`

**Payload (Query):**

```json
{
  id: number // optional
  walletAddressId: number // optional
  tokenId: number // optional
  txHash: string // optional
  status: enum // optional, and possible enums are (PENDING, COMPLETED, FAILED, COMPLETED WITH INVALID ORGANIZATION)
  search: string // optional, txHash or remarks
  startDate: Date  // optional
  endDate: Date  // optional
  pageNum: number // optional
  pageSize: number // optional
}
```

**Response:**

```json
{
    "message": "User donations listed successfully",
    "data": {
         "total": {
            "usdAmount": 0.001234,
            "tipUsdAmount": 0
        },
        "userDonations": [
            {
                "id": 1,
                "tokenAmount": "1234",
                "usdAmount": 0.001234,
                "tokenPrice": "0.9997342266931285",
                "txHash": "5VynRKVRsTdsrzVqnddKwDjiy78ypsWMuhmzNPAiGQVyp5728DJr4QR2eUzL6SdA3sjBV566scbj1kTFncGkKveN",
                "status": "PENDING",
                "tipTokenAmount": null,
                "tipUsdAmount": null,
                "tipAddress": null,
                "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
                "remarks": null,
                "createdAt": "2026-02-16T14:14:08.788Z",
                "walletAddressId": {
                    "id": 1,
                    "address": "DAdmbuHd2Viw6bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                    "chainType": "svm",
                    "isActive": true,
                    "createdAt": "2026-02-16T14:09:52.986Z"
                },
                "orgDonationTypeId": {
                    "id": 1,
                    "isActive": true,
                    "createdAt": "2026-02-16T14:09:52.986Z",
                    "donationTypeId": {
                        "id": 1,
                        "slug": "zakat-al-fiter",
                        "name": "zakat",
                        "description": "description",
                        "isActive": false,
                        "createdAt": "2026-02-16T14:04:51.001Z"
                    },
                    "orgId": {
                        "id": 1,
                        "name": "sahal-foundation",
                        "description": "A nonprofit organization focused on community development and aid",
                        "slug": "sahal-foundation",
                        "logoUrl": "https://example.com/logo.png",
                        "link": "https://example.com",
                        "isActive": true,
                        "createdAt": "2026-02-16T14:08:24.846Z"
                    }
                },
                "tokenId": {
                    "id": 217,
                    "name": "usd coin",
                    "symbol": "usdc",
                    "blockChain": 501,
                    "decimals": 6,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/3408.png",
                    "address": "Gh9ZwEmdLJ8DscKNTkTqPbNwLNNBjuSzaG9Vp2KGtKJr",
                    "isEnabled": true,
                    "shariahTokenId": 178,
                    "tokenType": "SYSTEM",
                    "createdAt": "2022-07-04T13:18:04.610Z"
                },
                "gasFeeTokenId": {
                    "id": 214,
                    "name": "solana",
                    "symbol": "sol",
                    "blockChain": 501,
                    "decimals": 9,
                    "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
                    "address": "0x0000000000dead",
                    "isEnabled": true,
                    "shariahTokenId": 183,
                    "tokenType": "SYSTEM",
                    "createdAt": "2022-07-04T13:18:04.610Z"
                }
            }
        ]
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the  
[Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20User%20Donation/UserDonationController_getUserDonations)

