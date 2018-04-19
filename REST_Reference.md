# API Reference



``` Composition rules of 'symbol' ： 'base-currency' + 'quote-currency'.For 'BTC/USDT' trading,the 'symbol' is btcusdt, and so on.```


### Market API

#### GET /market/history/kline  Get Candlestick Data

Request: 

| Param | required  | data type      | description  | default   | value range  |
| ------------ | ----- | ------ | ----- | ----- | ------- |
| symbol       | true  | string | trading asset  |  | btcusdt, bccbtc, rcneth ...   |
| period       | true  | string |    |    | 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1year |
| size | false | integer |   | 150 | [1,2000] |

Response: 

| Param   | required | data type    | description   | value range   |
| ------ | ---- | ------ | ----------- | ------ |
| status | true | string |      | "ok" , "error" |
| ts     | true | number | timestamp in millisecond  |    |
| tick   | true | object |     |      |
| ch     | true | string |   channel,format： market.$symbol.kline.$period |    |

data : 

```
  "data": [
{
    "id": kline id,
    "amount": trading amount,
    "count": 
    "open": Open price,
    "close": Closing price.If this is a latest kline,this shows the current price
    "low":  
    "high": 
    "vol": volume
  }
]
```

Example: 

```
/* GET /market/history/kline?period=1day&size=200&symbol=btcusdt */
{
  "status": "ok",
  "ch": "market.btcusdt.kline.1day",
  "ts": 1499223904680,
  “data”: [
{
    "id": 1499184000,
    "amount": 37593.0266,
    "count": 0,
    "open": 1935.2000,
    "close": 1879.0000,
    "low": 1856.0000,
    "high": 1940.0000,
    "vol": 71031537.97866500
  },
// more data here
]
}

/* GET /market/history/kline?period=not-exist&size=200&symbol=ethusdt */
{
  "ts": 1490758171271,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid period"
}

/* GET /market/history/kline?period=1day&size=not-exist&symbol=ethusdt */
{
  "ts": 1490758221221,
  "status": "error",
  "err-code": "bad-request",
  "err-msg": "invalid size, valid range: [1,2000]"
}

/* GET /market/history/kline?period=1day&size=200&symbol=not-exist */
{
  "ts": 1490758171271,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid symbol"
}
```

#### GET /market/detail/merged Get Ticker

Request: 

| Param   | required  | data type      | description  | default   | value range   |
| ------------ | ----- | ------ | -----  | ---  |  ----------- |
| symbol    | true  | string | trading asset   |   | btcusdt, bccbtc, rcneth ...|

Response: 

| Param   | required | data type    | description   | value range   |
| ------ | ---- | ------ | -------  | ----  |
| status | true | string |    | "ok" , "error" |
| ts     | true | number | timestamp in millisecond    |     |
| tick   | true | object | kline data    |      |
| ch     | true | string | channel, format： market.$symbol.detail.merged |     |

tick : 

```
  "tick": {
    "id":  
    "amount":  
    "count":  
    "open":  
    "close": Closing price.If this is a latest kline,this shows the current price
    "low":  
    "high":  
    "vol":  volume
    "bid": [bid1 price, volume],
    "ask": [ask1 price, volume]
  }

```

Example: 

```
/* GET /market/detail/merged?symbol=ethusdt */
{
"status":"ok",
"ch":"market.ethusdt.detail.merged",
"ts":1499225276950,
"tick":{
  "id":1499225271,
  "ts":1499225271000,
  "close":1885.0000,
  "open":1960.0000,
  "high":1985.0000,
  "low":1856.0000,
  "amount":81486.2926,
  "count":42122,
  "vol":157052744.85708200,
  "ask":[1885.0000,21.8804],
  "bid":[1884.0000,1.6702]
  }
}

/* GET /market/detail/merged?symbol=not-exist */
{
  "ts": 1490758171271,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid symbol”
}

```

#### GET /market/depth   Market Depth  

Request:

| Param   | required  | data type      | description    | default   | value range   |
| ------  | ----- | ------ | ------  | ----- | -------  |
| symbol     | true  | string | trading asset    |       | btcusdt, bccbtc, rcneth ... |
| type    | true  | string | Depth data type      |       | step0, step1, step2, step3, step4, step5 |


Response:

