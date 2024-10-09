# Crypto Insights  
We are introducing a new feature in the Sahal App called Crypto Insights with an associated **API** named **CryptoInsights**. This feature will allow users to track and analyze Crypto tokens.  

These changes will improve crypto insights tracking with flexible token data views.   
**Request:** query  
**API:**   
```
CryptoInsights()  
```
**Query Params:**   
```
{
id: number
name: string
symbol: string
search: string  // search by symbol and name
sortBy enum // possible enums (percent_change_1h,percent_change_24h,percent_change_7d,percent_change_30d,percent_change_60d,percent_change_90d)
orderBy: enum // possible enums (ASC,DESC)
status :enum // possible enums(PENDING,APPROVED,REJECTED)
pageSize = number
pageNum = number

}
```
**Response:**  
```
{
  "data": {
    "CryptoInsights": {
      "total": 1,
      "CryptoInsights": [
        {
          "id": 205072,
          "name": "bitcoin",
          "symbol": "btc",
          "max_supply": 21000000,
          "circulating_supply": 19764540,
          "price": 62261.48321081111,
          "volume_24h": 34217871361.429604,
          "percent_change_1h": -0.36041788,
          "percent_change_24h": -0.87477528,
          "percent_change_7d": -1.64475413,
          "percent_change_30d": 15.93136794,
          "percent_change_60d": 9.52698198,
          "percent_change_90d": 9.66672886,
          "market_cap": 1230569575379.4045,
          "icon": null,
          "total_supply": 19764540,
          "website": "https://bitcoin.org/",
          "explorer": null,
          "status": "APPROVED",
          "cmcId": 1
        }
      ]
    }
  }
}
```