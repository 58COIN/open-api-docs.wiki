目前关于apikey申请和修改，请在“账户 - API管理”页面进行相关操作。

支持所有Huobi Global中的交易对

常见问题请参考FAQ

欢迎有优秀 maker 策略且交易量大的用户参与长期做市商项目。如果您的火币现货账户或者合约账户中有折合大于20BTC资产（币币和合约账户分开统计），请提供以下信息发送邮件至：

Huobi Global（现货 / 杠杆）做市商申请：MM_service@huobi.com；
HBDM（合约）做市商申请：dm_mm@huobi.com；
提供uid（需不存在返佣关系的uid）
提供其他交易平台maker交易量截图证明（比如30天内成交量，或者VIP等级等）
简要阐述做市方法，不需要细节
做市商项目不支持点卡抵扣、VIP、交易量相关活动以及任何形式的返佣活动

现货与杠杆
WebSocket行情，资产和交易推送API
适用于 Huobi Global

WebSocket API简介
请求与订阅说明
API Reference
错误代码
代码示例：Python3 Node.js PHP CSharp
REST行情、交易API
适用于 Huobi Global

REST API简介
签名认证(重要，请仔细阅读)
请求说明(一定要看)
API Reference
错误代码
代码示例 Python3 Node.js Java C# go PHP C++ Objective-C QTC++ Python2.7 Ruby 易语言
子账号API相关说明
子账号 API Key 与现有母账户安全策略一致；
子账号开放的接口包括全部行情接口以及如下需要验签的接口。其他接口子账号不可访问，如果尝试访问，系统会返回error-code 403。
接口	说明
POST /v1/order/orders/place	创建并执行订单
POST /v1/order/orders/{order-id}/submitcancel	撤销一个订单
POST /v1/order/orders/batchcancel	批量撤销订单
POST /v1/order/orders/batchCancelOpenOrders	撤销当前委托订单
GET /v1/order/orders/{order-id}	查询一个订单详情
GET /v1/order/orders	查询当前委托、历史委托
GET /v1/order/openOrders	查询当前委托订单
GET /v1/order/matchresults	查询成交
GET /v1/order/orders/{order-id}/matchresults	查询某个订单的成交明细
GET /v1/account/accounts	查询当前用户的所有账户
GET /v1/account/accounts/{account-id}/balance	查询指定账户的余额
合约
WebSocket 行情,交易 API
适用于 火币合约站 hbdm.com

API Reference
错误代码
代码示例：Node.js
REST 行情、交易 API
适用于 火币合约站 hbdm.com

API Reference
错误代码
代码示例：Python Java Node.js PHP C# Go
English document click here