# **Cosmos Integrations Refactoring**            
# User APIs                
## Gasless Transactions (Cosmos Module)                      
### **Issue Fee Grant**            
**Description**: Issues a fee grant to enable gasless transactions on Cosmos-based chains. The relayer pays transaction fees on behalf of the user for a limited time.                 

**API**: `{{baseUrl}}/cosmos/fee/grant`                              
**Method**: `POST`                          
         
**Payload Changes**:                                                                

* msgTYPE -> msgType

* other attributes are same

**Response Changes**:                                                        
* Response is same as before       

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Cosmos/CosmosController_issueFeeGrant)

---
## Sahal Earn           

* Main controller route is changed from `sahal-earn` to `sahal/earn`                
* Old route `{{baseUrl}}/sahal-earn/user` is changed to `{{baseUrl}}/sahal/earn/user`        
### **Get All Validators**                   
**Description**: Retrieves all staking validators for a supported chain.                   

**API**: `{{baseUrl}}/sahal/earn/user/validators`                                   
**Method**: `GET`                                 
**Payload Changes**:                                   
* chainId -> blockChain // enum

* other attributes are same   

**Response Changes**:                                                    
* chainId -> blockChain // enum

* chainIdString -> chainId // enum  

**Latest Response**
```
{
    message: 'Validators retrieved successfully',
    status: 200,
    data: {
      chains: [
        {
          id: 1,
          name: "Cosmos Hub",
          chainValueForMob: 118,
          nativeTokenName: "Cosmos",
          nativeTokenSymbol: "ATOM",
          nativeTokenAddress: "",
          isEvmChain: false,
          isCosmosChain: true,
          isStakingEnabled: true,
          icon: "cosmos-icon.png",
          chainId: "cosmoshub-4",
          IsEnabled: true,
          isEnabledForSbt: false,
          providers: null,
          stakingProviders: [],
          gasPrice: { standard: 0.03, fast: 0.04, instant: 0.05 },
          moralisSupport: false,
          isEnabledForReloadly: false,
          isEnabledForMrhbStore: false,
          displaySequence: 1,
          explorerUrl: "https://www.mintscan.io/cosmos",
          validators: [
            {
              providerId: "ethicalnode",
              blockChain: 118,               // old was chainId
              chainId: "cosmoshub-4",        // old was chainIdString
              validatorAPR: 16.08914103627024,
              validatorAddress: "cosmosvaloper15uarq305pfjftjv532jakjx0p52zflzxfr8e42",
              validatorCommission: 0.05,
              validatorName: "EthicalNode",
              validatorPower: 0.06899702692701323,
              validatorUnbondingPeriod: "21 days",
              isEnabled: true,
              providerlogo: "https://example.com/ethicalnode-logo.png"
            }
          ],
          validatorCount: 1
        },
        .........................
      ]
    }
  }

```             

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20User/UserController_getValidators)

### **Register User On EthicalNode**                     
**Description**: Registers a user on EthicalNode for staking.                     

**API**: `{{baseUrl}}/sahal/earn/user/register`                                   
**Method**: `POST`                                 
**Payload Changes**:                                               
* No change         

**Response Changes**:                                    
* No change           

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20User/UserController_registerUser)

### **Get User Portfolio**                     
**Description**: Retrieves user staking positions, unstaking positions, and balances.                     
    
**API**: `{{baseUrl}}/sahal/earn/user/portfolio`                                   
**Method**: `GET`                                 
**Payload Changes**:                                   
* No change

**Response Changes**:                                   
* chainId -> blockChain

* chainIdString -> chainId

