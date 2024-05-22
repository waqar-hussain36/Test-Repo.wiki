We will remove deprecated code from the Sahal Wallet backend, including endpoints, objects, and attributes.      
# Mpower Section    
## Reloadly Module  
## Order placement 
This endpoint was deprecated and is now removed       
**API**
```
{{baseUrl}}/reloadly/place/order
```
**Method:** POST  
Replaced with this API  
**API**
```
{{baseUrl}}/reloadly/request/order
``` 
Some attributes from this API are removed and some updated as mention below.  
**Removed attributes from pre order response**  

* **amount** is removed and replace with **itemCost**   
* **totalAmount** is removedand replaced with **orderCostInUsd**  
* **currency** is removed from gate order response object    

### Order listing for user  
**Method:** GET 
**API**
```
{{baseUrl}}/reloadly/order/txs 
```
**Removed attributes from order listing response**  

* **amount** is removed and replace with **itemCost**  
* **operatorId** and **productId** are removed please used them from **oprId** and **prodId** object  
* **totalAmount** is removed and replace with **orderCostInUsd**    

### Order listing for admin  
**Method:** GET   
**API**
```
{{baseUrl}}/admin/reloadly/orders   
```    
### Removed attributes from order listing response 
* **amount** is removed and replace with **itemCost**  
* **unitPrice** is removed please use **itemCost** at this place
* **totalAmount** is removed and replace with **orderCostInUsd**  
## Esim Module    
**Method:** POST   
**API**
```
{{baseUrl}}/esim/purchase/package
```    
**Removed attributes from esim pre order response**    
 
* **totalAmount** is removed and replace with **orderCostInUsd**   
* **currency** is removed from gate order response object   
* **pkgId** object is removed  and replaced with item object  
   
**Removed attributes from payload**    

* **tokenAddress** and **blockChain** fields are removed and replaced with **tokenId**   
* The **tokenId** field, which was previously optional, is now required    

### Esim order history for user  
**Method:** GET 
**API**
```
{{baseUrl}}/esim/orders/history
```
**Removed attributes from esim order history response**  

* **totalAmount** is removed and replace with **orderCostInUsd**   
### Esim order history for admin  
**Method:** GET 
**API**
```
{{baseUrl}}/admin/esim/orders
```
**Removed attributes from esim order history response**  

* **totalAmount** is removed and replace with **orderCostInUsd** 
  