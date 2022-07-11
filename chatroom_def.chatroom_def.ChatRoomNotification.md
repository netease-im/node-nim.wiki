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

• **id\_**: [`NIMChatRoomNotificationId`](../wiki/chatroom_def.chatroom_def.NIMChatRoomNotificationId)

通知类型

#### Defined in

[ts/chatroom_def/chatroom_def.ts:264](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L264)

___

### ext\_

• **ext\_**: `string`

上层开发自定义的事件通知扩展字段, 必须为可以解析为json的非格式化的字符串

#### Defined in

[ts/chatroom_def/chatroom_def.ts:266](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L266)

___

### operator\_id\_

• **operator\_id\_**: `string`

操作者的账号accid

#### Defined in

[ts/chatroom_def/chatroom_def.ts:268](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L268)

___

### operator\_nick\_

• **operator\_nick\_**: `string`

操作者的账号nick

#### Defined in

[ts/chatroom_def/chatroom_def.ts:270](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L270)

___

### target\_nick\_

• **target\_nick\_**: `string`[]

被操作者的账号nick列表

#### Defined in

[ts/chatroom_def/chatroom_def.ts:272](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L272)

___

### target\_ids\_

• **target\_ids\_**: `string`[]

被操作者的accid列表

#### Defined in

[ts/chatroom_def/chatroom_def.ts:274](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L274)

___

### temp\_mute\_duration\_

• **temp\_mute\_duration\_**: `number`

当通知为聊天室进入事件，代表临时禁言时长(秒)其他通知事件不带该数据

#### Defined in

[ts/chatroom_def/chatroom_def.ts:277](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L277)

___

### muted\_

• **muted\_**: `boolean`

当通知为聊天室进入事件才有，代表是否禁言状态

#### Defined in

[ts/chatroom_def/chatroom_def.ts:279](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L279)

___

### temp\_muted\_

• **temp\_muted\_**: `boolean`

当通知为聊天室进入事件才有，代表是否临时禁言状态

#### Defined in

[ts/chatroom_def/chatroom_def.ts:281](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L281)

___

### queue\_change\_

• **queue\_change\_**: `string`

当通知为聊天室队列变更事件才有，代表变更的内容

#### Defined in

[ts/chatroom_def/chatroom_def.ts:283](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L283)

___

### target\_tag\_

• **target\_tag\_**: `string`

当通知为聊天室按标签禁言/解禁事件才有，代表当前被禁言的 tag

#### Defined in

[ts/chatroom_def/chatroom_def.ts:285](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L285)

___

### msg\_id\_

• **msg\_id\_**: `string`

当通知为聊天室撤回消息事件时才有，代表当前被撤回的消息 ID

#### Defined in

[ts/chatroom_def/chatroom_def.ts:287](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L287)

___

### msg\_timetag\_

• **msg\_timetag\_**: `number`

当通知为聊天室撤回消息事件时才有，代表当前被撤回消息的时间戳

#### Defined in

[ts/chatroom_def/chatroom_def.ts:289](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L289)