**Latest response:**         
```
{
    message: 'User portfolio retrieved successfully',
    status: 200,
    data: {
      stakingPositions: [
        {
          blockChain: 118,                            // old was chainId
          chainId: 'cosmoshub-4',                     // old was chainIdString
          chainName: 'cosmoshub',
          validatorAddress: 'cosmosvaloper15uarq305pfjftjv532jakjx0p52zflzxfr8e42',
          validatorCommission: 0.05,
          validatorAPR: 16.074589562487816,
          validatorPower: 0.0689185258401764,
          validatorUnbondingPeriod: '21 days',
          stakedAmount: {
            denom: 'uatom',
            amount: '1528'
          },
          pendingRewards: {
            denom: 'uatom',
            amount: '0.000056331386296011'
          }
        }
      ],
      unstakingPositions: [
        {
          blockChain: 118,
          chainId: 'cosmoshub-4',
          chainName: 'cosmoshub',
          validatorAddress: 'cosmosvaloper15uarq305pfjftjv532jakjx0p52zflzxfr8e42',
          validatorCommission: 0.05,
          validatorAPR: 16.074589562487816,
          validatorPower: 0.0689185258401764,
          validatorUnbondingPeriod: '21 days',
          unstakingEntries: [
            {
              amount: {
                amount: '99999',
                denom: 'uatom'
              },
              completionTime: '2025-11-28T21:26:11.484103261Z',
              creationHeight: '28316796',
              canWithdraw: false
            }
          ],
          totalUnstaking: '99999'
        }
      ],
      userBalances: [
        {
          blockChain: 18000118,
          chainId: 'akashnet-2',
          balance: {
            denom: 'uakt',
            amount: '1029088'
          },
          error: null
        },
        {
          blockChain: 118,
          chainId: 'cosmoshub-4',
          balance: {
            denom: 'uatom',
            amount: '9057613'
          },
          error: null
        }
      ]
    }
  }
```  

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20User/UserController_getUserPortfolio)

### **Submit transaction to EthicalNode**                     
**Description**: Submits a transaction to EthicalNode for staking.                      
       
**API**: `{{baseUrl}}/sahal/earn/user/transaction`                                   
**Method**: `POST`                                 
**Payload Changes**:                                   
* chainId -> blockChain

* other attributes are same

**Response Changes**:                                   
* chainId -> blockChain

* chainIdString -> chainId   

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20User/UserController_submitTransaction)

---             
## Swap & Bridging                               

### **Get Quote**                      
**Description**: Retrieves a quote for a swap transaction.                               

**API**: `{{baseUrl}}/swap/quote`                                   
**Method**: `GET`                                 
**Payload Changes**:                                   
* No change                

**Response Changes:**                       
* Removed `priceImpact` and `slippage` from the response.                     

* Previously, `routesId` stored the complete response from the quote API, which was used to build the transaction payload.

* Now, `routesId` will store only the route ID for the swap transaction, which will be used to build the transaction.    

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Swap%20Tokens/SwapController_qoute)

