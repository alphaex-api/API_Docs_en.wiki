# Reference

``` 请务必设置user agent为 'User-Agent': 'Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/39.0.2171.71 Safari/537.36' ```

## Connection

https://api.huobi.pro/v1

#### GET /market/history/kline 获取K线数据

请求参数: 

| 参数名称         | 是否必须  | 类型     | 描述 | 取值范围                                     |
| ------------ | ----- | ------ | ----------------- |---------------------------------------- |
| symbol       | true  | string | 交易对 | ethbtc, etcbtc, bccbtc|
| period       | true  | string | K线类型 | 1min, 5min, 15min, 30min, 60min, 1day, 1mon, 1week, 1year |
| size | false | integer | 获取数量 | [1,2000] |

响应数据: 

| 参数名称   | 是否必须 | 数据类型   | 描述                                       | 取值范围           |
| ------ | ---- | ------ | ---------------------------------------- | -------------- |
| status | true | string | 请求处理结果                                   | "ok" , "error" |
| ts     | true | number | 响应生成时间点，单位：毫秒                            |                |
| tick   | true | object | KLine 数据                                 |                |
| ch     | true | string | 数据所属的 channel，格式： market.$symbol.kline.$period |                |

data 说明: 

```
  "data": [
{
    "id": K线id,
    "amount": 成交量,
    "count": 成交笔数,
    "open": 开盘价,
    "close": 收盘价,当K线为最晚的一根时，是最新成交价
    "low": 最低价,
    "high": 最高价,
    "vol": 成交额, 即 sum(每一笔成交价 * 该笔的成交量)
  }
]
```

请求响应示例: 

```
/* GET /market/history/kline?period=1day&size=200&symbol=ethbtc */
{
  "status": "ok",
  "ch": "market.ethbtc.kline.1day",
  "ts": 1499223904680,
  “Data”: [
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

/* GET /market/history/kline?period=not-exist&size=200&symbol=ethbtc */
{
  "ts": 1490758171271,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid period"
}

/* GET /market/history/kline?period=1day&size=not-exist&symbol=ethbtc */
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

#### GET /market/detail/merged 获取聚合行情(Ticker)

请求参数: 

| 参数名称         | 是否必须  | 类型     | 描述 | 取值范围 |
| ------------ | ----- | ------ | ----------------- | ---------------------------------------- |
| symbol       | true  | string | 交易对 | ethbtc, etcbtc, bccbtc |

响应数据: 

| 参数名称   | 是否必须 | 数据类型   | 描述                                       | 取值范围           |
| ------ | ---- | ------ | ---------------------------------------- | -------------- |
| status | true | string | 请求处理结果                                   | "ok" , "error" |
| ts     | true | number | 响应生成时间点，单位：毫秒                            |                |
| tick   | true | object | K线数据                                 |                |
| ch     | true | string | 数据所属的 channel，格式： market.$symbol.detail.merged |                |

tick 说明: 

```
  "tick": {
    "id": K线id,
    "amount": 成交量,
    "count": 成交笔数,
    "open": 开盘价,
    "close": 收盘价,当K线为最晚的一根时，是最新成交价
    "low": 最低价,
    "high": 最高价,
    "vol": 成交额, 即 sum(每一笔成交价 * 该笔的成交量)
    "bid": [买1价,买1量],
    "ask": [卖1价,卖1量]
  }

