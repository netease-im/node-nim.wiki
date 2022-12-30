# Interface: QChatServerInviteResp

[qchat_def/server_def](../wiki/qchat_def.server_def).QChatServerInviteResp

**`Interface`**

QChatServerInviteResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.server_def.QChatServerInviteResp#res_code)
- [request\_id](../wiki/qchat_def.server_def.QChatServerInviteResp#request_id)
- [expire\_time](../wiki/qchat_def.server_def.QChatServerInviteResp#expire_time)
- [fail\_map](../wiki/qchat_def.server_def.QChatServerInviteResp#fail_map)

## Properties

### res\_code

• `Optional` **res\_code**: `number`

操作结果, 参考NIMResCode

#### Defined in

ts/qchat_def/server_def.ts:66

___

### request\_id

• `Optional` **request\_id**: `number`

请求ID

#### Defined in

ts/qchat_def/server_def.ts:68

___

### expire\_time

• `Optional` **expire\_time**: `number`

请求失效时间戳

#### Defined in

ts/qchat_def/server_def.ts:70

___

### fail\_map

• `Optional` **fail\_map**: `Map`<`string`, [`NIMQChatServerInviteFailReason`](../wiki/qchat_def.public_def.NIMQChatServerInviteFailReason)\>

邀请失败的成员id和失败原因

#### Defined in

ts/qchat_def/server_def.ts:72
