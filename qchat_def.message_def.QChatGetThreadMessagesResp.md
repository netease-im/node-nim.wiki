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

• `Optional` **res\_code**: [`NIMResCode`](../wiki/qchat_def.public_def.NIMResCode)

操作结果, 参考NIMResCode

#### Defined in

ts/qchat_def/message_def.ts:307

___

### meta\_info

• `Optional` **meta\_info**: [`NIMQChatThreadMessageMetaInfo`](../wiki/qchat_def.message_def.NIMQChatThreadMessageMetaInfo)

thread 消息元信息

#### Defined in

ts/qchat_def/message_def.ts:309

___

### root\_message

• `Optional` **root\_message**: [`QChatMessage`](../wiki/qchat_def.message_def.QChatMessage)

消息体

#### Defined in

ts/qchat_def/message_def.ts:311

___

### messages

• `Optional` **messages**: [`QChatMessage`](../wiki/qchat_def.message_def.QChatMessage)[]

消息列表

#### Defined in

ts/qchat_def/message_def.ts:313
