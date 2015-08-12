##Interval Chart（K line）
`Currently only supports RMB spot`
###Data file：
[BTC] `http://api.huobi.com/staticmarket/btc_kline_[period]_json.js`

[LTC] `http://api.huobi.com/staticmarket/ltc_kline_[period]_json.js`

<table class="table table-bordered">
    <thead>
    <tr>
        <th width='25%'>period parameter</th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>001</th>
        <td>1 minute</td>
    </tr>
    <tr>
        <th>005</th>
        <td>5 minute</td>
    </tr>
    <tr>
        <th>015</th>
        <td>15 minute</td>
    </tr>
    <tr>
        <th>030</th>
        <td>30 minute</td>
    </tr>
    <tr>
        <th>060</th>
        <td>60 minute</td>
    </tr>
    <tr>
        <th>100</th>
        <td>day moving average</td>
    </tr>
    <tr>
        <th>200</th>
        <td>week moving average</td>
    </tr>
    <tr>
        <th>300</th>
        <td>month moving average</td>
    </tr>
    <tr>
        <th>400</th>
        <td>year moving average</td>
    </tr>
    <tr>
    	<th>Example</th>
        <td>
            [BTC] http://api.huobi.com/staticmarket/btc_kline_005_json.js<br>
            [LTC] http://api.huobi.com/staticmarket/ltc_kline_005_json.js
        </td>
    </tr>
    </tbody>
</table>
###Data format:（json）
```javascript
[["20140417095000000",3297,3305,3290,3303,386.3926],...]
```

日期时间date time，开盘价opening price，最高价highest price，最低价lowest price，收盘价closing price，成交量trading volume
###Example：
![Market chart example](https://static.huobi.com/img/help/market_help_img1.png)