**Latest Response:**                  
```
{
    "message": "Success",
    "data": {
        "routes": [
            {
                "protocol": "skip go",
                "fromAmount": "223180",
                "fromAmountUSD": 0.0003,
                "gasCostUSD": 0.8,
                "fromToken": {
                    "address": "0x000000000000dead",
                    "name": "Cosmos Hub",
                    "symbol": "atom",
                    "decimals": 6,
                    "chainId": "cosmoshub-4",
                    "logoURI": "https://raw.githubusercontent.com/cosmos/chain-registry/master/cosmoshub/images/atom.png",
                    "blockChain": 118,
                    "priceUSD": "0.0013"
                },
                "toToken": {
                    "address": "0x0000000000000dead",
                    "name": "Akash",
                    "symbol": "akt",
                    "decimals": 6,
                    "chainId": "akashnet-2",
                    "logoURI": "https://raw.githubusercontent.com/cosmos/chain-registry/master/akash/images/akt.png",
                    "blockChain": 17000118,
                    "priceUSD": "0.2691"
                },
                "toAmount": "786888",
                "toAmountMin": "786888",
                "toAmountUSD": 0.2117,
                "tags": [
                    "SWAP"
                ],
                "executionTime": 60,
                "routeExpiryTime": 60,
                "toolDetails": {
                    "exchangeType": "DEX",
                    "tools": [
                        {
                            "key": "osmosis-1",
                            "name": "osmosis-poolmanager",
                            "logoURI": "https://raw.githubusercontent.com/skip-mev/skip-go-registry/main/swap-venues/osmosis/logo.png"
                        }
                    ]
                },
                "routesId": "701090f6-bc5d-4e65-b2dc-101011a6c143"
            }
        ]
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation]()

### **Build Transaction**                      
**Description**: Builds a transaction for a swap transaction.                           

**API**: `{{baseUrl}}/swap/transaction`                                   
**Method**: `POST`                                 
**Payload Changes**:                                    
* Removed `slippage`, `fromAddress` and `toAddress` from the payload.    
       
* Other attributes are same     
                     
**Response Changes:**               
* Removed `txType` from the response.        

* Initially, `txReq` was a stringified object. It is now an object that contains data encoded as a Base64 string.  

* To decode the `data` field in `txReq`, use: `JSON.parse(Buffer.from(data, 'base64').toString('utf-8'))`.          

**Latest Response**               
``` 
{
    "message": "Success",
    "data": [
        {
            "protocol": "skip go",
            "approvalRequired": [],
            "fromAmount": "223180",
            "fromAmountUSD": 0.0003,
            "gasCostUSD": 0.8,
            "fromToken": {
                "address": "0x000000000000dead",
                "name": "Cosmos Hub",
                "symbol": "atom",
                "decimals": 6,
                "chainId": "cosmoshub-4",
                "logoURI": "https://raw.githubusercontent.com/cosmos/chain-registry/master/cosmoshub/images/atom.png",
                "blockChain": 118,
                "priceUSD": "0.0013"
            },
            "toToken": {
                "address": "0x0000000000000dead",
                "name": "Akash",
                "symbol": "akt",
                "decimals": 6,
                "chainId": "akashnet-2",
                "logoURI": "https://raw.githubusercontent.com/cosmos/chain-registry/master/akash/images/akt.png",
                "blockChain": 17000118,
                "priceUSD": "0.2691"
            },
            "toAmount": "786888",
            "toAmountUSD": 0.2117,
            "executionTime": 299,
            "sender": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29",
            "receiver": "akash14jvxcaw3p333uznmv5jah7sm9mp5jfq0uj66nl",
            "toolDetails": {
                "exchangeType": "DEX",
                "tool": {
                    "key": "osmosis-1",
                    "name": "osmosis-poolmanager",
                    "logoURI": "https://raw.githubusercontent.com/skip-mev/skip-go-registry/main/swap-venues/osmosis/logo.png"
                }
            },
            "txReq": {
                "data": "eyJ0eXBlVXJsIjoiL2liYy5hcHBsaWNhdGlvbnMudHJhbnNmZXIudjEuTXNnVHJhbnNmZXIiLCJ2YWx1ZSI6eyJzb3VyY2VQb3J0IjoidHJhbnNmZXIiLCJzb3VyY2VDaGFubmVsIjoiY2hhbm5lbC0xNDEiLCJ0b2tlbiI6eyJkZW5vbSI6InVhdG9tIiwiYW1vdW50IjoiMjIzMTgwIn0sInNlbmRlciI6ImNvc21vczE0anZ4Y2F3M3AzMzN1em5tdjVqYWg3c205bXA1amZxMDNmaGEyOSIsInJlY2VpdmVyIjoib3NtbzEwYTNrNGh2azM3Y2M0aG54Y3R3NHA5NWZoc2NkMno2aDJybXgwYXVrYzZybTh1OXFxeDlzbWZzaDd1IiwidGltZW91dEhlaWdodCI6eyJyZXZpc2lvbk51bWJlciI6IjAiLCJyZXZpc2lvbkhlaWdodCI6IjAifSwidGltZW91dFRpbWVzdGFtcCI6IjE3NzQ2NDg4NDA2OTk4NDE3OTIiLCJtZW1vIjoie1wid2FzbVwiOntcImNvbnRyYWN0XCI6XCJvc21vMTBhM2s0aHZrMzdjYzRobnhjdHc0cDk1ZmhzY2QyejZoMnJteDBhdWtjNnJtOHU5cXF4OXNtZnNoN3VcIixcIm1zZ1wiOntcInN3YXBfYW5kX2FjdGlvblwiOntcInVzZXJfc3dhcFwiOntcInN3YXBfZXhhY3RfYXNzZXRfaW5cIjp7XCJzd2FwX3ZlbnVlX25hbWVcIjpcIm9zbW9zaXMtcG9vbG1hbmFnZXJcIixcIm9wZXJhdGlvbnNcIjpbe1wicG9vbFwiOlwiNFwiLFwiZGVub21faW5cIjpcImliYy8yNzM5NEZCMDkyRDJFQ0NENTYxMjNDNzRGMzZFNEMxRjkyNjAwMUNFQURBOUNBOTdFQTYyMkIyNUY0MUU1RUIyXCIsXCJkZW5vbV9vdXRcIjpcImliYy8xNDgwQjhGRDIwQUQ1RkNBRTgxRUE4NzU4NEQyNjk1NDdERDRENDM2ODQzQzFEMjBGMTVFMDBFQjY0NzQzRUY0XCJ9XX19LFwibWluX2Fzc2V0XCI6e1wibmF0aXZlXCI6e1wiZGVub21cIjpcImliYy8xNDgwQjhGRDIwQUQ1RkNBRTgxRUE4NzU4NEQyNjk1NDdERDRENDM2ODQzQzFEMjBGMTVFMDBFQjY0NzQzRUY0XCIsXCJhbW91bnRcIjpcIjc4Mjk1NFwifX0sXCJ0aW1lb3V0X3RpbWVzdGFtcFwiOjE3NzQ2NDg4NDA2OTk4NjI0NDQsXCJwb3N0X3N3YXBfYWN0aW9uXCI6e1wiaWJjX3RyYW5zZmVyXCI6e1wiaWJjX2luZm9cIjp7XCJzb3VyY2VfY2hhbm5lbFwiOlwiY2hhbm5lbC0xXCIsXCJyZWNlaXZlclwiOlwiYWthc2gxNGp2eGNhdzNwMzMzdXpubXY1amFoN3NtOW1wNWpmcTB1ajY2bmxcIixcIm1lbW9cIjpcIlwiLFwicmVjb3Zlcl9hZGRyZXNzXCI6XCJvc21vMTBxbXJzZHQ2cGhhNmt4bW1xZG1zeG0wanJ1OWQ5YXdqaHoyeTZ3XCJ9fX0sXCJhZmZpbGlhdGVzXCI6W3tcImJhc2lzX3BvaW50c19mZWVcIjpcIjYwXCIsXCJhZGRyZXNzXCI6XCJvc21vMXA3NzdzNXdsMzRkdXlseW5tam1seGFzaDB1dXY4ZzZndXd6cmpqXCJ9LHtcImJhc2lzX3BvaW50c19mZWVcIjpcIjIwXCIsXCJhZGRyZXNzXCI6XCJvc21vMTRnZjZ4c2x3ZTlwaG4yejk2NXQ0ZGN1N3ZjaGh0aGZndjJsaHl5XCJ9XX19fX0ifSwidHhUeXBlIjoiY29zbW9zIn0="
            }
        }
    ],
    "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Swap%20Tokens/SwapController_buildTxs)

---
## Transaction History         
### **Insert Bulk Transactions**                       
**Description**: Insert multiple transactions across different blockchains.                
 
**API**: `{{baseUrl}}/transaction/history/bulk/insert`                
**Method**: `POST`                   
**Payload Changes**:      
* Initially, for the Cosmos chain, the `type` field contained values like S`AHAL EARN DELEGATE, SAHAL EARN UNDELEGATE, SAHAL EARN CLAIM REWARD`, and `SAHAL EARN CANCEL_UNDELEGATE`. It has now been simplified to `SAHAL EARN`.

* The detailed action types have been moved to the subType field. You should now pass values such as `SAHAL EARN DELEGATE, SAHAL EARN UNDELEGATE, SAHAL EARN CLAIM REWARD`, and `SAHAL EARN CANCEL_UNDELEGATE` in `subType`.      

**Response Changes**:     
* No Change                      

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/Transaction%20History/TransactionHistoryController_insertBulkTxns)      

