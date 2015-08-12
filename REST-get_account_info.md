##REST get_account_info 
###Get personal assets information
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
        <td>Request method get_account_info</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access to the public key</td>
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
            md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&created=1386844119&method=get_account_info&secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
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
        <th>total</th>
        <td>Total assets</td>
    </tr>
    <tr>
        <th>net_asset</th>
        <td>Net asset</td>
    </tr>
    <tr>
        <th>available_cny_display</th>
        <td>Available RMB（USD exchange market returns available_usd_display）</td>
    </tr>
    <tr>
        <th>available_btc_display</th>
        <td>Available Bitcoin</td>
    </tr>
    <tr>
        <th>available_ltc_display</th>
        <td>Available Litecoin（only RMB exchange market will return）</td>
    </tr>
    <tr>
        <th>frozen_cny_display</th>
        <td>Forzen RMB（USD exchange market returns frozen_usd_display）</td>
    </tr>
    <tr>
        <th>frozen_btc_display</th>
        <td>Forzen Bitcoin</td>
    </tr>
    <tr>
        <th>frozen_ltc_display</th>
        <td>Forzen Litecoin（only RMB exchange market will return）</td>
    </tr>
    <tr>
        <th>loan_cny_display</th>
        <td>Application for the amount of RMB（SD exchange market returns loan_usd_display）</td>
    </tr>
    <tr>
        <th>loan_btc_display</th>
        <td>Application for the amount of Bitcoin</td>
    </tr>
    <tr>
        <th>loan_ltc_display</th>
        <td>Application for the amount of Litecoin（only RMB exchange market will return）</td>
    </tr>
    </tbody>
</table>