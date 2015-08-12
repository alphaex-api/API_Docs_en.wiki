##2. Trading Interface
####2.1. AccountInfoRequest(Z1000)
Huobi uses AccountInfoRequest(Z1000) to send request account information after logon succeeds. AccountInfoRequest(Z1000) is customized message type, which is specified by Huobi and can be extended by developers. Account request information is as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">AccountInfoRequest(Z1000)</th>
			<th>Account</th>
			<td>Y</td>
			<td>accessKey</td>
		</tr>
		<tr>
			<th>AccReqID</th>
			<td>Y</td>
			<td>Account request ID</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc is Bitcoin,ltc is Litecoin</td>
		</tr>

	</tbody>
</table>
####2.2. AccountInfoResponse(Z1001)
Fix server receives the request through AccountInfoRequest(Z1000) and then echoes the account information back to the client through AccountInfoReponse(Z1001).Account response information format is as follows: 
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="8">AccountInfoResponse(Z1001)</th>
			<th>Account</th>
			<td>Y</td>
			<td>accessKey</td>
		</tr>
		<tr>
			<th>AccReqID</th>
			<td>N</td>
			<td>Account information request ID</td>
		</tr>
		<tr>
			<th>Free_CNY</th>
			<td>N</td>
			<td>Available CNY</td>
		</tr>
		<tr>
			<th>Free_BTC</th>
			<td>N</td>
			<td>Available Bitcoin</td>
		</tr>
		<tr>
			<th>Free_LTC</th>
			<td>N</td>
			<td>Available Litecoin</td>
		</tr>
		<tr>
			<th>Freezed_CNY</th>
			<td>N</td>
			<td>Frozen CNY</td>
		</tr>
		<tr>
			<th>Freezed_BTC</th>
			<td>N</td>
			<td>Frozen Bitcoin</td>
		</tr>
		<tr>
			<th>Freezed_LTC</th>
			<td>N</td>
			<td>Frozen Litecoin</td>
		</tr>
	</tbody>
</table>

####2.3. NewOrderSingle(D)
Create new order through NewOrderSingle(D) when Logon succeeds. Information request format is as follows: 
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="11">NewOrderSingle(D)</th>
			<th>Account</th>
			<td>Y</td>
			<td>accessKey</td>
		</tr>
		<tr>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>
		<tr>
			<th>MinQty</th>
			<td>Y</td>
			<td>Order amount</td>
		</tr>
		<tr>
			<th>OrdType</th>
			<td>Y</td>
			<td>Order type:<br>
				1=Market<br>
				2=Limit
			</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>Y</td>
			<td>Price</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Request time</td>
		</tr>

		<tr>
			<th>OrdType</th>
			<td>Y</td>
			<td>Order Type</td>
		</tr>
	</tbody>
