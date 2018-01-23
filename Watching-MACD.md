MACD is a Moving Average Convergence Divergence. You can read more about it [here](https://www.investopedia.com/terms/m/macd.asp)
You can use console-trader to Watch MACD level of any pair on the exchange and execute task when completed

```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:[task] -when:macdcrossdown(pair)
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:[task] -when:macdcrossup(pair)
```
##### Example 1:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:[task] -when:macdcrossdown(XRP/USD)
```
Watches MACD of XRP/USD pair and executes task when MACD crosses down (previous histogram value was above zero but now it's below). Example output:
```
2018-01-15 10:07:11: MACD: -0.000423442431/-0.00120341023234
(task log)
```

##### Example 2:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:[task] -when:macdcrossup(XRP/USD)
```
Watches MACD of XRP/USD pair and executes task when MACD crosses up. Example output:
```
2018-01-15 10:07:11: MACD: -0.000423442431/-0.00120341023234
TASK COMPLETED
```

Also see [Buying on the dip](Buying-on-the-dip), [Selling on the high](Selling-on-the-high) or [Sending pushover notifications](Sending-pushover-notifications) sections of this wiki.