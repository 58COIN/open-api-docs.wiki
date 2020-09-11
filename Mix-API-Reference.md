
## 合约列表

> GET /mix/contract/list

### 参数:
无

### 返回结果:

```
{
  "code": 0,
  "message": "SUCCESS",
  "data": [
    {
      "seq": 4001,//合约id
      "name": "BTCMIX 永续",//合约id
      "currencyId": 1,//币种id
      "value": 0.002,//合约乘数
      "maxLeverage": 149,//最大杠杆
      "takerCommision": 0.0003,//taker手续费率
      "makerCommision": 0.00015,//maker手续费
      "maintenanceMarginRate": 0.005,//维持保证金率
      "liquidationLine": 1,//强平线
      "maxOrderSize": 10000000,//订单最大手数
      "maxOrderQuantity": 50//最大订单数
    },
    {
      "seq": 4002,
      "name": "EOSMIX 永续",
      "currencyId": 22,
      "value": 2,
      "maxLeverage": 99,
      "takerCommision": 0.0003,
      "makerCommision": 0.00015,
      "maintenanceMarginRate": 0.005,
      "liquidationLine": 1,
      "maxOrderSize": 1000000,
      "maxOrderQuantity": 50
    }
  ]
}
```

## K线接口

> GET /mix/market/kline

### 参数:

| 参数名        | 类型  | 必填  | 说明 |
| ------------ |:----:| -----:| :-----:|
| contractId     | long | true | 合约Id |
| type       | int | true | K线类型（0:1分钟 1:3分钟 2:5分钟 3:15分钟 4:30分钟 5:1小时 6:2小时 7:4小时 8:6小时 9:12小时 10:1天 11:1周 12:1月 13:1年）    |
| since       | long | false | 开始时间，毫秒数（如果不传则取最近200条，如果传则取此时间之后所有数据）    |

### 返回结果:
```
{
    "code":0,
    "message":"SUCCESS",
    "data":[
            {
                "id":"2534",
                "open":"0",//开盘价
                "high":"0",//最高价
                "low":"0",//最低价
                "close":"0",//收盘价
                "volume":"0",//成交量
                "amount":"0",//金额
                "productId":"4001",//合约id
                "type":"0",//K线类型
                "time":"1508210520000"//时间
            },
            {
                "id":"2546",
                "open":"0",
                "high":"0",
                "low":"0",
                "close":"0",
                "volume":"0",
                "amount":"0",
                "productId":"4001",
                "type":"0",
                "time":"1508210580000"
            }
        ]
}
```


## 交易记录
> Get：/mix/market/trades

### 参数:

| 参数名        | 类型  | 必填  | 说明 |
| ------------ |:----:| -----:| :-----:|
| contractId     | Long | true | 合约Id |

### 返回结果:
```
{
  "code": 0,
  "message": "SUCCESS",
  "data": [
    {
      "size": 11,//数量
      "price": 9426.2,//价格
      "side": 1,//买卖方向
      "createdDate": 1593324623579//创建时间
    },
    {
      "size": 1,
      "price": 9426.36,
      "side": 2,
      "createdDate": 1593324592334
    }
   ]
}
```

## 深度数据接口

> Get：/mix/market/depth  

### 参数:

| 参数名        | 类型  | 必填  | 说明 |
| ------------ |:----:| -----:| :-----:|
| contractId     | Long | true | 合约Id |  
               

### 返回结果:

```
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "deth": {
            "contractId": 4001,//合约id
            "asks": [
                [
                    "9021.2",//卖价
                    "120"//数量
                ]
            ],
            "bids": [
                [
                    "9002.3",//买价
                    "202"//数量
                ]
            ]
        }
    }
}
```


## 市场数据接口

> Get：/mix/market/ticker


### 参数:

| 参数名        | 类型  | 必填  | 说明 |
| ------------ |:----:| -----:| :-----:|
| contractId     | Long | true | 合约Id |


### 返回结果:

```
{
  "code": 0,
  "message": "操作成功",
  "data": {
    "seq": 1,
    "open": 9426.36,//开盘价
    "high": 9429.42,//24小时最高价格
    "low": 9426.2,//24小时最低价格
    "last": 9426.2,//最新价格
    "sell": 9429.42,//卖一价
    "buy": 9426.19,//买一价
    "volume": 3751,//成交量
    "amount": 70716.75116,//成交金额
    "productId": 4001,//合约id
    "change": 0,//涨幅
    "createdDate": 1574231616117,//创建时间
    "time": 1574231616117
  }
}
```
