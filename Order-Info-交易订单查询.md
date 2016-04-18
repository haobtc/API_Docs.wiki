##描述：##
获取订单信息

##示例：##
```
request：
POST http://haobtc.com/api/exchange/v1/order_info

respones:
{
  "status": "CANCELED",
  "amount": 0.1,
  "create_date": "2016-03-21T10:06:06.904Z",
  "avg_price": 0,
  "order_id": 57182,
  "price": 3000,
  "deal_size": 0,
  "type": "LIMIT",
  "side": "BUY"
}
```

##返回值说明##
status: 'PENDING', 'SUBMIT', 'OPEN', 'CLOSE', 'CANCELED'

amount: 委托数量

create_date: 委托时间

avg_price: 平均成交价

order_id: 订单id

price: 委托价格

deal_size: 成交数量

type: 'LIMIT', 'MARKET'

side: 'BUY', 'SELL'

##请求参数##
api_key: 用户申请的apiKey

order_id: 订单id

sign:请求参数的签名