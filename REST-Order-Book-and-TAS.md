##Order Book And TAS
`Currently only supports RMB spot`
###Data file：
[BTC] `http://api.huobi.com/staticmarket/detail_btc_json.js`

[LTC] `http://api.huobi.com/staticmarket/detail_ltc_json.js`

###Data format:(json)：
```javascript
{
  amount: 63165 //amount
  level: 86.999 //increase
  buys: Array[10] //buy 1o
  p_high: 4410 //highest
  p_last: 4275 &nbsp;//closing price
  p_low: 4250 //lowest
  p_new: 4362 //newest
  p_open: 4275 //open
  sells: Array[10] //sell10
  top_buy: Array[5] //buy5
  top_sell: Object //sell5 
  total: 273542407.24361 //total amount（RMB） 
  trades: Array[15] //Real-time transaction
}
```

Order example：

![order example](https://static.huobi.com/img/help/market_help_img3.png)

Transaction example:

![transaction example](https://static.huobi.com/img/help/market_help_img4.png)