##Get the limit of margin
###get_loan_available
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
        <td>Request method: get_loan_available</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access to the public key</td>
    </tr>
    <tr>
        <th>created</th>
        <td>required</td>
        <td>Request time, unix timestamp in second, length is 10</td>
    </tr>
    <tr>
        <th>sign</th>
        <td>required</td>
        <td>MD5 Signature result</td>
    </tr>
    <tr>
        <th>Encryption instance</th>
        <td colspan="2">sign=md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&created=1386844119&method=get_loan_available&secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
        </td>
    </tr>
    <tr>
        <th>market</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, the transaction market(cny:RMB market，usd:USD market，the default is cny)</td>
    </tr>
    </tbody>
</table>
####Return to the result
#####success
<table class="table table-bordered">
    <thead>
    <tr>
        <th>Field name</th>
        <th>Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>cny_net_asset</th>
        <td>Cny net asset(return only in cny market)</td>
    </tr>
    <tr>
        <th>btc_net_asset</th>
        <td>Bitcoin net asset</td>
    </tr>
    <tr>
        <th>ltc_net_asset</th>
        <td>Litecoin net asset</td>
    </tr>
    <tr>
        <th>usd_net_asset</th>
        <td>USD net asset(return only in usd market)</td>
    </tr>
    <tr>
        <th>loaned_cny</th>
        <td>Applied CNY (return only in cny market)</td>
    </tr>
    <tr>
        <th>loaned_btc</th>
        <td>Applied Bitcoin</td>
    </tr>
    <tr>
        <th>loaned_ltc</th>
        <td>Applied Litecoin</td>
    </tr>
    <tr>
        <th>loaned_usd</th>
        <td>Applied USD(return only in usd market)</td>
    </tr>
    <tr>
        <th>can_loan_cny</th>
        <td>available amount of cny for application(return only in cny market)</td>
    </tr>
    <tr>
        <th>can_loan_btc</th>
        <td>available amount of Bitcoin for application</td>
    </tr>
    <tr>
        <th>can_loan_ltc</th>
        <td>available amount of Litecoin for application</td>
    </tr>
    <tr>
        <th>can_loan_usd</th>
        <td>available amount of USD for application(return only in usd market)</td>
    </tr>
    </tbody>
</table>
#####e.g.：
``` javascript
{
    "cny_net_asset":"229.33",
    "btc_net_asset":"0.9970",
    "ltc_net_asset":"0.9970",
    "usd_net_asset":"229.33",
    "loaned_cny":"370.73",
    "loaned_btc":"0.3823",
    "loaned_ltc":"0.3823",
    "loaned_usd":"370.73",
    "can_loan_cny":"370.73",
    "can_loan_btc":"1.6118",
    "can_loan_ltc":"1.6118",
    "can_loan_usd":"370.73"
}
```
#####failure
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
        <td>error code </td>
    </tr>
    <tr>
        <th>msg</th>
        <td>error message（compatible with older versions）</td>
    </tr>
    <tr>
        <th>message</th>
        <td>error message</td>
    </tr>
    </tbody>
</table>
#####e.g.：
```javascript
{
	“code”:xxx,
	“message”:”xxx”,
	“msg”:”xxx”
}

```