# Interface: QChatSystemNotification

[qchat_def/system_notification_def](../wiki/qchat_def.system_notification_def).QChatSystemNotification

**`Interface`**

QChatSystemNotification

## Table of contents

### Properties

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

### server\_id

• **server\_id**: `number`

消息所属的server id

#### Defined in

[ts/qchat_def/system_notification_def.ts:7](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L7)

___

### channel\_id

• **channel\_id**: `number`

消息所属的channel id

#### Defined in

[ts/qchat_def/system_notification_def.ts:9](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L9)

___

### msg\_id

• **msg\_id**: `string`

消息id

#### Defined in

[ts/qchat_def/system_notification_def.ts:11](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L11)

___

### msg\_type

• **msg\_type**: [`NIMQChatSystemNotificationType`](../wiki/qchat_def.public_def.NIMQChatSystemNotificationType)

系统消息类型

#### Defined in

[ts/qchat_def/system_notification_def.ts:13](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L13)

___

### msg\_body

• **msg\_body**: `string`

消息内容

#### Defined in

[ts/qchat_def/system_notification_def.ts:15](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L15)

___

### msg\_attach

• **msg\_attach**: `string`

消息附件

#### Defined in

[ts/qchat_def/system_notification_def.ts:17](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L17)

___

### msg\_ext

• **msg\_ext**: `string`

消息扩展字段

#### Defined in

[ts/qchat_def/system_notification_def.ts:19](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L19)

___

### resend\_flag

• **resend\_flag**: `boolean`

重发标记，false:不是重发，true:是重发

#### Defined in

[ts/qchat_def/system_notification_def.ts:21](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L21)

___

### to\_accids

• **to\_accids**: `string`[]

通知接受者账号列表

#### Defined in

[ts/qchat_def/system_notification_def.ts:23](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L23)

___

### history\_enable

• **history\_enable**: `boolean`

false 或者 true, 是否存离线，只有 to_accids 不为空，才能设置为存离线，默认 false

#### Defined in

[ts/qchat_def/system_notification_def.ts:25](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L25)

___

### push\_payload

• **push\_payload**: `string`

自定义的推送属性，限制json

#### Defined in

[ts/qchat_def/system_notification_def.ts:27](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L27)

___

### push\_content

• **push\_content**: `string`

自定义的推送内容

#### Defined in

[ts/qchat_def/system_notification_def.ts:29](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L29)

___

### push\_enable

• **push\_enable**: `boolean`

是否需要推送, false: 不需要, true: 需要, 默认 false

#### Defined in

[ts/qchat_def/system_notification_def.ts:31](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L31)

___

### need\_badge

• **need\_badge**: `boolean`

是否需要消息计数, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/system_notification_def.ts:33](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L33)

___

### need\_push\_nick

• **need\_push\_nick**: `boolean`

是否需要推送昵称, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/system_notification_def.ts:35](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L35)

___

### route\_enable

• **route\_enable**: `boolean`

是否需要抄送, false: 不需要, true: 需要, 默认 true

#### Defined in

[ts/qchat_def/system_notification_def.ts:37](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L37)

___

### env

• **env**: `string`

环境变量，用于指向不同的抄送、第三方回调等配置

#### Defined in

[ts/qchat_def/system_notification_def.ts:39](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L39)

___

### status

• **status**: [`NIMQChatSystemNotificationStatus`](../wiki/qchat_def.public_def.NIMQChatSystemNotificationStatus)

消息状态

#### Defined in

[ts/qchat_def/system_notification_def.ts:42](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L42)

___

### msg\_server\_id

• **msg\_server\_id**: `number`

消息服务器端id

#### Defined in

[ts/qchat_def/system_notification_def.ts:44](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L44)

___

### from\_accid

• **from\_accid**: `string`

消息发送者的accid

#### Defined in

[ts/qchat_def/system_notification_def.ts:46](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L46)

___

### from\_client\_type

• **from\_client\_type**: `number`

消息发送者的客户端类型

#### Defined in

[ts/qchat_def/system_notification_def.ts:48](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L48)

___

### from\_device\_id

• **from\_device\_id**: `string`

消息发送者的设备id

#### Defined in

[ts/qchat_def/system_notification_def.ts:50](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L50)

___

### from\_nick

• **from\_nick**: `string`

消息发送者的昵称

#### Defined in

[ts/qchat_def/system_notification_def.ts:52](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L52)

___

### timestamp

• **timestamp**: `number`

消息发送时间戳

#### Defined in

[ts/qchat_def/system_notification_def.ts:54](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L54)

___

### update\_timestamp

• **update\_timestamp**: `number`

消息更新时间戳

#### Defined in

[ts/qchat_def/system_notification_def.ts:56](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L56)

___

### callback\_ext

• **callback\_ext**: `string`

回调扩展字段

#### Defined in

[ts/qchat_def/system_notification_def.ts:58](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/system_notification_def.ts#L58)
