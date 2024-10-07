# Portfolio  
We are introducing a new feature in the Sahal App called Portfolio Tokens with an associated **API** named **PortfolioTokens**. This feature will allow users to track and analyze tokens in their portfolios.  
## API Enhancements:  

* **Token List:** Fetch the top 2000 tokens from CoinMarketCap.  
* **Filtering: **Add filters for token status: Compliant, Non-compliant, Not screened yet.  
* **Sorting Options:**    
    * Price in USD (Low to High, High to Low) for 1 hour, 24 hours, and 7 days.   
    * Market Cap (Low to High, High to Low).  

These changes will improve portfolio tracking with flexible token data views.   
**Request:** query  
**API:**   
```
PortfolioTokens()  
```
**Query Params:**   
```
{
status:enum(Compliant, Non-compliant, Not screened yet)  
priceInUsd: enum(Low to high, High to low)
percentChange: enum(Percent change 1 hour, Percent change 24 hours, Percent change 7 days)
marketCap: enum(Low to high, High to low)
}
```
**Response:**  
```
{
  "data": {
    "PortfolioTokens": {
      "total": 667,
      "PortfolioTokens": [
        {
          "id": 897,
          "cmcId": 5690,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5690.png",
          "name": "render",
          "symbol": "render",
          "reviewStatus": "Compliant",
          "marketPrice": "34",  // usd
          "percentChange1Hour":0.046,  // usd
          "percentChange24Hours":0.0746,  // usd
          "percentChange7days":0.456  // usd
        },
        {
          "id": 896,
          "cmcId": 5434,
          "logoURI": "https://s2.coinmarketcap.com/static/img/coins/64x64/5434.png",
          "name": "ptokens btc",
          "symbol": "pbtc",
          "reviewStatus": "Non-compliant",
          "marketPrice": "34", // usd
          "percentChange1Hour":0.046, // usd
          "percentChange24Hours":0.0746, // usd
          "percentChange7days":0.456 // usd
        }
      ]
    }
  }
}
```