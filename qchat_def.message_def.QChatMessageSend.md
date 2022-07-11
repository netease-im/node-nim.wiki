# Interface: QChatMessageSend

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatMessageSend

**`Struct`**

QChatMessageSend 发送消息时指定的参数

## Table of contents

### Properties

- [server\_id](../wiki/qchat_def.message_def.QChatMessageSend#server_id)
- [channel\_id](../wiki/qchat_def.message_def.QChatMessageSend#channel_id)
- [msg\_type](../wiki/qchat_def.message_def.QChatMessageSend#msg_type)
- [msg\_body](../wiki/qchat_def.message_def.QChatMessageSend#msg_body)
- [msg\_attach](../wiki/qchat_def.message_def.QChatMessageSend#msg_attach)
- [msg\_ext](../wiki/qchat_def.message_def.QChatMessageSend#msg_ext)
- [msg\_id](../wiki/qchat_def.message_def.QChatMessageSend#msg_id)
- [resend\_flag](../wiki/qchat_def.message_def.QChatMessageSend#resend_flag)
- [mention\_all](../wiki/qchat_def.message_def.QChatMessageSend#mention_all)
- [mention\_accids](../wiki/qchat_def.message_def.QChatMessageSend#mention_accids)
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

• **server\_id**: `number`

必填，消息所属的server id

#### Defined in

[ts/qchat_def/message_def.ts:73](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L73)

___

### channel\_id

• **channel\_id**: `number`

必填，消息所属的channel id

#### Defined in

[ts/qchat_def/message_def.ts:75](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L75)

___

### msg\_type

• **msg\_type**: [`NIMQChatMsgType`](../wiki/qchat_def.public_def.NIMQChatMsgType)

必填，消息类型

#### Defined in

[ts/qchat_def/message_def.ts:77](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L77)

___

### msg\_body

• **msg\_body**: `string`

可选，消息内容

#### Defined in

[ts/qchat_def/message_def.ts:79](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L79)

___

### msg\_attach

• **msg\_attach**: `object`

可选，消息附件

#### Defined in

[ts/qchat_def/message_def.ts:81](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L81)

___

### msg\_ext

• **msg\_ext**: `string`

可选，消息扩展字段

#### Defined in

[ts/qchat_def/message_def.ts:83](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L83)

___

### msg\_id

• **msg\_id**: `string`

可选，消息重发时需要指定此参数

#### Defined in

[ts/qchat_def/message_def.ts:85](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L85)

___

### resend\_flag

• **resend\_flag**: `boolean`

必填，重发标记，false:不是重发，true:是重发

#### Defined in

[ts/qchat_def/message_def.ts:87](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L87)

___

### mention\_all

• **mention\_all**: `boolean`

可选，是否艾特所有人，false:否，true:是

#### Defined in

[ts/qchat_def/message_def.ts:89](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L89)

___

### mention\_accids

• **mention\_accids**: `string`[]

可选，被艾特的人的accid列表

#### Defined in

[ts/qchat_def/message_def.ts:91](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L91)

___

### history\_enable

• **history\_enable**: `boolean`

必填，该消息是否存储云端历史，0:不支持，1:支持

#### Defined in

[ts/qchat_def/message_def.ts:93](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L93)

___

### push\_payload

• **push\_payload**: `string`

可选，自定义的推送属性，限制json

#### Defined in

[ts/qchat_def/message_def.ts:95](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L95)

___

### push\_content

• **push\_content**: `string`

可选，自定义的推送内容

#### Defined in

[ts/qchat_def/message_def.ts:97](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L97)

___

### push\_enable

• **push\_enable**: `boolean`

可选，是否需要推送, false: 不需要, true: 需要, 默认 false

#### Defined in

[ts/qchat_def/message_def.ts:99](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L99)

___

### need\_badge

• **need\_badge**: `boolean`

可选，是否需要消息计数, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/message_def.ts:101](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L101)

___

### need\_push\_nick

• **need\_push\_nick**: `boolean`

可选，是否需要推送昵称, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/message_def.ts:103](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L103)

___

### route\_enable

• **route\_enable**: `boolean`

可选，是否需要抄送, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/message_def.ts:105](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L105)

___

### thread\_info

• **thread\_info**: [`QChatMessageThreadInfo`](../wiki/qchat_def.message_def.QChatMessageThreadInfo)

可选，thread 消息相关信息

#### Defined in

[ts/qchat_def/message_def.ts:107](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L107)

___

### anti\_spam\_info

• **anti\_spam\_info**: [`QChatMessageAntiSpamInfo`](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo)

可选，反垃圾信息

#### Defined in

[ts/qchat_def/message_def.ts:109](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L109)

___

### env

• **env**: `string`

可选，环境变量

#### Defined in

[ts/qchat_def/message_def.ts:111](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/qchat_def/message_def.ts#L111)
