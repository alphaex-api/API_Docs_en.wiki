##3. Market Data Interface
####3.1. MarketDataRequest(V)
User send a subscription for MarketDataRequest(V). According to the user's subscription, Server will send user the information

Server pushes subscripted messages in 3 different configurations:
1. Order book request    (NoMDEntryTypes&lt;267&gt;=2,MDEntryType&lt;269&gt; is 0,1)
2. Trade request    (NoMDEntryTypes&lt;267&gt;=1,MDEntryType&lt;269&gt; is 2)
3. 24 hour ticker request (NoMDEntryTypes&lt;267&gt;=6,MDEntryType&lt;269&gt; is 4,5,7,8,9,B)<table class="table table-bordered">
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
			<th rowspan="7">MarketDataRequest(V)</th>
			<th>&lt;NoRelatedSym&gt;</th>
			<td>Y</td>
			<td>Repeating group NoRelatedSym, always 1.</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny(customized by Huobi)</td>
		</tr>
		<tr>
			<th>MDReqID</th>
			<td>Y</td>
			<td>Unique ID assigned to this request or disable subscription by previous MarketDataRequest ID.</td>
		</tr>
		<tr>
			<th>SubscriptionRequestType</th>
			<td>Y</td>
			<td>0 = Snapshot<br>
				1 = Snapshot + Updates(subscribed)<br>
				2 =  Disable previous Snapshot + Updates(equal to cancel subscription)
			</td>
		</tr>
		<tr>
			<th>MarketDepth</th>
			<td>Y</td>
			<td>Applicable when update requests.<br>
				0 = Filled orders By Server<br>
				N = (1-150)Number of Depth Orders
			</td>
		</tr>
		<tr>
			<th>&lt;NoMDEntryTypes&gt;</th>
			<td>Y</td>
			<td>Number of entity types</td>
		</tr>
		<tr>
			<th>MDEntryType</th>
			<td>Y</td>
			<td>MDEntryType.BID, MDEntryType.OFFER must be included in the subscription of pushing market depth data(marketDepthTop)

MDEntryType.TRADE must be included in the subscription of pushing trading data(tradeDetail)

MDEntryType.OPENING_PRICE, MDEntryType.CLOSING_PRICE, MDEntryType.TRADING_SESSION_HIGH_PRICE, MDEntryType.TRADING_SESSION_LOW_PRICE, MDEntryType.TRADING_SESSION_VWAP_PRICE, MDEntryType.TRADE_VOLUME must be included in the subscription of pushing market data(marketOverview)</p></td>
		</tr>
	</tbody>
</table>
####3.2. MarketDataSnapshotFullRefresh(W)
Server pushes MarketDataSnapshotFullRefresh(W) data in real time after market data is being subscripted.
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
			<th rowspan="8">MarketDataSnapshotFullRefresh(W)</th>
			<th>OrigTime</th>
			<td>Y</td>
			<td>Response time</td>
		</tr>
		<tr>
			<th>Symbol</th>
			<td>Y</td>
			<td>btc/cny or ltc/cny</td>
		</tr>
		<tr>
			<th>MDReqID</th>
			<td>N</td>
			<td>Request ID</td>
		</tr>
		<tr>
			<th>&lt;NoMDEntries&gt;</th>
			<td>Y</td>
			<td>Market data group</td>
		</tr>
		<tr>
			<th>WV</th>
			<td>Y</td>
			<td>0=Bid<br>
				1=Offer<br>
				2=Trade<br>
				4=OpeningPrice<br>
				5=ClosingPrice<br>
				6=Trading Session High Price&lt;44&gt;<br>
				7= Trading Session Low Price&lt;44&gt;<br><br>
				8= Trading Session VWAP Price&lt;44&gt;
			</td>
		</tr>
		<tr>
			<th>MDEntryPx</th>
			<td>N</td>
			<td>Filled price</td>
		</tr>
		<tr>
			<th>MDEntrySize</th>
			<td>N</td>
			<td>Trading amount</td>
		</tr>
		<tr>
			<th>Side</th>
			<td>N</td>
			<td>Method<br>
				1=Buy<br>
				2=Sell
			</td>
		</tr>
	</tbody>
</table>