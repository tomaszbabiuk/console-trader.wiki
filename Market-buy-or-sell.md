You can use console-trader to buy assets quickly using one of those commands:

```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:marketbuy(pair|amount)
```

##### Example:

```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:marketbuy(XRP/USD|10XRP)
```
Places market order to buy 10XRP

```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:marketbuy(XRP/USD|100USD)
```
Places market order to buy ripple for about 100USD (the amount of XRP is calculated from market price in the moment)
