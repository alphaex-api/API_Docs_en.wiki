##2. Market API introduction
###2.1 Types of API

Socket.IO has 3 types of API: Service API, Market data API, History data API, The details of these APIs are as follows:

####1)	Service API:

	reqSymbolList：Request symbol list.<br>
	reqSymbolDetail：Request symbol details.<br>
	reqMsgSubscribe：Push message to subscribe.<br>
	reqMsgUnsubscribe：Push message to cancel subscription.

####2)	Market data API: 

	marketDetail：Push market detail.<br>
	tradeDetail：Push trade details.<br>
	marketDepthTop：Push top 150 market-depth data.<br>
	marketDepthTopShort：Push top short 20 market-depth data.<br>
	marketDepth：Push market-depth data.<br>
	marketDepthTopDiff：Push top market-depth difference.<br>
	marketDepthDiff：Push market-depth difference.<br>
	lastKLine：Push the last data details from candlestick chart.<br>
	lastTimeLine：Push the last time-interval data.<br>
	marketOverview：Push the market overview data.<br>
	marketStatic：Push market statistics details.(Temporarily not supported)


####3)	历史数据消息：


	reqTimeLine：Request history time-interval.<br>
	reqKLine：Request history candlestick data.<br>
	reqMarketDepthTop：Request top market-depth.<br>
	reqMarketDepth：Request market-depth.<br>
	reqTradeDetailTop：Request top trade details.<br>
	reqMarketDetail：Request market details.


###2.2 Definition of API constant

	Detailed definitions of each API are included in the article《常量、JSON字段定义》(Field definitions of constants and JSON) of 《火币行情服务器-开放接口设计.xlsx》(API design of Huobi market data server.xlsx),including JSON definition, message name, error code, and some other constants that might be used. 
Here is download address of design document:<br>
	<a href="https://news.huobi.com/download/socket_doc.zip">Download</a>


###2.3 Market-API demonstration

	Node.js demonstration can be found in node: huobi-hq-push-demo.js<br>
	Install node and socket.io-client:npm install socket.io-client@0.9.16.<br>
Execute node huobi-hq-push-demo.js.<br>
	Download huobi-hq-push-demo.js:

	huobi-hq-push-demo.js<br>
	<a href="https://news.huobi.com/download/socket_demo_js.zip">Download</a>
