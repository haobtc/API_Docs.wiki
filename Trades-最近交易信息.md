##描述：##
获取Haobtc 最近600条交易数据

##示例：##
```
request：
GET http://haobtc.com/exchange/api/v1/trades

respones:
[{

 "volume": "0.1747",
 "price": "2968.00",
 "side": "BUY", 
 "time": "2016-05-09 17:13:42"

}, 
{

 "volume": "1.0100", 
 "price": "2969.06", 
 "side": "SELL", 
 "time": "2016-05-09 17:13:42"

}
]
```

##返回值说明##
 "volume": "1.0100",  成交量
 "price": "2969.06",  价格
 "side": "SELL",      方向
 "time": "2016-05-09 17:13:42" 时间
