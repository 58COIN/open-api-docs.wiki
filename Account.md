## 接口列表

| 业务类型      | 请求方法                         | 请求类型   | 描述    |  
| ------------|:--------------------------------:| --------:| :-----:|
| 账户         | /v1/account/transfer/request    | POST     | 转账    |
| 账户         | /v1/account/assets/sites        | GET      | 资产查询 |

## 站点（账户）列表说明

| 账户id     | 账户名称     | 
| ----------|:----------:| 
|    1      | 币币账户    |        
|    3      | 充值提现账户 |       
|    6      | OTC账户    |       
|    7      | 数字合约账户 |     
|    10     | 抵押贷款账户 |
|    11     | USDT合约账户|
|    12     | 定期合约账户 |

## 转账接口

> POST /v1/account/transfer/request

### 参数:

| 参数名        | 类型  | 必填  | 说明 |
| ------------ |:------:| -----:| :-----:|
| currencyName    | String    | true  | 币种名称 |
| triggerSiteId         | int    | true  | 转出站点ID               |
| targetSiteId    | int | true | 转入站点ID             |
| amount    | string | true | 转账金额   |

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
| siteId       | int    | true  | 站点（账户）ID |

### 返回数据说明:
| 参数名        | 类型        | 说明    | 取值范围 |
| ------------ |:----------:| -------:| :-----:|
| id           | long       |  唯一标识   |  |
| userId       | long       |  用户ID  |   |
| currencyName   | String    | 币种名称   |  |
| available    | decimal | 可用金额  |  |
| hold         | decimal | 冻结金额  |  |
| status       | int    | 状态     | 0-正常,1-冻结 |
| createdDate  | long       | 创建时间  |  |
| modifyDate   | long       | 修改时间  |  |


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
            "status": 0,
            "createdDate": 1550462236000,
            "modifyDate": 1550462236000
        }
    ]
}
```