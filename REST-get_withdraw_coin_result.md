##Get BTC/LTC Withdrawal Results 
###get_withdraw_coin_result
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
        <td>Request method get_withdraw_coin_result</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access key</td>
    </tr>
    <tr>
        <th>created</th>
        <td>required</td>
        <td>Request time 10 Timestamp</td>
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
        <td colspan="2" style="word-break: break-all;">sign = md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;coin_type=1&amp;created=1386844119&amp;method=get_withdraw_coin_result&amp;secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;withdraw_coin_id=123)
        </td>
    </tr>
    <tr>
        <th>market</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, if you enter password when you submit order, this parameter is required</td>
    </tr>
    </tbody>
</table>
####Return to  the result
<table class="table table-bordered">
    <thead>
    <tr>
        <th>Field name<</th>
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
        <th>status_code</th>
        <td>Withdraw coin status code: 1 Not audit yet，2 Approved，3 Processing，4 Remitted，5 Canceled，6 Failure</td>
    </tr>
    <tr>
        <th>status_message</th>
        <td>Withdraw coin status information</td>
    </tr>
    </tbody>
</table>
