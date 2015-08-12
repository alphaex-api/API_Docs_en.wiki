##Get order detailed information 
###order_info
<table class="table table-bordered">
    <thead>
    <tr>
        <th>Field name</th>
        <th>Fill type/th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>method</th>
        <td>required/td>
        <td>Request method order_info</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access key</td>
    </tr>
    <tr>
        <th>coin_type</th>
        <td>required</td>
        <td>Currency type 1 Bitcoin 2 Litecoin</td>
    </tr>
    <tr>
        <th>id</th>
        <td>required</td>
        <td>Order ID</td>
    </tr>
    <tr>
        <th>created</th>
        <td>required</td>
        <td>Request time 10 Timestamp</td>
    </tr>
    <tr>
        <th>sign</th>
        <td>required</td>
        <td>MD5 Signature result</td>
    </tr>
    <tr>
        <th>Encryption instance</th>
        <td colspan="2">sign =
            md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;coin_type=1&amp;created=1386844119&amp;id=2&amp;method=order_info&amp;secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
        </td>
    </tr>
    <tr>
        <th>market</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, the transaction market(cny:RMB market，usd:US Dollars market，the default is cny)</td>
    </tr>
    </tbody>
</table>
####Return to  the result
<table class="table table-bordered">
    <thead>
    <tr>
        <th>Field name</th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>id</th>
        <td>Order id</td>
    </tr>
    <tr>
        <th>type</th>
        <td>1限价买　2限价卖　3市价买　4市价卖</td>
    </tr>
    <tr>
        <th>order_price</th>
        <td>Order price/td>
    </tr>
    <tr>
        <th>order_amount</th>
        <td>Order amount(市价买单，代表买入金额)</td>
    </tr>
    <tr>
        <th>processed_price</th>
        <td>processed average price</td>
    </tr>
    <tr>
        <th>processed_amount</th>
        <td>已经完成的数量(市价买单，代表成交金额)</td>
    </tr>
    <tr>
        <th>vot</th>
        <td>交易额</td>
    </tr>
    <tr>
        <th>fee</th>
        <td></td>
    </tr>
    <tr>
        <th>total</th>
        <td>总交易额（only RMB exchange market will return）</td>
    </tr>
    <tr>
        <th>status</th>
        <td>status　0未成交　1部分成交　2已完成　3已取消  4废弃 5异常 6部分成交已取消 7队列中</td>
    </tr>
    </tbody>
</table>