| Param   | required | data type    | description    | value range    |
| ------ | ---- | ------ | -------  | ---  |
| status | true | string |       | "ok" or "error" |
| ts     | true | number | timestamp in millisecond    |     |
| tick   | true | object | Depth     |     |
| ch     | true | string | channel, format： market.$symbol.depth.$type |  |

tick :

```
  "tick": {
    "id": 
    "ts": millisecond,
    "bids":  [price , amount ] 
    "asks":  [price , amount ] 
  }
```

Example:

```
/* GET /market/depth?symbol=ethusdt&type=step1 */
{
  "status": "ok",
  "ch": "market.btcusdt.depth.step1",
  "ts": 1489472598812,
  "tick": {
    "id": 1489464585407,
    "ts": 1489464585407,
    "bids": [
      [7964, 0.0678], // [price, amount]
      [7963, 0.9162],
      [7961, 0.1],
      [7960, 12.8898],
      [7958, 1.2],
      [7955, 2.1009],
      [7954, 0.4708],
      [7953, 0.0564],
      [7951, 2.8031],
      [7950, 13.7785],
      [7949, 0.125],
      [7948, 4],
      [7942, 0.4337],
      [7940, 6.1612],
      [7936, 0.02],
      [7935, 1.3575],
      [7933, 2.002],
      [7932, 1.3449],
      [7930, 10.2974],
      [7929, 3.2226]
    ],
    "asks": [
      [7979, 0.0736],
      [7980, 1.0292],
      [7981, 5.5652],
      [7986, 0.2416],
      [7990, 1.9970],
      [7995, 0.88],
      [7996, 0.0212],
      [8000, 9.2609],
      [8002, 0.02],
      [8008, 1],
      [8010, 0.8735],
      [8011, 2.36],
      [8012, 0.02],
      [8014, 0.1067],
      [8015, 12.9118],
      [8016, 2.5206],
      [8017, 0.0166],
      [8018, 1.3218],
      [8019, 0.01],
      [8020, 13.6584]
    ]
  }
}

/* GET /market/depth?symbol=ethusdt&type=not-exist */
{
  "ts": 1490759358099,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid type"
}
```


#### GET /market/trade  Trade Detail 

Request:

| Param   | required  | data type   | description   | default   | value range  |
| -------  | ----- | ------ | ------ | ----- | ---- |
| symbol   | true  | string | trading asset   |   | btcusdt, bccbtc, rcneth ... |

Response:

| Param   | required | data type    | description   | value range    |
| ------ | ---- | ------ | ----------| --------------- |
| status | true | string |    | "ok" or "error" |
| ts     | true | number | timestamp in millisecond    |      |
| tick   | true | object | Trade        |     |
| ch     | true | string | channel, format： market.$symbol.trade.detail |     |

tick ：

```
  "tick": {
    "id":  
    "ts": millisecond
    "data": [
      {
        "id":  
        "price":  
        "amount":  
        "direction":  
        "ts":  
      }
    ]
  }
```

Example:

```
/* GET /market/trade?symbol=ethusdt */
{
  "status": "ok",
  "ch": "market.btcusdt.trade.detail",
  "ts": 1489473346905,
  "tick": {
    "id": 600848670,
    "ts": 1489464451000,
    "data": [
      {
        "id": 600848670,
        "price": 7962.62,
        "amount": 0.0122,
        "direction": "buy",
        "ts": 1489464451000
      }
    ]
  }
}

/* GET /market/trade?symbol=not-exist */
{
  "ts": 1490759506429,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid symbol"
}
```
#### GET /market/history/trade orderbook

Request:

| Param   | required  | data type    | description   | default   | value range    |
| ------- | ----- | ------ | ---- | ----- | ---  |
| symbol   | true  | string | trading asset   |       | btcusdt, bccbtc, rcneth ... |
| size  | false  |integer|      |  1   | [1, 2000]    |

Response:

| Param   | required  | data type   | description  | default   | value range   |
| -------- | ----- | ------ | --------  | ----- | ----  |
| status   | true  | string |    |    | ok, error   |
| ch     | true | string | channel, format： market.$symbol.trade.detail  |    |
| ts    | true  |integer|  timestamp  |    |      |
| data  | true  | object |     |    |    |

data ：

```
  "data": {
    "id":  
    "ts":  
    "data": [
      {
        "id":  
        "price":  
        "amount":  
        "direction":  
        "ts":  
      }
    ]
  }
```

Example:

