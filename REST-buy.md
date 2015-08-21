##Buy 
###buy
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
        <td>Request method  buy</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access key</td>
    </tr>
    <tr>
        <th>coin_type</th>
        <td>required</td>
        <td>Digital coin type 1 is Bitcoin, coin type 2 is Litecoin</td>
    </tr>
    <tr>
        <th>price</th>
        <td>required</td>
        <td>Purchase price</td>
    </tr>
    <tr>
        <th>amount</th>
        <td>required</td>
        <td>Purchase amount</td>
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
            md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&amp;amount=10&amp;coin_type=1&amp;created=1386844119&amp;method=buy&amp;price=5000&amp;secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
        </td>
    </tr>
    <tr>
        <th>trade_password</th>
        <td>optional</td>
        <td>Not participate in the sign signature process. If you switched on "entering password when submitting order" function, this parameter is then required</td>
    </tr>
    <tr>
        <th>trade_id</th>
        <td>optional</td>
        <td>Not participate in the sign signature process. Customized order number is made up of digital number (up to 15 digits, unique id)</td>
    </tr>
    <tr>
        <th>market</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, the transaction market(cny:RMB market，usd:USD market，the default is cny)</td>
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
        <th>result</th>
        <td>Success status: success</td>
    </tr>
    <tr>
        <th>id</th>
        <td>Order id</td>
    </tr>
    </tbody>
</table>