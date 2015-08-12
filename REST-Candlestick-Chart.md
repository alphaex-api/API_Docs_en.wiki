##Candlestick Chart
`Currently only supports RMB spot`
###Data file：
[BTC] `http://api.huobi.com/staticmarket/ticker_btc_json.js`

[LTC] `http://api.huobi.com/staticmarket/ticker_ltc_json.js`

###Data format:
```javascript
{"ticker":{"high":86.48,"low":79.75,"last":83.9,"vol":2239560.1752883,"buy":83.88,"sell":83.9}}
```

##DepthData interface （json format）
###Data file
[BTC] `http://api.huobi.com/staticmarket/depth_btc_json.js`

[LTC] `http://api.huobi.com/staticmarket/depth_ltc_json.js`

The number of specific DepthData（1-150） 

[BTC] `http://api.huobi.com/staticmarket/depth_btc_X.js`

[LTC] `http://api.huobi.com/staticmarket/depth_ltc_X.js`

X represent the number of returned DepthDate, range 1-150

###Data format
```javascript
{"asks":[[90.8,0.5],...],"bids":[[86.06,79.243],...]]
```

Sell:price:amount,...    Buy:price:amount...

