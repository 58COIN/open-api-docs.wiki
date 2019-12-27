# 基础信息

## 产品介绍

| 业务线      |        业务线标识                  |  产品链接  | 是否已开放 |
| ------------|:--------------------------------:| --------:| :-----:|
|  季度合约    |  regular   |[季度合约列表](https://github.com/58COIN/open-api-docs/wiki/Regular-API-Reference#季度合约产品列表) | Y |
|  币币交易    |  spot   |[币币交易列表](https://github.com/58COIN/open-api-docs/wiki/Spot-API-Reference#币币合约产品列表) | Y(挂撤单接口暂时关闭) |
|  USDT合约   | usdt     | [USDT合约列表](https://github.com/58COIN/open-api-docs/wiki/Future-API-Reference#合约列表)  | Y（开放行情部分） |
|  数字合约   | swap     | [数字合约列表](https://github.com/58COIN/open-api-docs/wiki/Swaps-API-Reference#合约列表)  | Y(开放行情部分) |

# Stream 行情接口详细定义

**关键词**
1. **product**代表[合约产品ID](#产品介绍)

## 按product的Ticker
按product逐秒刷新的ticker信息

**Stream 名称:** \<product\>@ticker

**Payload:**
```javascript
{
  "type": "ticker",     // 事件类型
  "product": "2001",    // 产品编号
  "business": "regular", // 项目名称
  "data": {
      "id": "12",      // 数据ID
      "open": "3829.4",      // 整整24小时前，向后数的第一次成交价格
      "high": "3909.5",      // 24小时内最高成交价
      "low": "3819",      // 24小时内最低成交价
      "last": "3841.5",      // 最新成交价格
      "sell": "3841.8",          // 当前卖一
      "buy": "3839.7",      // 当前买一
      "volume": "244909933",          // 24小时内成交量
      "amount": "945261296288.4",      // 24小时内成交额
      "product": "2001",         // 产品编号
      "change": "0.315976",      // 24小时价格变化
      "time": "1551189035708"      //ticker生成时间
  }
  
}
```

## K线
K线stream逐秒推送所请求的K线种类(最新一根K线)的更新

**订阅Kline需要提供间隔参数，最短为分钟线，最长为周线。支持以下间隔:**

min -> 分钟; hour -> 小时; day -> 天; week -> 周;

* 1min
* 3min
* 5min
* 15min
* 30min
* 1hour
* 2hour
* 4hour
* 6hour
* 12hour
* 1day
* 1week

**Stream 名称:** \<product\>@kline_\<interval\>

**Payload:**
```javascript
{
  "type": "kline",     // 事件类型
  "product": "2001",    // 产品编号
  "business": "regular" // 项目名称
  "data": {
    "id": "1551184685154", // 数据ID 
    "open": "3845.3", // 这根K线期间第一笔成交价
    "high": "3845.3",  // 这根K线期间最高成交价
    "low": "3845.1",      // 这根K线期间最低成交价
    "close": "3845.3",       // 这根K线期间末一笔成交价
    "volume": "59388",       // 这根K线期间的成交量
    "amount": "228359247.4",  // 这根K线期间的成交金额
    "type": "1min",  // K线类别
    "time": "1551184680000",  // K线生成时间
  }
}
```

## 深度信息stream
每秒推送orderbook的部分挡数（默认10挡）（如果有）

**Stream 名称:** \<product\>@depth

**Payload:**
```javascript
{
  "type": "depth",     // 事件类型
  "product": "2001",    // 产品编号
  "business": "regular" // 项目名称
  "data":{
    "bids": [              // 变动的买单深度
        [
          "3845.1",       // 价
          "10"          // 量
        ]
      ],
  "asks": [              // 变动的卖单深度
    [
      "3845.3",       // 价
      "100"         // 量
    ]
  ]
  
  }
}
```

# Stream 订单接口详细定义
订单接口属于私有类接口，需要进行鉴权验证。
在连接握手时，header中以`X-58COIN-APIKEY`字段传递API-key，以及`Timestamp`参数和签名参数`Signature`

例: **/v1/stream?streams=regular@order**

**与Rest API的GET请求验签规则一致**，具体鉴权规则，请参考”[鉴权规则](https://github.com/58COIN/open-api-docs/wiki/Signature-Authentication)“


**关键词**
1. **business**代表[业务线标识](#产品介绍)

## 订单/交易 更新
当有新订单创建、订单有新成交或者新的状态变化时会推送此类事件

**Stream 名称:** \<business\>@order

**Payload:**
```javascript
{
  "type": "order",     // 事件类型
  "business": "regular", // 项目名称
  "data":[{
    "orderId": "432000907740454912", //订单ID
    "side": 1, // 订单方向 1-买，2-卖
    "type": 1, // 订单类型 1-限价，2-市价
    "close": 1, // 订单类型 0-开仓，1-平仓
    "status": 1, // 订单状态 0-新订单  1-部分成交  2-完全成交  3-撤销  4-失败
    "userId": 59326, // 当前用户ID
    "product": "2002", //产品编号 具体产品列表（点这里）
    "triggerPrice": "", //只有止盈止损单才有
    "orderPrice": "2.4726", //订单原始价格
    "orderSize": "858", //订单原始数量
    "operationType": "TRADE", //操作类型 ORDER-下单 CANCEL-撤单  TRADE-成交
    "fillPrice":"2.4726", // 本次成交价格
    "fillSize": "100", // 本次成交数量
    "fee": "0.00115947", //本次手续费数量
    "feeUnit": "USDT", //本次手续费资产类别
    "executedSize": "200", //累计成交数量
    "avgPrice":"2.4726", //累计成交部分的成交均价
    "operationResult": "SUCCESS", //处理结果 SUCCESS\FAIL
    "reason": "" //订单失败原因
  }]
 }
```