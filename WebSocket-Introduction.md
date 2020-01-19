# WebSocket简介
## 基本信息
* 本篇所列出的所有wss接口为: **wss://openws.58ex.com/v1/stream**
* URL格式为 **/v1/stream?streams=\<streamName1\>/\<streamName2\>/\<streamName3\>**
* 建立连接时，header中添加属性“Content-Type”，值为"application/json"
* 每个到**openws.58ex.com**的链接有效期不超过24小时，请妥善处理断线重连。

## 心跳

备注：此心跳机制即将废除，请兼容即将上线的[心跳机制](#心跳机制即将修改为以下规则-预计上线日期2020年01月19日)

WebSocket API 支持单向心跳，Client 发起 ping message，Server 返回 pong message。

**WebSocket Client 发送心跳：**

{"event":"ping"}

**WebSocket Server 应该返回：**

 {"event":"pong"}

注：每1分钟，客户端应向服务端发送ping帧，服务端回复pong帧，如果客户端超过5分钟没有发送ping帧，那么服务端会主动断开链接。

## 心跳机制即将修改为以下规则-预计上线日期2020年01月19日

WebSocket API 支持单向心跳，Server 发起 ping message，Client 返回 pong message。 

**WebSocket Server 发送心跳:**

{"event":"ping","ts":1579175196498}

**WebSocket Client 应该返回：**

{"event":"pong","ts":1579175196498}

**备注：**

"pong"操作返回数据里面的"ts"的值为"ping"推送收到的"ts"值

WebSocket Client 和 WebSocket Server 建⽴立连接之后，WebSocket Server 每隔 5s(这个频率可能会变化) 会向 WebSocket Client 发起⼀次心跳，WebSocket Client发送最近2次心跳message中的其中一个ping的值，WebSocket Server都会保持WebSocket连接，如果客户端超过3分钟(这个时间有可能会变化)没有发送ping帧，那么服务端会主动断开链接。

## 数据压缩

WebSocket API 返回的所有数据都进行了 ZIP 压缩，需要 client 在收到数据之后解压，解压方式可以参考实例([点这里](https://github.com/58COIN/58coin-api-demo-java/blob/master/58coin-api-demo-common/src/main/java/com/coin58/api/common/util/ZipUtil.java))。
