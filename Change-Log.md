**Changelog — Deprecated Code Removal**

All deprecated and unused code segments have been identified and removed to improve project maintainability, reduce technical debt, and ensure cleaner, more efficient future development. This update includes the removal of outdated methods, unused modules, and legacy logic that is no longer required.  

# 09-12-2025.  
## User Module.  
### User Registration.  
### Change in the payload** 
**Removed**
This endpoint was deprecated and is not further available      
**Method:** POST        
**API:** `{{baseUrl}}/user/register`

**Added**  
**The above endpoint `{{baseUrl}}/user/register` is replaced with this API**    
This endpoint is used to register users in bulk with addresses.        
**Method:** POST  
**API:** `{{baseUrl}}/user/bulk/register`.   
### Change in the response** 
**Removed**  
**The deprecated response has been removed from the bulk registration response**.  
```

```
* version

### Removed  
**Following deprecated attributes have been removed from the bulk register payload** 
* version