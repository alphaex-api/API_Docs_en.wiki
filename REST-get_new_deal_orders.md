##Get Latest 10 Deal Orders  
###get_new_deal_orders
<table class="table table-bordered">
    <thead>
    <tr>
        <th>Field name</th>
        <th width="12%">Fill type</th>
        <th width="30%">Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>method</th>
        <td>required</td>
        <td>Request method: get_new_deal_orders</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access key</td>
    </tr>
    <tr>
        <th>coin_type</th>
        <td>required</td>
        <td>Digital coin type 1 is Bitcoin, coin type 2 is Litecoin.</td>
    </tr>
    <tr>
        <th>created</th>
        <td>required</td>
        <td>Request time, unix timestamp in second, length is 10 </td>
    </tr>
    <tr>
        <th>sign</th>
        <td>required</td>
        <td>MD5 Signature result</td>
    </tr>
    <tr>
        <th>Encryption instance</th>
        <td colspan="2" style="word-break: break-all;">sign =
            md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;coin_type=1&amp;created=1386844119&amp;method=get_new_deal_orders&amp;secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
        </td>
    </tr>
    <tr>
        <th>market</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, the transaction market(cny:RMB market，usd:USD market，the default is cny)</td>
    </tr>
    </tbody>
</table>
####Results returned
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
        <td>1:Buy with limit price. 2: Sell with limit price. 3: Buy with market price.　4: Sell with market price.</td>
    </tr>
    <tr>
        <th>order_price</th>
        <td>Order price</td>
    </tr>
    <tr>
        <th>order_amount</th>
        <td>Order amount</td>
    </tr>
    <tr>
        <th>processed_amount</th>
        <td>Number of completed orders (When buying with market price, it stands for completed transaction amount)</td>
    </tr>
    <tr>
        <th>last_processed_time</th>
        <td>last processed time</td>
    </tr>
    <tr>
        <th>order_time</th>
        <td>Order time</td>
    </tr>
    <tr>
        <th>status</th>
        <td>status:　0 Not completed; 1 Part of the transaction has completed; 2 Completed; 3 Canceled.</td>
    </tr>
    </tbody>
</table>
