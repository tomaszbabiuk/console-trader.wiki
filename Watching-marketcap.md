Market capacity is really important on cryptocurrency market. The most trading pairs are connected with BTC or ETH. Usually if BTC is failing... other assets fails too.
You can Watch market capacity and execute task only when such capacity is above or below threshold you specify:
```
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:[task] -when:marketcapabove(value)
-exchange:EXCHANGE_NAME -key:YOUR_EXCHANGE_KEY -secret:YOUR_EXCHANGE_SECRET -task:[task] -when:marketcapbelow(value)
```

The value is in USD or billions of dollar:
```
-when:marketcapbelow(100000) - the value here is $100000
-when:marketcapbelow(100bln) - the value here is 100 billions of dollars (the words BLN and bln are invariant)
```


##### Example 1:
```
-exchange:[exchange] -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:[task] -when:marketcapbelow(500BLN)
```
Watches market capacity and executes task when the capacity is below $500BLN
```
2018-01-15 10:07:11: 546 BLN
(task log)
```

##### Example 2:
```
-exchange:[exchange] -key:XxxxxXxxxxX -secret:XxxxxXxxxxX -task:[task] -when:marketcapabove(500BLN)
```
Watches market capacity and executes task when the capacity is above $500BLN
```
2018-01-15 10:07:11: 480 BLN
(task log)
```

Also see [Buying on the dip](Buying-on-the-dip), [Selling on the high](Selling-on-the-high) or [Sending pushover notifications](Sending-pushover-notifications) sections of this wiki.