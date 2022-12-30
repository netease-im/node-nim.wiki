# Interface: QChatGetMentionedMeMessagesParam

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatGetMentionedMeMessagesParam

**`Interface`**

QChatGetMentionedMeMessagesParam

## Table of contents

### Properties

- [cb](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam#cb)
- [server\_id](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam#server_id)
- [channel\_id](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam#channel_id)
- [timestamp](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam#timestamp)
- [limit](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam#limit)
- [reverse](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam#reverse)

## Properties

### cb

• `Optional` **cb**: [`GetMentionedMeMessagesCallback`](../wiki/qchat_def.message_def#getmentionedmemessagescallback)

查询未读消息中 @ 当前用户的消息异步回调

#### Defined in

ts/qchat_def/message_def.ts:571

___

### server\_id

• `Optional` **server\_id**: `number`

服务器ID

#### Defined in

ts/qchat_def/message_def.ts:573

___

### channel\_id

• `Optional` **channel\_id**: `number`

频道ID

#### Defined in

ts/qchat_def/message_def.ts:575

___

### timestamp

• `Optional` **timestamp**: `number`

查询的起始时间位置, 0表示当前时间

#### Defined in

ts/qchat_def/message_def.ts:577

___

### limit

• `Optional` **limit**: `number`

查询条数, 0为使用默认值

#### Defined in

ts/qchat_def/message_def.ts:579

___

### reverse

• `Optional` **reverse**: `boolean`

是否倒序, false: 否, true: 是

#### Defined in

ts/qchat_def/message_def.ts:581
