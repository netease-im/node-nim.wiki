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

• `Optional` **room\_id\_**: `number`

聊天室id

#### Defined in

ts/chatroom_def/chatroom_def.ts:361

___

### account\_id\_

• `Optional` **account\_id\_**: `string`

成员账号

#### Defined in

ts/chatroom_def/chatroom_def.ts:363

___

### tags\_

• `Optional` **tags\_**: `string`

聊天室成员登录时指定的 tag 信息

#### Defined in

ts/chatroom_def/chatroom_def.ts:365

___

### type\_

• `Optional` **type\_**: `number`

成员类型, 0:普通;1:创建者;2:管理员;3:临时用户,非固定成员:-2:未设置;-1:受限用户;4:匿名非注册用户,非云信注册用户

#### Defined in

ts/chatroom_def/chatroom_def.ts:367

___

### level\_

• `Optional` **level\_**: `number`

成员级别: >=0表示用户开发者可以自定义的级别

#### Defined in

ts/chatroom_def/chatroom_def.ts:369

___

### nick\_

• `Optional` **nick\_**: `string`

聊天室内的昵称字段,预留字段, 可从Uinfo中取

#### Defined in

ts/chatroom_def/chatroom_def.ts:371

___

### avatar\_

• `Optional` **avatar\_**: `string`

聊天室内的头像,预留字段, 可从Uinfo中取icon

#### Defined in

ts/chatroom_def/chatroom_def.ts:373

___

### ext\_

• `Optional` **ext\_**: `string`

开发者扩展字段, 长度限制2k, 必须为可以解析为json的非格式化的字符串

#### Defined in

ts/chatroom_def/chatroom_def.ts:375

___

### notify\_tags\_

• `Optional` **notify\_tags\_**: `string`

聊天室成员登录时指定的 notify_tags 信息

#### Defined in

ts/chatroom_def/chatroom_def.ts:377

___

### state\_

• `Optional` **state\_**: [`NIMChatRoomOnlineState`](../wiki/chatroom_def.chatroom_def.NIMChatRoomOnlineState)

成员是否处于在线状态, 仅特殊成员才可能离线, 对游客/匿名用户而言只能是在线

#### Defined in

ts/chatroom_def/chatroom_def.ts:379

___

### guest\_flag\_

• `Optional` **guest\_flag\_**: [`NIMChatRoomGuestFlag`](../wiki/chatroom_def.chatroom_def.NIMChatRoomGuestFlag)

是否是普通游客类型,0:不是游客,1:是游客; 游客身份在聊天室中没有持久化, 只有在线时才会有内存状态

#### Defined in

ts/chatroom_def/chatroom_def.ts:381

___

### enter\_timetag\_

• `Optional` **enter\_timetag\_**: `number`

进入聊天室的时间点,对于离线成员该字段为空

#### Defined in

ts/chatroom_def/chatroom_def.ts:383

___

### is\_blacklist\_

• `Optional` **is\_blacklist\_**: `boolean`

是黑名单

#### Defined in

ts/chatroom_def/chatroom_def.ts:385

___

### is\_muted\_

• `Optional` **is\_muted\_**: `boolean`

是禁言用户

#### Defined in

ts/chatroom_def/chatroom_def.ts:387

___

### is\_valid\_

• `Optional` **is\_valid\_**: `boolean`

记录有效标记位

#### Defined in

ts/chatroom_def/chatroom_def.ts:389

___

### update\_timetag\_

• `Optional` **update\_timetag\_**: `number`

固定成员的记录更新时间,用于固定成员列表的排列查询

#### Defined in

ts/chatroom_def/chatroom_def.ts:391

___

### temp\_muted\_

• `Optional` **temp\_muted\_**: `boolean`

临时禁言

#### Defined in

ts/chatroom_def/chatroom_def.ts:393

___

### temp\_muted\_duration\_

• `Optional` **temp\_muted\_duration\_**: `number`

临时禁言的解除时长,单位秒

#### Defined in

ts/chatroom_def/chatroom_def.ts:395
