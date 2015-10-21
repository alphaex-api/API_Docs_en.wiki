##Get list of leverages
###get_loans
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
        <td>Request method:get_loans</td>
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
        <td colspan="2">sign=md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx&created=1386844119&method=get_loans&secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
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
        <th>id</th>
        <td>Margin id</td>
    </tr>
    <tr>
        <th>type</th>
        <td>Margin type：1 CNY 2 Bitcoin 3 Litecoin 4 USD</td>
    </tr>
    <tr>
        <th>status</th>
        <td>Margin status：0 Unpaid 1 Partly repaid 3 Fully repaid</td>
    </tr>
    <tr>
        <th>loan_amount</th>
        <td>Applied amount</td>
    </tr>
    <tr>
        <th>repayment_amount</th>
        <td>Repaid amount</td>
    </tr>
    <tr>
        <th>interest_rate</th>
        <td>interest rate</td>
    </tr>
    <tr>
        <th>interest_nopay</th>
        <td>interest fee of unpaid amount</td>
    </tr>
    <tr>
        <th>interest_payed</th>
        <td>interest fee of repaid amount</td>
    </tr>
    <tr>
        <th>interest_time</th>
        <td>interest begin time</td>
    </tr>
    <tr>
        <th>apply_time</th>
        <td>application time</td>
    </tr>
    <tr>
        <th>last_processed_time</th>
        <td>last processed time</td>
    </tr>
    <tr>
        <th>free_interest</th>
        <td>interest-free amount</td>
    </tr>
    <tr>
        <th>free_end_time</th>
        <td>end of interest-free period</td>
    </tr>
    </tbody>
</table>
#####e.g.：
``` javascript
[{
    "id":"1",
    "type":"2",
    "status":"0",
    "loan_amount":"229.33",
    "repayment_amount":"370.73",
    "interest_rate":"0.00045",
    "interest_nopay":"0.00",
    "interest_payed":"0.00",
    "interest_time":1444703886,
    "apply_time":1444703886,
    "last_processed_time":1444703886,
    "free_interest":"0.00",
    "free_end_time":0
},
{…}
]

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
        <td>error code</td>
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