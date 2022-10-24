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

• `Optional` **message**: [`QChatMessage`](../wiki/qchat_def.message_def.QChatMessage)

要查询的 thread 依据完整消息体

#### Defined in

ts/qchat_def/message_def.ts:536

___

### from\_time

• `Optional` **from\_time**: `number`

查询开始时间

#### Defined in

ts/qchat_def/message_def.ts:538

___

### to\_time

• `Optional` **to\_time**: `number`

查询结束时间

#### Defined in

ts/qchat_def/message_def.ts:540

___

### exclude\_msg\_server\_id

• `Optional` **exclude\_msg\_server\_id**: `number`

排除的消息 ID

#### Defined in

ts/qchat_def/message_def.ts:542

___

### limit

• `Optional` **limit**: `number`

查询条数

#### Defined in

ts/qchat_def/message_def.ts:544

___

### reverse

• `Optional` **reverse**: `boolean`

是否倒序, false: 否, true: 是

#### Defined in

ts/qchat_def/message_def.ts:546
