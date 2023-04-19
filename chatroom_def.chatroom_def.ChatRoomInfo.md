# Interface: ChatRoomInfo

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomInfo

## Table of contents

### Properties

- [id\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#id_)
- [name\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#name_)
- [announcement\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#announcement_)
- [broadcast\_url\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#broadcast_url_)
- [creator\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#creator_id_)
- [valid\_flag\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#valid_flag_)
- [ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#ext_)
- [online\_count\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#online_count_)
- [mute\_all\_](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#mute_all_)
- [queuelevel](../wiki/chatroom_def.chatroom_def.ChatRoomInfo#queuelevel)

## Properties

### id\_

• `Optional` **id\_**: `number`

聊天室ID

#### Defined in

ts/chatroom_def/chatroom_def.ts:428

___

### name\_

• `Optional` **name\_**: `string`

聊天室名称

#### Defined in

ts/chatroom_def/chatroom_def.ts:430

___

### announcement\_

• `Optional` **announcement\_**: `string`

聊天室公告

#### Defined in

ts/chatroom_def/chatroom_def.ts:432

___

### broadcast\_url\_

• `Optional` **broadcast\_url\_**: `string`

视频直播拉流地址

#### Defined in

ts/chatroom_def/chatroom_def.ts:434

___

### creator\_id\_

• `Optional` **creator\_id\_**: `string`

聊天室创建者账号

#### Defined in

ts/chatroom_def/chatroom_def.ts:436

___

### valid\_flag\_

• `Optional` **valid\_flag\_**: `number`

聊天室有效标记, 1:有效,0:无效

#### Defined in

ts/chatroom_def/chatroom_def.ts:438

___

### ext\_

• `Optional` **ext\_**: `string`

第三方扩展字段, 必须为可以解析为json的非格式化的字符串, 长度4k

#### Defined in

ts/chatroom_def/chatroom_def.ts:440

___

### online\_count\_

• `Optional` **online\_count\_**: `number`

在线人数

#### Defined in

ts/chatroom_def/chatroom_def.ts:442

___

### mute\_all\_

• `Optional` **mute\_all\_**: `number`

聊天室禁言标志 1:禁言,0:非禁言

#### Defined in

ts/chatroom_def/chatroom_def.ts:444

___

### queuelevel

• `Optional` **queuelevel**: `number`

number, 队列管理权限：0:所有人都有权限变更队列，1:只有主播管理员才能操作变更

#### Defined in

ts/chatroom_def/chatroom_def.ts:446
