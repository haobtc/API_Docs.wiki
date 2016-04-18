##描述：##
获取Haobtc深度

##示例：##
```
request：
GET http://haobtc.com/api/exchange/v1/depth?size=5

respones:
{
  "bids": [
    [
      3004.28,
      0.1428
    ],
    [
      3003.65,
      0.0583
    ],
    [
      3003.48,
      0.318
    ],
    [
      3003.47,
      0.6382
    ],
    [
      3003.46,
      0.8639
    ]
  ],
  "asks": [
    [
      3010,
      1
    ]
  ]
}
```

##返回值说明##
asks :卖方深度

bids :买方深度

##请求参数##
size: 深度大小