# WebSocket 行情\订单API(2019-03-28)
# 请求与订阅说明
## 基本信息
* 本篇所列出的所有wss接口为: **wss://openapi.58coin.com/v1/stream**
* URL格式为 **/v1/stream?streams=\<streamName1\>/\<streamName2\>/\<streamName3\>**
* 订阅组合streams时，**product是指的产品的代号（代号与产品映射关系请参考 http）**
* stream名称中所有交易对均为**小写**
* 每个到**openapi.58coin.com**的链接有效期不超过24小时，请妥善处理断线重连。

## 心跳

WebSocket API 支持双向心跳，无论是 Server 还是 Client 都可以发起 ping message，对方返回 pong message。

**WebSocket Client 发送心跳：**

{"event":"ping"}

**WebSocket Server 应该返回：**

 {"event":"pong"}

注：每1分钟，客户端应向服务端发送ping帧，服务端回复pong帧，如果客户端超过5分钟没有发送ping帧，那么服务端会主动断开链接。

## 数据压缩

WebSocket API 返回的所有数据都进行了 ZIP 压缩，需要 client 在收到数据之后解压，解压方式可以参考实例(点这里)。

# Stream 行情接口详细定义

## 按product的Ticker
按product逐秒刷新的ticker信息

**Stream 名称:** \<product\>@ticker

**Payload:**
```javascript
{
  "type": "kline",     // 事件类型
  "product": "2001",    // 产品编号
  "business": "regular", // 项目名称
  "data": {
      "id": "12",      // 数据ID
      "open": "3829.4",      // 整整24小时前，向后数的第一次成交价格
      "high": "3909.5",      // 24小时内最高成交价
      "low": "3819",      // 24小时内最低成交加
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
每秒推送orderbook的部分挡数（默认5挡）（如果有）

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
在HTTP头中以`X-58COIN-APIKEY`字段传递API-key，在 `query string` 中传递`Timestamp`参数及签名参数`Signature`

例: **/v1/stream?streams=regular@order&Timestamp=1499405658657
&Signature=/8g0icmGCLtPjpFQNq04H/w9QEzL8Qt8jRWwEMCOWiU=**

具体鉴权规则，请参考”鉴权规则“

## 订单/交易 更新
当有新订单创建、订单有新成交或者新的状态变化时会推送此类事件

**Payload:**
```javascript
{
  "type": "depth",     // 事件类型
  "business": "regular", // 项目名称
  "data":{
    "orderId": "432000907740454912", //订单ID
    "side": 1, // 订单方向 1-买，2-卖
    "type": 1, // 订单类型 1-限价，2-市价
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
  }
 }
```