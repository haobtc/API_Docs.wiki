##描述：##
下单交易

##示例：##
request：
post http://www.haobtc.com/api/exchange/v1/trade

respones:
{'order_id': 12345}

##返回值说明##
order_id: 订单id

##请求参数##
api_key: 用户申请的apiKey

type: 买卖类型： 限价单（buy/sell） 市价单（buy_market/sell_market）

amount: 交易数量

price:下单价格, 限价买单必填, 市价卖单不传price

sign:请求参数的签名