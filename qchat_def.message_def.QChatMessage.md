# Interface: QChatMessage

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatMessage

**`Interface`**

QChatMessage 接收到的完整消息体

## Table of contents

### Properties

- [server\_id](../wiki/qchat_def.message_def.QChatMessage#server_id)
- [channel\_id](../wiki/qchat_def.message_def.QChatMessage#channel_id)
- [msg\_type](../wiki/qchat_def.message_def.QChatMessage#msg_type)
- [msg\_body](../wiki/qchat_def.message_def.QChatMessage#msg_body)
- [msg\_attach](../wiki/qchat_def.message_def.QChatMessage#msg_attach)
- [msg\_ext](../wiki/qchat_def.message_def.QChatMessage#msg_ext)
- [msg\_id](../wiki/qchat_def.message_def.QChatMessage#msg_id)
- [resend\_flag](../wiki/qchat_def.message_def.QChatMessage#resend_flag)
- [mention\_all](../wiki/qchat_def.message_def.QChatMessage#mention_all)
- [mention\_accids](../wiki/qchat_def.message_def.QChatMessage#mention_accids)
- [history\_enable](../wiki/qchat_def.message_def.QChatMessage#history_enable)
- [push\_payload](../wiki/qchat_def.message_def.QChatMessage#push_payload)
- [push\_content](../wiki/qchat_def.message_def.QChatMessage#push_content)
- [push\_enable](../wiki/qchat_def.message_def.QChatMessage#push_enable)
- [need\_badge](../wiki/qchat_def.message_def.QChatMessage#need_badge)
- [need\_push\_nick](../wiki/qchat_def.message_def.QChatMessage#need_push_nick)
- [route\_enable](../wiki/qchat_def.message_def.QChatMessage#route_enable)
- [thread\_info](../wiki/qchat_def.message_def.QChatMessage#thread_info)
- [anti\_spam\_info](../wiki/qchat_def.message_def.QChatMessage#anti_spam_info)
- [env](../wiki/qchat_def.message_def.QChatMessage#env)
- [status](../wiki/qchat_def.message_def.QChatMessage#status)
- [msg\_server\_id](../wiki/qchat_def.message_def.QChatMessage#msg_server_id)
- [from\_accid](../wiki/qchat_def.message_def.QChatMessage#from_accid)
- [from\_client\_type](../wiki/qchat_def.message_def.QChatMessage#from_client_type)
- [from\_device\_id](../wiki/qchat_def.message_def.QChatMessage#from_device_id)
- [from\_nick](../wiki/qchat_def.message_def.QChatMessage#from_nick)
- [timestamp](../wiki/qchat_def.message_def.QChatMessage#timestamp)
- [update\_timestamp](../wiki/qchat_def.message_def.QChatMessage#update_timestamp)
- [notify\_reason](../wiki/qchat_def.message_def.QChatMessage#notify_reason)
- [is\_anti\_spamed](../wiki/qchat_def.message_def.QChatMessage#is_anti_spamed)
- [anti\_spam\_result](../wiki/qchat_def.message_def.QChatMessage#anti_spam_result)
- [callback\_ext](../wiki/qchat_def.message_def.QChatMessage#callback_ext)
- [update\_content](../wiki/qchat_def.message_def.QChatMessage#update_content)
- [update\_ope\_info](../wiki/qchat_def.message_def.QChatMessage#update_ope_info)

## Properties

### server\_id

• **server\_id**: `number`

必填，消息所属的server id

#### Defined in

[ts/qchat_def/message_def.ts:143](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L143)

___

### channel\_id

• **channel\_id**: `number`

必填，消息所属的channel id

#### Defined in

[ts/qchat_def/message_def.ts:145](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L145)

___

### msg\_type

• **msg\_type**: [`NIMQChatMsgType`](../wiki/qchat_def.public_def.NIMQChatMsgType)

必填，消息类型

#### Defined in

[ts/qchat_def/message_def.ts:147](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L147)

___

### msg\_body

• **msg\_body**: `string`

可选，消息内容

#### Defined in

[ts/qchat_def/message_def.ts:149](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L149)

___

### msg\_attach

• **msg\_attach**: `object`

可选，消息附件

#### Defined in

[ts/qchat_def/message_def.ts:151](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L151)

___

### msg\_ext

• **msg\_ext**: `string`

可选，消息扩展字段

#### Defined in

[ts/qchat_def/message_def.ts:153](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L153)

___

### msg\_id

• **msg\_id**: `string`

可选，消息重发时需要指定此参数

#### Defined in

[ts/qchat_def/message_def.ts:155](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L155)

___

### resend\_flag

• **resend\_flag**: `boolean`

必填，重发标记，false:不是重发，true:是重发

#### Defined in

[ts/qchat_def/message_def.ts:157](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L157)

___

### mention\_all

• **mention\_all**: `boolean`

可选，是否艾特所有人，false:否，true:是

#### Defined in

[ts/qchat_def/message_def.ts:159](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L159)

___

### mention\_accids

• **mention\_accids**: `string`[]

可选，被艾特的人的accid列表

#### Defined in

[ts/qchat_def/message_def.ts:161](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L161)

___

### history\_enable

• **history\_enable**: `boolean`

必填，该消息是否存储云端历史，0:不支持，1:支持

#### Defined in

[ts/qchat_def/message_def.ts:163](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L163)

___

### push\_payload

• **push\_payload**: `string`

可选，自定义的推送属性，限制json

#### Defined in

[ts/qchat_def/message_def.ts:165](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L165)

___

### push\_content

• **push\_content**: `string`

可选，自定义的推送内容

#### Defined in

[ts/qchat_def/message_def.ts:167](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L167)

___

### push\_enable

• **push\_enable**: `boolean`

可选，是否需要推送, false: 不需要, true: 需要, 默认 false

#### Defined in

[ts/qchat_def/message_def.ts:169](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L169)

___

### need\_badge

• **need\_badge**: `boolean`

可选，是否需要消息计数, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/message_def.ts:171](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L171)

___

### need\_push\_nick

• **need\_push\_nick**: `boolean`

可选，是否需要推送昵称, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/message_def.ts:173](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L173)

___

### route\_enable

• **route\_enable**: `boolean`

可选，是否需要抄送, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/message_def.ts:175](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L175)

___

### thread\_info

• **thread\_info**: [`QChatMessageThreadInfo`](../wiki/qchat_def.message_def.QChatMessageThreadInfo)

可选，thread 消息相关信息

#### Defined in

[ts/qchat_def/message_def.ts:177](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L177)

___

### anti\_spam\_info

• **anti\_spam\_info**: [`QChatMessageAntiSpamInfo`](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo)

可选，反垃圾信息

#### Defined in

[ts/qchat_def/message_def.ts:179](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L179)

___

### env

• **env**: `string`

可选，环境变量

#### Defined in

[ts/qchat_def/message_def.ts:181](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L181)

___

### status

• **status**: [`NIMQChatMessageStatus`](../wiki/qchat_def.public_def.NIMQChatMessageStatus)

消息状态

#### Defined in

[ts/qchat_def/message_def.ts:184](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L184)

___

### msg\_server\_id

• **msg\_server\_id**: `number`

更新消息时必填，消息服务器端id

#### Defined in

[ts/qchat_def/message_def.ts:186](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L186)

___

### from\_accid

• **from\_accid**: `string`

消息发送者的accid

#### Defined in

[ts/qchat_def/message_def.ts:188](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L188)

___

### from\_client\_type

• **from\_client\_type**: `number`

消息发送者的客户端类型

#### Defined in

[ts/qchat_def/message_def.ts:190](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L190)

___

### from\_device\_id

• **from\_device\_id**: `string`

消息发送者的设备id

#### Defined in

[ts/qchat_def/message_def.ts:192](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L192)

___

### from\_nick

• **from\_nick**: `string`

消息发送者的昵称

#### Defined in

[ts/qchat_def/message_def.ts:194](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L194)

___

### timestamp

• **timestamp**: `number`

更新消息时必填，消息创建的时间戳，以服务器返回信息为准

#### Defined in

[ts/qchat_def/message_def.ts:196](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L196)

___

### update\_timestamp

• **update\_timestamp**: `number`

消息更新时间戳

#### Defined in

[ts/qchat_def/message_def.ts:198](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L198)

___

### notify\_reason

• **notify\_reason**: [`NIMQChatMessageNotifyReason`](../wiki/qchat_def.public_def.NIMQChatMessageNotifyReason)

消息下发原因

#### Defined in

[ts/qchat_def/message_def.ts:200](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L200)

___

### is\_anti\_spamed

• **is\_anti\_spamed**: `boolean`

是否被反垃圾

#### Defined in

[ts/qchat_def/message_def.ts:202](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L202)

___

### anti\_spam\_result

• **anti\_spam\_result**: `string`

反垃圾结果

#### Defined in

[ts/qchat_def/message_def.ts:204](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L204)

___

### callback\_ext

• **callback\_ext**: `string`

可选，第三方回调扩展字段

#### Defined in

[ts/qchat_def/message_def.ts:206](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L206)

___

### update\_content

• **update\_content**: [`QChatMessageUpdateContent`](../wiki/qchat_def.message_def.QChatMessageUpdateContent)

上次消息变更内容

#### Defined in

[ts/qchat_def/message_def.ts:208](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L208)

___

### update\_ope\_info

• **update\_ope\_info**: [`QChatMessageUpdateOpeInfo`](../wiki/qchat_def.message_def.QChatMessageUpdateOpeInfo)

上次消息变更操作信息

#### Defined in

[ts/qchat_def/message_def.ts:210](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/message_def.ts#L210)
