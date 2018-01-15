You can use RSI to buy on the dip. In this approach console-trader will observe RSI of specified currency pair and place the order when RSI level is below threshold we define

General syntax for performing an action on specific RSI level is:
```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:watchrsibelow(pair|rsi) -action:[action]
```
To buy on the dip you need to perform "marketbuy" action. This command watches RSI of XRP/USD pair and places market order to buy 30XRP when rsi is below 30:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:watchrsiabove(XRP/USD|70) -action:marketbuy(XRP/USD|30XRP)
```