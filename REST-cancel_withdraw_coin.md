##Cancel BTC/LTC Withdrawal
###cancel_withdraw_coin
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
        <td>Request method: cancel_withdraw_coin</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access key</td>
    </tr>
    <tr>
        <th>created</th>
        <td>required</td>
        <td>Request time, unix timestamp in second, length is 10 </td>
    </tr>
    <tr>
        <th>withdraw_coin_id</th>
        <td>required</td>
        <td>withdraw coin id</td>
    </tr>
    <tr>
        <th>sign</th>
        <td>required</td>
        <td>MD5 Signature result</td>
    </tr>
    <tr>
        <th>Encryption instance</th>
        <td colspan="2" style="word-break: break-all;">sign = md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;coin_type=1&amp;created=1386844119&amp;method=cancel_withdraw_coin&amp;secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;withdraw_coin_id=123)
        </td>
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
    </tbody>
</table>