## User          
### **Bulk Register User With Addresses**                       
**Description**: Registers a user with multiple wallets                                                
 
**API**: `{{baseUrl}}/user/bulk/register`                
**Method**: `POST`                   
**Payload Changes**:      
* Bulk user registration is now updated to support cosmos chain.           

* `usersWalletsInfo` array now supports `cosmos` chain and `cosmosPublicKey`.

* `cosmosPublicKey` is the public key of the cosmos chain.

**New payload:**

```
{
usersWalletsInfo: [
        {
            "masterPubKey": "xpub03a08716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
            "cosmosPublicKey": "032ad30f7dfbed4e329a6734dcdb597b7b03227bc7c6700086e03dc1238f880c7b",   // new added attribute
            "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",   
            .................       // other attributes will be same as before
            "cosmos": [             // new added attribute
                {
                    "blockChain": 118,
                    "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29"
                },
                ...............
                ]
        }
    ],
    ............                     // other attributes will be same as before
}
```

**Response Changes:**     
* `cosmosPublicKey` is added in the userWalletId object                 

* `cosmos` array is added in the walletAddresses object                  

**Latest Response:**        

```
{
    "message": "User registered successfully with their wallet addresses",
    "data": {
        "user": {
            "id": "3838372657",
            "createdAt": "2025-12-08T02:47:12.397Z",
            "updatedAt": "2026-04-02T02:37:47.473Z",
            "userDeviceId": {
                "id": 1190,
                "callSecret": "MxmQ7JlQUZGZ",
                "deviceId": "4B98F665-3752-45F2-935E-C5765D99DB24",
                "deviceType": "IOS",
                "fcmToken": "dummy",
                "isBlocked": false,
                "pushNotification": true,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1775115467987",
                "createdAt": "2025-12-08T02:42:20.998Z",
                "updatedAt": "2025-12-12T07:59:46.957Z",
                "socialLoginId": null,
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
                        "createdAt": "2025-02-17T12:41:13.874Z",
                        "updatedAt": "2026-04-01T19:00:02.979Z"
                    },
                    "lastActiveTimestamp": "1775115467512",
                    "accountId": "hnQ8SH0oJnzp",
                    "referralCode": "siamvmedtmuw",
                    "id": 3978,
                    "referralType": "SIMPLE",
                    "isPortfolioCreated": false,
                    "createdAt": "2026-04-02T02:37:47.473Z",
                    "updatedAt": "2026-04-02T02:37:47.473Z"
                }
            },
            "userWalletId": [
                {
                    "id": 354,
                    "masterPubKey": "xpub03a08716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a08716ad89b588fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "cosmosPublicKey": "032ad30f7dfbed4e329a6734dcdb597b7b03227bc7c6700086e03dc1238f880c7b",
                    "createdAt": "2025-10-29T13:50:04.285Z",
                    "updatedAt": "2025-10-30T08:48:54.710Z",
                    "walletAddresses": {
                        "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
                        "btc": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0",
                        "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH",
                        "cosmos": [
                            {
                                "blockChain": 118,
                                "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29"
                            }
                        ]
                    }
                }
            ]
        }
    },
    "status": 200
}
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_bulkRegisterUsersWithAddresses)      

### **Register Bulk addresses**                       
**Description**: Registers multiple wallets for existing user                                   
 
**API**: `{{baseUrl}}/user/bulk/register/wallet`                
**Method**: `POST`                   
**Payload Changes**:      
* Bulk wallet registration is now updated to support cosmos chain.           

* `usersWalletsInfo` array now supports `cosmos` chain and `cosmosPublicKey`.

* `cosmosPublicKey` is the public key of the cosmos chain.

**New payload:**

```
{
usersWalletsInfo: [
        {
            "masterPubKey": "xpub03a08716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
            "cosmosPublicKey": "032ad30f7dfbed4e329a6734dcdb597b7b03227bc7c6700086e03dc1238f880c7b",   // new added attribute
            "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt", 
            .................       // other attributes will be same as before
            "cosmos": [             // new added attribute
                {
                    "blockChain": 118,
                    "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29"
                },
                ...............
                ]
        }
    ],
}
```

**Response Changes:**     
* `cosmosPublicKey` is added in the userWalletId object     

* `cosmos` array is added in the walletAddresses object         

**Latest Response:**        

```
{
    "message": "User registered successfully with their wallet addresses",
    "data": {
        "user": {
            "id": "3838372657",
            "createdAt": "2025-12-08T02:47:12.397Z",
            "updatedAt": "2026-04-02T02:37:47.473Z",
            "userDeviceId": {
                "id": 1190,
                "callSecret": "MxmQ7JlQUZGZ",
                "deviceId": "4B98F665-3752-45F2-935E-C5765D99DB24",
                "deviceType": "IOS",
                "fcmToken": "dummy",
                "isBlocked": false,
                "pushNotification": true,
                "userApp": "SAHAL",
                "lastActiveTimestamp": "1775115467987",
                "createdAt": "2025-12-08T02:42:20.998Z",
                "updatedAt": "2025-12-12T07:59:46.957Z",
                "socialLoginId": null,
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
                        "createdAt": "2025-02-17T12:41:13.874Z",
                        "updatedAt": "2026-04-01T19:00:02.979Z"
                    },
                    "lastActiveTimestamp": "1775115467512",
                    "accountId": "hnQ8SH0oJnzp",
                    "referralCode": "siamvmedtmuw",
                    "id": 3978,
                    "referralType": "SIMPLE",
                    "isPortfolioCreated": false,
                    "createdAt": "2026-04-02T02:37:47.473Z",
                    "updatedAt": "2026-04-02T02:37:47.473Z"
                }
            },
            "userWalletId": [
                {
                    "id": 354,
                    "masterPubKey": "xpub03a08716ad89b588fbfd0247920745fe3fd2cf535f2becc5dbcc92ac30095bde36fa769",
                    "legacyMasterPubKey": "03a08716ad89b588fbfd0e479075fe3fd2cf535f2becc5dbcc92ac30095bde36fc499",
                    "cosmosPublicKey": "032ad30f7dfbed4e329a6734dcdb597b7b03227bc7c6700086e03dc1238f880c7b",
                    "createdAt": "2025-10-29T13:50:04.285Z",
                    "updatedAt": "2025-10-30T08:48:54.710Z",
                    "walletAddresses": {
                        "svm": "Fa9W7czbB3VCAbPteQ7vef7vAUyHKA42hoeu97aHocRt",
                        "btc": "tb1qansv5ay3r886ewq2vwn9r6v8tljhktvn2hmhs0",
                        "tvm": "0QCF0VFIF_Rv13ZNplUYQeF2hVGiOqslilhAelzvr5t6MJSH",
                        "cosmos": [
                            {
                                "blockChain": 118,
                                "address": "cosmos14jvxcaw3p333uznmv5jah7sm9mp5jfq03fha29"
                            }
                        ]
                    }
                }
            ]
        }
    },
    "status": 200
}
```     

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/User/UserController_bulkRegisterWalletsWithAddresses)        

---             
# Admin APIs                                          
## Sahal Earn  
* Main controller route is changed from `sahal-earn` to `sahal/earn`               
* Old route `{{baseUrl}}/admin/sahal-earn` is changed to `{{baseUrl}}/admin/sahal/earn`               

### **Get All Validators**                   
**Description**: Retrieves all staking validators for a supported chain.               
 
**API**: `{{baseUrl}}/admin/sahal/earn/validator/providers`                
**Method**: `GET`                   
**Response Changes**:                                                               
* chainId -> blockChain // enum       

* chainIdString -> chainId // enum                  

**Latest Response:**        
```
{
    message: 'Validator providers retrieved successfully',
    status: 200,
    data: [
      {
        providerId: 'ethicalnode',
        blockChain: 118,                      // old was chainId
        chainId: 'cosmoshub-4',               // old was chainIdString
        validatorAPR: 16.08914103627024,
        validatorAddress: 'cosmosvaloper15uarq305pfjftjv532jakjx0p52zflzxfr8e42',
        validatorCommission: 0.05,
        validatorName: 'EthicalNode',
        validatorPower: 0.06899702692701323,
        validatorUnbondingPeriod: '21 days'
      },
      ..............
    ]
  }
