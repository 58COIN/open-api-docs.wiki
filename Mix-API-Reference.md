## 接口列表

| 业务类型 | 请求方法 | 请求类型 | 描述 | 需要鉴权 | 
| ----- |:------| :-----: | :----- | :-----:|
|合约     | [/v1/mix/contract/list](#合约列表) |GET|  合约列表  |N|
|市场行情  | [/v1/mix/market/kline](#K线数据)  |GET| K线数据  |N|
|市场行情  | [/v1/mix/market/ticker](#最新行情数据)  |GET|  最新行情数据 |N|
|市场行情  | [/v1/mix/market/depth](#深度数据)  |GET|  深度数据 |N|
|市场行情  | [/v1/mix/market/trades](#最新交易记录) |GET|  最新交易记录 |N|

## 合约列表

> GET /mix/contract/list

### 参数:
无

#### 返回数据说明：

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:------:| :-----| :-----:|
| seq  |  long  | 合约ID   |  |
| name  |  string  | 合约名称 |  |
| currencyId  |  string  | 币种id |  |
| value  |  decimal  | 合约乘数，例如 一手=0.1个btc |  |
| maxLeverage  |  int  | 合约最大杠杆 |  |
| maintenanceMarginRate  |  decimal  | 维持保证金率 |  |
| takerCommision  |  decimal  | taker默认手续费 |  |
| makerCommision  |  decimal  | maker默认手续费 |  |
| liquidationLine  |  decimal  | 强平线 |  |
| maxOrderSize  |  int  | 订单最大手数 |  |
| maxOrderQuantity  |  int  | 订单最大数量 |  |

### 返回结果:

```
{
  "code": 0,
  "message": "SUCCESS",
  "data": [
    {
      "seq": 4001,
      "name": "BTCMIX 永续",
      "currencyId": 1,
      "value": 0.002,
      "maxLeverage": 149,
      "takerCommision": 0.0003,
      "makerCommision": 0.00015,
      "maintenanceMarginRate": 0.005,
      "liquidationLine": 1,
      "maxOrderSize": 10000000,
      "maxOrderQuantity": 50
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

#### 返回数据说明:

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:----:| -----:| -----: | 
| id     | string | id |  | 
| open     | string | 开盘价格 |  | 
| high     | string | 24小时最高价格 |  |
| low     | string | 24小时最低价格 |  |
| close     | string | 收盘价格 |  |
| volume     | string | 成交量 |  |
| amount     | string | 成交金额 |  |
| productId     | string | 合约ID |  |
| type     | string | K线类型 |0:1分钟 1:5分钟 2:15分钟 ...|
| time     | string | 时间 |  |

### 返回结果:
```
{
    "code":0,
    "message":"SUCCESS",
    "data":[
            {
                "id":"2534",
                "open":"0",
                "high":"0",
                "low":"0",
                "close":"0",
                "volume":"0",
                "amount":"0",
                "productId":"4001",
                "type":"0",
                "time":"1508210520000"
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


#### 返回数据说明：

| 参数名        | 类型  | 描述 | 取值范围 |
| ------------ |:----:| :-----| :-----| 
| side         | int     | 方向 | 1：买，2：卖  |
| size         | int     | 数量 |    |
| price        | decimal | 价格 |   |
| createdDate  | long    | 创建时间 |   |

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
               

#### 返回数据说明:

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:----:| -----:| :-----:|
| bids     | array | 买价，[价格，数量] |  
| asks     | array | 卖价，[价格，数量] | 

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


#### 返回数据说明:

| 参数名        | 类型  | 描述 | 取值范围 |
| ------------ |:----:| -----:| -----: | 
| seq     | long | seq |  | |
| open     | decimal | 开盘价格 |  |
| high     | decimal | 24小时最高价格 |  |
| low     | decimal | 24小时最低价格 |  |
| last     | decimal | 最新成交价 |  |
| buy     | decimal | 买一价 |  |
| sell     | decimal | 卖一价 |  |
| change     | decimal | 涨幅 |  |
| volume     | decimal | 成交量 |  |
| amount     | decimal | 成交金额 |  |
| productId     | long | 合约ID |  |
| time     | long | 时间 |  |
| createdDate     | long | 创建时间 |  |

### 返回结果:

```
{
  "code": 0,
  "message": "操作成功",
  "data": {
    "seq": 1,
    "open": 9426.36,
    "high": 9429.42,
    "low": 9426.2,
    "last": 9426.2,
    "sell": 9429.42,
    "buy": 9426.19,
    "volume": 3751,
    "amount": 70716.75116,
    "productId": 4001,
    "change": 0,
    "createdDate": 1574231616117,
    "time": 1574231616117
  }
}
```
