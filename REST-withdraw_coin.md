##Withdraw BTC/LTC 
###withdraw_coin
<table class="table table-bordered">
    <thead>
    <tr>
        <th>Field name</th>
        <th>Fill type</th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>method</th>
        <td>required</td>
        <td>Request method: withdraw_coin</td>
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
        <th>withdraw_address</th>
        <td>required</td>
        <td>Authenticated address for withdrawal</td>
    </tr>
    <tr>
        <th>withdraw_amount</th>
        <td>required</td>
        <td>withdrawal amount BTC&gt;=0.01 LTC&gt;=0.1</td>
    </tr>
    <tr>
        <th>sign</th>
        <td>required</td>
        <td>MD5 Signature result</td>
    </tr>
    <tr>
        <th>Encryption instance</th>
        <td colspan="2" style="word-break: break-all;">sign = md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;coin_type=1&amp;created=1386844119&amp;method=withdraw_coin&amp;secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;withdraw_address=xxxxxx&amp;withdraw_amount=0.1)
        </td>
    </tr>
    <tr>
        <th>trade_password</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, for security reasons，this parameter is necessary to withdraw coin</td>
    </tr>
    <tr>
        <th>market</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, the transaction market(cny:RMB market, usd:USD market, the default is cny)</td>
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
        <th>code</th>
        <td>Normal shows code 200, get the error code when failure</td>
    </tr>
    <tr>
        <th>message</th>
        <td>Normal shows OK, get error information when failure</td>
    </tr>
    <tr>
        <th>withdraw_coin_id</th>
        <td>Withdraw coin id</td>
    </tr>
    </tbody>
</table>


