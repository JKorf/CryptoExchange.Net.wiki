Changes from 4.x to 5.x:

## Client structure
The client structure has been changed to make clients more consistent across different implementations. Where before clients could either have `client.Method() (bittrexClient.GetTickersAsync())`, `client.[Api].Method() (kcuoinClient.Spot.GetTickersAsync())` or `client.[Api].[Topic].Method() (binanceClient.Spot.Market.GetTickersAsync())`. This has been unified to be `client.[Api]Api.[Topic].Method()`:  
`bittrexClient.SpotApi.ExchangeData.GetTickersAsync()`  
`kucoinClient.SpotApi.ExchangeData.GetTickersAsync()`  
`binanceClient.SpotApi.ExchangeData.GetTickersAsync()`  

Socket clients are restructured as `client.[Api]Streams.Method()`:
`bittrexClient.SpotStreams.SubscribeToTickerUpdatesAsync()`  
`kucoinClient.SpotStreams.SubscribeToTickerUpdatesAsync()`  
`binanceClient.SpotStreams.SubscribeToAllTickerUpdatesAsync()`  


## Options structure
The options have been changed in 2 categories, options for the whole client, and options only for a specific sub Api. Some options might no longer be available on the base level and should be set on the Api options instead, for example the `BaseAddress`. 
The following example sets some basic options, and specifically overwrites the USD futures Api options to use the test net address and different Api credentials:
````C#
var binanceClient = new BinanceClient(new BinanceClientOptions()
{
	// 
	LogLevel = LogLevel.Trace,
	RequestTimeout = TimeSpan.FromSeconds(60),
	ApiCredentials = new ApiCredentials("API KEY", "API SECRET"),
	
	// Set options specifically for the USD futures API
	UsdFuturesApiOptions = new BinanceApiClientOptions
	{
		BaseAddress = BinanceApiAddresses.TestNet.UsdFuturesRestClientAddress,
		ApiCredentials = new ApiCredentials("OTHER API KEY ONLY FOR USD FUTURES", "OTHER API SECRET ONLY FOR USD FUTURES")
	}
});
````

## IExchangeClient
The `IExchangeClient` has been replaced by the `ISpotClient` and `IFuturesClient`. Where previously the `IExchangeClient` was implemented on the base client level, the `ISpotClient`/`IFuturesClient` have been implemented on the sub-Api level.
This, in combination with the client restructuring, allows for more logically implemented interfaces, see this example:
*V4*
````C#
var spotClients = new [] {
	(IExhangeClient)binanceClient,
	(IExchangeClient)bittrexClient,
	(IExchangeClient)kucoinClient.Spot
};

// There was no common implementation for futures client
````

*V5*
````C#
var spotClients = new [] {
	binanceClient.SpotApi.ComonSpotClient,
	bittrexClient.SpotApi.ComonSpotClient,
	kucoinClient.SpotApi.ComonSpotClient
};

var futuresClients = new [] {
	binanceClient.UsdFuturesApi.ComonFuturesClient,
	kucoinClient.FuturesApi.ComonFuturesClient
};
````

Where the IExchangeClient was returning interfaces which were implemented by models from the exchange, the `ISpotClient`/`IFuturesClient` returns actual objects defined in the `CryptoExchange.Net` library. This shifts the responsibility of parsing 
the library model to a shared model from the model class to the client class, which makes more sense and removes the need for separate library models to implement the mapping logic. It also removes the need for the `Common` prefix on properties:
*V4*
````C#
var kline = await ((IExhangeClient)binanceClient).GetKlinesAysnc(/*params*/);
var closePrice = kline.CommonClose;
````

*V5*
````C#
var kline = await binanceClient.SpotApi.ComonSpotClient.GetKlinesAysnc(/*params*/);
var closePrice = kline.ClosePrice;
````
