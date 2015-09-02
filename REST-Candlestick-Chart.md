##Real-time market data interface
`Currently only supports CNY spot`
###Data file：
[BTC-CNY] `http://api.huobi.com/staticmarket/ticker_btc_json.js`

[LTC-CNY] `http://api.huobi.com/staticmarket/ticker_ltc_json.js`

[BTC-USD] `http://api.huobi.com/usdmarket/ticker_btc_json.js`

###Data format:
```javascript
{"ticker":{"high":86.48,"low":79.75,"last":83.9,"vol":2239560.1752883,"buy":83.88,"sell":83.9}}
```

##Depth Data interface （json format）
###Data file
[BTC-CNY] `http://api.huobi.com/staticmarket/depth_btc_json.js`

[LTC-CNY] `http://api.huobi.com/staticmarket/depth_ltc_json.js`

[BTC-USD] `http://api.huobi.com/usdmarket/depth_btc_json.js`

The number of specific Depth Data（1-150 entries） 

[BTC-CNY] `http://api.huobi.com/staticmarket/depth_btc_X.js`

[LTC-CNY] `http://api.huobi.com/staticmarket/depth_ltc_X.js`

[BTC-USD] `http://api.huobi.com/usdmarket/depth_btc_X.js`

X represents the number of returned Depth Date, range from 1-150

###Data format
```javascript
{"asks":[[90.8,0.5],...],"bids":[[86.06,79.243],...]]
```

Sell:price:amount,...    Buy:price:amount...
