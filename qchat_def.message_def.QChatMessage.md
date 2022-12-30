# Interface: QChatMessage

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatMessage

**`Interface`**

QChatMessage 接收到的完整消息体

## Table of contents

### Properties

- [server\_id](../wiki/qchat_def.message_def.QChatMessage#server_id)
- [channel\_id](../wiki/qchat_def.message_def.QChatMessage#channel_id)
- [msg\_type](../wiki/qchat_def.message_def.QChatMessage#msg_type)
- [msg\_sub\_type](../wiki/qchat_def.message_def.QChatMessage#msg_sub_type)
- [msg\_body](../wiki/qchat_def.message_def.QChatMessage#msg_body)
- [msg\_attach](../wiki/qchat_def.message_def.QChatMessage#msg_attach)
- [msg\_ext](../wiki/qchat_def.message_def.QChatMessage#msg_ext)
- [msg\_id](../wiki/qchat_def.message_def.QChatMessage#msg_id)
- [resend\_flag](../wiki/qchat_def.message_def.QChatMessage#resend_flag)
- [mention\_all](../wiki/qchat_def.message_def.QChatMessage#mention_all)
- [mention\_accids](../wiki/qchat_def.message_def.QChatMessage#mention_accids)
- [mention\_role\_ids](../wiki/qchat_def.message_def.QChatMessage#mention_role_ids)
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

• `Optional` **server\_id**: `number`

必填，消息所属的server id

#### Defined in

ts/qchat_def/message_def.ts:150

___

### channel\_id

• `Optional` **channel\_id**: `number`

必填，消息所属的channel id

#### Defined in

ts/qchat_def/message_def.ts:152

___

### msg\_type

• `Optional` **msg\_type**: [`NIMQChatMsgType`](../wiki/qchat_def.public_def.NIMQChatMsgType)

必填，消息类型

#### Defined in

ts/qchat_def/message_def.ts:154

___

### msg\_sub\_type

• `Optional` **msg\_sub\_type**: `number`

可选，消息子类型

#### Defined in

ts/qchat_def/message_def.ts:156

___

### msg\_body

• `Optional` **msg\_body**: `string`

可选，消息内容

#### Defined in

ts/qchat_def/message_def.ts:158

___

### msg\_attach

• `Optional` **msg\_attach**: `object`

可选，消息附件

#### Defined in

ts/qchat_def/message_def.ts:160

___

### msg\_ext

• `Optional` **msg\_ext**: `string`

可选，消息扩展字段

#### Defined in

ts/qchat_def/message_def.ts:162

___

### msg\_id

• `Optional` **msg\_id**: `string`

可选，消息重发时需要指定此参数

#### Defined in

ts/qchat_def/message_def.ts:164

___

### resend\_flag

• `Optional` **resend\_flag**: `boolean`

必填，重发标记，false:不是重发，true:是重发

#### Defined in

ts/qchat_def/message_def.ts:166

___

### mention\_all

• `Optional` **mention\_all**: `boolean`

可选，是否艾特所有人，false:否，true:是

#### Defined in

ts/qchat_def/message_def.ts:168

___

### mention\_accids

• `Optional` **mention\_accids**: `string`[]

可选，被艾特的人的accid列表

#### Defined in

ts/qchat_def/message_def.ts:170

___

### mention\_role\_ids

• `Optional` **mention\_role\_ids**: `number`[]

可选，被艾特的人的身份组id列表

#### Defined in

ts/qchat_def/message_def.ts:172

___

### history\_enable

• `Optional` **history\_enable**: `boolean`

必填，该消息是否存储云端历史，0:不支持，1:支持

#### Defined in

ts/qchat_def/message_def.ts:174

___

### push\_payload

• `Optional` **push\_payload**: `string`

可选，自定义的推送属性，限制json

#### Defined in

ts/qchat_def/message_def.ts:176

___

### push\_content

• `Optional` **push\_content**: `string`

可选，自定义的推送内容

#### Defined in

ts/qchat_def/message_def.ts:178

___

### push\_enable

• `Optional` **push\_enable**: `boolean`

可选，是否需要推送, false: 不需要, true: 需要, 默认 false

#### Defined in

ts/qchat_def/message_def.ts:180

___

### need\_badge

• `Optional` **need\_badge**: `boolean`

可选，是否需要消息计数, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/message_def.ts:182

___

### need\_push\_nick

• `Optional` **need\_push\_nick**: `boolean`

可选，是否需要推送昵称, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/message_def.ts:184

___

### route\_enable

• `Optional` **route\_enable**: `boolean`

可选，是否需要抄送, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/message_def.ts:186

___

### thread\_info

• `Optional` **thread\_info**: [`QChatMessageThreadInfo`](../wiki/qchat_def.message_def.QChatMessageThreadInfo)

可选，thread 消息相关信息

#### Defined in

ts/qchat_def/message_def.ts:188

___

### anti\_spam\_info

• `Optional` **anti\_spam\_info**: [`QChatMessageAntiSpamInfo`](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo)

可选，反垃圾信息

#### Defined in

ts/qchat_def/message_def.ts:190

___

### env

• `Optional` **env**: `string`

可选，环境变量

#### Defined in

ts/qchat_def/message_def.ts:192

___

### status

• `Optional` **status**: [`NIMQChatMessageStatus`](../wiki/qchat_def.public_def.NIMQChatMessageStatus)

消息状态

#### Defined in

ts/qchat_def/message_def.ts:195

___

### msg\_server\_id

• `Optional` **msg\_server\_id**: `number`

更新消息时必填，消息服务器端id

#### Defined in

ts/qchat_def/message_def.ts:197

___

### from\_accid

• `Optional` **from\_accid**: `string`

消息发送者的accid

#### Defined in

ts/qchat_def/message_def.ts:199

___

### from\_client\_type

• `Optional` **from\_client\_type**: `number`

消息发送者的客户端类型

#### Defined in

ts/qchat_def/message_def.ts:201

___

### from\_device\_id

• `Optional` **from\_device\_id**: `string`

消息发送者的设备id

#### Defined in

ts/qchat_def/message_def.ts:203

___

### from\_nick

• `Optional` **from\_nick**: `string`

消息发送者的昵称

#### Defined in

ts/qchat_def/message_def.ts:205

___

### timestamp

• `Optional` **timestamp**: `number`

更新消息时必填，消息创建的时间戳，以服务器返回信息为准

#### Defined in

ts/qchat_def/message_def.ts:207

___

### update\_timestamp

• `Optional` **update\_timestamp**: `number`

消息更新时间戳

#### Defined in

ts/qchat_def/message_def.ts:209

___

### notify\_reason

• `Optional` **notify\_reason**: [`NIMQChatMessageNotifyReason`](../wiki/qchat_def.public_def.NIMQChatMessageNotifyReason)

消息下发原因

#### Defined in

ts/qchat_def/message_def.ts:211

___

### is\_anti\_spamed

• `Optional` **is\_anti\_spamed**: `boolean`

是否被反垃圾

#### Defined in

ts/qchat_def/message_def.ts:213

___

### anti\_spam\_result

• `Optional` **anti\_spam\_result**: `string`

反垃圾结果

#### Defined in

ts/qchat_def/message_def.ts:215

___

### callback\_ext

• `Optional` **callback\_ext**: `string`

可选，第三方回调扩展字段

#### Defined in

ts/qchat_def/message_def.ts:217

___

### update\_content

• `Optional` **update\_content**: [`QChatMessageUpdateContent`](../wiki/qchat_def.message_def.QChatMessageUpdateContent)

上次消息变更内容

#### Defined in

ts/qchat_def/message_def.ts:219

___

### update\_ope\_info

• `Optional` **update\_ope\_info**: [`QChatMessageUpdateOpeInfo`](../wiki/qchat_def.message_def.QChatMessageUpdateOpeInfo)

上次消息变更操作信息

#### Defined in

ts/qchat_def/message_def.ts:221
