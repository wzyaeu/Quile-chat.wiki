# API 文档

关于 API 的输入、返回等的一系列内容。

## 规定

**使用的请求方法**：`GET`、`POST`

## 系统类 API

### 测试连通性

**路径**：/api/

**介绍**：测试与服务器是否可以连接，亦可以检测是否为 quile-chat 服务器。

**Body**：无需 Body

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | String | chatapihost              |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

## 用户类 API

### 注册用户

**路径**：/api/user/register/

**介绍**：注册新的用户。

**Body**：

| 字段     | 说明   | 类型   | 必选 | 备注                        |
| -------- | ------ | ------ | ---- | --------------------------- |
| user     | 用户名 | String | 必选 | 仅能为 a-z、A-Z、0-9 的组合 |
| name     | 名称   | String | 可选 | 默认为 user                 |
| password | 密码   | String | 必选 |                             |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | None   | None                     |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

### 登录用户

**路径**：/api/user/login/

**介绍**：登录用户，获取 token。

**Body**：

| 字段     | 说明       | 类型   | 必选 | 备注                        |
| -------- | ---------- | ------ | ---- | --------------------------- |
| user     | 用户名     | String | 必选 | 仅能为 a-z、A-Z、0-9 的组合 |
| name     | 名称       | String | 可选 | 默认为 user                 |
| password | 密码       | String | 必选 |                             |
| otp      | OTP 验证码 | String | 可选 |                             |

**返回**：

