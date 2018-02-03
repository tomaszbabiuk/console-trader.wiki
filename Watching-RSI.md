RSI is a Relative-Strength-Index. You can read more about it [here](https://www.investopedia.com/terms/r/rsi.asp)
You can use console-trader to Watch RSI level of any pair on the exchange and execute task when completed:

```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:rsibelow(pair|rsi)
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:rsiabove(pair|rsi)
```
##### Example 1:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:rsibelow(XRP/USD|30)
```
Exits 0 if RSI of XRP/USD pair is below 30. Otherwise returns 1.

##### Example 2:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:rsiabove(XRP/USD|70)
```
Exits 0 if RSI of XRP/USD pair is above 70. Otherwise returns 1.

See [Buying on the dip](Buying-on-the-dip), [Selling on the high](Selling-on-the-high) or [Sending pushover notifications](Sending-pushover-notifications) sections of this wiki.