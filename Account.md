## 接口列表

| 业务类型      | 请求方法                         | 请求类型   | 描述    |  需要鉴权    |  
| ------------|:--------------------------------:| --------:| :-----:| :-----:|
| 账户         | /v1/account/transfer/request    | POST     | 转账    | Y |
| 账户         | /v1/account/assets/sites        | GET      | 资产查询 | Y |

## 转账接口

> POST /v1/account/transfer/request

### 参数:

| 参数名        | 类型  | 必填  | 描述 |取值范围 |
| ------------ |:------:| -----:| :-----:|:-----:|
| currencyName    | String    | true  | 币种名称 |USDT等（参考 [币种信息](https://github.com/58COIN/open-api-docs/wiki/base-data#币种信息)） |
| triggerSiteId         | int    | true  | 转出站点ID               |参考 [站点信息](https://github.com/58COIN/open-api-docs/wiki/base-data#站点（账户）信息) |
| targetSiteId    | int | true | 转入站点ID             |参考 [站点信息](https://github.com/58COIN/open-api-docs/wiki/base-data#站点（账户）信息) |
| amount    | string | true | 转账金额   | |

### 返回结果:

```
{
    "code": 0,
    "message": "操作成功",
    "data": {}
}
```

## 账户资产查询接口

> GET /v1/account/assets/sites

### 参数:

| 参数名        | 类型    | 必填  | 描述          |
| ------------ |:------:| -----:| :-----------:|
| siteId       | int    | true  | 站点（账户）ID （参考 [站点信息](https://github.com/58COIN/open-api-docs/wiki/base-data#站点（账户）信息)）|

### 返回数据说明:
| 参数名        | 类型        | 描述    | 
| ------------ |:----------:| -------:| 
| id           | long       |  唯一标识   |
| userId       | long       |  用户ID  |
| currencyName   | String    | 币种名称   |
| available    | decimal | 可用金额  |
| hold         | decimal | 冻结金额  |
| status       | int    | 状态, 0-正常,1-冻结 |


### 返回结果:

```
{
    "code": 0,
    "message": null,
    "data":  [
        {
            "id": 7747,
            "userId": 20023617,
            "currencyName": "USDT",
            "available": 9983.836719666815,
            "hold": 0,
            "status": 0
        }
    ]
}
```