```
/* GET /market/history/trade?symbol=ethusdt */
{
    "status": "ok",
    "ch": "market.ethusdt.trade.detail",
    "ts": 1502448925216,
    "data": [
        {
            "id": 31459998,
            "ts": 1502448920106,
            "data": [
                {
                    "id": 17592256642623,
                    "amount": 0.04,
                    "price": 1997,
                    "direction": "buy",
                    "ts": 1502448920106
                }
            ]
        }
    ]
}
```

#### GET /market/detail   Market Detail in 24 hours

 Request:

| Param    | required  | data type   | description    | default   | value range  |
| ------- | ----- | ------ | ----- | ----- | ----  |
| symbol    | true  | string | trading asset   |    | btcusdt, bccbtc, rcneth ...|

 Response:

| Param   | required | data type    | description     | value range     |
| ------ | ---- | ------ | ------- | ------  |
| status | true | string |     | "ok" or "error" |
| ts     | true | number | timestamp in millisecond     |      |
| tick   | true | object | Detail      |    |
| ch     | true | string | channel, format： market.$symbol.depth.$type |    |

tick :

```
  "tick": {
    "id":  
    "ts":  
    "amount":  
    "open":  
    "close":  
    "high":  
    "low":  
    "count":  
    "vol":  
  }
```


Example

```
/* GET /market/detail?symbol=ethusdt */
{
  "status": "ok",
  "ch": "market.btcusdt.detail",
  "ts": 1489473538996,
  "tick": {
    "amount": 4316.4346,
    "open": 8090.54,
    "close": 7962.62,
    "high": 8119.00,
    "ts": 1489464451000,
    "id": 1489464451,
    "count": 9595,
    "low": 7875.00,
    "vol": 34497276.905760
  }
}

/* GET /market/detail?symbol=not-exists */
{
  "ts": 1490759594752,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid symbol"
}
```

### Public API


####  GET /v1/common/symbols     Get all the trading assets in huobi.pro

Request:
none

Response:

| Param    | required | data type    | description    | value range |
| -------------- | ---- | ------ | ----- | ---- |
| base-currency  | true | string |    |      |
| quote-currency | true | string |   |      |
| price-precision | true | string |   |      |
| amount-precision | true | string |   |      |
| symbol-partition | true | string |   | main ,innovation ,bifurcation  |

 Example:

```
/* GET /v1/common/symbols */
{
  "status": "ok",
  "data": [
    {
      "base-currency": "eth",
      "quote-currency": "usdt",
      "symbol": "ethusdt"
    }
    {
      "base-currency": "etc",
      "quote-currency": "usdt",
      "symbol": "etcusdt"
    }
  ]
}
```

####  GET /v1/common/currencys     Get currencys supported in huobi.pro
####  GET /v1/hadax/common/currencys    Get currencys supported in hadax.com

 Request:

none

 Response:

```
currency list
```

Example:

```
/* GET /v1/common/currencys */
{
  "status": "ok",
  "data": [
    "usdt",
    "eth",
    "etc"
  ]
}
```

####  GET /v1/common/timestamp    Get system timestamp

Request:

none

 Response:

```
system timestamp
```

Example

```
/* GET /v1/timestamp */
{
  "status": "ok",
  "data": 1494900087029
}
```

### Account API

####  GET /v1/account/accounts Get all the accounts (Pro and HADAX share the same account-id)

Request:

none

Response://Notice: the user-id in the return results is invalid, so we delete it and add the new "subtype"

| Param  | required | data type    | description   | value range    |
| ----- | ---- | ------ | ----- | ----  |
| id    | true | long   | account-id |    |
| state | true | string |    | working , lock  |
| type  | true | string |     | spot, margin    |
| subtype  | true | string |     | system, trade, frozen,clearing    |

Example:

```
/* GET /v1/account/accounts */
{
  "status": "ok",
  "data": [
    {
      "id": 100009,
      "type": "spot",
      "state": "working",
      "user-id": 1000
    }
  ]
}
```

####  GET /v1/account/accounts/{account-id}/balance     Get balance in huobi.pro
####  GET /v1/hadax/account/accounts/{account-id}/balance    Get balance in hadax.com

Request

| Param   | required | data type    | description   | default  | value range |
| ---------- | ---- | ------ | --------------- | ---- | ---- |
| account-id | true | string | account-id, not UID, filled in the methos path |      |      |

