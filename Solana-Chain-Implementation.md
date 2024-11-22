# Sahal BE changes  
A detailed module-wise document about Sahal BE changes for Solana implementation.  
## Supported Chains     
* First of all we need to add the Solana chain to the supported chains.    
* Second we need to write a cron job to fetch the latest gas price for this chain.   
### Effected endpoints   
```
supported/chains/gas/price
supported/chains/admin/gas/price
```
These endpoints for the Solana chain need to be updated.   
## Supported Addresses  
### Effected endpoints   
```
supported/addresses/add
```
This endpoint for the Solana chain needs to be updated.   
In this endpoint for EVM chains, we register the address at Moralis for the transaction history we need to handle for Solana.  
```
supported/addresses/nfts  
```
This endpoint for the Solana chain needs to be updated.   

## Supported Tokens  
### Effected endpoints   
```
supported-token/update
```
This endpoint is used to update and add Shariah tokens by admin currently we support EVM and BTC we need to handle properly this endpoint for Solana as well as in the coin manager.   
```
supported-token/
```
This endpoint filter for the Solana chain needs to be updated.   
## Swap  
Currently, we support swapping on EVM networks. To support Solana for swapping, we need to reassess our approach    
## Transaction History   
### Effected endpoints   
```
transaction/history/bulk/insert
transaction/history/
```
These endpoints for the Solana chain need to be updated.     
## User       
### Effected endpoints    
```
user/contact/add
user/contact/update
user/remove/contact
```
These endpoints for the Solana chain need to be updated.     
```
admin/supported/chains
```
This endpoint filter for the Solana chain needs to be updated.    
## User token      
### Effected endpoints    
```
user/token/enable
user/token/bulk/enable
user/token/disable
user/token/favourite
```
These endpoints for the Solana chain need to be updated.     
```
user/token/balances
user/token/
```
These endpoints are used for token balances and user-enabled token balances with total worth we need to handle these endpoints for the Solana token balances.      
## Mpower     
* We need to implement an auto payment confirmation cron job for Solana for Mpower orders.   
* We need to implement an auto refund cron job for Solana.   

# Crypto Coin Manager Changes    
## Coin manager API   
**Shariah-Tokens**
### Effected endpoints   
```
AddNewShariahToken   
UpdateShariahToken
```
These endpoints are used to add and update Shariah tokens by admin currently we support EVM and BTC we need to handle these endpoints properly for Solana and in the Sahel BE.    
**Crypto-matrice**
### Effected endpoints   
```
CryptoInsights
```
This endpoint for the Solana chain needs to be updated.      
## Crypto coin manager  
**Shariah-Tokens**   
We need to update the cron job to fetch the latest tokens from CMC and add the Solana chain to the supported chains.   