```

请求响应示例: 

```
/* GET /market/detail/merged?symbol=ethbtc */
{
"status":"ok",
"ch":"market.ethbtc.detail.merged",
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

#### GET /market/depth 获取 Market Depth 数据

请求参数:

| 参数名称         | 是否必须  | 类型     | 描述 | 取值范围                                     |
| ------------ | ----- | ------ | ----------------- | ---------------------------------------- |
| symbol       | true  | string | 交易对 | ethbtc, ltcbtc, etcbtc, bccbtc   |
| type         | true  | string | Depth 类型 | step0, step1, step2, step3, step4, step5（合并深度0-5）；step0时，不合并深度 |

* 用户选择“合并深度”时，一定报价精度内的市场挂单将予以合并显示。合并深度仅改变显示方式，不改变实际成交价格。

响应数据:

| 参数名称   | 是否必须 | 数据类型   | 描述                                       | 取值范围            |
| ------ | ---- | ------ | ---------------------------------------- | --------------- |
| status | true | string | 状态                                        | "ok" 或者 "error" |
| ts     | true | number | 响应生成时间点，单位：毫秒                            |                 |
| tick   | true | object | Depth 数据                                 |                 |
| ch     | true | string | 数据所属的 channel，格式： market.$symbol.depth.$type |                 |

tick 说明:

```
  "tick": {
    "id": 消息id,
    "ts": 消息生成时间，单位：毫秒,
    "bids": 买盘,[price(成交价), amount(成交量)], 按price降序,
    "asks": 卖盘,[price(成交价), amount(成交量)], 按price升序
  }
```

请求响应示例:

```
/* GET /market/depth?symbol=ethbtc&type=step1 */
{
  "status": "ok",
  "ch": "market.ethbtc.depth.step1",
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

/* GET /market/depth?symbol=ethbtc&type=not-exist */
{
  "ts": 1490759358099,
  "status": "error",
  "err-code": "invalid-parameter",
  "err-msg": "invalid type"
}
```


#### GET /market/trade 获取 Trade Detail 数据

请求参数:

| 参数名称         | 是否必须  | 类型     | 描述 | 取值范围        |
| ------------ | ----- | ------ | ----------------- | ----------- |
| symbol       | true  | string | 交易对 | ethbtc, ltcbtc, etcbtc, bccbtc  |

响应数据:

| 参数名称   | 是否必须 | 数据类型   | 描述                                       | 取值范围            |
| ------ | ---- | ------ | ---------------------------------------- | --------------- |
| status | true | string |                                          | "ok" 或者 "error" |
| ts     | true | number | 响应生成时间点，单位：毫秒                            |                 |
| tick   | true | object | Trade 数据                                 |                 |
| ch     | true | string | 数据所属的 channel，格式： market.$symbol.trade.detail |                 |

tick 说明：

```
  "tick": {
    "id": 消息id,
    "ts": 最新成交时间,
    "data": [
      {
        "id": 成交id,
        "price": 成交价钱,
        "amount": 成交量,
        "direction": 主动成交方向,
        "ts": 成交时间
      }
    ]
  }
```

请求响应例子:

```
/* GET /market/trade?symbol=ethbtc */
{
  "status": "ok",
  "ch": "market.ethbtc.trade.detail",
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
#### GET /market/history/trade 批量获取最近的交易记录

请求参数:

| 参数名称         | 是否必须  | 类型     | 描述                | 默认值   | 取值范围        |
| ------------ | ----- | ------ | ----------------- | ----- | ----------- |
| symbol       | true  | string | 交易对                |       | ethbtc, ltcbtc, etcbtc, bccbtc      |
| size      | false  |integer| 获取交易记录的数量                |    1   | [1, 2000]      |

响应数据:

| 参数名称         | 是否必须  | 类型     | 描述 | 取值范围        |
| ------------ | ----- | ------ | ----------------- | ----------- |
| status      | true  | string |              | ok, error      |
| ch     | true | string | 数据所属的 channel，格式： market.$symbol.trade.detail  |
| ts      | true  |integer| 发送时间                |        |
| data     | true  | object | 成交记录               |        |

data 说明：

```
  "data": {
    "id": 消息id,
    "ts": 最新成交时间,
    "data": [
      {
        "id": 成交id,
        "price": 成交价,
        "amount": 成交量,
        "direction": 主动成交方向,
        "ts": 成交时间
      }
    ]
  }
```

请求响应例子:

```
/* GET /market/trade?symbol=ethbtc */
{
    "status": "ok",
    "ch": "market.ethbtc.trade.detail",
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

#### GET /market/detail 获取 Market Detail 24小时成交量数据

 请求参数:

| 参数名称         | 是否必须  | 类型     | 描述| 取值范围        |
| ------------ | ----- | ------ | ----------------- | ----------- |
| symbol       | true  | string | 交易对 | ethbtc, ltcbtc, etcbtc, bccbtc  |

 响应数据:

| 参数名称   | 是否必须 | 数据类型   | 描述                                       | 取值范围            |
| ------ | ---- | ------ | ---------------------------------------- | --------------- |
| status | true | string |                                          | "ok" 或者 "error" |
| ts     | true | number | 响应生成时间点，单位：毫秒                            |                 |
| tick   | true | object | Detail 数据                                |                 |
| ch     | true | string | 数据所属的 channel，格式： market.$symbol.depth.$type |                 |

tick 说明:

```
  "tick": {
    "id": 消息id,
    "ts": 24小时统计时间,
    "amount": 24小时成交量,
    "open": 前推24小时成交价,
    "close": 当前成交价,
    "high": 近24小时最高价,
    "low": 近24小时最低价,
    "count": 近24小时累积成交数,
    "vol": 近24小时累积成交额, 即 sum(每一笔成交价 * 该笔的成交量)
  }
```


请求响应例子

```
/* GET /market/detail?symbol=ethbtc */
{
  "status": "ok",
  "ch": "market.ethbtc.detail",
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


####  GET /v1/common/symbols 查询系统支持的所有交易对

 请求参数:
(无)

响应数据:

| 参数名称           | 是否必须 | 数据类型   | 描述    | 取值范围 |
| -------------- | ---- | ------ | ----- | ---- |
| base-currency  | true | string | 基础币种  |      |
| quote-currency | true | string | 计价币种  |      |
| symbol         | true | string | 交易对名称 |      |

 请求响应例子:

```
/* GET /v1/common/symbols */
{
  "status": "ok",
  "data": [
    {
      "base-currency": "eth",
      "quote-currency": "cny",
      "symbol": "ethcny"
    }
    {
      "base-currency": "etc",
      "quote-currency": "cny",
      "symbol": "etccny"
    }
  ]
}
```

####  GET /v1/common/currencys 查询系统支持的所有币种

 请求参数:

(无)

 响应数据:

```
currency list
```

请求响应例子:

```
/* GET /v1/common/currencys */
{
  "status": "ok",
  "data": [
    "cny",
    "eth",
    "etc"
  ]
}
```

####  GET /v1/common/timestamp 查询系统当前时间

请求参数:

(无)

 响应数据:

```
系统时间戳
```

请求响应例子

```
/* GET /v1/timestamp */
{
  "status": "ok",
  "data": 1494900087029
}
```

### 用户资产API


####  GET /v1/account/accounts 查询当前用户的所有账户(即account-id)

请求参数:

无

响应数据:

| 参数名称  | 是否必须 | 数据类型   | 描述    | 取值范围                   |
| ----- | ---- | ------ | ----- | ---------------------- |
| id    | true | long   | account-id |                        |
| state | true | string | 账户状态  | working：正常, lock：账户被锁定 |
| type  | true | string | 账户类型  | spot：现货账户              |

请求响应例子:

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

####  GET /v1/account/accounts/{account-id}/balance 查询指定账户的余额

请求参数

| 参数名称       | 是否必须 | 类型     | 描述              | 默认值  | 取值范围 |
| ---------- | ---- | ------ | --------------- | ---- | ---- |
| account-id | true | string | account-id，填在 path 中，可用 GET /v1/account/accounts 获取 |      |      |

* 如果不知道自己的账户ID，请使用 ```GET /v1/account/accounts``` 查询

响应数据:

| 参数名称  | 是否必须  | 数据类型   | 描述    | 取值范围                   |
| ----- | ----- | ------ | ----- | ---------------------- |
| id    | true  | long   | 账户 ID |                        |
| state | true  | string | 账户状态  | working：正常  lock：账户被锁定 |
| type  | true  | string | 账户类型  | spot：现货账户              |
| list  | false | Array  | 子账户数组 |                        |

list字段说明

| 参数名称     | 是否必须 | 数据类型   | 描述   | 取值范围                     |
| -------- | ---- | ------ | ---- | ------------------------ |
| balance  | true | string | 余额   |                          |
| currency | true | string | 币种   |                          |
| type     | true | string | 类型   | trade: 交易余额，frozen: 冻结余额 |

请求响应例子:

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
        "currency": "btc",
        "type": "trade",
        "balance": "500009195917.4362872650"
      },
      {
        "currency": "btc",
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

## 交易API


#### POST /v1/order/orders/place 创建并执行一个新订单 (一步下单， 推荐使用)

请求参数

| 参数名称       | 是否必须  | 类型     | 描述                                | 默认值  | 取值范围                                     |
| ----- | ----- | ------ | --------------------------------- | ---- | ---------------------------------------- |
| account-id | true  | string | 账户 ID                             |      |                                          |
| amount     | true  | string | 限价单表示下单数量，市价买单时表示买多少钱，市价卖单时表示卖多少币 |      |                                          |
| price      | false | string | 下单价格，市价单不传该参数                     |      |                                          |
| source     | false | string | 订单来源                              | api  |                                          |
| symbol     | true  | string | 交易对                               |      | ethbtc, ltcbtc, etcbtc, bccbtc   |
| type       | true  | string | 订单类型                              |      | buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |

响应数据:

| 参数名称 | 是否必须 | 数据类型 | 描述   | 取值范围 |
| ---- | ---- | ---- | ---- | ---- |
| data | false | string | 执行的订单ID  |      |

请求响应例子:

```
/* POST /v1/order/orders/place {
   "account-id": "100009",
   "amount": "10.1",
   "price": "100.1",
   "source": "api",
   "symbol": "ethbtc",
   "type": "buy-limit"
 } */
{
  "status": "ok",
  "data": "59378"
}
```


####  POST /v1/order/orders 创建一个新的订单请求 （仅创建订单，不执行下单）

请求参数

| 参数名称       | 是否必须  | 类型     | 描述                                | 默认值  | 取值范围                                     |
| ---------- | ----- | ------ | --------------------------------- | ---- | ---------------------------------------- |
| account-id | true  | string | 账户 ID                             |      |                                          |
| amount     | true  | string | 限价单表示下单数量，市价买单时表示买多少钱，市价卖单时表示卖多少币 |      |                                          |
| price      | false | string | 下单价格，市价单不传该参数                     |      |                                          |
| source     | false | string | 订单来源                              | api  |                                          |
| symbol     | true  | string | 交易对                               |      | ethbtc, ltcbtc, etcbtc, bccbtc |
| type       | true  | string | 订单类型                              |      | buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |

响应数据:

| 参数名称 | 是否必须 | 数据类型 | 描述   | 取值范围 |
| ---- | ---- | ---- | ---- | ---- |
| data | true | long | 订单号  |      |

* 创建订单后，请使用执行订单接口完成下单

请求响应例子:

```
/* POST /v1/order/orders {
   "account-id": "100009",
   "amount": "10.1",
   "price": "100.1",
   "source": "api",
   "symbol": "ethbtc",
   "type": "buy-limit"
 } */
{
  "status": "ok",
  "data": 59378
}
```

####  POST /v1/order/orders/{order-id}/place 执行一个订单 （仅执行已创建的订单）

请求参数: 

| 参数名称     | 是否必须 | 类型     | 描述            | 默认值  | 取值范围 |
| -------- | ---- | ------ | ------------- | ---- | ---- |
| order-id | true | string | 订单ID ，填在path中 |      |      |

响应数据: 

| 参数名称 | 是否必须  | 数据类型   | 描述       | 取值范围 |
| ---- | ----- | ------ | -------- | ---- |
| data | false | string | 执行的订单 ID |      |

请求响应例子:

```
/* POST /v1/order/orders/{order-id}/place */
{
  "status": "ok",
  "data": "59378"
}
```

####  POST /v1/order/orders/{order-id}/submitcancel  申请撤销一个订单请求

请求参数: 

| 参数名称     | 是否必须 | 类型     | 描述           | 默认值  | 取值范围 |
| -------- | ---- | ------ | ------------ | ---- | ---- |
| order-id | true | string | 订单ID，填在path中 |      |      |

响应数据: 

| 参数名称 | 是否必须 | 数据类型   | 描述    | 取值范围 |
| ---- | ---- | ------ | ----- | ---- |
| data | true | string | 订单 ID |      |

请求响应例子:

```
/* POST /v1/order/orders/{order-id}/submitcancel */
{
  "status": "ok",
  "data": "59378"
}
```

#### POST /v1/order/orders/batchcancel 批量撤销订单

请求参数:

| 参数名称        | 是否必须 | 类型   | 描述           | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| order-ids | true | list | 撤销订单ID列表 |      |单次不超过50个订单id|

响应数据:

| 参数名称 | 是否必须  | 数据类型 | 描述    | 取值范围 |
| ---- | ----- | ---- | ----- | ---- |
| data | false | map | 撤单结果 |      |

请求响应例子:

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


####  GET /v1/order/orders/{order-id} 查询某个订单详情

请求参数: 

| 参数名称     | 是否必须 | 类型     | 描述           | 默认值  | 取值范围 |
| -------- | ---- | ------ | ------------ | ---- | ---- |
| order-id | true | string | 订单ID，填在path中 |      |      |

响应数据: 

| 参数名称              | 是否必须  | 数据类型   | 描述                | 取值范围                                     |
| ----------------- | ----- | ------ | ----------------- | ---------------------------------------- |
| account-id        | true  | long   | 账户 ID             |                                          |
| amount            | true  | string | 订单数量              |                                          |
| canceled-at       | false | long   | 订单撤销时间            |                                          |
| created-at        | true  | long   | 订单创建时间            |                                          |
| field-amount      | true  | string | 已成交数量             |                                          |
| field-cash-amount | true  | string | 已成交总金额            |                                          |
| field-fees        | true  | string | 已成交手续费（买入为币，卖出为钱） |                                          |
| finished-at       | false | long   | 最后成交时间            |                                          |
| id                | true  | long   | 订单ID              |                                          |
| price             | true  | string | 订单价格              |                                          |
| source            | true  | string | 订单来源              | api                                      |
| state             | true  | string | 订单状态              | pre-submitted 准备提交, submitting , submitted 已提交, partial-filled 部分成交, partial-canceled 部分成交撤销, filled 完全成交, canceled 已撤销 |
| symbol            | true  | string | 交易对               |                                          |
| type              | true  | string | 订单类型              | buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |


请求响应例子:

```
/* GET /v1/order/orders/{order-id} */
{
  "status": "ok",
  "data": {
    "id": 59378,
    "symbol": "ethbtc",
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

####  GET /v1/order/orders/{order-id}/matchresults  查询某个订单的成交明细

请求参数:

| 参数名称     | 是否必须 | 类型     | 描述           | 默认值  | 取值范围 |
| -------- | ---- | ------ | ------------ | ---- | ---- |
| order-id | true | string | 订单ID，填在path中 |      |      |

响应数据:

| 参数名称          | 是否必须 | 数据类型   | 描述       | 取值范围                                     |
| ------------- | ---- | ------ | -------- | ---------------------------------------- |
| created-at    | true | long   | 成交时间     |                                          |
| filled-amount | true | string | 成交数量     |                                          |
| filled-fees   | true | string | 成交手续费    |                                          |
| id            | true | long   | 订单成交记录ID |                                          |
| match-id      | true | long   | 撮合ID     |                                          |
| order-id      | true | long   | 订单 ID    |                                          |
| price         | true | string | 成交价格     |                                          |
| source        | true | string | 订单来源     | api                                      |
| symbol        | true | string | 交易对      | ethcny, etccny, bcccny, ethbtc, ltcbtc, etcbtc, bccbtc  |
| type          | true | string | 订单类型     | buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |

请求响应例子:

```
/* GET /v1/order/orders/{order-id}/matchresults */
{
  "status": "ok",
  "data": [
    {
      "id": 29553,
      "order-id": 59378,
      "match-id": 59335,
      "symbol": "ethcny",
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

####  GET /v1/order/orders 查询当前委托、历史委托

请求参数:

| 参数名称       | 是否必须  | 类型     | 描述                     | 默认值  | 取值范围                                     |
| ---------- | ----- | ------ | ---------------------- | ---- | ---------------------------------------- |
| symbol     | true  | string | 交易对                    |      |ethcny, etccny, bcccny, ethbtc, ltcbtc, etcbtc, bccbtc  |
| types      | false | string | 查询的订单类型组合，使用','分割      |      | buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |
| start-date | false | string | 查询开始日期, 日期格式yyyy-mm-dd |      |                                          |
| end-date   | false | string | 查询结束日期, 日期格式yyyy-mm-dd |      |                                          |
| states     | true  | string | 查询的订单状态组合，使用','分割      |      | pre-submitted 准备提交, submitted 已提交, partial-filled 部分成交, partial-canceled 部分成交撤销, filled 完全成交, canceled 已撤销 |
| from       | false | string | 查询起始 ID                |      |                                          |
| direct     | false | string | 查询方向                   |      | prev 向前，next 向后                          |
| size       | false | string | 查询记录大小                 |      |                                          |

响应数据: 

| 参数名称              | 是否必须  | 数据类型   | 描述                | 取值范围                                     |
| ----------------- | ----- | ------ | ----------------- | ---------------------------------------- |
| account-id        | true  | long   | 账户 ID             |                                          |
| amount            | true  | string | 订单数量              |                                          |
| canceled-at       | false | long   | 订单撤销时间            |                                          |
| created-at        | true  | long   | 订单创建时间            |                                          |
| field-amount      | true  | string | 已成交数量             |                                          |
| field-cash-amount | true  | string | 已成交总金额            |                                          |
| field-fees        | true  | string | 已成交手续费（买入为币，卖出为钱） |                                          |
| finished-at       | false | long   | 最后成交时间            |                                          |
| id                | true  | long   | 订单ID              |                                          |
| price             | true  | string | 订单价格              |                                          |
| source            | true  | string | 订单来源              | api                                      |
| state             | true  | string | 订单状态              | pre-submitted 准备提交, submitting , submitted 已提交, partial-filled 部分成交, partial-canceled 部分成交撤销, filled 完全成交, canceled 已撤销 |
| symbol            | true  | string | 交易对               |                                          |
| type              | true  | string | 订单类型              | submit-cancel：已提交撤单申请  ,buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |


请求响应例子:

```
/* GET /v1/order/orders */
{
  "status": "ok",
  "data": [
    {
      "id": 59378,
      "symbol": "ethbtc",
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

####  GET /v1/order/matchresults 查询当前成交、历史成交

请求参数:

| 参数名称       | 是否必须  | 类型     | 描述                     | 默认值  | 取值范围                                     |
| ---------- | ----- | ------ | ---------------------- | ---- | ---------------------------------------- |
| symbol     | true  | string | 交易对                    |      |                                          |
| types      | false | string | 查询的订单类型组合，使用','分割      |      | buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |
| start-date | false | string | 查询开始日期, 日期格式yyyy-mm-dd |      |                                          |
| end-date   | false | string | 查询结束日期, 日期格式yyyy-mm-dd |      |                                          |
| from       | false | string | 查询起始 ID                |      |                                          |
| direct     | false | string | 查询方向                   |      | prev 向前，next 向后                          |
| size       | false | string | 查询记录大小                 |      |                                          |

响应数据: 

| 参数名称          | 是否必须 | 数据类型   | 描述       | 取值范围                                     |
| ------------- | ---- | ------ | -------- | ---------------------------------------- |
| created-at    | true | long   | 成交时间     |                                          |
| filled-amount | true | string | 成交数量     |                                          |
| filled-fees   | true | string | 成交手续费    |                                          |
| id            | true | long   | 订单成交记录ID |                                          |
| match-id      | true | long   | 撮合ID     |                                          |
| order-id      | true | long   | 订单 ID    |                                          |
| price         | true | string | 成交价格     |                                          |
| source        | true | string | 订单来源     | api                                      |
| symbol        | true | string | 交易对      | ethbtc, ltcbtc, etcbtc, bccbtc  |
| type          | true | string | 订单类型     | buy-market：市价买, sell-market：市价卖, buy-limit：限价买, sell-limit：限价卖 |

请求响应例子:

```
/* GET /v1/order/orders/matchresults */
{
  "status": "ok",
  "data": [
    {
      "id": 29555,
      "order-id": 59378,
      "match-id": 59335,
      "symbol": "ethbtc",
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


## 虚拟币提现API

> **仅支持提现到【安全地址】**

####  GET /v1/dw/withdraw-virtual/addresses 查询虚拟币提现地址

请求参数:

| 参数名称     | 是否必须 | 类型     | 描述   | 默认值  | 取值范围 |
| -------- | ---- | ------ | ---- | ---- | ---- |
| currency | true | string | 币种   |      | eth, etc...     |

响应数据: 

| 参数名称 | 是否必须  | 数据类型 | 描述     | 取值范围 |
| ---- | ----- | ---- | ------ | ---- |
| data | false | list | 提现地址集合 |      |

请求响应例子:

```
/* GET /v1/dw/withdraw-virtual/addresses */
{
  "status": "ok",
  "data": [
    {
      "id": 190,
      "address": "fa3f6acf7f33273e09318c0a3f8dfaddc63d9b47",
      "level": "default",
      "alias": "1000eth"
    }
  ]
}
```

####  POST /v1/dw/withdraw-virtual/create 申请提现虚拟币

请求参数:

| 参数名称       | 是否必须 | 类型     | 描述     | 默认值  | 取值范围 |
| ---------- | ---- | ------ | ------ | ---- | ---- |
| address-id | true | long   | 提现地址ID |      |      |
| amount     | true | string | 提币数量   |      |      |

响应数据: 

| 参数名称 | 是否必须  | 数据类型 | 描述   | 取值范围 |
| ---- | ----- | ---- | ---- | ---- |
| data | false | long | 提现ID |      |

请求响应例子:

```
/* POST /v1/dw/withdraw-virtual/create {
   "address-id": "190",
   "amount": "10.1"
 } */
{
  "status": "ok",
  "data": 700
}
```

####  POST /v1/dw/withdraw-virtual/{withdraw-id}/place 确认申请虚拟币提现

请求参数:

| 参数名称        | 是否必须 | 类型   | 描述           | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| withdraw-id | true | long | 提现ID，填在path中 |      |      |

响应数据: 

| 参数名称 | 是否必须  | 数据类型 | 描述   | 取值范围 |
| ---- | ----- | ---- | ---- | ---- |
| data | false | long | 提现ID |      |

请求响应例子:

```
/* POST /v1/dw/withdraw-virtual/{withdraw-id}/place */
{
  "status": "ok",
  "data": 700
}
```

####  POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel 申请取消提现虚拟币

请求参数:

| 参数名称        | 是否必须 | 类型   | 描述           | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| withdraw-id | true | long | 提现ID，填在path中 |      |      |

响应数据:

| 参数名称 | 是否必须  | 数据类型 | 描述    | 取值范围 |
| ---- | ----- | ---- | ----- | ---- |
| data | false | long | 提现 ID |      |

请求响应例子:

```
/* POST /v1/dw/withdraw-virtual/{withdraw-id}/cancel */
{
  "status": "ok",
  "data": 700
}
```

