# 基本信息
* 所有REST接口的 baseurl `https://api.58coin.com`
* 所有接口的响应都是JSON格式
* 所有时间、时间戳均为UNIX时间，单位为毫秒
* HTTP `200` 表示请求被正确处理
* HTTP `400` 表示错误的请求内容、行为、格式
* HTTP `401` 表示错误的签名
* HTTP `404` 表示错误的请求路径
* HTTP `413` 表示大体积请求
* HTTP `429` 表示访问频率超过限制
* HTTP `424` 表示超过频率超过限制之后继续访问而受到惩罚
* HTTP `5xx` 表示服务侧存在问题 
* HTTP `503` 表示服务处于维护状态
* 所有接口响应格式如下：
```javascript
{
      "code": 0,
      "msg": null,
      "data": {
        "price": "1.11"
      }
}
```

* 业务失败示例：
```javascript
{
      "code": -1111,
      "msg": "订单不存在",
      "data": null
}
```

* 仅code为0表示请求被正确处理，其它表示业务异常(具体解释在 [错误代码汇总.md](./错误代码汇总.md))
* `GET` 接口的参数必须在 `query string` 中携带
* `POST`, `PUT`, 和 `DELETE` 接口的参数必须在 `request body` 中携带
* 如果有 `request body`，content type 必须是 `application/x-www-form-urlencoded`
* 参数的顺序没有要求

# 访问限制
