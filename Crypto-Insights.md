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
symbol: string
search: string  // search by symbol and name
sortBy enum // possible enums values (percent_change_1h, percent_change_24h, percent_change_7d, percent_change_30d,percent_change_60d, percent_change_90d, price, market_cap, circulating_supply, total_supply, max_supply, review_status)
chainName: enum // possible enums values (Ethereum, BNB, Polygon, Avalanche, Cronos, Fantom, Bitcoin, Arbitrum, Optimism)
orderBy: enum // possible enums values (ASC, DESC)
status :enum // possible enums values (PENDING, APPROVED, REJECTED)
pageSize = number // default 10
pageNum = number // default 0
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
          "id": 209803,
          "name": "bnb",
          "symbol": "bnb",
          "max_supply": null,
          "circulating_supply": 145931713.22469863,
          "price": "595.828791482626",
          "volume_24h": 1922024245.820303,
          "percent_change_1h": -0.42611746,
          "percent_change_24h": 0.68650089,
          "percent_change_7d": 4.66340101,
          "percent_change_30d": 10.45207901,
          "percent_change_60d": 10.5069111,
          "percent_change_90d": 4.98302106,
          "market_cap": 86950316329.66132,
          "icon": "https://s2.coinmarketcap.com/static/img/coins/64x64/1839.png",
          "total_supply": 145931713.22469863,
          "website": "https://bnbchain.org/en",
          "explorer": "https://explorer.bnbchain.org/,https://bsctrace.com/,https://bscscan.com/token/0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c,https://www.okx.com/web3/explorer/bsc",
          "status": "APPROVED",
          "block_chains": "{\"Ethereum\":\"0xb8c77482e45f1f44de1745f52c74426c631bdd52\"}",
          "created_at": "2024-10-17 00:00:15"
        }
      ]
    }
  }
}
```