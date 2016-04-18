##描述：##
获取Haobtc行情

##示例：##
```
request：
GET http://www.haobtc.com/api/exchange/v1/ticker

response: 
{
  "date": 1458549679,
  "ticker": {
    "sell": 3003.5,
    "buy": 3003,
    "last": 3004,
    "vol": 604.0888,
    "high": 3005,
    "low": 3002
  }
}
```

##返回值说明##
date: 返回数据时服务器时间
buy: 买一价
high: 最高价
last: 最新成交价
low: 最低价
sell: 卖一价
vol: 成交量(最近的24小时)