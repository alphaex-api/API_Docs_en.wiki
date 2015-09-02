##Interval Chart
`Currently only supports RMB spot`
###Data file：
[BTC-CNY] `http://api.huobi.com/staticmarket/btc_kline_[period]_json.js`

[LTC-CNY] `http://api.huobi.com/staticmarket/ltc_kline_[period]_json.js`

[BTC-USD] `http://api.huobi.com/usdmarket/btc_kline_[period]_json.js`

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
        <td>1 day</td>
    </tr>
    <tr>
        <th>200</th>
        <td>1 week</td>
    </tr>
    <tr>
        <th>300</th>
        <td>1 month</td>
    </tr>
    <tr>
        <th>400</th>
        <td>1 year</td>
    </tr>
    <tr>
    	<th>Example</th>
        <td>
            [BTC-CNY] http://api.huobi.com/staticmarket/btc_kline_005_json.js<br>
            [LTC-LTC] http://api.huobi.com/staticmarket/ltc_kline_005_json.js<br>
            [BTC-USD] http://api.huobi.com/usdmarket/btc_kline_005_json.js<br>
        </td>
    </tr>
    </tbody>
</table>
###Data format:(json)
```javascript
[["20140417095000000",3297,3305,3290,3303,386.3926],...]
```

date & time, opening price, highest price, lowest price, closing price, trading volume
###Example：
![Market chart example](https://static.huobi.com/img/help/market_help_img1.png)