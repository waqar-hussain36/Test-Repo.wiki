# 23-05-2024             
## Reloadly Module    
### Pre Order placement   
### Removed   
This endpoint was deprecated and is not further available      
**Method:** POST        
**API**    
```
{{baseUrl}}/reloadly/place/order
```  
### Added  
**The above endpoint is replaced with this API**    
This endpoint is used to place pre-order       
**Method:** POST  
**API**  
``` 
{{baseUrl}}/reloadly/request/order
```      
### Removed  
**Following deprecated attributes have been removed from the pre-order response** 
* amount
* totalAmount
* currency is removed from the gate order response object   
### Added    
**Following attributes have been added to the pre-order response**     
* itemCost
* orderCostInUsd  
### Changed    
**Change in the response**   
* **amount** is removed and replaced with **itemCost**   
* **totalAmount** is removed and replaced with **orderCostInUsd**       

### Order listing for user   
This endpoint is used to retrieve the order listing for the user   
**Method:** GET      
**API**  
```
{{baseUrl}}/reloadly/order/txs 
```
### Removed  
**Following deprecated attributes have been removed from the order listing response**  
* amount
* operatorId
* productId
* totalAmount   
### Added   
**Following attributes have been added to the order listing response**  
* itemCost
* orderCostInUsd   
### Changed  
**Change in the response** 
* **amount** is removed and replaced with **itemCost**    
* **operatorId** and **productId** are removed please use them from **oprId** and **prodId** object  
* **totalAmount** is removed and replaced with **orderCostInUsd**    

### Order listing for admin    
This endpoint is used to retrieve the order listing for the admin    
**Method:** GET     
**API**  
```
{{baseUrl}}/admin/reloadly/orders   
```    
### Removed   
**Following deprecated attributes have been removed from the order listing response**     
* amount
* unitPrice
* totalAmount   
### Added   
**Following attributes have been added to the order listing response**       
* itemCost
* orderCostInUsd   
### Changed 
**Change in the response**   
* **amount** is removed and replaced with **itemCost**    
* **unitPrice** is removed pleased use **itemCost** at this place  
* **totalAmount** is removed and replaced with **orderCostInUsd**  
## Esim Module    
### Purchase package 
This endpoint is used to place pre-order     
**Method:** POST     
**API**  
```
{{baseUrl}}/esim/purchase/package 
```     
### Removed   
**Following deprecated attributes have been removed from esim pre-order response**      
* totalAmount
* currency is removed from gate order response object
* pkgId object is removed  and replaced with item object 
   
**Following attributes have been removed from the esim pre-order payload**       
* tokenAddress
* blockChain
### Added  
**Following attributes have been added to the pre-order response**      
* orderCostInUsd  
* tokenId   

**Following attributes have been added to the payload**   
* tokenId
### Changed 
**Change in the response**   
* **totalAmount** is removed and replaced with **orderCostInUsd**

**Change in the payload**  
* **tokenAddress** and **blockChain** fields are removed and replaced with **tokenId**   
* The **tokenId** field, which was previously optional, is now required     

### Esim order history for user  
This endpoint is used to retrieve the order history of the user               
**Method:** GET    
**API**  
```
{{baseUrl}}/esim/orders/history
```
### Removed   
**Following deprecated attributes have been removed from esim order history response**  
* totalAmount  
### Added  
Following attributes have been added to the order history response     
* orderCostInUsd 
### Changed   
**Change in the response**   
* **totalAmount** is removed and replaced with **orderCostInUsd**   
### Esim order history for admin  
This endpoint is used to retrieve the order history for the admin    
**Method:** GET   
**API**  
```
{{baseUrl}}/admin/esim/orders
```
### Removed   
**Following deprecated attributes have been removed from esim order history response**    
* totalAmount  
### Added  
Following attributes have been added to the order history response     
* orderCostInUsd
### Changed   
**Change in the response** 
* **totalAmount** is removed and replaced with **orderCostInUsd**   
## Supported Chain Module   
### Get supported chains for wallet
This endpoint is used to retrieve the supported chains for the wallet    
  **Method:** GET   
**API**  
```
{{baseUrl}}/supported/chains/wallet 
```
### Removed   
**Following attributes have been removed from the payload of the supported chains for the wallet**  
* version    
## Supported Token Module   
### Get system supported tokens  
This endpoint is used to retrieve the system-supported tokens       
**Method:** GET   
**API**  
```
{{baseUrl}}/supported/tokens
```
### Removed   
**Following attributes have been removed from the payload of the supported tokens API**    
* version 
* enabledForReloadly  
### Added  
Following attributes have been added to the supported token's response     
* enabledForMpower  

**Following attributes have been added to the supported tokens params**         
* enabledForMpower   

## Transaction History Module   
### Insert transaction history  
### Removed   
These endpoints were deprecated and are not available further               
**Method:** POST        
**API**    
```
{{baseUrl}}/transaction/history/btc/insert
```  
**Method:** POST        
**API**    
```
{{baseUrl}}/transaction/history/insert
```  
### Added  
**The above endpoints are replaced with this API**        
**Method:** POST    
**API**    
``` 
{{baseUrl}}/transaction/history/bulk/insert
```
### Changed  
**Change in the endpoints**  
* These endpoints **{{baseUrl}}/transaction/history/btc/insert** and **{{baseUrl}}/transaction/history/insert** have been removed and replaced with this endpoint **{{baseUrl}}/transaction/history/bulk/insert**     
### Get transaction history   
This end point is used to retrieve the transaction history          
**Method:** GET            
**API**    
```
{{baseUrl}}/transaction/history
```  
### Removed   
**Following attributes have been removed from the payload of the transaction history for the user**   
* version
