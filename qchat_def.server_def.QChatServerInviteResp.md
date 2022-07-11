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

• **res\_code**: `number`

操作结果, 参考NIMResCode

#### Defined in

[ts/qchat_def/server_def.ts:50](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L50)

___

### request\_id

• **request\_id**: `number`

请求ID

#### Defined in

[ts/qchat_def/server_def.ts:52](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L52)

___

### expire\_time

• **expire\_time**: `number`

请求失效时间戳

#### Defined in

[ts/qchat_def/server_def.ts:54](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L54)

___

### fail\_map

• **fail\_map**: `Map`<`string`, [`NIMQChatServerInviteFailReason`](../wiki/qchat_def.public_def.NIMQChatServerInviteFailReason)\>

邀请失败的成员id和失败原因

#### Defined in

[ts/qchat_def/server_def.ts:56](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/server_def.ts#L56)
