# USDT合约接口

## USDT合约产品列表
* 最新合约列表以合约列表接口为准 '/v1/usdt/contract/list'

| 合约名称 | 合约Id |
| -----   |:-----:|
| BTCUSDT | 1001  |
| EOSUSDT | 1002  |
| ETHUSDT | 1003  |
| LTCUSDT | 1004  |
| XRPUSDT | 1005  |
| ETCUSDT | 1006  |
| DASHUSDT| 1007  |
| BCHUSDT | 1008  |
| BSVUSDT | 1009  |

## 接口列表

| 业务类型 | 请求方法 | 请求类型 | 描述 | 需要鉴权 | 
| ----- |:------| :-----: | :----- | :-----:|
|合约     | [/v1/usdt/contract/list](#合约列表) |GET|  合约列表  |N|
|市场行情  | [/v1/usdt/market/kline](#K线数据)  |GET| K线数据  |N|
|市场行情  | [/v1/usdt/market/ticker](#最新行情数据)  |GET|  最新行情数据 |N|
|市场行情  | [/v1/usdt/market/depth](#深度数据)  |GET|  深度数据 |N|
|市场行情  | [/v1/usdt/market/trades](#最新交易记录) |GET|  最新交易记录 |N|

### 合约列表

> GET /v1/usdt/contract/list


#### 返回数据说明：

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:------:| :-----| :-----:|
| id  |  long  | 合约ID   |  |
| name  |  string  | 合约名称 |  |
| unit  |  string  | 计价单位 |  |
| value  |  decimal  | 合约乘数，例如 一手=0.1个btc |  |
| maxLeverage  |  int  | 合约最大杠杆 |  |
| maintenanceMarginRate  |  decimal  | 维持保证金率 |  |
| takerCommision  |  decimal  | taker默认手续费 |  |
| makerCommision  |  decimal  | maker默认手续费 |  |
| liquidationLine  |  decimal  | 强平线 |  |
| intervalHour  |  int  | 资金费用时间间隔，小时数 |  |
| settlementBeginHour  |  long  | 互换补偿率开始执行的时间 |  |
| maxOrderSize  |  int  | 订单最大手数 |  |
| maxOrderQuantity  |  int  | 订单最大数量 |  |


#### 返回结果:


```
{
	"code": 0,
	"message": null,
	"data": [{
		"id": 1001,
		"name": "BTCUSDT",
		"unit": "usdt",
		"value": 0.002,
		"maxLeverage": 100,
		"maintenanceMarginRate": 0.005,
		"takerCommision": 0.0015,
		"makerCommision": 0.0015,
		"liquidationLine": 0.22,
		"intervalHour": 8,
		"settlementBeginHour": 0,
		"maxOrderSize": 1000000,
		"maxOrderQuantity": 100
	}]
}
```


### K线数据

>GET /v1/usdt/market/kline

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| -----:| :-----| -----:| :-----|
| contractId    | long | true | 合约ID |
| type        | int  | true | K线类型 | | 0:1分钟 1:3分钟 2:5分钟 3:15分钟 5:30分钟 6:1小时 7:2小时 8:4小时 9:6小时 10:12小时 11:1天 12:1周|
| since       | long | false | 开始时间，时间戳，最多3000条   |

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


#### 返回结果:

```
{
    "code":0,
    "message":null,
    "data":[{
        "id": "1551334800053",
        "open": "3811.71",
        "high": "3814.86",
        "low": "3811.65",
        "close": "3812.92",
        "volume": "2696414.00",
        "amount": "10281286266.38000000",
        "productId": "1001",
        "type": "2",
        "time": "1551334800000"
    }, {
        "id": "1551335100473",
        "open": "3812.92",
        "high": "3814.12",
        "low": "3811.89",
        "close": "3813.40",
        "volume": "1992893.00",
        "amount": "7599171850.24000000",
        "productId": "1001",
        "type": "2",
        "time": "1551335100000"
    }]
}
```


### 最新行情数据

> GET /v1/usdt/market/ticker  

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| -----:| :----- | :-----: | :----- |
| contractId     | long | true | 合约ID |

#### 返回数据说明:

| 参数名        | 类型  | 描述 | 取值范围 |
| ------------ |:----:| -----:| -----: | 
| id     | long | id |  | |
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

#### 返回结果:



```
{
    "code": 0,
    "message": null,
    "data": [{
        "amount": 66035782082.50000000,
        "last": 45.09,
        "productId": 1004,
        "buy": 0,
        "change": 0.53511700,
        "sell": 0,
        "volume": 1477500471.00,
        "high": 45.99,
        "createdDate": 1551335809811,
        "low": 42.54,
        "id": 4,
        "time": 1551335809000,
        "open": 44.85
    }, {
        "amount": 225831709998.99100000,
        "last": 135.668,
        "productId": 1003,
        "buy": 0,
        "change": -0.54905200,
        "sell": 0,
        "volume": 1670828377.0000,
        "high": 139.676,
        "createdDate": 1551335807568,
        "low": 127.175,
        "id": 3,
        "time": 1551335807000,
        "open": 136.417
    }, {
        "amount": 15396487635.06000000,
        "last": 3.518,
        "productId": 1002,
        "buy": 0,
        "change": 1.23741000,
        "sell": 1,
        "volume": 4418674594.0000,
        "high": 3.623,
        "createdDate": 1551335811805,
        "low": 3.328,
        "id": 2,
        "time": 1551335811000,
        "open": 3.475
    }]
}
```






### 深度数据
> GET /v1/usdt/market/depth  


#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 |取值范围
| ------------ |:----:| -----:| :-----:| -----:| :-----:|
| contractId     | long | true | 合约ID |  
               

#### 返回数据说明:

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:----:| -----:| :-----:|
| bids     | array | 买价，[价格，数量] |  
| asks     | array | 卖价，[价格，数量] |  



#### 返回结果:



```
{
    "code": 0,
    "message": null,
    "data":  {
        "bids": [
            ["115.971", "360000"],
            ["135.316", "7000"],
            ["135.451", "8000"],
            ["135.585", "2000"]
        ],
        "asks": [
            ["135.700", "2000"],
            ["135.836", "8000"],
            ["153", "30"],
            ["158", "30"]
    ]}
}
```

### 最新交易记录

> GET /v1/usdt/market/trades

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| :-----:| :----- | -----:| :-----|
| contractId   | long | false  | 合约Id  |  |  |



#### 返回数据说明：

| 参数名        | 类型  | 描述 | 取值范围 |
| ------------ |:----:| :-----| :-----| 
| side         | int     | 方向 | 1：买，2：卖  |
| size         | int     | 数量 |    |
| price        | decimal | 价格 |   |
| createdDate  | long    | 创建时间 |   |

#### 返回结果:

```
{
  "code": 0,
  "message": "SUCCESS",
  "data": [
    {
      "size": 100,
      "price": 7221.92,
      "side": 1,
      "createdDate": 1577357172354
    },
    {
      "size": 2400,
      "price": 7221.92,
      "side": 2,
      "createdDate": 1577357172353
    },
    {
      "size": 91,
      "price": 7493.38,
      "side": 1,
      "createdDate": 1577272881529
    },
    {
      "size": 101,
      "price": 7493.38,
      "side": 2,
      "createdDate": 1577272881528
    }
  ]
}
```