```         

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20Admin/AdminController_getValidatorProviders)

### **Add Validator**                                  
**Description**: Adds a new validator for a supported chain.                                  

**API**: `{{baseUrl}}/admin/sahal/earn/validator/add`                                
**Method**: `POST`                                 
**Payload Changes**:                                                                        
* chainId -> blockChain
  
* chainIdString -> chainId        
* providerlogo -> providerLogo

* other attributes are same

**Response Changes**                                            
* chainId -> blockChain

* providerlogo -> providerLogo      

* chainIdString -> chainId       

**Latest Response**
```
{
    message: 'Validator added/updated successfully',
    status: 200,
    data: {
      providerId: 'ethicalnode',
      blockChain: 118,                      // old was chainId
      chainId: 'cosmoshub-4',               // old was chainIdString
      validatorAddress: 'cosmosvaloper15uarq305pfjftjv532jakjx0p52zflzxfr8e42',
      isEnabled: true,
      providerLogo: 'https://example.com/ethicalnode-logo.png'
    }
  }
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20Admin/AdminController_addValidator)

### **Remove Validator**                                  
**Description**: Removes a specific staking validator for a supported chain.                                  

**API**: `{{baseUrl}}/admin/sahal/earn/validator/remove`                                   
**Method**: `DELETE`                                 
**Payload Changes**:                                                                          
* chainId -> blockChain

