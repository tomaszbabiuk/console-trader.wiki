RSI is a Relative-Strength-Index. You can read more about it [here](https://www.investopedia.com/terms/r/rsi.asp)
You can use console-trader to Watch RSI level of any pair on the exchange and execute task when completed:

```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:[task] -when:rsibelow(pair|rsi)
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:[task] -when:rsiabove(pair|rsi)
```
##### Example 1:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:marketbuy(XRP/USD|10XRP) -when:rsibelow(XRP/USD|30)
```
Watches RSI of XRP/USD pair and makes a market order when RSI is below 30. Example output:
```
2018-01-15 10:07:11: RSI: 55.41
2018-01-15 10:12:11: RSI: 45.30
2018-01-15 10:17:11: RSI: 35.40
(transaction log)
```

##### Example 2:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:marketsell(XRP/USD|100XRP) -when:rsiabove(XRP/USD|70)
```
Watches RSI of XRP/USD pair and places an order to sell 100XRP when RSI is above 70. Example output:
```
2018-01-15 10:07:11: RSI: 45.40
2018-01-15 10:12:11: RSI: 55.30
2018-01-15 10:17:11: RSI: 65.41
(transaction log)
```

See [Buying on the dip](Buying-on-the-dip), [Selling on the high](Selling-on-the-high) or [Sending pushover notifications](Sending-pushover-notifications) sections of this wiki.