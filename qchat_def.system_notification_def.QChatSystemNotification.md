# Interface: QChatSystemNotification

[qchat_def/system_notification_def](../wiki/qchat_def.system_notification_def).QChatSystemNotification

**`Interface`**

QChatSystemNotification

## Table of contents

### Properties

- [to\_type](../wiki/qchat_def.system_notification_def.QChatSystemNotification#to_type)
- [server\_id](../wiki/qchat_def.system_notification_def.QChatSystemNotification#server_id)
- [channel\_id](../wiki/qchat_def.system_notification_def.QChatSystemNotification#channel_id)
- [msg\_id](../wiki/qchat_def.system_notification_def.QChatSystemNotification#msg_id)
- [msg\_type](../wiki/qchat_def.system_notification_def.QChatSystemNotification#msg_type)
- [msg\_body](../wiki/qchat_def.system_notification_def.QChatSystemNotification#msg_body)
- [msg\_attach](../wiki/qchat_def.system_notification_def.QChatSystemNotification#msg_attach)
- [msg\_ext](../wiki/qchat_def.system_notification_def.QChatSystemNotification#msg_ext)
- [resend\_flag](../wiki/qchat_def.system_notification_def.QChatSystemNotification#resend_flag)
- [to\_accids](../wiki/qchat_def.system_notification_def.QChatSystemNotification#to_accids)
- [history\_enable](../wiki/qchat_def.system_notification_def.QChatSystemNotification#history_enable)
- [push\_payload](../wiki/qchat_def.system_notification_def.QChatSystemNotification#push_payload)
- [push\_content](../wiki/qchat_def.system_notification_def.QChatSystemNotification#push_content)
- [push\_enable](../wiki/qchat_def.system_notification_def.QChatSystemNotification#push_enable)
- [need\_badge](../wiki/qchat_def.system_notification_def.QChatSystemNotification#need_badge)
- [need\_push\_nick](../wiki/qchat_def.system_notification_def.QChatSystemNotification#need_push_nick)
- [route\_enable](../wiki/qchat_def.system_notification_def.QChatSystemNotification#route_enable)
- [env](../wiki/qchat_def.system_notification_def.QChatSystemNotification#env)
- [status](../wiki/qchat_def.system_notification_def.QChatSystemNotification#status)
- [msg\_server\_id](../wiki/qchat_def.system_notification_def.QChatSystemNotification#msg_server_id)
- [from\_accid](../wiki/qchat_def.system_notification_def.QChatSystemNotification#from_accid)
- [from\_client\_type](../wiki/qchat_def.system_notification_def.QChatSystemNotification#from_client_type)
- [from\_device\_id](../wiki/qchat_def.system_notification_def.QChatSystemNotification#from_device_id)
- [from\_nick](../wiki/qchat_def.system_notification_def.QChatSystemNotification#from_nick)
- [timestamp](../wiki/qchat_def.system_notification_def.QChatSystemNotification#timestamp)
- [update\_timestamp](../wiki/qchat_def.system_notification_def.QChatSystemNotification#update_timestamp)
- [callback\_ext](../wiki/qchat_def.system_notification_def.QChatSystemNotification#callback_ext)

## Properties

### to\_type

• **to\_type**: [`NIMQChatSystemNotificationToType`](../wiki/qchat_def.public_def.NIMQChatSystemNotificationToType)

消息通知目标

#### Defined in

ts/qchat_def/system_notification_def.ts:7

___

### server\_id

• `Optional` **server\_id**: `number`

消息所属的server id

#### Defined in

ts/qchat_def/system_notification_def.ts:9

___

### channel\_id

• `Optional` **channel\_id**: `number`

消息所属的channel id

#### Defined in

ts/qchat_def/system_notification_def.ts:11

___

### msg\_id

• `Optional` **msg\_id**: `string`

消息id

#### Defined in

ts/qchat_def/system_notification_def.ts:13

___

### msg\_type

• `Optional` **msg\_type**: [`NIMQChatSystemNotificationType`](../wiki/qchat_def.public_def.NIMQChatSystemNotificationType)

系统消息类型

#### Defined in

ts/qchat_def/system_notification_def.ts:15

___

### msg\_body

• `Optional` **msg\_body**: `string`

消息内容

#### Defined in

ts/qchat_def/system_notification_def.ts:17

___

### msg\_attach

• `Optional` **msg\_attach**: `string`

消息附件

#### Defined in

ts/qchat_def/system_notification_def.ts:19

___

### msg\_ext

• `Optional` **msg\_ext**: `string`

消息扩展字段

#### Defined in

ts/qchat_def/system_notification_def.ts:21

___

### resend\_flag

• `Optional` **resend\_flag**: `boolean`

重发标记，false:不是重发，true:是重发

#### Defined in

ts/qchat_def/system_notification_def.ts:23

___

### to\_accids

• `Optional` **to\_accids**: `string`[]

通知接受者账号列表

#### Defined in

ts/qchat_def/system_notification_def.ts:25

___

### history\_enable

• `Optional` **history\_enable**: `boolean`

false 或者 true, 是否存离线，只有 to_accids 不为空，才能设置为存离线，默认 false

#### Defined in

ts/qchat_def/system_notification_def.ts:27

___

### push\_payload

• `Optional` **push\_payload**: `string`

自定义的推送属性，限制json

#### Defined in

ts/qchat_def/system_notification_def.ts:29

___

### push\_content

• `Optional` **push\_content**: `string`

自定义的推送内容

#### Defined in

ts/qchat_def/system_notification_def.ts:31

___

### push\_enable

• `Optional` **push\_enable**: `boolean`

是否需要推送, false: 不需要, true: 需要, 默认 false

#### Defined in

ts/qchat_def/system_notification_def.ts:33

___

### need\_badge

• `Optional` **need\_badge**: `boolean`

是否需要消息计数, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/system_notification_def.ts:35

___

### need\_push\_nick

• `Optional` **need\_push\_nick**: `boolean`

是否需要推送昵称, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/system_notification_def.ts:37

___

### route\_enable

• `Optional` **route\_enable**: `boolean`

是否需要抄送, false: 不需要, true: 需要, 默认 true

#### Defined in

ts/qchat_def/system_notification_def.ts:39

___

### env

• `Optional` **env**: `string`

环境变量，用于指向不同的抄送、第三方回调等配置

#### Defined in

ts/qchat_def/system_notification_def.ts:41

___

### status

• `Optional` **status**: [`NIMQChatSystemNotificationStatus`](../wiki/qchat_def.public_def.NIMQChatSystemNotificationStatus)

消息状态

#### Defined in

ts/qchat_def/system_notification_def.ts:44

___

### msg\_server\_id

• `Optional` **msg\_server\_id**: `number`

消息服务器端id

#### Defined in

ts/qchat_def/system_notification_def.ts:46

___

### from\_accid

• `Optional` **from\_accid**: `string`

消息发送者的accid

#### Defined in

ts/qchat_def/system_notification_def.ts:48

___

### from\_client\_type

• `Optional` **from\_client\_type**: `number`

消息发送者的客户端类型

#### Defined in

ts/qchat_def/system_notification_def.ts:50

___

### from\_device\_id

• `Optional` **from\_device\_id**: `string`

消息发送者的设备id

#### Defined in

ts/qchat_def/system_notification_def.ts:52

___

### from\_nick

• `Optional` **from\_nick**: `string`

消息发送者的昵称

#### Defined in

ts/qchat_def/system_notification_def.ts:54

___

### timestamp

• `Optional` **timestamp**: `number`

消息发送时间戳

#### Defined in

ts/qchat_def/system_notification_def.ts:56

___

### update\_timestamp

• `Optional` **update\_timestamp**: `number`

消息更新时间戳

#### Defined in

ts/qchat_def/system_notification_def.ts:58

___

### callback\_ext

• `Optional` **callback\_ext**: `string`

回调扩展字段

#### Defined in

ts/qchat_def/system_notification_def.ts:60
