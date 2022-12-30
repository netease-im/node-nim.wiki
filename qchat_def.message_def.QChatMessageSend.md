# Interface: QChatMessageSend

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatMessageSend

**`Interface`**

QChatMessageSend 发送消息时指定的参数

## Table of contents

### Properties

- [server\_id](../wiki/qchat_def.message_def.QChatMessageSend#server_id)
- [channel\_id](../wiki/qchat_def.message_def.QChatMessageSend#channel_id)
- [msg\_type](../wiki/qchat_def.message_def.QChatMessageSend#msg_type)
- [msg\_sub\_type](../wiki/qchat_def.message_def.QChatMessageSend#msg_sub_type)
- [msg\_body](../wiki/qchat_def.message_def.QChatMessageSend#msg_body)
- [msg\_attach](../wiki/qchat_def.message_def.QChatMessageSend#msg_attach)
- [msg\_ext](../wiki/qchat_def.message_def.QChatMessageSend#msg_ext)
- [msg\_id](../wiki/qchat_def.message_def.QChatMessageSend#msg_id)
- [resend\_flag](../wiki/qchat_def.message_def.QChatMessageSend#resend_flag)
- [mention\_all](../wiki/qchat_def.message_def.QChatMessageSend#mention_all)
- [mention\_accids](../wiki/qchat_def.message_def.QChatMessageSend#mention_accids)
- [mention\_role\_ids](../wiki/qchat_def.message_def.QChatMessageSend#mention_role_ids)
- [history\_enable](../wiki/qchat_def.message_def.QChatMessageSend#history_enable)
- [push\_payload](../wiki/qchat_def.message_def.QChatMessageSend#push_payload)
- [push\_content](../wiki/qchat_def.message_def.QChatMessageSend#push_content)
- [push\_enable](../wiki/qchat_def.message_def.QChatMessageSend#push_enable)
- [need\_badge](../wiki/qchat_def.message_def.QChatMessageSend#need_badge)
- [need\_push\_nick](../wiki/qchat_def.message_def.QChatMessageSend#need_push_nick)
- [route\_enable](../wiki/qchat_def.message_def.QChatMessageSend#route_enable)
- [thread\_info](../wiki/qchat_def.message_def.QChatMessageSend#thread_info)
- [anti\_spam\_info](../wiki/qchat_def.message_def.QChatMessageSend#anti_spam_info)
- [env](../wiki/qchat_def.message_def.QChatMessageSend#env)

## Properties

### server\_id

• `Optional` **server\_id**: `number`

必填，消息所属的server id

#### Defined in

ts/qchat_def/message_def.ts:76

___

### channel\_id

• `Optional` **channel\_id**: `number`

必填，消息所属的channel id

#### Defined in

ts/qchat_def/message_def.ts:78

___

### msg\_type

• `Optional` **msg\_type**: [`NIMQChatMsgType`](../wiki/qchat_def.public_def.NIMQChatMsgType)

必填，消息类型

#### Defined in

ts/qchat_def/message_def.ts:80

___

### msg\_sub\_type

• `Optional` **msg\_sub\_type**: `number`

可选，消息子类型

#### Defined in

ts/qchat_def/message_def.ts:82

___

### msg\_body

• `Optional` **msg\_body**: `string`

可选，消息内容

#### Defined in

ts/qchat_def/message_def.ts:84

___

### msg\_attach

• `Optional` **msg\_attach**: `object`

可选，消息附件

#### Defined in

ts/qchat_def/message_def.ts:86

___

### msg\_ext

• `Optional` **msg\_ext**: `string`

可选，消息扩展字段

#### Defined in

ts/qchat_def/message_def.ts:88

___

### msg\_id

• `Optional` **msg\_id**: `string`

可选，消息重发时需要指定此参数

#### Defined in

ts/qchat_def/message_def.ts:90

___

### resend\_flag

• `Optional` **resend\_flag**: `boolean`

必填，重发标记，false:不是重发，true:是重发

#### Defined in

ts/qchat_def/message_def.ts:92

___

### mention\_all

• `Optional` **mention\_all**: `boolean`

可选，是否艾特所有人，false:否，true:是

#### Defined in

ts/qchat_def/message_def.ts:94

___

### mention\_accids

• `Optional` **mention\_accids**: `string`[]

可选，被艾特的人的accid列表

#### Defined in

ts/qchat_def/message_def.ts:96

___

### mention\_role\_ids

• `Optional` **mention\_role\_ids**: `number`[]

可选，被艾特的人的身份组id列表

#### Defined in

ts/qchat_def/message_def.ts:98

___

### history\_enable

• `Optional` **history\_enable**: `boolean`

必填，该消息是否存储云端历史，0:不支持，1:支持

#### Defined in

ts/qchat_def/message_def.ts:100

___

### push\_payload

• `Optional` **push\_payload**: `string`

可选，自定义的推送属性，限制json

#### Defined in

ts/qchat_def/message_def.ts:102

___

### push\_content

• `Optional` **push\_content**: `string`

可选，自定义的推送内容

#### Defined in

ts/qchat_def/message_def.ts:104

___

### push\_enable

• `Optional` **push\_enable**: `boolean`

可选，是否需要推送, false: 不需要, true: 需要, 默认 false

#### Defined in

ts/qchat_def/message_def.ts:106

___

### need\_badge

• `Optional` **need\_badge**: `boolean`

可选，是否需要消息计数, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/message_def.ts:108

___

### need\_push\_nick

• `Optional` **need\_push\_nick**: `boolean`

可选，是否需要推送昵称, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/message_def.ts:110

___

### route\_enable

• `Optional` **route\_enable**: `boolean`

可选，是否需要抄送, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/message_def.ts:112

___

### thread\_info

• `Optional` **thread\_info**: [`QChatMessageThreadInfo`](../wiki/qchat_def.message_def.QChatMessageThreadInfo)

可选，thread 消息相关信息

#### Defined in

ts/qchat_def/message_def.ts:114

___

### anti\_spam\_info

• `Optional` **anti\_spam\_info**: [`QChatMessageAntiSpamInfo`](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo)

可选，反垃圾信息

#### Defined in

ts/qchat_def/message_def.ts:116

___

### env

• `Optional` **env**: `string`

可选，环境变量

#### Defined in

ts/qchat_def/message_def.ts:118
