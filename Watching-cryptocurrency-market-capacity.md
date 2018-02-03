Market capacity is really important on cryptocurrency market. The most trading pairs are connected with BTC or ETH. Usually if BTC is failing... other assets fails too.
You can use **marketcapabove** or **marketcapbelow** tasks to build trading scripts that depends on market capacity.
```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:marketcapabove(value)
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:marketcapbelow(value)
```

The value should be in USD or billions of dollar:
```
-when:marketcapbelow(100000) - the value here is $100000
-when:marketcapbelow(100bln) - the value here is 100 billions of dollars (the words BLN and bln are invariant)
```


##### Example 1:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:marketcapbelow(500BLN)
```
Exits 0 if market capacity is below $500BLN. Otherwise exits 1.


##### Example 2:
```
-exchange:bitfinex -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:marketcapabove(500BLN)
```
Exits 0 if market capacity is above $500BLN. Otherwise exits 1.

Also see [Buying on the dip](Buying-on-the-dip), [Selling on the high](Selling-on-the-high) or [Sending pushover notifications](Sending-pushover-notifications) sections of this wiki.