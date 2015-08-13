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

###Error Code

All API method call will return JSON format of the associated error when request fails or unexpected errors exist.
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
	<td>Server error</td>
</tr>
<tr>
	<th>2</th>
	<td>Insufficient RMB</td>
</tr>
<tr>
	<th>3</th>
	<td>Restart failed</td>
</tr>
<tr>
	<th>4</th>
	<td>Trade over</td>
</tr>
<tr>
	<th>5</th>
	<td>Account locked</td>
</tr>
<tr>
	<th>10</th>
	<td>Insufficient Bitcoin</td>
</tr>
<tr>
	<th>11</th>
	<td>Insufficient Litecoin</td>
</tr>
<tr>
	<th>26</th>
	<td>The order does not exists</td>
</tr>
<tr>
	<th>32</th>
	<td>Not enough balance, unable to trade or withdraw</td>
</tr>
<tr>
	<th>41</th>
	<td>The order has ended, can not be modified</td>
</tr>
<tr>
	<th>42</th>
	<td>The order has been canceled, can not be canceled or modified</td>
</tr>
<tr>
	<th>44</th>
	<td>Price is too low</td>
</tr>
<tr>
	<th>45</th>
	<td>Price is too high</td>
</tr>
<tr>
	<th>46</th>
	<td>Minimum amount is 0.001</td>
</tr>
<tr>
	<th>47</th>
	<td>Exceed the limit amount</td>
</tr>
<tr>
	<th>48</th>
	<td>Minimum buy amount is 1 yuan</td>
</tr>
<tr>
	<th>49</th>
	<td>Bitcoin buy amount can not be less than 0.001</td>
</tr>
<tr>
	<th>50</th>
	<td>Purchase price of Litecoin can not be higher than 110% of Present price</td>
</tr>
<tr>
	<th>51</th>
	<td>Litecoin buy amount can not be less than 0.01</td>
</tr>
<tr>
	<th>52</th>
	<td>Bitcoin sell amount can not be less than 0.001</td>
</tr>
<tr>
	<th>53</th>
	<td>Litecoin sell amount can not be less than 0.01</td>
</tr>
<tr>
	<th>54</th>
	<td>Selling price of Litecoin can not be lower than 90% of Present price</td>
</tr>
<tr>
	<th>55</th>
	<td>Purchase price of Bitcoin can not be higher than 110% of Present price</td>
</tr>
<tr>
	<th>56</th>
	<td>Selling price of Bitcoin can not be lower than 90% of Present price</td>
</tr>
<tr>
	<th>64</th>
	<td>Invalid request</td>
</tr>
<tr>
	<th>65</th>
	<td>Invalid method</td>
</tr>
<tr>
	<th>66</th>
	<td>Access key verification is failed</td>
</tr>
<tr>
	<th>67</th>
	<td>Private key verification is failed</td>
</tr>
<tr>
	<th>68</th>
	<td>Invalid price</td>
</tr>
<tr>
	<th>69</th>
	<td>Invalid amount</td>
</tr>
<tr>
	<th>70</th>
	<td>Invalid request time<</td>
</tr>
<tr>
	<th>71</th>
	<td>Overflowed requests</td>
</tr>
<tr>
	<th>87</th>
	<td>Trading amount is less than 0.1 BTC, the purchase price can not be 1% higher than the market price</td>
</tr>
<tr>
	<th>88</th>
	<td>Trading amount is less than 0.1 BTC, the selling price can not be 1% lower than the market price</td>
</tr>
<tr>
	<th>89</th>
	<td>Trading amount is less than 0.1 LTC, the purchase price can not be 1% higher than the market price</td>
</tr>
<tr>
	<th>90</th>
	<td>Trading amount is less than 0.1 LTC, the selling price can not be 1% lower than the market price</td>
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