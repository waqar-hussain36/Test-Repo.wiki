## Coinformance    
### Portfolio Pay Transactions     
This endpoint retrieves the portfolio payment required transactions   

Method: POST     
API
```
{{baseUrl}}/coinformance/portfolios/pay/txs
```
**Response**  
```
{
    "message": "Success",
    "data": [...........],
    "status": 200
}
```
### Portfolio Pay Transactions     
This endpoint is used to validite the paying transaction       
Method: POST    
API
```
{{baseUrl}}/coinformance/portfolios/pay
```
**Payload:**
```
payingWallet: string // required
```
**Response**  
```
{
    "message": "Success",
    "data": "",
    "status": 200
}
```

### Portfolio Pay Done
This endpoint is used to mark pay transaction as done                
Method: POST         
API
```
{{baseUrl}}/coinformance/portfolios/pay/done
```
**Payload:**
```
payingWallet: string // required
portId: string // required
```
**Response**  
```
{
    "message": "Success",
    "data": "",
    "status": 200
}
```

