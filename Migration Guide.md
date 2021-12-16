Changes from 4.x to 5.x:

Client structure
	binanceClient.Spot.Market.GetTickersAsync(), binanceClient.Spot.System.GetExchangeInfoAsync() => binanceClient.SpotApi.ExchangeData.XXX
	binanceSocketClient.Spot.Subscribe => binanceSocketClient.SpotStreams.Subscribe
Options
	BaseAddress -> ApiOptions.BaseAddress
	
IExchangeClient
	IKline
		CommonHigh => CommonHighPrice
		CommonLow => CommonLowPrice
		CommonOpen => CommonOpenPrice
		CommonClose => CommonClosePrice
	ISymbol
		CommonMinimumTradeSize => CommonMinimumTradeQuantity
	ITicker
		CommonHigh => CommonHighPrice
		CommonLow => CommonLowPrice

ISymbolOrderBook.LastOrderBookUpdate => UpdateTime
Rate limiter