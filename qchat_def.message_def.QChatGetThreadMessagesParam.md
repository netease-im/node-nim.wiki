# Interface: QChatGetThreadMessagesParam

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatGetThreadMessagesParam

**`Interface`**

QChatGetThreadMessagesParam

## Table of contents

### Properties

- [message](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam#message)
- [from\_time](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam#from_time)
- [to\_time](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam#to_time)
- [exclude\_msg\_server\_id](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam#exclude_msg_server_id)
- [limit](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam#limit)
- [reverse](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam#reverse)

## Properties

### message

• **message**: [`QChatMessage`](../wiki/qchat_def.message_def.QChatMessage)

要查询的 thread 依据完整消息体

#### Defined in

[ts/qchat_def/message_def.ts:512](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L512)

___

### from\_time

• **from\_time**: `number`

查询开始时间

#### Defined in

[ts/qchat_def/message_def.ts:514](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L514)

___

### to\_time

• **to\_time**: `number`

查询结束时间

#### Defined in

[ts/qchat_def/message_def.ts:516](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L516)

___

### exclude\_msg\_server\_id

• **exclude\_msg\_server\_id**: `number`

排除的消息 ID

#### Defined in

[ts/qchat_def/message_def.ts:518](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L518)

___

### limit

• **limit**: `number`

查询条数

#### Defined in

[ts/qchat_def/message_def.ts:520](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L520)

___

### reverse

• **reverse**: `boolean`

是否倒序, false: 否, true: 是

#### Defined in

[ts/qchat_def/message_def.ts:522](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L522)
