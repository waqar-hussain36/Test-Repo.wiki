# Cosmos Integrations Refactoring

## Gasless Transactions (Cosmos Module)

### User APIs

#### **Issue Fee Grant**
**Description**: Issues a fee grant to enable gasless transactions on Cosmos-based chains. The relayer pays transaction fees on behalf of the user for a limited time.                 

**API**: `{{baseUrl}}/cosmos/fee/grant`                              
**Method**: `POST`                          
         
**Payload Changes**:                                                                
* sourceChainId -> blockChain

* msgTYPE -> msgType

* other attributes are same

**Response Changes**:                                                        
* Response is same as before

---

## Sahal Earn                 

### Admin APIs                                   

* Main controller route is changed from `sahal-earn` to `sahal/earn`               
* Old route `{{baseUrl}}/admin/sahal-earn/validators` is changed to `{{baseUrl}}/admin/sahal/earn/validators`               

#### **Get All Validators**                   
**Description**: Retrieves all staking validators for a supported chain.               
 
**API**: `{{baseUrl}}/admin/sahal/earn/validators`                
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

#### **Add Validator**                                  
**Description**: Adds a new validator for a supported chain.                                  

**API**: `{{baseUrl}}/admin/sahal/earn/validator/add`                                
**Method**: `POST`                                 
**Payload Changes**:                                                                        
* chainId -> blockChain
  
* chainIdString -> chainId

* other attributes are same

**Response Changes**                                            
* chainId -> blockChain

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
      providerlogo: 'https://example.com/ethicalnode-logo.png'
    }
  }
```

#### **Remove Validator**                                  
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

#### **Toggle Validator Status**                   
**Description**: Enables or disables a specific staking validator for a supported chain.                

**API**: `{{baseUrl}}/admin/sahal/earn/validator/toggle`                                   
**Method**: `POST`                                 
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

#### **Toggle Staking Status**                                  
**Description**: Enables or disables a chain for staking.                                  

**API**: `{{baseUrl}}/admin/sahal/earn/chain/toggle/staking`                                   
**Method**: `PUT`                                 
**Payload Changes**:                                   
* chainId -> blockChain       

* other attributes are same 

**Response Changes**:                                   
* Response is same as before        

---

### User APIs            
* Main controller route is changed from `sahal-earn` to `sahal/earn`                
* Old route `{{baseUrl}}/sahal-earn/user/validators` is changed to `{{baseUrl}}/sahal/earn/user/validators`        
#### **Get All Validators**                   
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

#### **Register User On EthicalNode**                     
**Description**: Registers a user on EthicalNode for staking.                     

**API**: `{{baseUrl}}/sahal/earn/user/register`                                   
**Method**: `POST`                                 
**Payload Changes**:                                               
* No change         

**Response Changes**:                                    
* No change           

#### **Get User Portfolio**                     
**Description**: Retrieves user staking positions, unstaking positions, and balances.                     
    
**API**: `{{baseUrl}}/sahal/earn/user/portfolio`                                   
**Method**: `POST`                                 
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

#### **Submit transaction to EthicalNode**                     
**Description**: Submits a transaction to EthicalNode for staking.                      
       
**API**: `{{baseUrl}}/sahal/earn/user/transaction`                                   
**Method**: `POST`                                 
**Payload Changes**:                                   
* chainId -> blockChain

* other attributes are same

**Response Changes**:                                   
* chainId -> blockChain

* chainIdString -> chainId   

## Swap & Bridging           

### User APIs                        

#### **Get Quote**                      
**Description**: Retrieves a quote for a swap transaction.                               

**API**: `{{baseUrl}}/swap/quote`                                   
**Method**: `POST`                                 
**Payload Changes**:                                   
* No change                

**Response Changes:**                       
* Removed `priceImpact` and `slippage` from the response.                     

* Previously, `routesId` stored the complete response from the quote API, which was used to build the transaction payload.

* Now, `routesId` will store only the route ID for the swap transaction, which will be used to build the transaction.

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

#### **Build Transaction**                      
**Description**: Builds a transaction for a swap transaction.                           

**API**: `{{baseUrl}}/swap/transaction`                                   
**Method**: `POST`                                 
**Payload Changes**:                                    
* Removed `slippage`, `fromAddress` and `toAddress` from the payload.    
       
* Other attributes are same     ]\
                     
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
