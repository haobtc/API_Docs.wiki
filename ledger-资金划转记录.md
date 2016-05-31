##描述：##
获取钱包和交易所之间的资金划转历史记录 

##示例：##
```
request：
POST http://haobtc.com/exchange/api/v1/ledger

respones:
[{
 'status': 'FINISHED',
 'currency': 'BTC',
 'amount': '27.7075', 
 'description': 'E-W',
 'time': '2016-05-18 18:07:45'
}]

```

##返回值说明##
status: 'FINISHED' 状态
 
currency: 货币种类

amount: 资金转账数量

description: E-W (E-W: 比特币聪交易所转到比特币钱包 ，W-E: 比特币从钱包转到交易所， C-E: 人民币从人民币账户转到交易所 , E-C:人民币从交易所转到人民币账户) 
 
time: 资金划转时间

##请求参数##
api_key: 用户申请的apiKey

size: 记录数量