| 位置   | 字段  | 说明       | 类型   | 成功返回                 |
| ------ | ----- | ---------- | ------ | ------------------------ |
| (root) | code  | 状态码     | Number | 200                      |
| (root) | data  | 返回数据   | object | Object                   |
| data   | token | 当前 token | String | -                        |
| (root) | msg   | 信息       | String | [msgSC](resources#msgSC) |

### 用户信息

**路径**：/api/user/info/

**介绍**：获取用户信息，可在聊天中根据用户名获取用户信息

**Body**：

| 字段 | 说明   | 类型   | 必选 | 备注 |
| ---- | ------ | ------ | ---- | ---- |
| user | 用户名 | String | 必选 |      |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | object | Object                   |
| data   | user | 用户名   | String | -                        |
| data   | name | 名称     | String | -                        |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

### 已加入聊天信息

**路径**：/api/user/joinchat/

**介绍**：获取用户已加入聊天的信息

**Body**：

| 字段  | 说明       | 类型   | 必选 | 备注 |
| ----- | ---------- | ------ | ---- | ---- |
| token | 用户 token | String | 必选 |      |

**返回**：

| 位置      | 字段 | 说明     | 类型   | 成功返回                 |
| --------- | ---- | -------- | ------ | ------------------------ |
| (root)    | code | 状态码   | Number | 200                      |
| (root)    | data | 返回数据 | array  | Array                    |
| data[Any] | id   | 聊天 id  | String | -                        |
| data[Any] | name | 聊天名称 | String | -                        |
| (root)    | msg  | 信息     | String | [msgSC](resources#msgSC) |

### 刷新令牌

**路径**：/api/user/refreshtoken/

**介绍**：刷新用户令牌

**Body**：

| 字段  | 说明       | 类型   | 必选 | 备注 |
| ----- | ---------- | ------ | ---- | ---- |
| token | 用户 token | String | 必选 |      |

**返回**：

| 位置   | 字段  | 说明     | 类型   | 成功返回                 |
| ------ | ----- | -------- | ------ | ------------------------ |
| (root) | code  | 状态码   | Number | 200                      |
| (root) | data  | 返回数据 | object | Object                   |
| data   | token | 新 token | String | -                        |
| (root) | msg   | 信息     | String | [msgSC](resources#msgSC) |

### 生成 otp 密钥

**路径**：/api/user/otp/generated

**介绍**：生成用户的 otp 密钥

**Body**：

| 字段  | 说明       | 类型   | 必选 | 备注                                              |
| ----- | ---------- | ------ | ---- | ------------------------------------------------- |
| token | 用户 token | String | 必选 |                                                   |
| img   | 输出二维码 | bool   | 可选 | 为 dataurl 形式，输入`true`则返回，其余则不返回。 |

**返回**：

| 位置   | 字段 | 说明                                               | 类型   | 成功返回                 |
| ------ | ---- | -------------------------------------------------- | ------ | ------------------------ |
| (root) | code | 状态码                                             | Number | 200                      |
| (root) | data | 返回数据                                           | object | Object                   |
| data   | key  | otpkey 为 TOTP 密钥，`interval`=`30`、`digits`=`6` | String | -                        |
| (root) | msg  | 信息                                               | String | [msgSC](resources#msgSC) |

### 验证 otp 密钥

**路径**：/api/user/otp/generated

**介绍**：验证上一接口的 otp 密钥，成为这个用户的 otp 密钥

**Body**：

| 字段    | 说明             | 类型   | 必选 | 备注     |
| ------- | ---------------- | ------ | ---- | -------- |
| token   | 用户 token       | String | 必选 |          |
| otpcode | 密钥当前的验证码 | Number | 必选 | 6 位数字 |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | None   | None                     |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

### 清除 otp 密钥

**路径**：/api/user/otp/clear

**介绍**：清除用户的 otp 密钥

**Body**：

| 字段   | 说明            | 类型   | 必选 | 备注 |
| ------ | --------------- | ------ | ---- | ---- |
| token  | 用户 token      | String | 必选 |      |
| otpkey | 用户的 otp 密钥 | String | 必选 |      |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | None   | None                     |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

## 聊天类 API

### 添加聊天

**路径**：/api/chat/add

**介绍**：添加新的聊天，添加后默认成为房间的[房主](resources#房主)

**Body**：

| 字段     | 说明       | 类型   | 必选 | 备注 |
| -------- | ---------- | ------ | ---- | ---- |
| token    | 用户 token | String | 必选 |      |
| name     | 聊天名     | String | 必选 |      |
| password | 聊天密码   | String | 可选 |      |

**返回**：

| 位置   | 字段   | 说明     | 类型   | 成功返回                 |
| ------ | ------ | -------- | ------ | ------------------------ |
| (root) | code   | 状态码   | Number | 200                      |
| (root) | data   | 返回数据 | Object | Object                   |
| data   | chatid | 聊天编号 | String | -                        |
| (root) | msg    | 信息     | String | [msgSC](resources#msgSC) |

### 加入聊天

**路径**：/api/chat/join

**介绍**：加入到聊天内，加入后默认成为房间的[访客](resources#访客)

**Body**：

| 字段     | 说明       | 类型   | 必选 | 备注 |
| -------- | ---------- | ------ | ---- | ---- |
| token    | 用户 token | String | 必选 |      |
| chatid   | 聊天编号   | String | 必选 |      |
| password | 聊天密码   | String | 可选 |      |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | None   | None                     |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

### 用户列表

**路径**：/api/chat/{chatid}/user/list

**介绍**：房间内的用户列表

**路径参数**：

| 字段   | 说明 | 类型   | 必选 | 备注 |
| ------ | ---- | ------ | ---- | ---- |
| chatid | 聊天 | String | 必选 |

**Body**：

| 字段  | 说明       | 类型   | 必选 | 备注 |
| ----- | ---------- | ------ | ---- | ---- |
| token | 用户 token | String | 必选 |      |

**返回**：

| 位置      | 字段     | 说明                                     | 类型   | 成功返回                 |
| --------- | -------- | ---------------------------------------- | ------ | ------------------------ |
| (root)    | code     | 状态码                                   | Number | 200                      |
| (root)    | data     | 用户列表                                 | Object | Object                   |
| data[Any] | user     | 用户编号                                 | String | -                        |
| data[Any] | level    | 用户等级，详情可见[资料](resources#等级) | String | -                        |
| data[Any] | jointime | 用户加入时间                             | Number | -                        |
| (root)    | msg      | 信息                                     | String | [msgSC](resources#msgSC) |

### 发送聊天消息

**路径**：/api/chat/{chatid}/chat/send

**介绍**：房间内发送聊天消息

**路径参数**：

| 字段   | 说明 | 类型   | 必选 | 备注 |
| ------ | ---- | ------ | ---- | ---- |
| chatid | 聊天 | String | 必选 |

**Body**：

| 字段     | 说明             | 类型                                        | 必选                   | 备注                                              |
| -------- | ---------------- | ------------------------------------------- | ---------------------- | ------------------------------------------------- |
| token    | 用户 token       | String                                      | 必选                   |                                                   |
| type     | 消息类型         | Number                                      | 必选                   | `0`为`普通消息`，`1`为`引用消息`，`2`为`文件消息` |
| message  | 消息             | String                                      | `type`=`0`或`1` 时必选 |                                                   |
| citation | 引用消息的用户名 | `type`=`1` 时必选 String                    |                        |                                                   |
| file     | 文件数据         | `type`=`2` 时必选，使用`wb`模式读取。String |                        |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | None   | None                     |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

### 获取聊天消息

**路径**：/api/chat/{chatid}/chat/get

**介绍**：获取聊天信息

**路径参数**：

| 字段   | 说明 | 类型   | 必选 | 备注 |
| ------ | ---- | ------ | ---- | ---- |
| chatid | 聊天 | String | 必选 |

**Body**：

| 字段      | 说明               | 类型   | 必选 | 备注                   |
| --------- | ------------------ | ------ | ---- | ---------------------- |
| token     | 用户 token         | String | 必选 |                        |
| starttime | 获取消息最久的时间 | Number | 必选 | 超过加入时间的消息无效 |
| overtime  | 获取消息最早的时间 | Number | 必选 |                        |

**返回**：

| 位置      | 字段    | 说明                                                                  | 类型   | 成功返回                 |
| --------- | ------- | --------------------------------------------------------------------- | ------ | ------------------------ |
| (root)    | code    | 状态码                                                                | Number | 200                      |
| (root)    | data    | 消息列表                                                              | Object | Object                   |
| data[Any] | type    | 消息类型，`0`为普通消息、`1`为引用消息、`2`为文件消息、`-1`为提示消息 | String | -                        |
| data[Any] | id      | 消息编号                                                              | String | -                        |
| data[Any] | sender  | 发送者编号                                                            | String | -                        |
| data[Any] | time    | 发送时间                                                              | Number | -                        |
| data[Any] | content | 消息内容间                                                            | Number | -                        |
| (root)    | msg     | 信息                                                                  | String | [msgSC](resources#msgSC) |

**`type`为 0 时的返回**：

| 位置                | 字段 | 说明     | 类型   | 成功返回 |
| ------------------- | ---- | -------- | ------ | -------- |
| data[Any] - content | text | 消息内容 | String | -        |

**`type`为 1 时的返回**：

| 位置                | 字段     | 说明             | 类型   | 成功返回 |
| ------------------- | -------- | ---------------- | ------ | -------- |
| data[Any] - content | text     | 消息内容         | String | -        |
| data[Any] - content | citation | 引用消息的用户名 | String | -        |

**`type`为 2 时的返回**：

| 位置                | 字段   | 说明     | 类型   | 成功返回 |
| ------------------- | ------ | -------- | ------ | -------- |
| data[Any] - content | fileid | 文件编号 | String | -        |
| data[Any] - content | name   | 文件名称 | String | -        |

**`type`为 -1 时的返回**：

| 位置                | 字段    | 说明         | 类型   | 成功返回 |
| ------------------- | ------- | ------------ | ------ | -------- |
| data[Any] - content | tiptype | 提示消息编号 | String | -        |

**`tiptype`为 join 时的返回**：

| 位置                | 字段 | 说明                   | 类型   | 成功返回 |
| ------------------- | ---- | ---------------------- | ------ | -------- |
| data[Any] - content | user | 加入房间的用户的用户名 | String | -        |

**`tiptype`为 retract 时的返回**：

| 位置                | 字段 | 说明                   | 类型   | 成功返回 |
| ------------------- | ---- | ---------------------- | ------ | -------- |
| data[Any] - content | user | 撤回消息的用户的用户名 | String | -        |

**`tiptype`为 levelset 时的返回**：

| 位置                | 字段     | 说明                     | 类型   | 成功返回 |
| ------------------- | -------- | ------------------------ | ------ | -------- |
| data[Any] - content | user     | 设置等级的用户的用户名   | String | -        |
| data[Any] - content | reactive | 被设置等级的用户的用户名 | String | -        |

### 获取文件

**路径**：/api/chat/{chatid}/chat/getfile

**介绍**：获取文件

**路径参数**：

| 字段   | 说明 | 类型   | 必选 | 备注 |
| ------ | ---- | ------ | ---- | ---- |
| chatid | 聊天 | String | 必选 |

**Body**：

| 字段   | 说明       | 类型   | 必选 | 备注 |
| ------ | ---------- | ------ | ---- | ---- |
| token  | 用户 token | String | 必选 |      |
| fileid | 文件 id    | String | 必选 |      |

**返回**：文件数据(`rb`方式读取)

### 撤销聊天消息

**路径**：/api/chat/{chatid}/chat/retract

**介绍**：撤销自己的聊天信息

**路径参数**：

| 字段   | 说明 | 类型   | 必选 | 备注 |
| ------ | ---- | ------ | ---- | ---- |
| chatid | 聊天 | String | 必选 |

**Body**：

| 字段  | 说明         | 类型   | 必选 | 备注 |
| ----- | ------------ | ------ | ---- | ---- |
| token | 用户 token   | String | 必选 |      |
| msgid | 聊天消息编号 | String | 必选 |      |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | None   | None                     |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |

### 修改等级

**路径**：/api/chat/{chatid}/level/set

**介绍**：修改其他人的等级，只有[管理](resources#管理)及更高等级可修改，不可以修改自己的等级，低等级不能修改高等级，不能修改[房主](resources#房主)的等级。

**路径参数**：

| 字段   | 说明 | 类型   | 必选 | 备注 |
| ------ | ---- | ------ | ---- | ---- |
| chatid | 聊天 | String | 必选 |      |

**Body**：

| 字段  | 说明                     | 类型   | 必选 | 备注                                      |
| ----- | ------------------------ | ------ | ---- | ----------------------------------------- |
| token | 用户 token               | String | 必选 |                                           |
| user  | 被修改等级的用户的用户名 | String | 必选 |                                           |
| level | 目标等级                 | String | 必选 | 可为[所有等级](resources#等级)的名称/数值 |

**返回**：

| 位置   | 字段 | 说明     | 类型   | 成功返回                 |
| ------ | ---- | -------- | ------ | ------------------------ |
| (root) | code | 状态码   | Number | 200                      |
| (root) | data | 返回数据 | None   | None                     |
| (root) | msg  | 信息     | String | [msgSC](resources#msgSC) |
