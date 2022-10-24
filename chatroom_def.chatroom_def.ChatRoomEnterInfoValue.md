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

• `Optional` **nick**: `string`

设置进入聊天室后展示的昵称

#### Defined in

ts/chatroom_def/chatroom_def.ts:177

___

### avatar

• `Optional` **avatar**: `string`

设置进入聊天室后展示的头像

#### Defined in

ts/chatroom_def/chatroom_def.ts:179

___

### ext

• `Optional` **ext**: `string`

设置聊天室可用的扩展字段

#### Defined in

ts/chatroom_def/chatroom_def.ts:181

___

### notify\_ext

• `Optional` **notify\_ext**: `string`

设置进入聊天室通知开发者扩展字段

#### Defined in

ts/chatroom_def/chatroom_def.ts:183

___

### login\_tags

• `Optional` **login\_tags**: `string`[]

设置登录携带的 tag 列表

#### Defined in

ts/chatroom_def/chatroom_def.ts:185

___

### notify\_tags

• `Optional` **notify\_tags**: `string`

登录时携带的 notify tag 表达式

#### Defined in

ts/chatroom_def/chatroom_def.ts:187

___

### auth\_type

• `Optional` **auth\_type**: `number`

设置鉴权方式 0表示最初的loginToken的校验方式，1表示基于appSecret计算的token鉴权方式，2表示基于第三方回调的token鉴权方式

#### Defined in

ts/chatroom_def/chatroom_def.ts:189

___

### login\_ext

• `Optional` **login\_ext**: `string`

登录自定义字段

#### Defined in

ts/chatroom_def/chatroom_def.ts:191

___

### anti\_spam\_business\_id

• `Optional` **anti\_spam\_business\_id**: `string`

配置反垃圾相关业务id

#### Defined in

ts/chatroom_def/chatroom_def.ts:193

___

### enable\_location

• `Optional` **enable\_location**: `boolean`

是否启用聊天室空间位置信息功能，启用后 SetLocation 功能才生效，否则 SDK 不解析 Location 信息

#### Defined in

ts/chatroom_def/chatroom_def.ts:195

___

### location\_x

• `Optional` **location\_x**: `number`

登录聊天室时传递的位置信息

#### Defined in

ts/chatroom_def/chatroom_def.ts:197

___

### location\_y

• `Optional` **location\_y**: `number`

#### Defined in

ts/chatroom_def/chatroom_def.ts:198

___

### location\_z

• `Optional` **location\_z**: `number`

#### Defined in

ts/chatroom_def/chatroom_def.ts:199

___

### location\_distance

• `Optional` **location\_distance**: `number`

#### Defined in

ts/chatroom_def/chatroom_def.ts:200
