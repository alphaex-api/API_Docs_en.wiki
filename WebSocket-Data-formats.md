##3.Data formats
###3.1 Request address
Market data server address: hq.huobi.com:80

###3.2 Market-API introduction
####1) Get symbol list

        eqSymbolList-- Get symbol list and basic information. Each message contains one or many symbol details (integration, string, json object, json array).<br>

	Client requests additions from market data server listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Optional</td>
			<td>[btccny,ltccny]</td>
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted. Symbol list(integration, string, json object, json array). Return all symbol if no code exists.</td>
		</tr>
	</tbody>
</table>

Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field Name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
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


	reqSymbolDetail--Fetch detailed info of symbol list. Each info includes one or many symbol list details(integration, string, json object, json array).<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>[btccny,ltccny]</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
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


	reqMsgSubscribe-- Push subscription message that contains symbol and message type. User can subscribe many times but subject to final confirmation.<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>{Name:[{"symbolId":Array,"pushType":Array,"period":Candlestick period array,"percent":Array of market depth Percentage }]}</td>
			<td>A symbol list that needs to push. Each request includes symbol, message type, and push strategy</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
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

####4) Push message of subscription cancelation


	reqMsgUnsubscribe--Push message of subscription cancelation, in which contains symbol and message type. User can subscribe many times but cancel it only for once. Short-valid message will not demonstrate due to the last request covers the previous one.<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Push message of subscription cancelation</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolIdList</th>
			<td>Required</td>
			<td>{Name:[{"symbolId":Array,"pushType":Array,"period":Candlestick period array,"percent":Array of market depth Percentage}]}</td>
			<td>A symbol list needs to push. Each request includes symbol, message type and push strategy</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="5">Push cancelation request</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
		</tr>
		<tr>
			<th>retMsg</th>
			<td>Required</td>
			<td>Success</td>
			<td>Return message</td>
		</tr>
	</tbody>
</table>

####5) Get history time-interval data


	reqTimeLine-- Get history time-interval data, default 300 items.<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
		<tr>
			<th>from</th>
			<td>Optional</td>
			<td></td>
			<td>Begin time, default time- interval 300 items.</td>
		</tr>
		<tr>
			<th>to</th>
			<td>Optional</td>
			<td></td>
			<td>End time, default to latest.</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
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

####6) Get history candlestick details


	reqKLine--Get history candlestick info, default 300 items.<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get history candlestick data</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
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
			<td>Begin time, default time interval of 300 items.</td>
		</tr>
		<tr>
			<th>to</th>
			<td>Optional</td>
			<td></td>
			<td>End time, default to latest</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get history candlestick data</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>Echo back the error data. 200 for Success, for other results please check HTTP return code for reference</td>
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

####7) Get top market-depth


	reqMarketDepthTop--Get full Top market-depth.<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">Get top market-depth data</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="7">Get top market-depth data</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>For client version</td>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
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
			<td>Market data snapshot(Removed)</td>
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


	reqMarketDepth--Get full market-depth.<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
		<tr>
			<th>percent</th>
			<td>Required</td>
			<td></td>
			<td>Percentage of market depth, 10% default</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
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
			<td>Market-depth snapshot (Removed)</td>
		</tr>
		<tr>
			<th>payload</th>
			<td>Required</td>
			<td></td>
			<td>Valid data</td>
		</tr>
	</tbody>
</table>

####9) Get top trade details


	reqMarketDetail --Get full market-depth.<br>
	Client requests additions from market data server listed as follows:

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>Symbol list(integration, string, json object, json array)</td>
		</tr>
		<tr>
			<th>Count</th>
			<td>Optional</td>
			<td></td>
			<td>Get exact number of detailed information, 50 defaults</td>
		</tr>
	</tbody>
</table>
Market data server returns additions to the client listed as follows:
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">Name</th>
			<th>Field name</th>
			<th style="width: 60px;">Fill type</th>
			<th>Value</th>
			<th>Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">Get top trade details</th>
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
			<td>Get serial number to sort multiple requests, the server side will echo back the consistent data that client posted.</td>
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

####10)	获取盘口信息


	reqMarketDetail该消息用于获取完整的行情深度。<br>
	终端向实时行情服务器请求消息格式如下：

<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">接口名称</th>
			<th>字段名称</th>
			<th style="width: 60px;">是否可选</th>
			<th>字段值</th>
			<th>字段说明</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="4">获取盘口信息</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>终端版本</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqMarketDetail</td>
			<td>消息类型</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>可选</td>
			<td>100</td>
			<td>请求序列号，方便判断多个请求的先后顺序，终端发送的数据，服务端会返回相同的数据</td>
		</tr>
		<tr>
			<th>symbolId</th>
			<td>Required</td>
			<td>btccny</td>
			<td>交易代码列表，1个到多个交易编码。</td>
		</tr>
	</tbody>
</table>
实时行情服务器向终端回应消息格式如下：
<table class="table table-bordered">
	<thead>
		<tr>
			<th style="width: 200px;">接口名称</th>
			<th>字段名称</th>
			<th style="width: 60px;">是否可选</th>
			<th>字段值</th>
			<th>字段说明</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<th rowspan="6">获取盘口信息</th>
			<th>version</th>
			<td>Required</td>
			<td>1</td>
			<td>终端版本</td>
		</tr>
		<tr>
			<th>msgType</th>
			<td>Required</td>
			<td>reqTradeDetailTop</td>
			<td>消息类型</td>
		</tr>
		<tr>
			<th>requestIndex</th>
			<td>可选</td>
			<td>100</td>
			<td>请求序列号，方便判断多个请求的先后顺序，终端发送的数据，服务端会返回相同的数据</td>
		</tr>
		<tr>
			<th>retCode</th>
			<td>Required</td>
			<td>200</td>
			<td>返回错误码，200为成功，其他的参照http返回码</td>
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