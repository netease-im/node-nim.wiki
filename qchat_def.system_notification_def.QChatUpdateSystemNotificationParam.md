# Interface: QChatUpdateSystemNotificationParam

[qchat_def/system_notification_def](../wiki/qchat_def.system_notification_def).QChatUpdateSystemNotificationParam

**`Interface`**

QChatUpdateSystemNotificationParam

## Table of contents

### Properties

- [msg\_server\_id](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam#msg_server_id)
- [msg\_type](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam#msg_type)
- [status](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam#status)
- [msg\_body](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam#msg_body)
- [msg\_ext](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam#msg_ext)
- [update\_info](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam#update_info)

## Properties

### msg\_server\_id

• `Optional` **msg\_server\_id**: `number`

系统通知服务器ID

#### Defined in

ts/qchat_def/system_notification_def.ts:160

___

### msg\_type

• `Optional` **msg\_type**: [`NIMQChatSystemNotificationType`](../wiki/qchat_def.public_def.NIMQChatSystemNotificationType)

系统通知类型

#### Defined in

ts/qchat_def/system_notification_def.ts:162

___

### status

• `Optional` **status**: [`NIMQChatSystemNotificationStatus`](../wiki/qchat_def.public_def.NIMQChatSystemNotificationStatus)

消息状态

#### Defined in

ts/qchat_def/system_notification_def.ts:164

___

### msg\_body

• `Optional` **msg\_body**: `string`

消息内容

#### Defined in

ts/qchat_def/system_notification_def.ts:166

___

### msg\_ext

• `Optional` **msg\_ext**: `string`

消息扩展字段

#### Defined in

ts/qchat_def/system_notification_def.ts:168

___

### update\_info

• `Optional` **update\_info**: [`QChatMessageUpdateInfo`](../wiki/qchat_def.message_def.QChatMessageUpdateInfo)

更新信息

#### Defined in

ts/qchat_def/system_notification_def.ts:170
