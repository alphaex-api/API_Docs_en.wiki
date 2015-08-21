##3.Data formats
###3.1 Request address
Market data server address: hq.huobi.com:80

###3.2 Market-API introduction
####1) Get symbol list

        reqSymbolList-- Get symbol list and basic information. Each message contains one or more symbol details .<br>

	Request message formats from client to market data server are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get symbol list</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolList</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Optional</td>
			<td>[btccny,ltccny,btcusd]</td>
			<td>List of trading code, from zero to several. All symbols will return if no code exists.</td>
		</tr>
	</tbody>
</table>

Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field Name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get symbol list</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolList</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>

####2) Get detailed info of symbol list


	reqSymbolDetail--Fetch detailed info of symbol list from the given code. Each message includes only one or several symbol list details.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get symbol details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolDetail</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>[btccny,ltccny]</td>
			<td>Symbol list,from one to several</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get symbol details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqSymbolDetail</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>

####3) Push subscription message


	reqMsgSubscribe-- Push subscription message that contains trading code and message type as basic unit. User can subscribe many times but subject to final confirmation.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Push subscription request</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgSubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>{Name:[{"symbolId":Array,"pushType":Array,"period":Candlestick charts period array,"percent":Array of market depth percentage }]}</td>
			<td>A symbol list that needs to push, from one to several trading code. Each push message includes trading code, message type, and push strategy.</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Push subscription request</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgSubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
	</tbody>
</table>

####4) Push message to cancel subscription


	reqMsgUnsubscribe--Push message to cancel subscription. The message contains trading code and message type as basic unit. User can subscribe many times but cancel it only for once. Short-valid message will not demonstrate due to the last request covers the previous ones.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Push message to cancel subscription</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgUnsubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>{Name:[{"symbolId":Array,"pushType":Array,"period":Candlestick charts period array,"percent":Array of market depth percentage}]}</td>
			<td>A symbol list that needs to push, from one to several trading code. Each push message includes trading code, message type, and push strategy.</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Push cancellation request</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMsgUnsubscribe</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple request. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
	</tbody>
</table>

####5) Get time-interval history data


	reqTimeLine-- Get time-interval history data. Latest 300 items default.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get time-interval history data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTimeLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list,from one to several trading code</td>
		</tr>
		<tr>
			<th>from</th>
			<td>Optional</td>
			<td></td>
			<td>Begin time, default is the latest 300 items in time-interval.</td>
		</tr>
		<tr>
			<th>to</th>
			<td>Optional</td>
			<td></td>
			<td>End time, default is the latest.</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get history time-interval data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTimeLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>

####6) Get candlestick charts history details


	reqKLine--Get history candlestick charts info, default is the latest 300 items.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get candlestick charts history data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqKLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list,from one to several trading code</td>
		</tr>
		<tr>
			<th>period</th>
			<td>Required</td>
			<td></td>
			<td>Type of candlestick chart</td>
		</tr>
		<tr>
			<th>from</th>
			<td>Optional</td>
			<td></td>
			<td>Begin time, default is the latest 300 items.</td>
		</tr>
		<tr>
			<th>to</th>
			<td>Optional</td>
			<td></td>
			<td>End time, default is the latest.</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get candlestick charts history data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTimeLine</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
		<tr>
			<th>period</th>
			<td>Required</td>
			<td></td>
			<td>Type of candlestick chart</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data/td>
		</tr>
	</tbody>
</table>

####7) Get Top market-depth


	reqMarketDepthTop--Get complete Top market-depth.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get Top market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list,from one to several trading code</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get Top market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference.</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
		<tr>
			<th>version</th>
			<td>Optional</td>
			<td></td>
			<td>Market data snapshot</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>

####8) Get market-depth


	reqMarketDepth--Get complete market-depth data.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Get market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list,from one to several trading code</td>
		</tr>
		<tr>
			<th>percent</th>
			<td>Required</td>
			<td></td>
			<td>Percentage of market depth, 10% default</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDepthTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>version</th>
			<td>Optional</td>
			<td></td>
			<td>Market-depth snapshot</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>

####9) Get Top trading details


	reqMarketDetail --Get complete market-depth.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Get top trade details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTradeDetailTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list,from one to several trading code</td>
		</tr>
		<tr>
			<th>Count</th>
			<td>Optional</td>
			<td></td>
			<td>Number of detailed information received, 50 entries default</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get Top market depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTradeDetailTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td></td>
			<td>Return message</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>

####10)	 Get order book details


	reqMarketDetail--Get complete market depth details.<br>
	Request message formats from client to market data server are listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get order book details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDetail</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list,from one to several trading code</td>
		</tr>
	</tbody>
</table>
Return message formats from market data server to client are listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Interface Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Remark</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get order book details</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>Client version</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTradeDetailTop</td>
			<td>Message type</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>Optional</td>
			<td>100</td>
			<td>Get serial number to sort multiple requests. The server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check http return code for reference.</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td></td>
			<td>Return message</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>