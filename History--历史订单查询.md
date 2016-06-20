##描述：##
历史成交订单信息

##示例：##
```
request：
post http://haobtc.com/exchange/api/v1/history_info

response:
[
  {
    "status": "CLOSE",
    "price": "3002.00",
    "total_cny": 30.02,
    "unit": "CNY",
    "order_size": "0.0100",
    "size": "0.0100",
    "fee": "0.03",
    "deal_price": "3002.00",
    "created_at": "2016-04-13 17:12:39",
    "role": "maker",
    "order_price": "3002.00",
    "type": "LIMIT",
    "side": "BUY",
    "order_id": 3211
  }
]

```
##返回值说明##
status: 'PENDING', 'SUBMIT', 'OPEN', 'CLOSE', 'CANCELED'

amount: 委托数量

unit: 货币种类

create_date: 委托时间

avg_price: 平均成交价

order_id: 订单id

price: 委托价格

deal_size: 成交数量

type: 'LIMIT', 'MARKET'

side: 'BUY', 'SELL'

##请求参数##
api_key: 用户申请的apiKey

size: 历史交易条数

order_id: 交易的order id （只返回一条记录，size长度为1）

sign:请求参数的签名