##Internal Transfer
###transfer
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
        <td>Request method: transfer</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access key</td>
    </tr>
    <tr>
        <th>account_from</th>
        <td>required</td>
        <td>Account type: 1 CNY; 2 USD. </td>
    </tr>
    <tr>
        <th>account_to</th>
        <td>required</td>
        <td>Account type: 1 CNY; 2 USD.</td>
    </tr>
    <tr>
        <th>amount</th>
        <td>required</td>
        <td>Transfer amount</td>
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
        <td colspan="2">sign =
            md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;coin_type=1&amp;created=1386844119&amp;id=2&amp;method=order_info&amp;secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
        </td>
    </tr>
    <tr>
        <th>coin_type</th>
        <td>optional</td>
        <td>Digital coin type: 1 BTC(default); 2 LTC. Not participate in signature.</td>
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
        <td>Transfer record id</td>
    </tr>
    <tr>
        <th>result</th>
        <td>Transfer result: success</td>
    </tr>
    </tbody>
</table>