* Please get your accountid by 'GET /v1/account/accounts'.

Response:

| Param  | required  | data type    | description    | value range   |
| ----- | ----- | ------ | ----- | ----- |
| id    | true  | long   |   |      |
| state | true  | string |    | working, lock  |
| type  | true  | string |     | spot, margin             |
| list  | false | Array  |   |     |

list

| Param   | required | data type    | description   | value range    |
| -------- | ---- | ------ | ---- |  ------ |
| balance  | true | string |     |    |
| currency | true | string |     |    |
| type     | true | string |      | trade ,frozen  |

Example:

```
/* GET /v1/account/accounts/{account-id}/balance */
{
  "status": "ok",
  "data": {
    "id": 100009,
    "type": "spot",
    "state": "working",
    "list": [
      {
        "currency": "usdt",
        "type": "trade",
        "balance": "500009195917.4362872650"
      },
      {
        "currency": "usdt",
        "type": "frozen",
        "balance": "328048.1199920000"
      },
     {
        "currency": "etc",
        "type": "trade",
        "balance": "499999894616.1302471000"
      },
      {
        "currency": "etc",
        "type": "frozen",
        "balance": "9786.6783000000"
      }
     {
        "currency": "eth",
        "type": "trade",
        "balance": "499999894616.1302471000"
      },
      {
        "currency": "eth”,
        "type": "frozen",
        "balance": "9786.6783000000"
      }
    ],
    "user-id": 1000
  }
}
```

## Trade API

#### POST /v1/order/orders/place  Make an order in huobi.pro
#### POST /v1/hadax/order/orders/place Make an order in hadax.com

Request

| Param   | required  | data type      | description    | default  | value range    |
| ----- | ----- | ------ | --------  | ---- | -------  |
| account-id | true  | string |  accountid in ‘spot’ for spot trade, ‘margin’ for margin trade |      |     |
| amount     | true  | string | Amount in buy-limit or sell-limitorder. It presents how much quote-currency you trade in buy-market order, and how many base-currency you trade in sell-market order |   |   |
| price      | false | string | don't use this param in buy-market or sell-market order   |      |       |
| source     | false | string |  'api' for spot trade and 'margin-api' for margin trade |    |
| symbol     | true  | string | trading asset    |      | btcusdt, bccbtc, rcneth ...   |
| type       | true  | string |      |    | buy-market , sell-market , buy-limit , sell-limit  |

Response:

| Param | required | data type  | description   | value range |
| ---- | ---- | ---- | ---- | ---- |
| data | false | string | order id  |      |

Example:

```
/* POST /v1/order/orders/place {
   "account-id": "100009",
   "amount": "10.1",
   "price": "100.1",
   "source": "api",
   "symbol": "ethusdt",
   "type": "buy-limit"
 } */
{
  "status": "ok",
  "data": "59378"
}
```


####  POST /v1/order/orders/{order-id}/submitcancel  Request for cancelling an order

Request: 

| Param     | required | data type      | description           | default  | value range |
| -------- | ---- | ------ | ------------ | ---- | ---- |
| order-id | true | string | order id,filled in method path  |      |      |

Response: 

| Param | required | data type    | description    | value range |
| ---- | ---- | ------ | ----- | ---- |
| data | true | string | order id |      |

Example:

```
/* POST /v1/order/orders/{order-id}/submitcancel */
{
  "status": "ok",
  "data": "59378"
}
```

#### POST /v1/order/orders/batchcancel  Batch Cancel 

Request:

| Param  | required | data type    | description   | default  | value range |
| ---- | ---- | ---- | ----  | ---- | ---- |
| order-ids | true | list | order id list |  | maximum is 50 |

Response:

| Param | required  | data type  | description    | value range |
| ---- | ----- | ---- | ----- | ---- |
| data | false | map | status list |      |

Example:

```
/* POST /v1/order/orders/batchcancel */
{
  "order-ids": [
    "1", "2", "3"
  ]
}

-----

{
  "status": "ok",
  "data": {
    "success": [
      "1",
      "3"
    ],
    "failed": [
      {
        "err-msg": "记录无效",
        "order-id": "2",
        "err-code": "base-record-invalid"
      }
    ]
  }
}
```


####  GET /v1/order/orders/{order-id}    Get Order Info

Request:

