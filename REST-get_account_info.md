##REST get_account_info 
###get_account_info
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
        <td>MD5Signature result</td>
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
        <td>This does not participate in the sign signature process, the transaction market(cny:RMB market，usd:US Dollars market，the default is cny)</td>
    </tr>
 </tr>
    </tbody>
</table>
####返回结果
<table class="table table-bordered">
    <thead>
    <tr>
        <th>字段名</th>
        <th>描述</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <th>total</th>
        <td>总资产折合</td>
    </tr>
    <tr>
        <th>net_asset</th>
        <td>净资产折合</td>
    </tr>
    <tr>
        <th>available_cny_display</th>
        <td>可用人民币（美元交易市场返回available_usd_display）</td>
    </tr>
    <tr>
        <th>available_btc_display</th>
        <td>可用比特币</td>
    </tr>
    <tr>
        <th>available_ltc_display</th>
        <td>可用莱特币（只有人民币交易市场才会返回）</td>
    </tr>
    <tr>
        <th>frozen_cny_display</th>
        <td>冻结人民币（美元交易市场返回frozen_usd_display）</td>
    </tr>
    <tr>
        <th>frozen_btc_display</th>
        <td>冻结比特币</td>
    </tr>
    <tr>
        <th>frozen_ltc_display</th>
        <td>冻结莱特币（只有人民币交易市场才会返回）</td>
    </tr>
    <tr>
        <th>loan_cny_display</th>
        <td>申请人民币数量（美元交易市场返回loan_usd_display）</td>
    </tr>
    <tr>
        <th>loan_btc_display</th>
        <td>申请比特币数量</td>
    </tr>
    <tr>
        <th>loan_ltc_display</th>
        <td>申请莱特币数量（只有人民币交易市场才会返回）</td>
    </tr>
    </tbody>
</table>