</table>
####2.4. ACK/REJECT-ExecutionReport(8)
Upon receiving a new order, the server reponds with the ACK/REJECT ExecutionReport(8) message communicating whether the order was accepted or rejected.Information format is as follows: 
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th width='20%'>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="14">ExecutionReport(8)</th>
			<th>Account</th>
			<td>Y</td>
			<td>accessKey</td>
		</tr>
		<tr>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>
		<tr>
			<th>MinQty</th>
			<td>Y</td>
			<td>Order amount</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Huobi.com Order ID</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>N</td>
			<td>Price</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny 或ltc/cny</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Request time</td>
		</tr>
		<tr>
			<th>ExecType</th>
			<td>Y</td>
			<td>Result(NEW for success, REJECT for failed)</td>
		</tr>
		<tr>
			<th>ExecID</th>
			<td>Y</td>
			<td>Executed mark(Error code will be contained if failed</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status</td>
		</tr>
		<tr>
			<th>LeavesQty</th>
			<td>Y</td>
			<td>Quantity of completed orders</td>
		</tr>
		<tr>
			<th>CumQty</th>
			<td>Y</td>
			<td>Order quantity</td>
		</tr>
		<tr>
			<th>AvgPx</th>
			<td>Y</td>
			<td>Average price</td>
		</tr>
	</tbody>
</table>
####2.5. OrderCancelRequest(F)
The Order Cancel Request(F) message requests the order cancelation.Information format is as follows: 
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">OrderCancelRequest(F)</th>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Newly generated order ID</td>
		</tr>
		<tr>
			<th>OrigClOrdID</th>
			<td>Y</td>
			<td>Requested cancelation ID</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Requested cancelation time</td>
		</tr>

		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>1 buy  2 Sell</td>
		</tr>
	</tbody>
</table>
####2.6. OrderCancelReject(9)
The Order Cancel Reject(9) is issued upon receipt of Order Cancel Request(F) message which cannot be honored. Information format is as follows: 
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">OrderCancelReject(9)</th>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Requested cancelation ID</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>

		<tr>
			<th>OrigClOrdID</th>
			<td>Y</td>
			<td>Requested cancelation ID</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>Y</td>
			<td>Rejection time</td>
		</tr>
		<tr>
			<th>Text</th>
			<td>N</td>
			<td>Remarks</td>
		</tr>
	</tbody>
</table>

####2.7. Order Mass Status Request(AF)
Order Mass Status Request(AF) message is used for requesting and echoing back the order status incrementally.
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Order Mass Status Request(AF)</th>
			<th>Account</th>
			<td>N</td>
			<td>accessKey</td>
		</tr>
		<tr>
			<th>MassStatusReqID</th>
			<td>Y</td>
			<td>Request ID</td>
		</tr>
		<tr>
			<th>MassStatusReqType</th>
			<td>Y</td>
			<td>Specifies the scope of the mass status request.</td>
		</tr>

	</tbody>
</table>
####2.8. Execution Report(8)
Server echoes back detailed Execution Report(8) message if request received. Information format is as follows: 
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="17">EXECUTION REPORT(8)</th>
			<th>Account</th>
			<td>Y</td>
			<td>accessKey</td>
		</tr>
		<tr>
			<th>CIOrdID</th>
			<td>Y</td>
			<td>Submit order original value</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Order reference number</td>
		</tr>
		<tr>
			<th>AvgPx</th>
			<td>Y</td>
			<td>Average price</td>
		</tr>
		<tr>
			<th>CumQty</th>
			<td>Y</td>
			<td>Total executed quantity</td>
		</tr>
		<tr>
			<th>OrderQty</th>
			<td>Y</td>
			<td>Quantity of the original order</td>
		</tr>
		<tr>
			<th>OrdType</th>
			<td>Y</td>
			<td>Mirrors the value from the original order</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>N</td>
			<td>Price</td>
		</tr>
		<tr>
			<th>TransactTime</th>
			<td>N</td>
			<td>Report time</td>
		</tr>
		<tr>
			<th>ExecID</th>
			<td>N</td>
			<td>Executed message identifier</td>
		</tr>
		<tr>
			<th>ExecType</th>
			<td>Y</td>
			<td>Report description</td>
		</tr>
		<tr>
			<th>LeavesQty</th>
			<td>Y</td>
			<td>Executed amount</td>
		</tr>
		<tr>
			<th>TotNumReports</th>
			<td>Y</td>
			<td>Amount of report</td>
		</tr>
		<tr>
			<th>Text</th>
			<td>N</td>
			<td>Remarks</td>
		</tr>
	</tbody>
</table>
####2.9 OrderStatusRequest(H)
Client send OrderStatusRequest(H), Server echoes the single detailed order status if request received.
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">OrderStatusRequest(H)</th>
			<th>Account</th>
			<td>N</td>
			<td>accessKey</td>
		</tr>

		<tr>
			<th>ClOrdID</th>
			<td>Y</td>
			<td>Order ID</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>BTC/LTC</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>Y</td>
			<td>1buy 2sell</td>
		</tr>

	</tbody>
</table>
####2.10	HuobiOrderInfoResponse(Z1003)
Results can be echoed back if request received.
<table class="table table-bordered">
	<thead>
		<tr>
			<th>Tag</th>
			<th>Field Name</th>
			<th width='20%'>Req'd</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="11">HuobiOrderInfoResponse(Z1003)</th>
			<th>Symbol</th>
			<td>N</td>
			<td>BTC/LTC</td>
		</tr>
		<tr>
			<th>OrderID</th>
			<td>Y</td>
			<td>Order ID</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>N</td>
			<td>1 buy  2 sell</td>
		</tr>
		<tr>
			<th>Price</th>
			<td>Y</td>
			<td>price</td>
		</tr>
		<tr>
			<th>OrdStatus</th>
			<td>Y</td>
			<td>Order status(0 Uncompleted 1 Partially completed 2 completed 4 Cancelled)</td>
		</tr>
		<tr>
			<th>Quantity</th>
			<td>Y</td>
			<td>Order amount</td>
		</tr>
		<tr>
			<th>ProcessedPrice</th>
			<td>Y</td>
			<td>Average price</td>
		</tr>
		<tr>
			<th>ProcessedAmount</th>
			<td>Y</td>
			<td>Processed Amount</td>
		</tr>
		<tr>
			<th>Vot</th>
			<td>Y</td>
			<td>Volume</td>
		</tr>
		<tr>
			<th>Fee</th>
			<td>Y</td>
			<td>Fee</td>
		</tr>
		<tr>
			<th>Total</th>
			<td>Y</td>
			<td>Total volume</td>
		</tr>
	</tbody>
</table>

###错误代码

所有 API 方法调用在请求失败或遇到未知错误时会返回相关错误的JSON格式。
<table class="table table-bordered">
<thead>
<tr>
	<th>code</th>
	<th>message</th>
</tr>
</thead>
<tbody>
<tr>
	<th>1</th>
	<td>服务器错误</td>
</tr>
<tr>
	<th>2</th>
	<td>没有足够的人民币</td>
</tr>
<tr>
	<th>3</th>
	<td>交易已经开始，不能再次开始</td>
</tr>
<tr>
	<th>4</th>
	<td>交易已经结束</td>
</tr>
<tr>
	<th>5</th>
	<td>账户锁定</td>
</tr>
<tr>
	<th>10</th>
	<td>没有足够的比特币</td>
</tr>
<tr>
	<th>11</th>
	<td>没有足够的莱特币</td>
</tr>
<tr>
	<th>26</th>
	<td>该委托不存在</td>
</tr>
<tr>
	<th>32</th>
	<td>金额不足，无法交易或提现</td>
</tr>
<tr>
	<th>41</th>
	<td>该委托已经结束，不能修改</td>
</tr>
<tr>
	<th>42</th>
	<td>该委托已经被取消，不能修改</td>
</tr>
<tr>
	<th>44</th>
	<td>交易价钱太低</td>
</tr>
<tr>
	<th>45</th>
	<td>交易价格太高</td>
</tr>
<tr>
	<th>46</th>
	<td>交易数目太少,最少数量0.001</td>
</tr>
<tr>
	<th>47</th>
	<td>交易数目太多</td>
</tr>
<tr>
	<th>48</th>
	<td>买入金额不能小于1元</td>
</tr>
<tr>
	<th>49</th>
	<td>比特币买入数量不能小于0.001</td>
</tr>
<tr>
	<th>50</th>
	<td>莱特币买入价格不能高于现价的110%</td>
</tr>
<tr>
	<th>51</th>
	<td>莱特币买入数量不能小于0.01</td>
</tr>
<tr>
	<th>52</th>
	<td>比特币卖出数量不能小于0.001</td>
</tr>
<tr>
	<th>53</th>
	<td>莱特币卖出数量不能小于0.01</td>
</tr>
<tr>
	<th>54</th>
	<td>莱特币卖出价格不能低于现价的90%</td>
</tr>
<tr>
	<th>55</th>
	<td>比特币买入价格不能高于现价的110%</td>
</tr>
<tr>
	<th>56</th>
	<td>卖出价格不能低于现价的90%</td>
</tr>
<tr>
	<th>64</th>
	<td>无效的请求</td>
</tr>
<tr>
	<th>65</th>
	<td>无效的方法</td>
</tr>
<tr>
	<th>66</th>
	<td>访问密匙验证失败</td>
</tr>
<tr>
	<th>67</th>
	<td>私钥验证失败</td>
</tr>
<tr>
	<th>68</th>
	<td>无效的价格</td>
</tr>
<tr>
	<th>69</th>
	<td>无效的数量</td>
</tr>
<tr>
	<th>70</th>
	<td>无效的提交时间</td>
</tr>
<tr>
	<th>71</th>
	<td>请求次数过多</td>
</tr>
<tr>
	<th>87</th>
	<td>交易数量小于 0.1 BTC，买入价格请不要高于市价 1%</td>
</tr>
<tr>
	<th>88</th>
	<td>交易数量小于 0.1 BTC，卖出价格请不要低于市价 1%</td>
</tr>
<tr>
	<th>89</th>
	<td>交易数量小于 0.1 LTC，买入价格请不要高于市价 1%</td>
</tr>
<tr>
	<th>90</th>
	<td>交易数量小于 0.1 LTC，卖出价格请不要低于市价 1%</td>
</tr>
<tr>
	<th>91</th>
	<td>无效的币种</td>
</tr>
<tr>
	<th>92</th>
	<td>买入价格不能高于现价的110%</td>
</tr>
<tr>
	<th>93</th>
	<td>卖出价格不能低于现价的90%</td>
</tr>
<tr>
	<th>95</th>
	<td>连续输错5次资金密码，24小时内不能提现</td>
</tr>
<tr>
	<th>96</th>
	<td>连续输错资金密码次数</td>
</tr>
<tr>
	<th>97</th>
	<td>请输入资金密码</td>
</tr>
<tr>
	<th>98</th>
	<td>该委托单不存在</td>
</tr>
<tr>
	<th>107</th>
	<td>委托已经存在</td>
</tr>
<tr>
	<th>110</th>
	<td>买入价格不能超过2位小数</td>
</tr>
<tr>
	<th>111</th>
	<td>买入数量不能超过4位小数</td>
</tr>
<tr>
	<th>112</th>
	<td>卖出价格不能超过2位小数</td>
</tr>
<tr>
	<th>113</th>
	<td>卖出数量不能超过4位小数</td>
</tr>
<tr>
	<th>114</th>
	<td>买入金额不能多于1000000元</td>
</tr>
<tr>
	<th>119</th>
	<td>比特币交易不能超过500个</td>
</tr>
<tr>
	<th>220</th>
	<td>莱特币交易不能超过20000个</td>
</tr>
</tbody>
</table>