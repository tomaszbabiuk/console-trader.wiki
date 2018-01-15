You can use RSI to sell on the high. In this approach console-trader will observe RSI of specified currency pair and place the order when RSI level is above threshold we define

General syntax for performing an action on specific RSI level is:
```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:watchrsiabove(pair|rsi) -action:[action]
```
To sell on the high you need to perform "marketsell" action. This command watches RSI of XRP/USD pair and places market order to sell 30XRP when rsi is above 70:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:watchrsiabove(XRP/USD|70) -action:marketsell(XRP/USD|30XRP)
```