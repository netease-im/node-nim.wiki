# Interface: QChatGetThreadMessagesResp

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatGetThreadMessagesResp

**`Interface`**

QChatGetThreadMessagesResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp#res_code)
- [meta\_info](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp#meta_info)
- [root\_message](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp#root_message)
- [messages](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp#messages)

## Properties

### res\_code

• **res\_code**: [`NIMResCode`](../wiki/qchat_def.public_def.NIMResCode)

操作结果, 参考NIMResCode

#### Defined in

[ts/qchat_def/message_def.ts:296](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/message_def.ts#L296)

___

### meta\_info

• **meta\_info**: [`NIMQChatThreadMessageMetaInfo`](../wiki/qchat_def.message_def.NIMQChatThreadMessageMetaInfo)

thread 消息元信息

#### Defined in

[ts/qchat_def/message_def.ts:298](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/message_def.ts#L298)

___

### root\_message

• **root\_message**: [`QChatMessage`](../wiki/qchat_def.message_def.QChatMessage)

消息体

#### Defined in

[ts/qchat_def/message_def.ts:300](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/message_def.ts#L300)

___

### messages

• **messages**: [`QChatMessage`](../wiki/qchat_def.message_def.QChatMessage)[]

消息列表

#### Defined in

[ts/qchat_def/message_def.ts:302](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/message_def.ts#L302)
