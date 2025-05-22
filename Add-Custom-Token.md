This document describes how to integrate the Add Custom Token feature into the frontend. This flow allows users to view information about any token by contract address and chain ID, and add custom tokens to their wallet, which are then enabled for the specific user's wallet address.  
# GraphQL APIs   
## Fetch Token Info    
**Purpose:** Retrieve detailed information about a token using its contract address and chainId.   
**Request:** query   
**API:** GetTokenInfo()    
**Payload:**  
```
tokenAddress: string // required
blockChain: enum // required and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501)
```
**Response:**
```

```
## Add Custom Token   
**Purpose:** Add a custom token to a user's wallet, enabling it for that specific wallet.    
**Request:** mutation   
**API:** AddCustomToken()    
**Payload:**  
```
tokenAddress: string // required
blockChain: enum // required and possible values are(60,20000714,966,10009000,10000025,10000250,10042221,10000070,501)
walletAddress: string // required
```
**Response:**
```

```
