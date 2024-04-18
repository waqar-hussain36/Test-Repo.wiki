This endpoint facilitates crypto transactions on the Binance Smart Chain (BNB) for third-party users. Authorization to perform transactions is granted through an API key provided by our service.   

## Supported Chains  
**BNB**  
## Suppordet Tokens  
**USDT,USDC**  
### Supported Tokens ids on staging  
```USDT:192, USDC: 140```
### Supported Tokens ids on pre prod and prod  
```USDT:4, USDC: 10```  
# Transaction broadcasting  
**API**  
```
{{baseUrl}}/crypto/transact/
```  
**Method:** POST  
**Payload**  
```
{
    "tokenId":140, 
    "amount":14,
    "receiverAddress":"0x2fF29d0Ff5EA1769daB506D5F4664c315b530B27"
}   
```
**Response**  
```
{
    "message": "Transaction broadcasted successfully",
    "data": {
        "hash": "0x324b8b76f4d302d11a90049ed712310746b480b231184bafbb5b73e4b0fed50a"
    },
    "status": 200
}
```