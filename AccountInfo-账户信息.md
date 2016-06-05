##描述：##
获取账户信息

##示例：##
```
request：
POST http://haobtc.com/exchange/api/v1/account_info

response: 
{
             'exchange_cny': 311.0,
             'exchange_btc': 0.23,
             'wallet_cny': 4212,
             'wallet_btc': 123,
             'exchange_frozen_cny': 0,
             'exchange_frozen_btc': 0,
             'open_order': 0
}

```
##返回值说明##
exchange_cny 交易所人民币数量

exchange_btc 交易所比特币数量

wallet_cny 钱包人民币数量

wallet_btc 钱包比特币数量

exchange_frozen_cny 交易所中被占用的人民币数量

exchange_frozen_btc 交易所中被占用的比特币数量

open_order 交易委托数目

##curl实例##

```
curl -H "Content-Type:application/x-www-form-urlencoded" -vX POST -d 'api_key=a8qwea7-f3fa-166c-b79f-a3eca2b79qw8e&sign=XUA358ED69245E4J67879DF67366A42B' https://haobtc.com/exchange/api/v1/account_info
```