| Param     | required | data type   | description   | default  | value range |
| -------- | ---- | ------ | -----  | ---- | ---- |
| order-id | true | string | order id,filled in method path |      |      |

Response://Notice: Three fields have been changed as follows: field-amount ->filled-amount; field-cash-amount->filled-cash-amount; field-fees->filled-fees

| Param     | required  | data type    | description   | value range     |
| ----------------- | ----- | ------ | -------  | ----  |
| account-id        | true  | long   |      |       |
| amount            | true  | string |               |    |
| canceled-at       | false | long   |     |     |
| created-at        | true  | long   |    |   |
| filld-amount      | true  | string |     |     |
| filld-cash-amount | true  | string |       |      |
| filld-fees        | true  | string |   |     |
| finished-at       | false | long   |      |     |
| id                | true  | long   |     |     |
| price             | true  | string |         |     |
| source            | true  | string |   | api |
| state             | true  | string |     | pre-submitted , submitting , submitted , partial-filled , partial-canceled , filled, canceled |
| symbol            | true  | string | trading asset   | btcusdt, bccbtc, rcneth ... |
| type              | true  | string |      | buy-market, sell-market, buy-limit, sell-limit |


Example:

```
/* GET /v1/order/orders/{order-id} */
{
  "status": "ok",
  "data": {
    "id": 59378,
    "symbol": "ethusdt",
    "account-id": 100009,
    "amount": "10.1000000000",
    "price": "100.1000000000",
    "created-at": 1494901162595,
    "type": "buy-limit",
    "field-amount": "10.1000000000",
    "field-cash-amount": "1011.0100000000",
    "field-fees": "0.0202000000",
    "finished-at": 1494901400468,
    "user-id": 1000,
    "source": "api",
    "state": "filled",
    "canceled-at": 0,
    "exchange": "huobi",
    "batch": ""
  }
}
```

####  GET /v1/order/orders/{order-id}/matchresults  Get Order matchresult

Request:

| Param  | required | data type   | description  | default  | value range |
| -------- | ---- | ------ | -----  | ---- | ---- |
| order-id | true | string | order id,filled in method path |      |      |

Response:

| Param    | required | data type    | description   | value range     |
| ------------- | ---- | ------ | -------- | -------- |
| created-at    | true | long   |      |    |
| filled-amount | true | string |     |    |
| filled-fees   | true | string |     |     |
| id            | true | long   |   |     |
| match-id      | true | long   |    |     |
| order-id      | true | long   |    |      |
| price         | true | string |   |    |
| source        | true | string |   | api      |
| symbol        | true | string | trading asset   | btcusdt, bccbtc, rcneth ...  |
| type          | true | string |     | buy-market, sell-market, buy-limit, sell-limit |

Example:

```
/* GET /v1/order/orders/{order-id}/matchresults */
{
  "status": "ok",
  "data": [
    {
      "id": 29553,
      "order-id": 59378,
      "match-id": 59335,
      "symbol": "ethusdt",
      "type": "buy-limit",
      "source": "api",
      "price": "100.1000000000",
      "filled-amount": "9.1155000000",
      "filled-fees": "0.0182310000",
      "created-at": 1494901400435
    }
  ]
}
```

####  GET /v1/order/orders  Get Order list

Request:

| Param   | required  | data type      | description   | default  | value range   |
| ---------- | ----- | ------ | ------  | ---- | ----  |
| symbol     | true  | string | trading asset      |      |btcusdt, bccbtc, rcneth ...  |
| types      | false | string | separate by ',' |      | buy-market, sell-market, buy-limit, sell-limit |
| start-date | false | string | yyyy-mm-dd |      |      |
| end-date   | false | string |  yyyy-mm-dd |      |    |
| states     | true  | string | separate by ','  |      | pre-submitted, submitted , partial-filled , partial-canceled , filled , canceled |
| from       | false | string |    |      |    |
| direct     | false | string |    |      | prev  ,next      |
| size       | false | string |        |      |         |

Response: 

