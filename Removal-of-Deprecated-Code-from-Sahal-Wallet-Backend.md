# Change Log  
## 23-05-2024  
We will remove deprecated code from the Sahal Wallet backend, including endpoints, objects, and attributes.    
# Mpower Section    
## Reloadly Module  
### Pre Order placement   
### Removed   
This endpoint was deprecated and is not further proceed      
**Method:** POST        
**API**    
```
{{baseUrl}}/reloadly/place/order
```  
### Added  
**The above endpoint is replaced with this API**    
This endpoint retrieves the updated pre order response    
**Method:** POST  
**API**  
``` 
{{baseUrl}}/reloadly/request/order
```      
### Removed  
**All deprecated attributes have been removed from pre order response** 
* amount
* totalAmount
* currency is removed from gate order response object   
### Added  
* itemCost
* orderCostInUsd  
### Changed  
* **amount** is removed and replace with **itemCost**   
* **totalAmount** is removedand replaced with **orderCostInUsd**       

### Order listing for user   
This endpoint retrieves the updated order listing response for the user    
**Method:** GET      
**API**  
```
{{baseUrl}}/reloadly/order/txs 
```
### Removed  
**All deprecated attributes have been removed from order listing for user**  
* amount
* operatorId
* productId
* totalAmount   
### Added  
* itemCost
* orderCostInUsd   
### Changed  
* **amount** is removed and replace with **itemCost**    
* **operatorId** and **productId** are removed please used them from **oprId** and **prodId** object  
* **totalAmount** is removed and replace with **orderCostInUsd**    

### Order listing for admin    
This endpoint retrieves the updated order listing response for the admin    
**Method:** GET     
**API**  
```
{{baseUrl}}/admin/reloadly/orders   
```    
### Removed   
**All deprecated attributes have been removed from order listing for admin**     
* amount
* unitPrice
* totalAmount   
### Added  
* itemCost
* orderCostInUsd   
### Changed 
* **amount** is removed and replace with **itemCost**    
* **unitPrice** is removed please use **itemCost** at this place  
* **totalAmount** is removed and replace with **orderCostInUsd**  
## Esim Module    
### Purchase package 
This endpoint retrieves the updated pre order response    
**Method:** POST     
**API**  
```
{{baseUrl}}/esim/purchase/package 
```     
### Removed   
**All deprecated attributes have been removed from esim pre order response**      
* totalAmount
* currency is removed from gate order response object
* pkgId object is removed  and replaced with item object    
**Removed attributes from esim pre order payload**       
* tokenAddress
* blockChain
### Added  
* orderCostInUsd   
**Added attributes to the payload as well as the response**   
* tokenId
### Changed 
**Change in response**   
* **totalAmount** is removed and replace with **orderCostInUsd**     
**Change in payload**  
* **tokenAddress** and **blockChain** fields are removed and replaced with **tokenId**   
* The **tokenId** field, which was previously optional, is now required     

### Esim order history for user  
This endpoint retrieves the updated order history resonse         
**Method:** GET    
**API**  
```
{{baseUrl}}/esim/orders/history
```
### Removed   
**All deprecated attributes have been removed from esim order history response**  
* totalAmount  
### Changed   
* **totalAmount** is removed and replace with **orderCostInUsd**   
### Esim order history for admin  
This endpoint retrieves the updated order history response    
**Method:** GET   
**API**  
```
{{baseUrl}}/admin/esim/orders
```
### Removed   
**All deprecated attributes have been removed from esim order history response**    
* totalAmount  
### Changed   
* **totalAmount** is removed and replace with **orderCostInUsd**   
# Supported Chain Module   
### Get supported chains for wallet
There is no effect on the response of this API  
  **Method:** GET   
**API**  
```
{{baseUrl}}/supported/chains/wallet 
```
### Removed   
**Removed attributes from payload of the supported chains for the wallet**  
* version    
# Supported Token Module   
### Get system supported tokens  
There is no effect on the response of this API  
  **Method:** GET   
**API**  
```
{{baseUrl}}/supported/tokens
```
### Removed   
**Removed attributes from payload of the supported tokens**    
* version 
* enabledForReloadly  
# Tramsaction History Module   
### Insert transaction history  
### Removed   
These endpoints were deprecated and are no longer in use         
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
### Impacted Endpoints 
* {{baseUrl}}/transaction/history/btc/insert 
* {{baseUrl}}/transaction/history/insert  
### Changed
Removed all impacted endpoints and replaced them with this endpoint    
* {{baseUrl}}/transaction/history/bulk/insert    
### Get transaction history   
There is no effect on the response of this API        
**Method:** GET           
**API**    
```
{{baseUrl}}/transaction/history
```  
### Removed   
**Removed attributes from payload of the transaction history for user**   
* version