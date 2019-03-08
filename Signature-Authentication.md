# 接口鉴权
* 特定接口要求鉴权（参考具体接口说明）
* 用户可以在网页 `用户中心-我的API` 创建、删除 API-key (不要向其它人透露创建的两个秘钥，并建议隔段时间删除重建秘钥以确保安全)
* 目前不对 API-key 做具体的权限划分，API-key 拥有开放 API 之内的所有操作权限
* API-key 与 API-secret 的内容大小写敏感
* 如果接口需要鉴权 ，应当在HTTP头中以 `X-58COIN-APIKEY` 参数传递API-key
* 调用需要鉴权的接口时，除了接口本身所需的参数外，还需要在请求头中传递签名参数 `Signature`，
* 签名使用 `HMAC SHA256` 算法. API-key 所对应的 API-Secret 作为 `HMAC SHA256` 的密钥，其他所有参数作为 `HMAC SHA256` 的操作对象，得到的输出即为签名
* 签名大小写不敏感

# 时间同步
* 所有需要鉴权的接口均需要在请求头中传递 `Timestamp` 参数, 其值应当是请求发送时刻的 UNIX 时间戳（毫秒）
* 服务器收到请求时会判断请求中的时间戳，如果是 5000 毫秒之前发出的，则请求会被认为无效
* 另外，如果服务器计算得出客户端时间戳在服务器时间的‘未来’一秒以上，也会拒绝请求


# 签名细节
###一个需要签名的请求由以下几部分组成
* 访问密钥（AccessKeyId） 创建的 API-key
* 签名方法（SignatureMethod） 用户计算签名的基于哈希的协议，此处使用 HmacSHA256
* 签名版本（SignatureVersion） 签名协议的版本，此处使用2
* 时间戳（Timestamp） 发出请求时刻的 UNIX 时间戳（毫秒）
* 参数 每个接口都有自己的参数定义

###签名示例
> POST /v1/regular/order/place 的示例

以下演示 linux bash 环境下使用 echo openssl 和 curl 工具实现的一个调用接口下单的示例。API-key、API-secret仅供示范

| key | value | 
| ----- | :-----:|
| API-key | 089cf604-7b87-4b13-b806-eaadb67c8b70 |
| API-secret | CE5DB7F718510CF47D73AF75D3CDF3B6 |

| 参数 | 取值 | 
| ----- | :-----:|
| contractId | 2001 |
| type     | 2 |
| side | 1 |
| size | 1 |

#### 示例 1: 所有参数通过 query string 发送
* queryString: 

    ```
    contractId=2001&type=2&side=1&size=1
    ```

* 补全需要参与签名的参数并按照ASCII码的顺序对参数名进行排序：

    ```
AccessKeyId=089cf604-7b87-4b13-b806-eaadb67c8b70&SignatureMethod=HmacSHA256&SignatureVersion=2&Timestamp=1551084749915&contractId=2001&side=1&size=1&type=2
    ```

* HMAC SHA256 签名:

    ```
    [linux]$ echo -n "AccessKeyId=089cf604-7b87-4b13-b806-eaadb67c8b70&SignatureMethod=HmacSHA256&SignatureVersion=2&Timestamp=1551084749915&contractId=2001&side=1&size=1&type=2" | openssl dgst -sha256 -hmac "CE5DB7F718510CF47D73AF75D3CDF3B6"
    (stdin)=617cfbed0db129bc27feca8adedb829e5294f0c81ac3408067479fc4ecfd276b
    ```

* curl 调用

    ```
[linux]$ curl -H "X-58COIN-APIKEY:089cf604-7b87-4b13-b806-eaadb67c8b70" -H "Timestamp:1551084749915" -H "Signature:617cfbed0db129bc27feca8adedb829e5294f0c81ac3408067479fc4ecfd276b" -X POST 'https://api.58coin.com/v1/regular/order/place?contractId=2001&type=2&side=1&size=1'
    ```
    
#### 示例 2: 所有参数通过 query body 发送
* 前三步跟 [示例1](#示例-1:-所有参数通过-query-string-发送) 相同
* curl 调用

    ```
[linux]$ curl -H "X-58COIN-APIKEY:089cf604-7b87-4b13-b806-eaadb67c8b70" -H "Timestamp:1551084749915" -H "Signature:617cfbed0db129bc27feca8adedb829e5294f0c81ac3408067479fc4ecfd276b" -X POST 'https://api.58coin.com/v1/regular/order/place' -d 'contractId=2001&type=2&side=1&size=1'
    ```