| Param    | required  | data type    | description   | value range   |
| ----------------- | ----- | ------ | ----------------- | ----  |
| account-id        | true  | long   |    |     |
| amount            | true  | string |    |   |
| canceled-at       | false | long   |   |    |
| created-at        | true  | long   |  |    |
| filld-amount      | true  | string |    |    |
| filld-cash-amount | true  | string |    |    |
| filld-fees        | true  | string |   |       |
| finished-at       | false | long   |      |   |
| id                | true  | long   |      |    |
| price             | true  | string |    |    |
| source            | true  | string |     | api  |
| state             | true  | string |      | pre-submitted , submitting , submitted , partial-filled , partial-canceled , filled, canceled |
| symbol            | true  | string | trading asset    | btcusdt, bccbtc, rcneth ... |
| type              | true  | string |     | submit-cancel  ,buy-market, sell-market, buy-limit, sell-limit |


Example:

```
/* GET /v1/order/orders */
{
  "status": "ok",
  "data": [
    {
      "id": 59378,
      "symbol": "ethusdt",
      "account-id": 100009,
      "amount": "10.1000000000",
      "price": "100.1000000000",
      "created-at": 1494901162595,
      "type": "buy-limit",
      "field-amount": "10.1000000000",
      "field-cash-amount": "1011.0100000000",
      "field-fees": "0.0202000000",
      "finished-at": 1494901400468,
      "user-id": 1000,
      "source": "api",
      "state": "filled",
      "canceled-at": 0,
      "exchange": "huobi",
      "batch": ""
    }
  ]
}
```

####  GET /v1/order/matchresults    Get order matchresults

Request://Notice: add a new filed"account-id", and change "symbol" to "symbols"

| Param   | required  | data type   | description   | default  | value range    |
| ---------- | ----- | ------ | ------ | ---- | ----------- |
| account-id     | true  | string | account-id   |    | 12345 |
| symbols     | true  | string | trading asset   |    | btcusdt, bccbtc, rcneth ... |
| types      | false | string | separate by ','   |      | buy-market, sell-market, buy-limit, sell-limit |
| start-date | false | string |  yyyy-mm-dd |      |   |
| end-date   | false | string |  yyyy-mm-dd |      |     |
| from       | false | string |    |      |     |
| direct     | false | string |    |      | prev ,next   |
| size       | false | string |    |      |      |

Response: //Notice: Three fields have been changed as follows: field-amount ->filled-amount; field-cash-amount->filled-cash-amount; field-fees->filled-fees

| Param   | required | data type    | description   | value range   |
| ------------- | ---- | ------ | -------- | ------- |
| created-at    | true | long   |    |    |
| filled-amount | true | string |    |    |
| filled-fees   | true | string |     |    |
| id            | true | long   |   |    |
| match-id      | true | long   |  |    |
| order-id      | true | long   |  |    |
| price         | true | string |    |    |
| source        | true | string |    | api   |
| symbol        | true | string | trading asset      | btcusdt, bccbtc, rcneth ...  |
| type          | true | string |      | buy-market, sell-market, buy-limit, sell-limit |

Example:

```
/* GET /v1/orders/matchresults */
{
  "status": "ok",
  "data": [
    {
      "id": 29555,
      "order-id": 59378,
      "match-id": 59335,
      "symbol": "ethusdt",
      "type": "buy-limit",
      "source": "api",
      "price": "100.1000000000",
      "filled-amount": "0.9845000000",
      "filled-fees": "0.0019690000",
      "created-at": 1494901400487
    }
  ]
}
```

## MARGIN API (Please fill in the field 'source' in method '/v1/order/orders/place' with 'margin-api', and the field 'accountid' should be a 'margin' accountid queried in method '/v1/account/accounts')

` only usdt-trading assets(except btc) are supported  `

#### POST /v1/dw/transfer-in/margin  Transfer asset from spot account to margin account 
#### POST /v1/dw/transfer-out/margin  Transfer asset from margin account to spot account 

Request

| Param  | required  | data type      | description     | default  | value range |
| ----- | ----- | ------ | ----- | ---- | -------- |
| symbol | true  | string | trading asset like 'btcusdt'  |      |      |
| currency  | true  | string |   |      |    |
| amount      | true | string |      |      |    |


Response:

| Param | required | data type  | description   | value range |
| ---- | ---- | ---- | ---- | ---- |
| data | true | long | transfer id |      |

Example:

```
/* POST /v1/dw/transfer-in/margin 
{
  "symbol": "ethusdt",
  "currency": "eth",
  "amount": "1.0"
} */
{
  "status": "ok",
  "data": 1000
}
```


#### POST /v1/margin/orders  Margin application 

Request

