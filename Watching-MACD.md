MACD is a Moving Average Convergence Divergence. You can read more about it [here](https://www.investopedia.com/terms/m/macd.asp)
You can use console-trader to Watch MACD level of any pair on the exchange:

```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:watchmacdcrossdown(pair)
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:watchmacdcrossup(pair)
```
##### Example 1:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:watchmacdcrossdown(XRP/USD)
```
Watches MACD of XRP/USD pair and completes when MACD crosses down (previous histogram value was above zero but now it's below). Example output:
```
2018-01-15 10:07:11: MACD: -0.000423442431/-0.00120341023234
TASK COMPLETED
```

##### Example 2:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:watchmacdcrossup(XRP/USD)
```
Watches MACD of XRP/USD pair and completes when MACD crosses up. Example output:
```
2018-01-15 10:07:11: MACD: -0.000423442431/-0.00120341023234
TASK COMPLETED
```

You can watch MACD indicator and perform some action (like buy some assets or send notification):
```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:watchmacdcrossdown(pair) - action:[action]
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:watchmacdcrossup(pair) - action:[action]
```

Also see [Buying on the dip](Buying-on-the-dip), [Selling on the high](Selling-on-the-high) or [Sending pushover notifications](Sending-pushover-notifications) sections of this wiki.