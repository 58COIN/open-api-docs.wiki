## 季度合约产品列表

* 季度合约名称带有最终交割日期，交割后名称也会随着改变
* 最新合约列表以合约列表接口为准 '/v1/regular/contract/list'

| 合约名称 | 合约Id |
| -----   |:-----:|
| BTC0327 | 2001  |
| EOS0327 | 2002  |
| ETH0327 | 2003  |
| LTC0327 | 2004  |
| XRP0327 | 2005  |
| ETC0327 | 2006  |
| TRX0327 | 2007  |
| BNB0327 | 2008  |

----

## 接口列表

| 业务类型 | 请求方法 | 请求类型 | 描述 | 需要鉴权 | 
| ----- |:------| :-----: | :----- | :-----:|
|合约     | [/v1/regular/contract/list](#合约列表) |GET|  合约列表  |N|
|合约指南  | [/v1/regular/guide/settlement/list](#结算列表) |GET|  结算列表 |N|
|市场行情  | [/v1/regular/market/kline](#K线数据)  |GET| K线数据  |N|
|市场行情  | [/v1/regular/market/ticker](#最新行情数据)  |GET|  最新行情数据 |N|
|市场行情  | [/v1/regular/market/depth](#深度数据)  |GET|  深度数据 |N|
|市场行情  | [/v1/regular/market/trades](#最新成交记录)  |GET|  最新成交记录 |N|
|账户     | [/v1/regular/account/asset](#合约币对账户)  |GET|  合约币对账户 |Y|
|账户     | [/v1/regular/account/wallet](#合约总账户)  |GET|  合约总账户 |Y|
|账户     | [/v1/regular/account/transfer](#合约币对账户转账)  |POST|  合约币对账户转账 |Y|
|交易     | [/v1/regular/order/place](#下单)  |POST|  下单 |Y|
|交易     | [/v1/regular/order/cancel](#撤单)  |POST|  撤单 |Y|
|交易     | [/v1/regular/order/cancel/batch](#批量撤单)  |POST|  批量撤单 |Y|
|交易     | [/v1/regular/order/close/all](#一键全平)  |POST|  一键全平 |Y|
|订单     | [/v1/regular/order/list](#委托单列表)  |GET|  委托单列表 |Y|
|订单     | [/v1/regular/order/fill/list](#成交记录)  |GET|  成交记录  |Y|
|订单     | [/v1/regular/order/finish](#已完成订单信息)  |GET|  已完成订单信息  |Y|
|仓位     | [/v1/regular/position/list](#用户仓位列表)  |GET| 用户仓位列表  |Y|
|计划委托  | [/v1/regular/order/plan/close](#止盈止损下单)  |POST|  止盈/止损下单 |Y|
|计划委托  | [/v1/regular/order/plan/cancel](#计划委托撤单)  |POST|  计划委托撤单 |Y|
|计划委托  | [/v1/regular/order/plan/cancel/batch](#计划委托批量撤单)  |POST| 计划委托批量撤单  |Y|
|计划委托  | [/v1/regular/order/plan/list](#计划委托单列表)  |GET| 计划委托单列表  |Y|
|账单     | [/v1/regular/ledger/list](#账单列表)  |GET| 账单列表  |Y|


### 合约列表

> GET /v1/regular/contract/list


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
| limitPrizeOffsetRate  |  decimal  | 限价价格上下幅度率 |  |
| deliverDate  |  long  | 交割时间  |  |

#### 返回结果:


```
{
    "code": 0,
    "message": null,
    "data": [{
        "id": 2001,
        "name": "BTC0726",
        "unit": "usdt",
        "value": 1,
        "maxLeverage": 100,
        "maintenanceMarginRate": 0.005,
        "takerCommision": 0.0015,
        "makerCommision": 0.0015,
        "liquidationLine": 0.22,
        "intervalHour": 8,
        "settlementBeginHour": 0,
        "maxOrderSize": 1000000,
        "maxOrderQuantity": 100,
        "limitPrizeOffsetRate": 0.5,
        "deliverDate": 1547279070000
    }]
}
```



### 结算列表

> GET /v1/regular/guide/settlement/list



#### 参数:

| 参数名        | 类型  | 必填   | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| -----:| :-----| :-----:| :-----:|
| contractIds  | string | false  | 合约IDs,多个合约以逗号分隔 |
| limit        | int    | false  | 限制条数 | 20  | 1-200 |

#### 返回数据说明：

| 参数名        | 类型  | 描述   | 取值范围 |
| ------------ |:----:| -----| :-----:|
| seq   | long    | 结算/交割标识  |   |
| settlementDate   | long | 结算/交割日期 |   |
| contractId    | long | 合约ID |   |
| contractName    | string | 合约名称 |   |
| settlementType    | long | 类型  | 1:结算 2:交割 |
| settlementPrice    | decimal | 结算/交割价格 |   |
| overLoss        | decimal | 穿仓损失 |   |
| insuranceFund   | decimal | 保证金扣除金额 |   |
| shareRate      | decimal | 分摊比例 |   |
| createdDate    | long | 创建时间 |   |

#### 返回结果：

```
{
    "code": 0,
    "message": null,
    "data": [{
        "seq":1011512253,
        "settlementDate":1540535888000,
        "contractId":2001,
        "contractName":"BTC0726",
        "settlementType":1,
        "settlementPrice":1232.22,
        "overLoss":1232.112,
        "insuranceFund":2232.22,
        "shareRate":1,
        "createdDate":1540535888000
        }]
}
```


### K线数据

>GET /v1/regular/market/kline

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| -----:| :-----| -----:| :-----|
| contractId     | long | true | 合约ID |
| type        | int  | true | K线类型 | | 0:1分钟 1:3分钟 2:5分钟 3:15分钟 4:30分钟 5:1小时 6:2小时 7:4小时 8:6小时 9:12小时 10:1天 11:1周 |
| since       | long | false | 开始时间，时间戳（如果不传则取最近200条，如果传则取此时间之后所有数据）    |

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
| type     | string | K线类型 | 0:1分钟 1:3分钟 2:5分钟 3:15分钟 4:30分钟 5:1小时 6:2小时 7:4小时 8:6小时 9:12小时 10:1天 11:1周 |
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
        "productId": "2001",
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
        "productId": "2001",
        "type": "2",
        "time": "1551335100000"
    }]
}
```




### 最新行情数据

> GET /v1/regular/market/ticker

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
        "productId": 2004,
        "buy": 58.5,
        "change": 0.53511700,
        "sell": 58.3,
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
        "productId": 2003,
        "buy": 135.3,
        "change": -0.54905200,
        "sell": 135.2,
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
        "productId": 2002,
        "buy": 3.59,
        "change": 1.23741000,
        "sell": 3.4,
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
> GET /v1/regular/market/depth  


#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 |取值范围
| ------------ |:----:| -----:| :-----:| -----:| :-----:|
| contractId     | long | true | 合约ID |  
               

#### 返回数据说明:

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:----:| -----:| :-----:|
| bids     | long | 买价，[价格，数量] |  
| asks     | long | 卖价，[价格，数量] |  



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

### 最新成交记录

> GET /v1/regular/market/trades

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| :-----:| :----- | -----:| :-----|
| contractId   | long | false  | 合约Id  | 默认所有 |  |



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

### 合约总账户

> GET /v1/regular/account/wallet

#### 返回数据说明:

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:----:| -----:| :-----:|
| userId     | long | 用户id |  
| balance     | decimal | 可分配金额  |  

#### 返回结果:

```
{
    "code": 0,
    "message": null,
    "data": {
        "userId": 55228,
        "balance": 890091
    }
}
```


### 合约币对账户

> GET /v1/regular/account/asset

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| -----:| :-----:| -----:| :-----:|
| contractId   | long | true | 合约ID |

#### 返回数据说明:

| 参数名        | 类型  | 描述  | 取值范围 |
| ------------ |:----:| -----:| :-----:|
| userId     | long | 用户id |  
| current     | decimal | 当前资产 |  
| balance     | decimal | 当前开仓可用 |  
| positionFrozen     | decimal | 持仓占用  |  
| orderFrozen     | decimal | 挂单冻结 |  
| unRealised     | decimal | 持仓浮盈  |  
| realised     | decimal | 浮盈（平仓-未结算）|  
| positionType     | long | 仓位类型（0 全仓, 1逐仓） |  
| liquidationPrice     | decimal | 爆仓触发价  |  
| balanceTransferMax     | decimal | 最大可转出 |  

#### 返回结果:

```
{
    "code": 0,
    "message": null,
    "data": {
        "userId": 55228,
        "current": 112,
        "balance": 112,
        "positionFrozen": 0,
        "orderFrozen": 0,
        "unRealised": 0,
        "realised": 0,
        "positionType": 0,
        "liquidationPrice": 0,
        "balanceTransferMax": 112
    }
}
```

### 合约币对账户转账

> POST /v1/regular/account/transfer

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| -----:| :-----:| -----:| :-----:|
| contractId   | long | true | 合约ID |
| action   | long | true | 操作类型：1总账户转入到子账户，2子账户转入到总账户 |
| amount   | decimal | true | 金额 |


#### 返回结果:


```
{
    "code": 0,
    "data": {},
    "message": null
}
```


### 下单

> POST /v1/regular/order/place

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| :-----:| :-----| :-----:| :-----|
| contractId   | long    | true  | 合约ID    |
| type         | int     | true  | 下单类型  |     | 1:限价单 2:市价单
| side         | int     | true  | 仓位方向  |     | 1:多仓 2:空仓
| leverage     | int     | false | 杠杆（平仓时可以不传）     |      | 2,3,5,10,20,33,50,100 |
| size         | int     | true  | 下单数量 (手数)   |
| price        | string  | false | 下单价格,市价单可以为空 |
| close        | int     | false | 开平单标识 |  0   | 0:开仓 1:平仓|

#### 返回数据说明:
| 参数名        | 类型  | 描述   | 取值范围 |
| ------------ |:----:| -----:| :-----:|
| orderId    | string | 订单ID |   |

#### 返回结果:
 
```
{
    "code":0,
    "message":null,
    "data":{
       "orderId": "102002300232"
    }
 }
```


## 撤单

> POST /v1/regular/order/cancel

### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| -----:| :-----:| :-----:| :-----:|
| orderId      | long    | true  | 订单ID |
| contractId      | long    | true  | 合约ID |


### 返回结果:

 
```
{
    "code": 0,
    "message": null,
    "data": {}
}
```



### 批量撤单

> POST /v1/regular/order/cancel/batch

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| -----:| :-----| -----:| :-----:|
| contractId   | long    | true  | 合约ID  |


#### 返回结果:


```
{
    "code": 0,
    "message": null,
    "data": {}
}
```



### 一键全平

> POST /v1/regular/order/close/all


#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| -----:| :-----| -----:| :-----:|
| contractId   | long    | true  | 合约ID   |


#### 返回结果:

```
{
    "code": 0,
    "message": null,
    "data": {}
}
```



### 委托单列表

> GET /v1/regular/order/list

### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| -----:| :-----| -----:| :-----|
| contractId   | long    | true  | 合约ID    |
| side          | int       | false  | 买入方向 | | 1:多仓 2:空仓 |
| close         | int       | false  | 开平单标识  | |  0:开仓 1:平仓 |

#### 返回数据说明:

| 参数名        | 类型  | 描述   | 取值范围 |
| ------------ |:----:| :-----| :-----:|
| id    | long | 订单ID |   |
| userId    | long | 用户ID |   |
| contractId    | long | 合约ID |   |
| contractName    | string | 合约名称 |   |
| priceType    | int | 类型  |  1:限价 2:市价  |
| side    | int | 仓位方向 | 1:多仓 2:空仓  |
| hold    | decimal | 下单冻结金额 |  |
| leverage    | int | 杠杆 |   |
| price    | decimal | 下单价格 |   |
| size    | int | 下单数量 |   |
| executedSize    | int | 已成交数量 |   |
| status    | int | 订单状态 | 0:未成交  1:部分成交 |  
| liquidation    | int | 爆仓单标识 | 0:非爆仓单  1:爆仓单   |
| close    | int | 开平单标识 |  0:开仓单 1:平仓单 |
| askPrice    | int | 卖一价 | |
| bidPrice    | int | 买一价 | |
| indexPrice    | decimal | 最新成交价 |   |
| createdDate    | long | 创建时间 |   |

### 返回结果:

 

```
{
    "code": 0,
    "message": null,
    "data": [{
        "id":102002300232,
        "userId":10223,
        "contractId":2001,
        "contractName":"BTC0726",
        "priceType": 1,
        "side":2,
        "leverage":100,
        "hold":100,
        "price":22,
        "size":10,
        "executedSize":44,
        "status":0,
        "liquidation":0,
        "close":0,
        "askPrice":44,
        "bidPrice":45,
        "indexPrice":44,
        "createdDate":1540350541000
    }]
}
```



## 成交记录

> GET /v1/regular/order/fill/list

### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| :-----:| :-----| :-----:| :-----|
| contractId  | long    | true | 合约ID   |
| close        | int       | false | 开平单标识 | | 0:开仓 1:平仓 |
| limit        | int       | false  | 限制数量   | 20 | 1-200 |

#### 返回数据说明:

| 参数名        | 类型  | 描述   | 取值范围 |
| ------------ |:----:| :-----| :-----|
| id         | long | 成交ID |   |
| orderId    | long | 订单ID |   |
| userId     | long | 用户ID |   |
| contractId    | long | 合约ID |   |
| contractName    | string | 合约名称 |   |
| priceType    | int | 类型  |  1:限价 2:市价  |
| side     | int | 仓位方向 | 1:多仓 2:空仓  |
| price    | decimal | 成交价格 |   |
| size     | int | 成交数量 |   |
| close    | int | 平仓单标识 |  0:非平仓单 1:平仓单 |
| fee      | decimal | 手续费 |   |
| profitRate    | decimal | 收益率 | |
| liquidation    | int | 爆仓单标识 | 0:非爆仓单  1:爆仓单   |
| liquidity    | int | Maker-Taker | 1:maker 2:taker |
| createdDate    | long | 创建时间 |   |

### 返回结果:


```
{
    "code": 0,
    "message": null,
    "data": [{
        "id":1020023001221,
        "orderId":102002300232,
        "userId":10223,
        "contractId":2001,
        "contractName":"BTC0726",
        "priceType": 1,
        "side":2,
        "price":22,
        "size":10,
        "close":0,
        "fee":0.4,
        "profitRate":0.3,
        "liquidation":0,
        “liquidity”:1,
        "createdDate":1553247241000
    }]
}
```

### 已完成订单信息

> GET /v1/regular/order/finish

### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| -----:| :-----| -----:| :-----|
| orderId     | long    | true  | 订单Id    |

#### 返回数据说明:

| 参数名        | 类型  | 描述   | 取值范围 |
| ------------ |:----:| :-----| :-----:|
| id    | string | 订单ID |   |
| userId    | long | 用户ID |   |
| contractId    | long | 合约ID |   |
| contractName    | string | 合约名称 |   |
| priceType    | int | 类型  |  1:限价 2:市价  |
| side    | int | 仓位方向 | 1:多仓 2:空仓  |
| hold    | decimal | 下单冻结金额 |  |
| leverage    | int | 杠杆 |   |
| price    | decimal | 下单价格 |   |
| size    | int | 下单数量 |   |
| avgPrice  | decimal | 平均成交价格 |   |
| executedSize    | int | 已成交数量 |   |
| status    | int | 订单状态 | 2:完全成交  3:已撤销 4:失败 |  
| liquidation    | int | 爆仓单标识 | 0:非爆仓单  1:爆仓单   |
| close    | int | 开平单标识 |  0:开仓单 1:平仓单 |
| askPrice    | decimal | 卖一价 | |
| bidPrice    | decimal | 买一价 | |
| indexPrice    | decimal | 最新成交价 |   |
| createdDate    | long | 创建时间 |   |

### 返回结果:

 

```
{
    "code": 0,
    "message": null,
    "data": {
        "id":“102002300232”,
        "userId":10223,
        "contractId":2001,
        "contractName":"BTC0726",
        "priceType": 1,
        "side":2,
        "leverage":100,
        "hold":100,
        "price":22,
        "size":10,
        "avgPrice":22,
        "executedSize":44,
        "status":0,
        "liquidation":0,
        "close":0,
        "askPrice":44,
        "bidPrice":45,
        "indexPrice":44,
        "createdDate":1540350541000
    }
}
```


### 用户仓位列表

> GET /v1/regular/position/list


### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:------:| :-----:| :-----| :-----:| :-----|
| contractId  | long    | true | 合约ID   |


#### 返回数据说明:

| 参数名        | 类型  | 描述 | 取值范围 |
| ------------ |:------:| :-----| -----:|
| totalUnRealised   | decimal    | 未实现盈亏总计  |
| totalPositionMargin   | decimal    | 仓位保证金总计  |
| id                | long    | id  |
| userId            | long    | 用户ID  |
| contractId        | long    | 合约ID  |
| leverage          | int    | 杠杆  |
| positionType      | int    | 仓位类型 |  0:全仓 1:逐仓  |
| side              | int    | 仓位方向 |  1:多仓 2:空仓  |
| entryPrice        | decimal    | 开仓均价  |
| liquidationPrice  | decimal    | 爆仓价格  |
| unRealised        | decimal    | 未实现盈亏  |
| positionQty       | int    | 持仓数量  |
| availablePositionQty | int    | 可用仓位数量  |
| positionMargin    | decimal    | 仓位保证金  |
| closeCommission   | decimal    | 平仓佣金  |
| bankruptPrice     | decimal    | 穿仓价格  |
| positionValue     | decimal    | 仓位价格  |
| planProfitQty     | int    | 止盈数量  |
| planLossQty       | int    | 止损数量  |
| createdDate       | long    | 创建时间  |
| modifyDate        | long    | 更新时间  |


#### 返回结果:


```
{
    "code": 0,
    "message": null,
    "data": {
        "totalUnRealised":1213,
        "totalPositionMargin":542342,
        "positionList":[
            {"id": 1,
            "userId": 129,
            "contractId": 2001,
            "leverage": 100,
            "positionType": 0,
            "side": 1,
            "entryPrice": null,
            "liquidationPrice": null,
            "unRealised": -0.00406,
            "positionQty": null,
            "availablePositionQty": null,
            "positionMargin": null,
            "closeCommission": 0,
            "bankruptPrice": null,
            "positionValue": 0,
            "planProfitQty":0,
            "planLossQty":0,
            "createdDate": null,
            "modifyDate": null
        }]
    }
}
```

<a name="计划委托下单1"></a>
### 止盈止损下单

> POST /v1/regular/order/plan/close

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:---- | :-----| :-----| -----:| :-----|
| contractId   | long   | true  | 合约ID  |
| side         | int    | true  | 平仓方向 |  |  1:多仓 2:空仓  |
| triggerPrice | string | true  | 触发价   |
| size         | int    | true  | 数量     |
| mode         | int    | true  | 下单类型 | | 1:止盈单 2:止损单 |
| type         | int    | true  | 价格类型 | | 1:限价 2:市价 |
| price        | string | false | 挂单执行价格，限价时必传 |



#### 返回结果:


```
{
    "code": 0,
    "message": null,
    "data": {}
}
```


###  计划委托撤单

> POST /v1/regular/order/plan/cancel

#### 参数:

| 参数名        | 类型  | 必填  | 说明 |
| ------------ |:----:| -----:| :-----:|
| contractId   | long   | true  | 合约ID  |
| planId       | long | true  | 计划委托单ID |

#### 返回结果:



```
{
    "code": 0,
    "message": null,
    "data": {}
}
```



## 计划委托批量撤单

> POST /v1/regular/order/plan/cancel/batch

### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| -----:| :-----| -----:| :-----|
| contractId   | long | true  | 合约ID |

### 返回结果:



```
{
    "code": 0,
    "message": null,
    "data": {}
}
```





### 计划委托单列表

> GET /v1/regular/order/plan/list

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| :-----:| :----- | -----:| :-----|
| contractId   | long | true  | 合约ID |
| limit         | int | false  | 限制条数 | 20 | 1-200 |

#### 返回数据说明：

| 参数名        | 类型  | 描述 | 取值范围 |
| ------------ |:----:| :-----| :-----| 
| id    | long | 计划委托ID |   |
| userId    | long | 用户ID |   |
| contractId    | long | 合约ID |   |
| contractName    | string | 合约名称 |   |
| priceType    | int | 类型 |  1:限价 2:市价  |
| side    | int | 仓位方向 | 1:多仓 2:空仓  |
| mode    | int | 委托单类型   | 1:止盈单 2:止损单 |
| size    | int | 下单数量 |   |
| triggerPrice    | int | 触发价格 |   |
| price    | decimal | 挂单价格 |   |
| indexPrice    | decimal | 最新成交价 |   |
| status    | int | 状态 | 1:新委托单 2:触发成功 3:撤单 4:触发失败 5:爆仓撤单 |  
| close    | int | 开平单标识 |  0:开仓单 1:平仓单 |
| createdDate    | long | 创建时间 |   |
| modifyDate    | long | 更新时间 |   |

#### 返回结果:


```
{
    "code": 0,
    "message": null,
    "data": [{
        "id": 2,
        "userId": 54030,
        "contractId": 2001,
        "contractName": "BTC0726",
        "priceType": 1,
        "mode": 3,
        "side": 2,
        "triggerPrice": 288.99,
        "indexPrice": 3.3,
        "price": 290,
        "size": 1,
        "close": 0,
        "status": 3,
        "createdDate": 1544530539000,
        "modifyDate": 1544532135000
    },
    {
        "id": 1,
        "userId": 54030,
        "contractId": 2001,
        "contractName": "BTC0726",
        "priceType": 2,
        "mode": 3,
        "side": 2,
        "triggerPrice": 288.99,
        "indexPrice": 3.3,
        "price": 280.3203,
        "size": 1,
        "close": 0,
        "status": 3,
        "createdDate": 1544528830000,
        "modifyDate": 1544531900000
    }]
}
```
### 账单列表

> GET /v1/regular/ledger/list

#### 参数:

| 参数名        | 类型  | 必填  | 描述 | 默认值 | 取值范围 |
| ------------ |:----:| :-----:| :----- | -----:| :-----|
| action       | int  | false  | 账单类型 |  | 0:买,1:卖,2:转入,3:转出,20:爆仓,27:每周结算,28:交割,30:子账户的转入记录,31:子账户的转出记录 |
| startDate    | long | false  | 开始时间,时间戳 |  |  |
| endDate      | long | false  | 结束时间,时间戳 |  |  |
| contractId   | long | false  | 合约Id  |  |  |
| curPage      | int  | false  | 当前页  | 1  | 可以查到最近30天数据 |
| pageSize     | int  | false  | 每页条数  | 10  | 1~100 |



#### 返回数据说明：

| 参数名        | 类型  | 描述 | 取值范围 |
| ------------ |:----:| :-----| :-----| 
| id           | long    | ID |   |
| userId       | long    | 用户ID |   |
| contractId   | long    | 合约ID |   |
| contractName | string  | 合约名称 |   |
| action       | int     | 账单类型 |    |
| amount       | decimal | 流水金额 |   |
| fee          | decimal | 手续费   |  |
| realised     | decimal | 已实现 |   |
| oldBalance   | decimal | 交易变化前账户余额 |   |
| newBalance   | decimal | 交易变化后余额 |   |
| createdDate  | long    | 创建时间 |   |

#### 返回结果:

```
{
  "code": 0,
  "message": "SUCCESS",
  "data": [
    {
      "id": 547925677526269950,
      "userId": 50752,
      "action": 27,
      "contractId": 2001,
      "contractName": "BTC1025",
      "amount": 188.88343564,
      "fee": 0,
      "realised": 190.84032,
      "oldBalance": 1994.56153716,
      "newBalance": 2183.4449728,
      "createdDate": 1565317831000
    }
  ]
}
```
