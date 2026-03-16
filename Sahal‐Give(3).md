# Sahal Give
## Funding Initiative

Funding initiatives (such as a campaign or project) manage charitable goals along with associated wallet addresses and funds breakdown.

### Admin APIs

#### Create Funding Initiative
**Description**: Creates a new funding initiative (such as a campaign or project) along with its associated wallet addresses, funds breakdown, and optional media uploads (images, videos, documents, cover image).                 
API: `{{baseUrl}}/admin/sahal/give/funding/initiative`     
Method: POST.  
Auth: AdminAuthGuard (Authorization header).      

Payload (multipart/form-data fields):
```
{
  orgId: number // required
  slug: string // required, lower-case, alphabets, numbers, hyphens
  title: string // required
  conciseDescription: string // required, short summary
  description: string // optional, detailed description like story
  isActive: boolean // optional, default true
  goalAmountUsd: number // required, target amount
  startAt: string // required, ISO date string
  endAt: string // required if type is CAMPAIGN, ISO date string
  link: string // optional, external link
  type: enum // required, enum: CAMPAIGN or PROJECT
  donationTypeIds: string // optional, comma-separated IDs e.g. "1, 34"
  mediaCaptions: string // optional. JSON string for media captions. Note: If an uploaded image or video has no caption, pass an empty string "" in the array at the corresponding index. , e.g. '{"imagesCaption": ["caption1", "","caption2"], "videosCaption": ["","caption1"]}'
  fundsBreakdown: string // optional, JSON string array, e.g. '[{"title": "Clean Water", "percentage": 40}, {"title": "Food Supplies", "percentage": 35}, {"title": "Shelter", "percentage": 25}]'
  walletAddresses: string // required, e.g. '[{"address": "0x12..", "chainType": "evm", "label": "Main EVM", "walletIsActive": true}, ...]'
}
```

Media Uploads (Form-Data Files):
```
- images - Optional. Array of image files (Max: 10). Each image must not exceed 10 MB in size.
- videos - Optional. Array of video files (Max: 5). Each video must not exceed 100 MB in size.
- documents - Optional. Array of document files (Max: 5). Each document must not exceed 10 MB in size.
- coverImage - Required. Single cover image file (Max: 1). CoverImage must not exceed 10 MB in size.
```

**Note:** We only store the media keys for images, videos, cover images, and documents. The base URL is provided through the Sahal Info API `({{baseUrl}}/sahalinfo)` under the sahalGive object. To construct the full media URL, you need to combine the base URL with the media key.        
**Example:**      
```
mediaBaseUrl = https://d1dswspz4uioax.cloudfront.net   // Retrieved from the Sahal Info API               
imageKey = any-media-key..........                     // Retrieved from the funding initiative                
imageUrl = https://d1dswspz4uioax.cloudfront.net/any-media-key..........
```

