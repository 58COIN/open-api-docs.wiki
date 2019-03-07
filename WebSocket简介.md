# WebSocket简介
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
