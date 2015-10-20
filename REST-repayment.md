##repayment
###repayment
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
        <td>Request method: repayment</td>
    </tr>
    <tr>
        <th>access_key</th>
        <td>required</td>
        <td>Access to the public key</td>
    </tr>
     <tr>
        <th>loan_id</th>
        <td>required</td>
        <td>Id of loan record</td>
    </tr>
    <tr>
        <th>amount</th>
        <td>required</td>
        <td>Repayment amount</td>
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
        <td colspan="2">sign=md5(access_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx
&amount=1000&created=1386844119&loan_id=1&method=repayment
&secret_key=xxxxxxxx-xxxxxxxx-xxxxxxxx-xxxxxxxx)
        </td>
    </tr>
    <tr>
        <th>repay_all</th>
        <td>optional</td>
        <td>Whether repay all(1) or not(0),0 is default.Not participate in the sign signature process.</td>
    </tr>
    <tr>
        <th>repay_type</th>
        <td>optional</td>
        <td>Repayment type,user is 1, system is 2, 1 is default.Not participate in the sign signature process.</td>
    </tr>
    <tr>
        <th>market</th>
        <td>optional</td>
        <td>Not participate in the sign signature process, the transaction market(cny:RMB market，usd:USD market，the default is cny)</td>
    </tr>
    </tbody>
</table>
####Return result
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
        <td>Id of loan record</td>
    </tr>
    <tr>
        <th>result</th>
        <td>success</td>
    </tr>
    </tbody>
</table>
#####e.g.：
```javascript
{
    “id”:”1234”,
	“result”:”success”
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
        <td>failure code</td>
    </tr>
    <tr>
        <th>msg</th>
        <td>failure message（Compatibility with older versions）</td>
    </tr>
    <tr>
        <th>message</th>
        <td>failure message</td>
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