Response:
```json
{
  "message": "Funding initiative created successfully",
  "data": {
        "fundingInitiative": {
            "id": 3,
            "slug": "flood-relief-2026",
            "title": "Flood Relief Fund 2026",
            "conciseDescription": "Providing immediate relief to flood-affected families",
            "description": null,
            "isActive": true,
            "goalAmountUsd": 1000,
            "startAt": "2026-03-01T00:00:00.000Z",
            "endAt": "2026-03-01T00:00:00.000Z",
            "link": null,
            "coverImage": "https://example.com/flood-relief",
            "media": {
                "images": [
                    {
                        "key": "Screenshot 2026-02-26 at 10.33.23 AM.png-1772358651678"
                    },
                    {
                        "key": "Screenshot 2026-02-26 at 12.40.10 PM.png-1772358651681",
                        "caption": "2"
                    },
                    {
                        "key": "1689918098465images.jpg-1772446463771",
                        "caption": "caption added"
                    },
                    {
                        "key": "1689918098465images.jpg-1772523798544"
                    }
                ]
            },
            "documents": [
                {
                    "key": "Referral & Ambassador Program.pdf-1773214569824",
                    "name": "Referral & Ambassador Program.pdf",
                    "mimeType": "application/pdf"
                }
            ],
            "fundsBreakdown": {
                "Clean Water": 40
            },
            "type": "CAMPAIGN",
            "fundingInitiativeTypes": [
                {
                    "donationTypeId": {
                        "id": 3,
                        "slug": "zakata",
                        "name": "zakat",
                        "description": "description",
                        "isActive": true,
                        "logoUrl": null,
                        "rank": 0,
                        "createdAt": "2026-02-12T06:29:34.603Z",
                        "updatedAt": "2026-02-12T06:29:34.603Z",
                        "deletedAt": null
                    },
                    "id": 10,
                    "createdAt": "2026-03-06T09:01:33.522Z",
                    "updatedAt": "2026-03-11T08:00:37.185Z",
                    "deletedAt": null
                },
                {
                    "donationTypeId": {
                        "id": 4,
                        "slug": "zakat-al-fiter",
                        "name": "zakat",
                        "description": "description",
                        "isActive": true,
                        "logoUrl": null,
                        "rank": 0,
                        "createdAt": "2026-02-12T08:06:11.290Z",
                        "updatedAt": "2026-02-12T08:06:11.290Z",
                        "deletedAt": null
                    },
                    "id": 14,
                    "createdAt": "2026-03-11T07:45:31.585Z",
                    "updatedAt": "2026-03-11T08:00:37.185Z",
                    "deletedAt": null
                }
            ],
            "createdAt": "2026-03-01T09:50:41.802Z",
            "updatedAt": "2026-03-11T07:36:09.817Z",
            "orgId": {
                "id": 2,
                "name": "organization 1",
                "logoUrl": null,
                "description": "description",
                "slug": "organization-1",
                "contactEmail": null,
                "isActive": true,
                "createdAt": "2026-02-12T10:03:02.171Z",
                "updatedAt": "2026-02-13T06:59:47.627Z"
            },
            "walletAddresses": [
                {
                    "id": 11,
                    "address": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                    "chainType": "svm",
                    "label": null,
                    "isActive": true,
                    "createdAt": "2026-03-03T04:40:46.425Z",
                    "updatedAt": "2026-03-03T04:42:50.947Z"
                },
                {
                    "id": 8,
                    "address": "0xfd45742d17eef5fa754364253807989c675b6e17",
                    "chainType": "evm",
                    "label": null,
                    "isActive": false,
                    "createdAt": "2026-03-01T09:50:41.802Z",
                    "updatedAt": "2026-03-03T05:26:03.364Z"
                }
            ]
        }
    },
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Funding%20Initiative/AdminFundingInitiativeController_createFundingInitiative)

#### Get Funding Initiatives
**Description**: Lists all funding initiatives with their related data (donation types, wallets), supporting optional filtering, searching, and pagination.           
**Note:** We only store the media keys for images, videos, cover images, and documents. The base URL is provided through the Sahal Info API `({{baseUrl}}/sahalinfo)` under the sahalGive object. To construct the full media URL, you need to combine the base URL with the media key.        
**Example:**      
```
mediaBaseUrl = https://d1dswspz4uioax.cloudfront.net   // Retrieved from the Sahal Info API               
imageKey = any-media-key..........                     // Retrieved from the funding initiative                
imageUrl = https://d1dswspz4uioax.cloudfront.net/any-media-key..........
```
      
API: `{{baseUrl}}/admin/sahal/give/funding/initiative`    
Method: `GET`             .   
Auth: AdminAuthGuard (Authorization header).   

Payload (Query):
```
{
  pageNum: number // optional, default: 0
  pageSize: number // optional, default: 10
  orgId: number // optional
  type: string // optional, CAMPAIGN or PROJECT
  chainType: string // optional, evm or svm
  isActive: boolean // optional
  walletIsActive: boolean // optional
  orgIsActive: boolean // optional
  search: string // optional, search by title, slug, org name, or wallet address
}
```

Response:
```json
{
    "message": "Funding initiatives listed successfully",
    "data": {
        "fundingInitiatives": [
            {
                "id": 3,
                "slug": "flood-relief-2026",
                "title": "Flood Relief Fund 2026",
                "conciseDescription": "Providing immediate relief to flood-affected families",
                "description": null,
                "isActive": true,
                "goalAmountUsd": 1000,
                "startAt": "2026-03-01T00:00:00.000Z",
                "endAt": "2026-03-01T00:00:00.000Z",
                "link": null,
                "coverImage": "https://example.com/flood-relief",
                "media": {
                    "images": [
                        {
                            "key": "Screenshot 2026-02-26 at 10.33.23 AM.png-1772358651678"
                        },
                        {
                            "key": "Screenshot 2026-02-26 at 12.40.10 PM.png-1772358651681",
                            "caption": "2"
                        },
                        {
                            "key": "1689918098465images.jpg-1772446463771",
                            "caption": "caption added"
                        },
                        {
                            "key": "1689918098465images.jpg-1772523798544"
                        }
                    ]
                },
                "documents": [
                    {
                        "key": "Referral & Ambassador Program.pdf-1773214569824",
                        "name": "Referral & Ambassador Program.pdf",
                        "mimeType": "application/pdf"
                    }
                ],
                "fundsBreakdown": {
                    "Clean Water": 40
                },
                "type": "CAMPAIGN",
                "createdAt": "2026-03-01T09:50:41.802Z",
                "updatedAt": "2026-03-11T07:36:09.817Z",
                "orgId": {
                    "id": 2,
                    "name": "organization 1",
                    "slug": "organization-1",
                    "description": "description",
                    "contactEmail": null,
                    "logoUrl": null,
                    "isActive": true,
                    "createdAt": "2026-02-12T15:03:02.171",
                    "updatedAt": "2026-02-13T11:59:47.627"
                },
                "initiativeDonationTypes": [
                    {
                        "id": 14,
                        "createdAt": "2026-03-11T12:45:31.58538",
                        "updatedAt": "2026-03-11T13:00:37.185057",
                        "donationTypeId": {
                            "id": 4,
                            "name": "zakat",
                            "slug": "zakat-al-fiter",
                            "description": "description",
                            "isActive": true,
                            "createdAt": "2026-02-12T13:06:11.290168",
                            "updatedAt": "2026-02-12T13:06:11.290168"
                        }
                    },
                    {
                        "id": 10,
                        "createdAt": "2026-03-06T14:01:33.522785",
                        "updatedAt": "2026-03-11T13:00:37.185057",
                        "donationTypeId": {
                            "id": 3,
                            "name": "zakat",
                            "slug": "zakata",
                            "description": "description",
                            "isActive": true,
                            "createdAt": "2026-02-12T11:29:34.603",
                            "updatedAt": "2026-02-12T11:29:34.603"
                        }
                    }
                ],
                "walletAddresses": [
                    {
                        "id": 11,
                        "address": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                        "chainType": "svm",
                        "label": null,
                        "isActive": true,
                        "createdAt": "2026-03-03T09:40:46.425074",
                        "updatedAt": "2026-03-03T09:42:50.947478"
                    }
                ],
                "total": {
                    "donors": 2,
                    "donationUsdAmount": 318902.62,
                    "tipUsdAmount": 3101.16
                }
            }
        ]
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Funding%20Initiative/AdminFundingInitiativeController_getFundingInitiatives)

#### Update Funding Initiative
**Description**: Updates an existing funding initiative's basic fields, media files, media captions, or wallet addresses.           
API: `{{baseUrl}}/admin/sahal/give/funding/initiative`    
Method: PUT.   
Auth: AdminAuthGuard (Authorization header).   

Payload (multipart/form-data fields):
```
{
  id: number // required
  orgId: number // optional
  slug: string // optional
  title: string // optional
  conciseDescription: string // optional
  description: string // optional
  isActive: boolean // optional
  goalAmountUsd: number // optional
  startAt: string // optional
  endAt: string // optional
  link: string // optional
  type: string // optional
  donationTypeIds: string // optional
  mediaCaptions: string // optional. JSON string array to add new captions for new media. Example: '{"imagesCaption": ["new image caption", ""], "videosCaption": [""]}'
  mediaCaptionsToUpdate: string // optional. JSON string to update existing captions. If an image/video has no caption, use an empty string "". Example: '{"imagesCaption": ["new image caption", ""], "videosCaption": [""]}'
  mediaToBeRemoved: string // optional. JSON string specifying which existing media to delete, e.g. '{"imageKeys": ["image1.png"], "videoKeys": ["video1.mp4"], "coverImageKey": "cover1.jpg"}'
  fundsBreakdown: string // optional, JSON string array
  walletAddresses: string // optional, JSON string array
}
```

Media Uploads (Form-Data Files):
```
- images - Optional. Array of image files (Max: 10). Each image must not exceed 10 MB in size.
- videos - Optional. Array of video files (Max: 5). Each video must not exceed 100 MB in size.
- documents - Optional. Array of document files (Max: 5). Each document must not exceed 10 MB in size.
- coverImage - Optional. Single cover image file (Max: 1). CoverImage must not exceed 10 MB in size.
```

**Note:** We only store the media keys for images, videos, cover images, and documents. The base URL is provided through the Sahal Info API `({{baseUrl}}/sahalinfo)` under the sahalGive object. To construct the full media URL, you need to combine the base URL with the media key.        
**Example:**      
```
mediaBaseUrl = https://d1dswspz4uioax.cloudfront.net   // Retrieved from the Sahal Info API               
imageKey = any-media-key..........                     // Retrieved from the funding initiative                
imageUrl = https://d1dswspz4uioax.cloudfront.net/any-media-key..........
```


Response:
```json
{
    "message": "Funding initiative updated successfully",
    "data": {
        "fundingInitiative": {
            "id": 3,
            "slug": "flood-relief-2026",
            "title": "Flood Relief Fund 2026",
            "conciseDescription": "Providing immediate relief to flood-affected families",
            "description": null,
            "isActive": true,
            "goalAmountUsd": 1000,
            "startAt": "2026-03-01T00:00:00.000Z",
            "endAt": "2026-03-01T00:00:00.000Z",
            "link": null,
            "coverImage": "https://example.com/flood-relief",
            "media": {
                "images": [
                    {
                        "key": "Screenshot 2026-02-26 at 10.33.23 AM.png-1772358651678"
                    },
                    {
                        "key": "Screenshot 2026-02-26 at 12.40.10 PM.png-1772358651681",
                        "caption": "2"
                    },
                    {
                        "key": "1689918098465images.jpg-1772446463771",
                        "caption": "caption added"
                    },
                    {
                        "key": "1689918098465images.jpg-1772523798544"
                    }
                ]
            },
            "documents": [
                {
                    "key": "Referral & Ambassador Program.pdf-1773214569824",
                    "name": "Referral & Ambassador Program.pdf",
                    "mimeType": "application/pdf"
                }
            ],
            "fundsBreakdown": {
                "Clean Water": 40
            },
            "type": "CAMPAIGN",
            "fundingInitiativeTypes": [
                {
                    "donationTypeId": {
                        "id": 3,
                        "slug": "zakata",
                        "name": "zakat",
                        "description": "description",
                        "isActive": true,
                        "logoUrl": null,
                        "rank": 0,
                        "createdAt": "2026-02-12T06:29:34.603Z",
                        "updatedAt": "2026-02-12T06:29:34.603Z",
                        "deletedAt": null
                    },
                    "id": 10,
                    "createdAt": "2026-03-06T09:01:33.522Z",
                    "updatedAt": "2026-03-11T08:00:37.185Z",
                    "deletedAt": null
                },
                {
                    "donationTypeId": {
                        "id": 4,
                        "slug": "zakat-al-fiter",
                        "name": "zakat",
                        "description": "description",
                        "isActive": true,
                        "logoUrl": null,
                        "rank": 0,
                        "createdAt": "2026-02-12T08:06:11.290Z",
                        "updatedAt": "2026-02-12T08:06:11.290Z",
                        "deletedAt": null
                    },
                    "id": 14,
                    "createdAt": "2026-03-11T07:45:31.585Z",
                    "updatedAt": "2026-03-11T08:00:37.185Z",
                    "deletedAt": null
                }
            ],
            "createdAt": "2026-03-01T09:50:41.802Z",
            "updatedAt": "2026-03-11T07:36:09.817Z",
            "orgId": {
                "id": 2,
                "name": "organization 1",
                "logoUrl": null,
                "description": "description",
                "slug": "organization-1",
                "contactEmail": null,
                "isActive": true,
                "createdAt": "2026-02-12T10:03:02.171Z",
                "updatedAt": "2026-02-13T06:59:47.627Z"
            },
            "walletAddresses": [
                {
                    "id": 11,
                    "address": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                    "chainType": "svm",
                    "label": null,
                    "isActive": true,
                    "createdAt": "2026-03-03T04:40:46.425Z",
                    "updatedAt": "2026-03-03T04:42:50.947Z"
                },
                {
                    "id": 8,
                    "address": "0xfd45742d17eef5fa754364253807989c675b6e17",
                    "chainType": "evm",
                    "label": null,
                    "isActive": false,
                    "createdAt": "2026-03-01T09:50:41.802Z",
                    "updatedAt": "2026-03-03T05:26:03.364Z"
                }
            ]
        }
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Admin%20Funding%20Initiative/AdminFundingInitiativeController_updateFundingInitiative)

### User APIs

#### Get Active Funding Initiatives
**Description**: Fetches a list of active funding initiatives available for user donation, along with related wallet addresses.      
API: `{{baseUrl}}/sahal/give/funding/initiative`         
Method: `GET`                          
Auth: `UserAuthGuard` (Authorization header)          

Payload (Query):
```
{
  pageNum: number // optional, default: 0
  pageSize: number // optional, default: 10
  orgId: number // optional
  type: string // optional, CAMPAIGN or PROJECT
  chainType: string // optional, evm or svm
  search: string // optional, search by title, slug, org name, or wallet address
}
```

Response:
```json
{
    "message": "Funding initiatives listed successfully",
    "data": {
        "fundingInitiatives": [
            {
                "id": 3,
                "slug": "flood-relief-2026",
                "title": "Flood Relief Fund 2026",
                "conciseDescription": "Providing immediate relief to flood-affected families",
                "description": null,
                "isActive": true,
                "goalAmountUsd": 1000,
                "startAt": "2026-03-01T00:00:00.000Z",
                "endAt": "2026-03-01T00:00:00.000Z",
                "link": null,
                "coverImage": "https://example.com/flood-relief",
                "media": {
                    "images": [
                        {
                            "key": "Screenshot 2026-02-26 at 10.33.23 AM.png-1772358651678"
                        },
                        {
                            "key": "Screenshot 2026-02-26 at 12.40.10 PM.png-1772358651681",
                            "caption": "2"
                        },
                        {
                            "key": "1689918098465images.jpg-1772446463771",
                            "caption": "caption added"
                        },
                        {
                            "key": "1689918098465images.jpg-1772523798544"
                        }
                    ]
                },
                "documents": [
                    {
                        "key": "Referral & Ambassador Program.pdf-1773214569824",
                        "name": "Referral & Ambassador Program.pdf",
                        "mimeType": "application/pdf"
                    }
                ],
                "fundsBreakdown": {
                    "Clean Water": 40
                },
                "type": "CAMPAIGN",
                "createdAt": "2026-03-01T09:50:41.802Z",
                "updatedAt": "2026-03-11T07:36:09.817Z",
                "orgId": {
                    "id": 2,
                    "name": "organization 1",
                    "slug": "organization-1",
                    "description": "description",
                    "contactEmail": null,
                    "logoUrl": null,
                    "isActive": true,
                    "createdAt": "2026-02-12T15:03:02.171",
                    "updatedAt": "2026-02-13T11:59:47.627"
                },
                "initiativeDonationTypes": [
                    {
                        "id": 14,
                        "createdAt": "2026-03-11T12:45:31.58538",
                        "updatedAt": "2026-03-11T13:00:37.185057",
                        "donationTypeId": {
                            "id": 4,
                            "name": "zakat",
                            "slug": "zakat-al-fiter",
                            "description": "description",
                            "isActive": true,
                            "createdAt": "2026-02-12T13:06:11.290168",
                            "updatedAt": "2026-02-12T13:06:11.290168"
                        }
                    },
                    {
                        "id": 10,
                        "createdAt": "2026-03-06T14:01:33.522785",
                        "updatedAt": "2026-03-11T13:00:37.185057",
                        "donationTypeId": {
                            "id": 3,
                            "name": "zakat",
                            "slug": "zakata",
                            "description": "description",
                            "isActive": true,
                            "createdAt": "2026-02-12T11:29:34.603",
                            "updatedAt": "2026-02-12T11:29:34.603"
                        }
                    }
                ],
                "walletAddresses": [
                    {
                        "id": 11,
                        "address": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
                        "chainType": "svm",
                        "label": null,
                        "isActive": true,
                        "createdAt": "2026-03-03T09:40:46.425074",
                        "updatedAt": "2026-03-03T09:42:50.947478"
                    }
                ],
                "total": {
                    "donors": 2,
                    "donationUsdAmount": 318902.62,
                    "tipUsdAmount": 3101.16
                }
            }
        ]
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20Funding%20Initiative/FundingInitiativeController_getFundingInitiatives)

---

## User Donation

User Donations handle the submission and retrieval of on-chain donation tracking, including tokens, gas fees, and tips.

### User APIs

#### Create User Donation
**Description**: Submits a record of a user's on-chain donation. The frontend token price is validated against backend pricing (incorporating margin thresholds), and the USD value is automatically calculated.                      
API: `{{baseUrl}}/sahal/give/user/donation`
Method: `POST`
Auth: `UserAuthGuard` (Authorization header)

Payload:
```
{
  walletAddressId: number // required, ID of the wallet receiving the donation
  tokenId: number // required, Supported token ID
  gasFeeTokenId: number // optional, Gas-fee token ID
  tokenAmount: string // required, Donated amount in token base units (e.g., "0.0122")
  tipTokenAmount: string // optional, Tip amount in token base units
  tokenPrice: string // required, Frontend-recorded USD price of token
  txHash: string // required, On-chain transaction hash
  tipAddress: string // required if tipTokenAmount provided
  fromAddress: string // required, Sender wallet address
  remarks: string // optional, max 500 chars
}
```

Response:
```json
{
  "message": "success",
  "data": {},
  "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20User%20Donation/UserDonationController_createUserDonation)

#### Get User Donations
**Description**: Retrieves a user's donation history with pagination and extensive filtering options.                 
API: `{{baseUrl}}/sahal/give/user/donation`            
Method: `GET`                         
Auth: `UserAuthGuard` (Authorization header)

Payload (Query):
```
  id: number // optional
  walletAddressId: number // optional
  tokenId: number // optional
  txHash: string // optional
  status: enum // optional, and possible enums are (PENDING, COMPLETED, FAILED, COMPLETED WITH INVALID ORGANIZATION, EXPIRED)
  subStatus: enum // optional, and possible enums are (PENDING, COMPLETED, FAILED)
  search: string // optional, txHash or remarks
  startDate: Date  // optional
  endDate: Date  // optional
  walletsAddresses: string // optional, JSON string of wallet addresses, e.g {"evm": "0x5B38Da6a701c568545dCfcB03FcB875f56beddC4", "btc": "bc1qx4cawtq39z49nkzqut29djeuqclt0aca7y8ru4", "svm": "DAdmbuHd5Viw7bhtpLCYHxq2pf655GHAkaU3AS5JwJff"}
  donationInitiativeType: enum // optional, and possible enums are (INTENTION, CAMPAIGN, PROJECT)
  pageNum: number // optional, default 0
  pageSize: number // optional, default 10
```

Response:
```json
{
  "message": "User donations listed successfully",
  "data": {
    "total": { "donationUsdAmount": 105877.2, "tipUsdAmount": 1029.6 },
    "userDonations": [
      {
        "id": 6,
        "tokenAmount": "1234",
        "usdAmount": 105877.2,
        "tokenPrice": "85.8",
        "txHash": "3vsHie2AZZZPer8eTL2F1Gr1KB2QCGsr6JLMt8uT2V8gApNcgxSy4iRnrBhyVRfbHUHzqAma5XSGpdpaEzqGNEnG",
        "status": "CONFIRMED",
        "subStatus": "PENDING",
        "tipTokenAmount": "12",
        "tipUsdAmount": 1029.6,
        "tipAddress": "cEcuxaa9DByv3WKfaRiMEyqJTMFYuSJChsDrQB95dwh",
        "fromAddress": "5FLTnmW4iuY5uWLrwvTqnHBeXpwkWvjxK7nk2d4DgGDd",
        "remarks": null,
        "createdAt": "2026-03-03T04:52:21.595Z",
        "walletAddressId": {
          "id": 11,
          "address": "DAdmbuHd2Viw3bhtpLCYHxq1pf655GHAkaU3AS5JwJff",
          "chainType": "svm",
          "isActive": true,
          "createdAt": "2026-03-03T04:40:46.425Z"
        },
        "orgDonationTypeId": null,
        "fundingInitiativeId": {
          "id": 3,
          "slug": "flood-relief-2026",
          "title": "Flood Relief Fund 2026",
          "conciseDescription": "Providing immediate relief to flood-affected families",
          "description": null,
          "isActive": true,
          "goalAmountUsd": 1000,
          "startAt": "2026-03-01T00:00:00.000Z",
          "endAt": "2026-03-01T00:00:00.000Z",
          "link": null,
          "coverImage": "https://example.com/flood-relief",
          "media": {
            "images": [
              {
                "key": "Screenshot 2026-02-26 at 10.33.23 AM.png-1772358651678"
              },
              {
                "key": "Screenshot 2026-02-26 at 12.40.10 PM.png-1772358651681",
                "caption": "2"
              },
              {
                "key": "1689918098465images.jpg-1772446463771",
                "caption": "caption added"
              },
              { "key": "1689918098465images.jpg-1772523798544" }
            ]
          },
          "documents": null,
          "fundsBreakdown": null,
          "type": "CAMPAIGN",
          "createdAt": "2026-03-01T09:50:41.802Z",
          "orgId": {
            "id": 2,
            "name": "organization 1",
            "description": "description",
            "slug": "organization-1",
            "isActive": true,
            "link": null,
            "logoUrl": null,
            "createdAt": "2026-02-12T10:03:02.171Z"
          },
          "fundingInitiativeTypes": [
            {
              "id": 10,
              "createdAt": "2026-03-06T09:01:33.522Z",
              "updatedAt": "2026-03-06T09:01:46.509Z",
              "deletedAt": null,
              "donationTypeId": {
                "id": 3,
                "slug": "zakata",
                "name": "zakat",
                "description": "description",
                "isActive": true,
                "logoUrl": null,
                "createdAt": "2026-02-12T06:29:34.603Z",
                "updatedAt": "2026-02-12T06:29:34.603Z",
                "deletedAt": null
              }
            }
          ]
        },
        "tokenId": {
          "id": 14,
          "name": "solana",
          "symbol": "sol",
          "blockChain": 501,
          "decimals": 9,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5426.png",
          "address": "0x0000000000dead",
          "isEnabled": true,
          "shariahTokenId": 183,
          "tokenType": "SYSTEM",
          "createdAt": "2025-08-21T14:25:00.734Z"
        },
        "gasFeeTokenId": null
      }
    ]
  },
  "status": 200
}

```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Sahal%20Give%20User%20Donation/UserDonationController_getUserDonations)
