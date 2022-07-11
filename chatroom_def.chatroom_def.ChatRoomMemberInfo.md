# Interface: ChatRoomMemberInfo

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomMemberInfo

## Table of contents

### Properties

- [room\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#room_id_)
- [account\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#account_id_)
- [tags\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#tags_)
- [type\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#type_)
- [level\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#level_)
- [nick\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#nick_)
- [avatar\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#avatar_)
- [ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#ext_)
- [notify\_tags\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#notify_tags_)
- [state\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#state_)
- [guest\_flag\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#guest_flag_)
- [enter\_timetag\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#enter_timetag_)
- [is\_blacklist\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#is_blacklist_)
- [is\_muted\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#is_muted_)
- [is\_valid\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#is_valid_)
- [update\_timetag\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#update_timetag_)
- [temp\_muted\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#temp_muted_)
- [temp\_muted\_duration\_](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo#temp_muted_duration_)

## Properties

### room\_id\_

• **room\_id\_**: `number`

聊天室id

#### Defined in

[ts/chatroom_def/chatroom_def.ts:332](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L332)

___

### account\_id\_

• **account\_id\_**: `string`

成员账号

#### Defined in

[ts/chatroom_def/chatroom_def.ts:334](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L334)

___

### tags\_

• **tags\_**: `string`

聊天室成员登录时指定的 tag 信息

#### Defined in

[ts/chatroom_def/chatroom_def.ts:336](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L336)

___

### type\_

• **type\_**: `number`

成员类型, 0:普通;1:创建者;2:管理员;3:临时用户,非固定成员:-2:未设置;-1:受限用户;4:匿名非注册用户,非云信注册用户

#### Defined in

[ts/chatroom_def/chatroom_def.ts:338](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L338)

___

### level\_

• **level\_**: `number`

成员级别: >=0表示用户开发者可以自定义的级别

#### Defined in

[ts/chatroom_def/chatroom_def.ts:340](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L340)

___

### nick\_

• **nick\_**: `string`

聊天室内的昵称字段,预留字段, 可从Uinfo中取

#### Defined in

[ts/chatroom_def/chatroom_def.ts:342](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L342)

___

### avatar\_

• **avatar\_**: `string`

聊天室内的头像,预留字段, 可从Uinfo中取icon

#### Defined in

[ts/chatroom_def/chatroom_def.ts:344](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L344)

___

### ext\_

• **ext\_**: `string`

开发者扩展字段, 长度限制2k, 必须为可以解析为json的非格式化的字符串

#### Defined in

[ts/chatroom_def/chatroom_def.ts:346](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L346)

___

### notify\_tags\_

• **notify\_tags\_**: `string`

聊天室成员登录时指定的 notify_tags 信息

#### Defined in

[ts/chatroom_def/chatroom_def.ts:348](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L348)

___

### state\_

• **state\_**: [`NIMChatRoomOnlineState`](../wiki/chatroom_def.chatroom_def.NIMChatRoomOnlineState)

成员是否处于在线状态, 仅特殊成员才可能离线, 对游客/匿名用户而言只能是在线

#### Defined in

[ts/chatroom_def/chatroom_def.ts:350](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L350)

___

### guest\_flag\_

• **guest\_flag\_**: [`NIMChatRoomGuestFlag`](../wiki/chatroom_def.chatroom_def.NIMChatRoomGuestFlag)

是否是普通游客类型,0:不是游客,1:是游客; 游客身份在聊天室中没有持久化, 只有在线时才会有内存状态

#### Defined in

[ts/chatroom_def/chatroom_def.ts:352](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L352)

___

### enter\_timetag\_

• **enter\_timetag\_**: `number`

进入聊天室的时间点,对于离线成员该字段为空

#### Defined in

[ts/chatroom_def/chatroom_def.ts:354](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L354)

___

### is\_blacklist\_

• **is\_blacklist\_**: `boolean`

是黑名单

#### Defined in

[ts/chatroom_def/chatroom_def.ts:356](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L356)

___

### is\_muted\_

• **is\_muted\_**: `boolean`

是禁言用户

#### Defined in

[ts/chatroom_def/chatroom_def.ts:358](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L358)

___

### is\_valid\_

• **is\_valid\_**: `boolean`

记录有效标记位

#### Defined in

[ts/chatroom_def/chatroom_def.ts:360](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L360)

___

### update\_timetag\_

• **update\_timetag\_**: `number`

固定成员的记录更新时间,用于固定成员列表的排列查询

#### Defined in

[ts/chatroom_def/chatroom_def.ts:362](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L362)

___

### temp\_muted\_

• **temp\_muted\_**: `boolean`

临时禁言

#### Defined in

[ts/chatroom_def/chatroom_def.ts:364](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L364)

___

### temp\_muted\_duration\_

• **temp\_muted\_duration\_**: `number`

临时禁言的解除时长,单位秒

#### Defined in

[ts/chatroom_def/chatroom_def.ts:366](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L366)