* other attributes are same

**Response Changes**                                            
* chainId -> blockChain

* chainIdString -> chainId       

**Latest Response**
```
{
    message: 'Validator removed successfully',
    status: 200,
    data: {
      removedValidator: {
        providerId: 'ethicalnode',
        blockChain: 118,
        chainId: 'cosmoshub-4',
        validatorAddress: 'cosmosvaloper15uarq305pfjftjv532jakjx0p52zflzxfr8e42',
        isEnabled: true,
        providerlogo: 'https://example.com/ethicalnode-logo.png'
      },
      remainingValidators: [
        {
          providerId: 'stakewithus',
          blockChain: 118,
          chainId: 'cosmoshub-4',
          validatorAddress: 'cosmosvaloper1we6knm8qartmmh2r0qfpsz6pq0s7emv3e0meuw',
          isEnabled: true,
          providerlogo: 'https://example.com/stakewithus-logo.png'
        }
      ]
    }
  }
  ```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20Admin/AdminController_removeValidator)

### **Toggle Validator Status**                   
**Description**: Enables or disables a specific staking validator for a supported chain.                

**API**: `{{baseUrl}}/admin/sahal/earn/validator/toggle`                                   
**Method**: `PUT`                                 
**Payload Changes**:                                                                          
* chainId -> blockChain

* other attributes are same              

**Response Changes**                                            
* chainId -> blockChain

* chainIdString -> chainId       

**Latest Response**
```
{
    message: 'Validator status toggled successfully',
    status: 200,
    data: {
      providerId: 'ethicalnode',
      blockChain: 118,                  // old was chainId
      chainId: 'cosmoshub-4',           // old was chainIdString
      validatorAddress: 'cosmosvaloper15uarq305pfjftjv532jakjx0p52zflzxfr8e42',
      isEnabled: false
    }
  }
```

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20Admin/AdminController_toggleValidator)

### **Toggle Staking Status**                                  
**Description**: Enables or disables a chain for staking.                                  

**API**: `{{baseUrl}}/admin/sahal/earn/chain/toggle/staking`                                   
**Method**: `PUT`                                 
**Payload Changes**:                                   
* chainId -> blockChain       

* other attributes are same 

**Response Changes**:                                   
* Response is same as before        

To view the detailed response and schema, please visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api#/SahalEarn%20Admin/AdminController_toggleChainStaking)

---
