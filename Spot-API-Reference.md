
## 交易对

最小下单量说明：
- 以 usdt 为计价货币的最小下单量是 10
- 以 btc 为计价货币的最小下单量是 0.001
- 以 eth 为计价货币的最小下单量是 0.01

## 订单状态

一个订单有效的顺序可能在其生命周期中有四个状态值
- Received:下单中。 
- Active:委托中。 
- Finished:订单已完全成交。 
- Cancelling:撤单中。 
- Cancelled:订单已取消。 

----

## 接口列表

| 业务类型| 请求方法| 请求类型 | 描述 | 需要鉴权 |
|:- |:- |:- |:-|:- |
| 产品列表 | [/v1/spot/product/list](#获取所有交易对信息) | GET | 交易对列表  | N  |
| 账户 | [/v1/spot/my/accounts](#获取币币交易账户的资产列表) | GET | 查询账户  | Y  |
| 交易 | [/v1/spot/my/order/place](#下单) | POST | 下单（暂停开放）  | Y  |
| 交易 | [/v1/spot/my/order/cancel](#撤单) | POST | 撤单（暂停开放）  | Y  |
| 订单 | [/v1/spot/my/order](#查询订单) | GET | 查询订单 | Y  |
| 订单 | [/v1/spot/my/orders](#查询所有订单) | GET | 查询所有订单 | Y  |
| 订单 | [/v1/spot/my/trades](#查询历史成交) | GET | 查询历史成交 | Y  |
| 市场行情 | [/v1/spot/ticker/price](#24小时最新价) | GET | 24小时最新价 | N  |
| 市场行情 | [/v1/spot/ticker](#24小时统计数据) | GET | 24小时统计数据 | N  |
| 市场行情 | [/v1/spot/order_book](#最新买卖深度数据) | GET | 最新买卖深度数据 | N  |
| 市场行情 | [/v1/spot/trades](#查询历史成交) | GET | 查询历史成交 | N  |
| 市场行情 | [/v1/spot/candles](#k线) | GET | K线 | N  |


### 获取所有交易对信息

> GET /v1/spot/product/list

#### 参数

| Name | Type | Required | Description |
|:- |:- |:- |:- |
| symbol | string | no | null |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| symbol | string | 交易对名称 |  |
| baseCurrencyName | string | 基准货币名称 |  |
| quoteCurrencyName | string | 计价货币名称 |  |
| baseMinSize | string | 基准货币单笔最小数量 |  |
| baseIncrement | string | 基准货币最小交易增量 |  |
| quoteIncrement | string | 计价货币最小交易增量 |  |

#### 返回数据示例

```
{
  "code": 0,
  "message": null,
  "data": {
        "symbol": "btc_usdt",
        "baseCurrencyName": "BTC",
        "quoteCurrencyName": "USDT",
        "baseMinSize": "0.001",
        "baseIncrement": "0.001",
        "quoteIncrement": "0.001"
    }
}
```


### 获取币币交易账户的资产列表

> GET /v1/spot/my/accounts

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| currency | string | 币种 |  |
| balance | string | 余额 |  |
| available | string | 可用 |  |

#### 返回数据示例

```
{
  "code": 0,
  "message": null,
  "data": [
        {
            "currency": "BTC",
            "balance": "0.00000000",
            "available": "0.00000000"
        },
        {
            "currency": "LTC",
            "balance": "0.00000000",
            "available": "0.00000000"
        },
        {
            "currency": "ETH",
            "balance": "0.00000000",
            "available": "0.00000000"
        }
    ]
}
```


### 下单

买卖资产的新订单

委托中的订单不得超过100单

> POST /v1/spot/my/order/place

#### 参数

| Name | Type | Required | Description |
|:- |:- |:- |:- |
| client_oid | string | no | 您的自定义订单ID |
| symbol | string | yes | 货币对的符号 |
| type | string | yes | “limit”或“market” |
| side | string | yes | “buy”或“sell” |
| price | string |  | 买进或卖出价格（限价单必传） |
| amount | string |  | 买卖的数量（限价单必传） |
| amount | string |  | 买卖的数量（市价单必传） |

##### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| order_id | string | 订单id |  |
| client_oid | string | 自定义订单id |  |
| symbol | string | 交易对 |  |
| type | string | 下单类型 | "limit"、"market" |
| side | string | 方向 | "buy"、"sell" |
| price | string |价格 |  |
| amount | string | 数量 |  |
| base_filled | string | 基准货币已成交数量 |  |
| quote_filled | string | 计价货币已成交数量 |  |
| status | string | 订单状态 | "received" |
| created_time | string | 下单时间 |  |



#### 返回数据示例

```
{
    "code": 0,
    "message": "SUCCESS",
    "data": {
        "order_id": "1411881",
        "client_oid": null,
        "symbol": "btc_usdt",
        "type": "limit",
        "side": "buy",
        "price": "4064",
        "amount": "1",
        "base_filled": "0.0",
        "quote_filled": "0.0",
        "status": "received",
        "created_time": "1560414609445"
    }
}
```


### 撤单

> POST spot/my/order/cancel

##### 参数 

| Name | Type | Required | Description |
|:- |:- |:- |:- |
| symbol | string | yes | 货币对的名称 |
| order_id | string | yes | 订单的ID |

##### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| order_id | string | 订单id |  |
| client_oid | string | 自定义订单id |  |
| symbol | string | 交易对 |  |
| type | string | 下单类型 | "limit"、"market" |
| side | string | 方向 | "buy"、"sell" |
| price | string |价格 |  |
| amount | string | 价值 |  |
| base_filled | string | 基准货币已成交数量 |  |
| quote_filled | string | 计价货币已成交数量 |  |
| status | string | 订单状态 | "Cancelling" |
| created_time | string | 下单时间 |  |

##### 返回数据示例

```
{
  "code": 0,
  "message": null,
  "data": {
        "order_id": "4303100732",
        "client_oid": "...",
        "symbol": "ltc_btc",
        "type": "limit",
        "side": "buy",
        "price": "0.019708",
        "amount": "0.322",
        "base_filled": "0.261",
        "quote_filled": "23.123",
        "status": "cancelling",
        "created_time": "1521142156000"
    }
}
```


### 查询订单

> GET /v1/spot/my/order

#### 参数

| Name | Type | Required | Description |
| :- | :- | :- | :- |
| symbol | string | yes | 货币对的名称 |
| order_id | string | yes | 订单的ID |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| order_id | string | 订单id |  |
| client_oid | string | 自定义订单id |  |
| symbol | string | 交易对 |  |
| type | string | 下单类型 | "limit"、"market" |
| side | string | 方向 | "buy"、"sell" |
| price | string |价格 |  |
| amount | string | 价值 |  |
| base_filled | string | 基准货币已成交数量 |  |
| quote_filled | string | 计价货币已成交数量 |  |
| status | string | 订单状态 | "Active","Finished","Cancelling", "Cancelled" |
| created_time | string | 下单时间 |  |

#### 返回数据示例

```
{
  "code": 0,
  "message": null,
  "data": {
        "order_id": "4303100732",
        "client_oid": "...",
        "symbol": "ltc_btc",
        "type": "limit",
        "side": "buy",
        "price": "0.019708",
        "amount": "0.322",
        "base_filled": "0.261",
        "quote_filled": "23.123",
        "status": "active",
        "created_time": "1521142156000"
    }
}
```


### 查询所有订单

> GET /v1/spot/my/orders

#### 参数

| Name | Type | Required | Description |
| :- | :- | :- | :- |
| symbol | string | yes | 币对的名称 |
| status | string | no | “active”、“finished”、“cancelling”或者“cancelled”(默认为“active”) |
| limit | int | no | 每页返回记录数(默认值为10) |
| page | int | no | 查询订单的当前页 |
| isHistory | boolean | no | true:查询7天之前的订单(finished和cancelled的时候才有效),false:查询7天之内的订单 |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| order_id | string | 订单id |  |
| client_oid | string | 自定义订单id |  |
| symbol | string | 交易对 |  |
| type | string | 下单类型 | "limit"、"market" |
| side | string | 方向 | "buy"、"sell" |
| price | string |价格 |  |
| amount | string | 价值 |  |
| base_filled | string | 基准货币已成交数量 |  |
| quote_filled | string | 计价货币已成交数量 |  |
| status | string | 订单状态 | "active" |
| created_time | string | 下单时间 |  |

#### 返回数据说明

```
{
  "code": 0,
  "message": null,
  "data": [
        {
            "order_id": "4303100732",
            "client_oid": "...",
            "symbol": "ltc_btc",
            "type": "limit",
            "side": "buy",
            "price": "0.019708",
            "amount": "0.322",
            "base_filled": "0.261",
            "quote_filled": "23.123",
            "status": "active",
            "created_time": "1521142156000"
        }
    ]
}
```


### 查询历史成交

> GET /v1/spot/my/trades

#### 参数

| Name | Type | Required | Description |
| :- | :- | :- | :- |
| symbol | string | yes | 货币对的名称 |
| order_id | string | yes | 订单的ID |
| limit | int | no | 返回记录数(默认值为50) |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| trade_id | string | 成交记录id |  |
| order_id | string | 订单id |  |
| symbol | string | 交易对 |  |
| price | string | 成交价格 |  |
| amount | string | 数量 |  |
| side | string | 方向 | "buy"、"sell" |
| liquidity | string | 内外盘 | "taker"、"maker" |
| time | long | 成交时间 |  |

#### 返回数据示例

```
{
  "code": 0,
  "message": null,
  "data": [
        {
            "trade_id": "231234",
            "order_id": "4303100732",
            "symbol": "ltc_btc",
            "price": "4.00000000",
            "amount": "1.00000000",
            "side": "buy",
            "liquidity": "maker",
            "time": "1499865549590"
        }
    ]
}
```


#### 24小时最新价

> GET /v1/spot/ticker/price

#### 参数

| Name | Type | Required | Description |
| :- | :- | :- | :- |
| symbol | string | no | 货币对的名称。 |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| symbol | string | 交易对 |  |
| time | long | 成交时间 |  |
| last | string | 最新成交价 |  |


#### 返回数据示例

```
{
  "code": 0,
  "message": null,
  "data": [
        {
            "symbol": "ltc_btc",
            "time": "1512744759000",
            "last": "0.019984"
        }
    ]
}
```


### 24小时统计数据

> GET /v1/spot/ticker

#### 参数

| Name | Type | Required | Description |
| :- | :- | :- | :- |
| symbol | string | no | 货币对的名称。 |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| symbol | string | 交易对 |  |
| time | long | 时间 |  |
| bid | string | 卖一价 |  |
| ask | string | 买一价  |  |
| last | string | 最新成交价 |  |
| change | string | 百分比 |  |
| open | string | 开盘价 |  |
| high | string | 最高价 |  |
| low | string | 最低价 |  |
| volume | string | 成交量 |  |
| quote_volume | string | 成交金额 |  |

#### 返回数据示例

```
{
  "code": 0,
  "message": null,
  "data": [
        {
            "symbol": "ltc_btc",
            "time": "1512744759000",
            "bid": "0.019983",
            "ask": "0.019984",
            "last": "0.019984",
            "change": "4.02",
            "open": "0.019223",
            "high": "0.020268",
            "low": "0.019107",
            "volume": "1425.391",
            "quote_volume": "28.046991116"
        }
    ]
}
```


### 最新买卖深度数据

> GET /v1/spot/order_book

#### 参数

| Name | Type | Required | Description |
| :- | :- | :- | :- |
| symbol | string | yes | 货币对的名称 |
| limit | int | no | 返回记录数(默认值为60) |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| bids | list | 卖盘价格 |  |
| asks | list | 买盘价格 |  |

#### 返回数据示例

```
{
    "code": 0,
    "message": null,
    "data": {
        "bids": [
        // price, amount
        [ "0.018", "0.5" ],
        [ "0.0187", "0.176" ]
        ],
        "asks": [
        // price, amount
        [ "0.019726", "0.017" ],
        [ "0.019727", "0.349" ]
        ]
    }
}
```


### 查询历史成交

> GET /v1/spot/trades

#### 参数

| Name | Type | Required | Description  |
| :- | :- | :- | :- |
| symbol | string | yes | 货币对的名称 |
| limit | int | no | 返回记录数(默认值为60) |

#### 返回数据说明

| 参数名| 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| time | long | 成交时间 |  |
| price | string | 成交价格 |  |
| amount | string | 成交金额 |  |
| side | string | 方向 | "buy"、"sell" |

#### 返回数据示例

```
{
    "code": 0,
    "message": null,
    "data": [
        // [ time, price, amount, side ]
        [ 1521119063078, "0.020022", "0.018", "buy" ],
        [ 1521119063078, "0.020022", "-0.018", "sell" ]
    ]
}
```


### k线

> GET /v1/spot/candles

#### 参数

| Name | Type | Required | Description |
| :- | :- | :- | :- |
| symbol | string | yes | 货币对的名称。 |
| period | string | yes | 如 "1min", "3min", "5min", "15min", "30min", "1hour", "2hour", "4hour", "6hour", "12hour", "1day",  "1week" |
| since | long | no | 时间戳，返回大于此时间的数据 |
| limit | int | no | 返回记录数(默认为200) |

#### 返回数据说明

| 序号 | 类型| 描述 | 取值范围|
|:- |:- |:- |:- |
| 1 | long | 时间 |  |
| 2 | string | 开盘价格 |  |
| 3 | string | 最高价格 |  |
| 4 | string | 最低价格 |  |
| 5 | string | 收盘价格 |  |
| 6 | string | 成交量 |  |
| 7 | string | 成交金额 |  |

#### 返回数据示例

```
{
    "code": 0,
    "message": null,
    "data": [
        [
            1521119063000,  // Open time
            "0.00000000",  // Open
            "0.00000000",  // High
            "0.00000000",  // Low
            "0.00000000",  // Close
            "0.00000000",  // Base Volume
            "0.00000000",  // Quote volume
        ]
    ]
}
```