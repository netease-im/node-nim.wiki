# Interface: ChatRoomNotification

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomNotification

## Table of contents

### Properties

- [id\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#id_)
- [ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#ext_)
- [operator\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#operator_id_)
- [operator\_nick\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#operator_nick_)
- [target\_nick\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#target_nick_)
- [target\_ids\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#target_ids_)
- [temp\_mute\_duration\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#temp_mute_duration_)
- [muted\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#muted_)
- [temp\_muted\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#temp_muted_)
- [queue\_change\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#queue_change_)
- [target\_tag\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#target_tag_)
- [msg\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#msg_id_)
- [msg\_timetag\_](../wiki/chatroom_def.chatroom_def.ChatRoomNotification#msg_timetag_)

## Properties

### id\_

• `Optional` **id\_**: [`NIMChatRoomNotificationId`](../wiki/chatroom_def.chatroom_def.NIMChatRoomNotificationId)

通知类型

#### Defined in

ts/chatroom_def/chatroom_def.ts:276

___

### ext\_

• `Optional` **ext\_**: `string`

上层开发自定义的事件通知扩展字段, 必须为可以解析为json的非格式化的字符串

#### Defined in

ts/chatroom_def/chatroom_def.ts:278

___

### operator\_id\_

• `Optional` **operator\_id\_**: `string`

操作者的账号accid

#### Defined in

ts/chatroom_def/chatroom_def.ts:280

___

### operator\_nick\_

• `Optional` **operator\_nick\_**: `string`

操作者的账号nick

#### Defined in

ts/chatroom_def/chatroom_def.ts:282

___

### target\_nick\_

• `Optional` **target\_nick\_**: `string`[]

被操作者的账号nick列表

#### Defined in

ts/chatroom_def/chatroom_def.ts:284

___

### target\_ids\_

• `Optional` **target\_ids\_**: `string`[]

被操作者的accid列表

#### Defined in

ts/chatroom_def/chatroom_def.ts:286

___

### temp\_mute\_duration\_

• `Optional` **temp\_mute\_duration\_**: `number`

当通知为聊天室进入事件，代表临时禁言时长(秒)其他通知事件不带该数据

#### Defined in

ts/chatroom_def/chatroom_def.ts:289

___

### muted\_

• `Optional` **muted\_**: `boolean`

当通知为聊天室进入事件才有，代表是否禁言状态

#### Defined in

ts/chatroom_def/chatroom_def.ts:291

___

### temp\_muted\_

• `Optional` **temp\_muted\_**: `boolean`

当通知为聊天室进入事件才有，代表是否临时禁言状态

#### Defined in

ts/chatroom_def/chatroom_def.ts:293

___

### queue\_change\_

• `Optional` **queue\_change\_**: `string`

当通知为聊天室队列变更事件才有，代表变更的内容

#### Defined in

ts/chatroom_def/chatroom_def.ts:295

___

### target\_tag\_

• `Optional` **target\_tag\_**: `string`

当通知为聊天室按标签禁言/解禁事件才有，代表当前被禁言的 tag

#### Defined in

ts/chatroom_def/chatroom_def.ts:297

___

### msg\_id\_

• `Optional` **msg\_id\_**: `string`

当通知为聊天室撤回消息事件时才有，代表当前被撤回的消息 ID

#### Defined in

ts/chatroom_def/chatroom_def.ts:299

___

### msg\_timetag\_

• `Optional` **msg\_timetag\_**: `number`

当通知为聊天室撤回消息事件时才有，代表当前被撤回消息的时间戳

#### Defined in

ts/chatroom_def/chatroom_def.ts:301
