# Change Log   
# 05-03-2025    
## Category   

**Added**   
* Added a new section with the name **Category** in the MRHB store. Please check the details in the wiki documentation section or visit the [Swagger Documentation](https://api-sahal-v2-staging.mrhb.network/api)

## MRHB Store   
### Uer Portal    

**Order Listing**    
**Method:** GET      
**Api:**   
```
{{baseUrl}}/mrhb/store/order
```
**Added**   
**Following attributes have been added to the gift card payload**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card payload**
* category 

### Admin Portal  
**Order Listing**     
**Method:** GET      
**Api:**   
```
{{baseUrl}}/admin/store/order
```
**Added**   
**Following attributes have been added to the gift card payload**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card payload**
* category 

## Gift Card    
### User Portal  
**Gift Card Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/gift/card/
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category 

**Order Request**      
**Method:** POST    
**API:**       
```
{{baseUrl}}/store/gift/card/order
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category  // added in the giftCardId object

**Order Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/gift/card/order
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId // added in the giftCardId object
* countryId // added in the giftCardId object
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category  // added in the giftCardId object

### Admin Portal   
**Gift Card Listing**   
**Method:** GET      
**Api:**   
```
{{baseUrl}}/store/admin/gift/card/
```
**Added**   
**Following attributes have been added to the gift card listing response**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card listing response**
* category 

**Update Gift Card**    
**Method:** POST    
**Api:**   
```
{{baseUrl}}/store/admin/gift/card
```
**Added**   
**Following attributes have been added to the gift card payload**
* categoryId
 
**Removed**   
**Following attributes have been removed from the gift card payload**
* category 

## Operator   
**User Portal**   
**Order Listing**      
**Method:** GET    
**API:**       
```
{{baseUrl}}/store/operator/order
```
**Added**   
**Following attributes have been added to the order request response**
* countryId  // added in the operatorId object