| Param   | required  | data type      | description    | default  | value range  |
| ----- | ----- | ------ |  --------------- | ---- | -------- |
| symbol | true  | string |    |      |      |
| currency  | true  | string |   |      |    |
| amount  | true | string |        |      |   |


Response:

| Param | required | data type  | description   | value range |
| ---- | ---- | ---- | ---- | ---- |
| data | true | long | margin order id |      |

Example:

```
/* POST /v1/margin/orders {
   "amount": "10.1",
   "symbol": "ethusdt",
   "currency": "eth"
} */
{
  "status": "ok",
  "data": 59378
}
```


#### POST /v1/margin/orders/{order-id}/repay     Repayment

Request

| Param       | required  | data type      | description   | default  | value range   |
| ----- | ----- | ------ | -----  | ---- | --------- |
| order-id | true  | long | margin order id, filled in method path  |      |      |
| amount   | true | string |   |      |       |


Response:

| Param | required | data type  | description   | value range |
| ---- | ---- | ---- | ---- | ---- |
| data | true | long | margin order id  |      |

Example:

```
/* POST /v1/margin/orders/59378/repay {
   "amount": "10.1"
}*/
{
  "status": "ok",
  "data": 59378
}
```


#### GET /v1/margin/loan-orders  Margin order list

Request

| Param       | required  | data type      | description    | default  | value range   |
| ----- | ----- | ------ |  -------  | ---- |  ----  |
| symbol | true | string |    |  |  |
| currency | true | string |   |  |  |
| start-date | false | string |  yyyy-mm-dd  |     |    |
| end-date | false | string |  yyyy-mm-dd  |    |    |
| states | true | string |   |     |   |
| from   | false | string |    |    |     |
| direct | false | string |      |    | prev  ,next  |
| size   | false | string |    |    |     |


Response:

| Param | required | data type  | description | value range |
|-----|-----|-----|-----|------|
|   id  |  true  |  long  |    | |
|   user-id  |  true  |  long  |  | |
|   account-id  |  true  |  long  |    | |
|   symbol  |  true  |  string  |    | |
|   currency  |  true  |  string  |    | |
| loan-amount | true |string |   | |
| loan-balance | true | string |   | |
| interest-rate | true | string |   | |
| interest-amount | true | string |   | |
| interest-balance | true | string |   | |
| created-at | true | long |   | |
| accrued-at | true | long |   | |
| state | true | string |   |created  ,accrual ,cleared ,invalid |

Example:

```
/* GET /v1/margin/orders?symbol=btcusdt 

*/
{
    "status": "ok",
    "data": [
        {
            "currency": "btc",
            "symbol": "btcusdt",
            "accrued-at": 1511760873587,
            "loan-amount": "0.333000000000000000",
            "loan-balance": "0.333000000000000000",
            "interest-balance": "0.000000000000000000",//unrepaid
            "created-at": 1511762673587,
            "interest-amount": "0.000000000000000000", 
            "interest-rate": "0.000000000000000000", 
            "account-id": 18298,
            "user-id": 111899,
            "updated-at": 1511762673654,
            "id": 232,
            "state": "accrual"
        }
      ]
}

```


#### GET /v1/margin/accounts/balance?symbol={symbol}  Margin account info

Request

| Param | required | data type  | description | default | value range |
|-----|-----|-----|-----|-----|-----|
| symbol | false | string |  filled in method path   |  |  |


Response:

| Param | required | data type  | description | value range |
|-----|-----|-----|-----|------|
| symbol  |  true  |  string  |  trading asset | |
| state  |  true  |  string  |    |working,fl-sys,fl-mgt,fl-end |
| risk-rate | true | object |   | |
| fl-price | true | string |   | |
| list | true | array | subaccount list   | |

Example:

