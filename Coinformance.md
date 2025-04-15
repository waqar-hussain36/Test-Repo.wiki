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
Pay portfolio transaction validity     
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

### Portfolio Pay           
Pay portfolio transaction validity     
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
Mark pay transaction as done                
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

