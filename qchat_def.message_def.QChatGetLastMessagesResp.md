# Interface: QChatGetLastMessagesResp

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatGetLastMessagesResp

**`Interface`**

QChatGetLastMessagesResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.message_def.QChatGetLastMessagesResp#res_code)
- [messages](../wiki/qchat_def.message_def.QChatGetLastMessagesResp#messages)

## Properties

### res\_code

• **res\_code**: [`NIMResCode`](../wiki/qchat_def.public_def.NIMResCode)

操作结果, 参考NIMResCode

#### Defined in

[ts/qchat_def/message_def.ts:259](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L259)

___

### messages

• **messages**: `Map`<`number`, [`QChatMessage`](../wiki/qchat_def.message_def.QChatMessage)\>

消息列表, key为channel_id

#### Defined in

[ts/qchat_def/message_def.ts:261](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L261)
