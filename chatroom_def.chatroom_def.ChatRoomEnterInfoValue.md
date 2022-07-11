# Interface: ChatRoomEnterInfoValue

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomEnterInfoValue

## Table of contents

### Properties

- [nick](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#nick)
- [avatar](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#avatar)
- [ext](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#ext)
- [notify\_ext](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#notify_ext)
- [login\_tags](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#login_tags)
- [notify\_tags](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#notify_tags)
- [auth\_type](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#auth_type)
- [login\_ext](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#login_ext)
- [anti\_spam\_business\_id](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#anti_spam_business_id)
- [enable\_location](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#enable_location)
- [location\_x](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#location_x)
- [location\_y](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#location_y)
- [location\_z](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#location_z)
- [location\_distance](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue#location_distance)

## Properties

### nick

• **nick**: `string`

设置进入聊天室后展示的昵称

#### Defined in

[ts/chatroom_def/chatroom_def.ts:163](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L163)

___

### avatar

• **avatar**: `string`

设置进入聊天室后展示的头像

#### Defined in

[ts/chatroom_def/chatroom_def.ts:165](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L165)

___

### ext

• **ext**: `string`

设置聊天室可用的扩展字段

#### Defined in

[ts/chatroom_def/chatroom_def.ts:167](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L167)

___

### notify\_ext

• **notify\_ext**: `string`

设置进入聊天室通知开发者扩展字段

#### Defined in

[ts/chatroom_def/chatroom_def.ts:169](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L169)

___

### login\_tags

• **login\_tags**: `string`[]

设置登录携带的 tag 列表

#### Defined in

[ts/chatroom_def/chatroom_def.ts:171](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L171)

___

### notify\_tags

• **notify\_tags**: `string`

登录时携带的 notify tag 表达式

#### Defined in

[ts/chatroom_def/chatroom_def.ts:173](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L173)

___

### auth\_type

• **auth\_type**: `number`

设置鉴权方式 0表示最初的loginToken的校验方式，1表示基于appSecret计算的token鉴权方式，2表示基于第三方回调的token鉴权方式

#### Defined in

[ts/chatroom_def/chatroom_def.ts:175](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L175)

___

### login\_ext

• **login\_ext**: `string`

登录自定义字段

#### Defined in

[ts/chatroom_def/chatroom_def.ts:177](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L177)

___

### anti\_spam\_business\_id

• **anti\_spam\_business\_id**: `string`

配置反垃圾相关业务id

#### Defined in

[ts/chatroom_def/chatroom_def.ts:179](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L179)

___

### enable\_location

• **enable\_location**: `boolean`

是否启用聊天室空间位置信息功能，启用后 SetLocation 功能才生效，否则 SDK 不解析 Location 信息

#### Defined in

[ts/chatroom_def/chatroom_def.ts:181](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L181)

___

### location\_x

• **location\_x**: `number`

登录聊天室时传递的位置信息

#### Defined in

[ts/chatroom_def/chatroom_def.ts:183](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L183)

___

### location\_y

• **location\_y**: `number`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:184](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L184)

___

### location\_z

• **location\_z**: `number`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:185](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L185)

___

### location\_distance

• **location\_distance**: `number`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:186](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L186)
