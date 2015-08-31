##Order Book And Real-time Filled data
`Currently only supports CNY spot`
###Data file：
[BTC-CNY] `http://api.huobi.com/staticmarket/detail_btc_json.js`

[LTC-CNY] `http://api.huobi.com/staticmarket/detail_ltc_json.js`

[BTC-USD] `http://api.huobi.com/usdmarket/detail_btc_json.js`

###Data format:(json)：
```javascript
{
  amount: 63165 //amount
  level: 86.999 //increase level
  buys: Array[10] //buy 10
  p_high: 4410 //highest
  p_last: 4275 &nbsp;//closing price
  p_low: 4250 //lowest
  p_new: 4362 //latest
  p_open: 4275 //open
  sells: Array[10] //sell 10
  top_buy: Array[5] //buy 5
  top_sell: Object //sell 5 
  total: 273542407.24361 //total amount（CNY） 
  trades: Array[15] //Real-time transaction
}
```

Order example：

![order example](https://static.huobi.com/img/help/market_help_img3.png)

Transaction example:

![transaction example](https://static.huobi.com/img/help/market_help_img4.png)