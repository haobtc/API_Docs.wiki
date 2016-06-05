##描述：##
获取所有open状态的订单信息

##示例：##
```
request：
post http://www.haobtc.com/exchange/api/v1/orders_info

responses:
{
  "status": "CANCELED",
  "amount": 0.1,
  "create_date": "2016-03-21T10:06:06.904Z",
  "avg_price": 0,
  "order_id": 57182,
  "price": 3000,
  "type": "LIMIT",
}
```
##返回值说明##
status: 有 OPEN , CANCELED , CLOSED 三种状态. < 'OPEN':订单部分成交或未成交， 'CANCELED':订单取消， 'CLOSED':订单关闭  >

amount: 委托数量

create_date: 委托时间

avg_price: 平均成交价

order_id: 订单id

price: 委托价格

type: 'BUY', 'SELL'

##请求参数##
api_key: 用户申请的apiKey

sign:请求参数的签名