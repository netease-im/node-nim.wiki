# Interface: QChatServerMarkReadResp

[qchat_def/server_def](../wiki/qchat_def.server_def).QChatServerMarkReadResp

**`Interface`**

QChatServerMarkReadResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.server_def.QChatServerMarkReadResp#res_code)
- [failed\_servers](../wiki/qchat_def.server_def.QChatServerMarkReadResp#failed_servers)
- [succeeded\_servers](../wiki/qchat_def.server_def.QChatServerMarkReadResp#succeeded_servers)
- [timestamp](../wiki/qchat_def.server_def.QChatServerMarkReadResp#timestamp)

## Properties

### res\_code

• `Optional` **res\_code**: `number`

操作结果, 参考NIMResCode

#### Defined in

ts/qchat_def/server_def.ts:126

___

### failed\_servers

• `Optional` **failed\_servers**: `number`[]

订阅失败列表

#### Defined in

ts/qchat_def/server_def.ts:128

___

### succeeded\_servers

• `Optional` **succeeded\_servers**: `number`[]

订阅成功列表

#### Defined in

ts/qchat_def/server_def.ts:130

___

### timestamp

• `Optional` **timestamp**: `number`

标记已读时间戳

#### Defined in

ts/qchat_def/server_def.ts:132
