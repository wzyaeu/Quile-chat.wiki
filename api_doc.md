# API文档
关于API的输入、返回等的一系列内容。
## 规定
**使用的请求方法**：`GET`、`POST`
## 系统
### 测试连通性 /api/
**介绍**：测试与服务器是否可以连接，亦可以检测是否为quile-chat服务器。  

**Body**：无需Body

**返回**：

| 位置 | 字段 | 说明 | 类型 | 成功返回 |
| --- | --- | --- | --- | --- |
| (root) | code | 状态码 | number | 200 |
| (root) | data | 返回数据 | string | chatapihost |
| (root) | msg | 信息 | string | [msgSC](resources/returnmsg) |

## 用户类 API
### 注册用户 /api/user/register/
**介绍**：注册新的用户。  

**Body**：

|  字段 | 说明 | 类型 | 必选 | 备注 |
|  --- | --- | --- | --- | --- |
|  user | 用户名 | string | 必选 | 仅能为a-z、A-Z、0-9的组合 |
|  name | 名称 | string | 可选 | 默认为user |
|  password | 密码 | string | 必选 |  |