```
/* GET /v1/margin/accounts/balance?symbol=btcusdt

*/
{
    "status": "ok",
    "data": [
        {
            "id": 18264,
            "type": "margin",
            "state": "working",
            "symbol": "btcusdt",
            "fl-price": "0",
            "fl-type": "safe",
            "risk-rate": "475.952571086994250554",
            "list": [
                {
                    "currency": "btc",
                    "type": "trade",
                    "balance": "1168.533000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "frozen",
                    "balance": "0.000000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "loan",
                    "balance": "-2.433000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "interest",
                    "balance": "-0.000533000000000000"
                },
                {
                    "currency": "usdt",
                    "type": "trade", 
                    "balance": "1313.534000000000000000"
                },
                {
                    "currency": "usdt",
                    "type": "frozen", 
                    "balance": "0.000000000000000000"
                },
                {
                    "currency": "usdt",
                    "type": "loan", 
                    "balance": "-140.234099999999999920"
                },
                {
                    "currency": "usdt",
                    "type": "interest", 
                    "balance": "-0.931206660000000000"
                },
                {
                    "currency": "btc",
                    "type": "transfer-out-available", 
                    "balance": "1163.872174670000000000"
                },
                { "currency": "usdt",
                    "type": "transfer-out-available", 
                    "balance": "1313.534000000000000000"
                },
                {
                    "currency": "btc",
                    "type": "loan-available", 
                    "balance": "8161.876538350676000000"
                },
                {
                    "currency": "usdt",
                    "type": "loan-available", 
                    "balance": "49859.765900000000000080"
                }
            ]
        }
    ]
}

```


## Withdraw API

> **Only supported the existed addresses in your withdraw address list **


####  POST /v1/dw/withdraw/api/create   Create a withdraw application

Request:

| Param       | required | data type      | description     | default  | value range |
| ---------- | ---- | ------ | ------ | ---- | ---- |
| address | true | string   |   |      |      |
| amount     | true | string |    |      |      |
| currency | true | string |      |   |  btc, ltc, bcc, eth, etc ...  |
| fee     | false | string |    |      |      |
| addr-tag|false | string | only in XRP |  | example, "123" |

Response: 

| Param | required  | data type  | description   | value range |
| ---- | ----- | ---- | ---- | ---- |
| data | false | long | withdraw id |      |

Example:

```
/* POST /v1/dw/withdraw-virtual/create*/
{
  "address": "0xde709f2102306220921060314715629080e2fb77",
  "amount": "0.05",
  "currency": "eth",
  "fee": "0.01"
}
{
  "status": "ok",
  "data": 700
}
```

####  POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel Cancel a withdraw

Request:

| Param        | required | data type    | description | default  | value range |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| withdraw-id | true | long | withdraw id,filled in method path |      |      |

Response:

| Param | required  | data type  | description    | value range |
| ---- | ----- | ---- | ----- | ---- |
| data | false | long | withdraw id |      |

Example:

```
/* POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel */
{
  "status": "ok",
  "data": 700
}
```

####  GET /v1/query/deposit-withdraw   Get Deposit Or Withdraw Records

Request:

| Param        | required | data type    | description | default  | value range |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| currency | true | string |   |  |  |
| type | true | string | 'deposit' or 'withdraw'  |     |    |
| from   | false | string |   ID  |    |     |
| size   | false | string |    |    |     |

Response:

| Param | required  | data type  | description    | value range |
|-----|-----|-----|-----|------|
|   id  |  true  |  long  |   | |
|   type  |  true  |  long  |   | 'deposit' 'withdraw' |
|   currency  |  true  |  string  |    | |
| tx-hash | true |string |   | |
| amount | true | long |   | |
| address | true | string |   | |
| address-tag | true | string |   | |
| fee | true | long |   | |
| state | true | string |   |  meanings of states as following tables |
| created-at | true | long |   | |
| updated-at | true | long |   | |

###### withdraw states：

| state | description  |
|--|--|
| submitted |   |
| reexamine |   |
| canceled  |   |
| pass    |   |
| reject  |   |
| pre-transfer | dealing |
| wallet-transfer | sending |
| wallet-reject   |   |
| confirmed      |   |
| confirm-error  |   |
| repealed       |   |

###### deposit states：

| state | description  |
|--|--|
|unknown| |
|confirming| |
|confirmed| |
|safe| |
|orphan| |

Example:

```
/* GET /v1/query/deposit-withdraw?currency=xrp&type=deposit&from=5&size=12 */

{
    
    "status": "ok",
    "data": [
      {
        "id": 1171,
        "type": "deposit",
        "currency": "xrp",
        "tx-hash": "ed03094b84eafbe4bc16e7ef766ee959885ee5bcb265872baaa9c64e1cf86c2b",
        "amount": 7.457467,
        "address": "rae93V8d2mdoUQHwBDBdM4NHCMehRJAsbm",
        "address-tag": "100040",
        "fee": 0,
        "state": "safe",
        "created-at": 1510912472199,
        "updated-at": 1511145876575
      },
     ...
    ]
}