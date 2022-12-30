# Interface: QChatAreMentionedMeMessagesResp

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatAreMentionedMeMessagesResp

**`Interface`**

QChatAreMentionedMeMessagesResp

## Table of contents

### Properties

- [res\_code](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp#res_code)
- [result](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp#result)

## Properties

### res\_code

• `Optional` **res\_code**: `number`

操作结果, 参考NIMResCode

#### Defined in

ts/qchat_def/message_def.ts:382

___

### result

• `Optional` **result**: `Map`<`string`, `boolean`\>

消息是否 @ 当前用户列表, key: 消息 id, value: 是否 @ 当前用户

#### Defined in

ts/qchat_def/message_def.ts:384
