# CMC API Reference for Fetching Graph Data    
Returns historical OHLCV (Open, High, Low, Close, Volume) data along with market cap for any cryptocurrency using time interval parameters.  
```
https://coinmarketcap.com/api/documentation/v1/#operation/getV2CryptocurrencyOhlcvHistorical
```
**API Cost**  
1 call credit per 100 OHLCV data points   
**Cache / Update frequency:**  
* Latest Daily OHLCV record is available 5 to 10 minutes after each midnight UTC.   
* The latest hourly OHLCV record is available 5 minutes after each UTC hour.    
**This endpoint is available on the following API plans:**  
* Startup (1 month)  
* Standard (3 months)  
* Professional (12 months)  
* Enterprise (Up to 6 years)  
**Available intervals**
* **h:** Get the first quote available every "h" hours (3600 second intervals). Supported hour intervals are: "1h", "2h", "3h", "4h", "6h", "12h".   
* **d:** Time periods that repeat every "d" days (86400 second intervals). Supported day intervals are: "1d", "2d", "3d", "7d", "14d", "15d", "30d", "60d", "90d", "365d".   
**API Response**  
```
{
"data": {
"id": 1,
"name": "Bitcoin",
"symbol": "BTC",
"quotes": [
{
"time_open": "2019-01-02T00:00:00.000Z",
"time_close": "2019-01-02T23:59:59.999Z",
"time_high": "2019-01-02T03:53:00.000Z",
"time_low": "2019-01-02T02:43:00.000Z",
"quote": {
"USD": {
"open": 3849.21640853,
"high": 3947.9812729,
"low": 3817.40949569,
"close": 3943.40933686,
"volume": 5244856835.70851,
"market_cap": 68849856731.6738,
"timestamp": "2019-01-02T23:59:59.999Z"
}
}
},
{
"time_open": "2019-01-03T00:00:00.000Z",
"time_close": "2019-01-03T23:59:59.999Z",
"time_high": "2019-01-02T03:53:00.000Z",
"time_low": "2019-01-02T02:43:00.000Z",
"quote": {
"USD": {
"open": 3931.04863841,
"high": 3935.68513083,
"low": 3826.22287069,
"close": 3836.74131867,
"volume": 4530215218.84018,
"market_cap": 66994920902.7202,
"timestamp": "2019-01-03T23:59:59.999Z"
}
}
}
]
},
"status": {
"timestamp": "2024-10-24T02:36:43.708Z",
"error_code": 0,
"error_message": "",
"elapsed": 10,
"credit_count": 1,
"notice": ""
}
}
```  
# CoinGecko API Reference for Fetching Graph Data  
This endpoint allows you to get the OHLC chart (Open, High, Low, Close) of a coin based on particular coin id.  
```
https://docs.coingecko.com/reference/coins-id-ohlc
```
**API Cost**  
1 credit for single OHLCV data points   
**Cache / Update frequency:**  
* Every 15 minutes for all the API plans  
* The last completed UTC day (00:00) is available 35 minutes after midnight on the next UTC day (00:35)      
**Available intervals**  
Exclusive **daily** and **hourly** candle interval parameter for all **paid plan**  
* **daily** interval is available for 1 / 7 / 14 / 30 / 90 / 180 days only.  
* **hourly** interval is available for 1 /7 / 14 / 30 / 90 days only.  
**API Response**  
```
[
  [
    1709395200000,
    61942,
    62211,
    61721,
    61845
  ],
  [
    1709409600000,
    61828,
    62139,
    61726,
    62139
  ],
  [
    1709424000000,
    62171,
    62210,
    61821,
    62068
  ]
]
```
