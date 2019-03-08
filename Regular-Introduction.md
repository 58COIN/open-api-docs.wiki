### 58COIN 为了帮助用户快速实现程序化交易推出了一套完整的API接口
# 接口地址

    基础访问地址 | 适用范围
    ------------ | ------------ 
    https://api.58coin.com | 全部开放接口
    
# 基本信息
* 所有时间、时间戳均为 UNIX 时间，单位为毫秒

# 请求信息
* `GET` 接口的参数必须在 `query string` 中携带
* `POST`, `PUT`, 和 `DELETE` 接口的参数必须在 `request body` 中携带
* 所有请求必须携带 content type
* 如果请求有 `request body`，content type 必须是 `application/x-www-form-urlencoded`
* 参数的顺序没有要求