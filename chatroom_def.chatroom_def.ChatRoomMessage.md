# Interface: ChatRoomMessage

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomMessage

## Table of contents

### Properties

- [room\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#room_id_)
- [from\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#from_id_)
- [timetag\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#timetag_)
- [from\_client\_type\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#from_client_type_)
- [from\_nick\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#from_nick_)
- [from\_avatar\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#from_avatar_)
- [from\_ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#from_ext_)
- [third\_party\_callback\_ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#third_party_callback_ext_)
- [notify\_tags\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#notify_tags_)
- [anti\_spam\_res\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#anti_spam_res_)
- [msg\_type\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#msg_type_)
- [msg\_attach\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#msg_attach_)
- [client\_msg\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#client_msg_id_)
- [msg\_body\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#msg_body_)
- [msg\_setting\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#msg_setting_)
- [sub\_type\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#sub_type_)
- [local\_res\_path\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#local_res_path_)
- [local\_res\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessage#local_res_id_)

## Properties

### room\_id\_

• `Optional` **room\_id\_**: `number`

消息所属的聊天室id,服务器填写,发送方不需要填写

#### Defined in

ts/chatroom_def/chatroom_def.ts:237

___

### from\_id\_

• `Optional` **from\_id\_**: `string`

消息发送者的账号,服务器填写,发送方不需要填写

#### Defined in

ts/chatroom_def/chatroom_def.ts:239

___

### timetag\_

• `Optional` **timetag\_**: `number`

消息发送的时间戳(毫秒),服务器填写,发送方不需要填写

#### Defined in

ts/chatroom_def/chatroom_def.ts:241

___

### from\_client\_type\_

• `Optional` **from\_client\_type\_**: [`NIMChatRoomClientType`](../wiki/chatroom_def.chatroom_def.NIMChatRoomClientType)

消息发送方客户端类型,服务器填写,发送方不需要填写

#### Defined in

ts/chatroom_def/chatroom_def.ts:243

___

### from\_nick\_

• `Optional` **from\_nick\_**: `string`

发送方昵称,服务器填写,发送方不需要填写

#### Defined in

ts/chatroom_def/chatroom_def.ts:245

___

### from\_avatar\_

• `Optional` **from\_avatar\_**: `string`

发送方头像,服务器填写,发送方不需要填写

#### Defined in

ts/chatroom_def/chatroom_def.ts:247

___

### from\_ext\_

• `Optional` **from\_ext\_**: `string`

发送方身份扩展字段,服务器填写,发送方不需要填写

#### Defined in

ts/chatroom_def/chatroom_def.ts:249

___

### third\_party\_callback\_ext\_

• `Optional` **third\_party\_callback\_ext\_**: `string`

第三方回调回来的自定义扩展字段

#### Defined in

ts/chatroom_def/chatroom_def.ts:251

___

### notify\_tags\_

• `Optional` **notify\_tags\_**: `string`

对端发送消息或通知时携带的 notify tags 信息

#### Defined in

ts/chatroom_def/chatroom_def.ts:253

___

### anti\_spam\_res\_

• `Optional` **anti\_spam\_res\_**: `string`

String, 易盾反垃圾返回的结果字段

#### Defined in

ts/chatroom_def/chatroom_def.ts:255

___

### msg\_type\_

• `Optional` **msg\_type\_**: [`NIMChatRoomMsgType`](../wiki/chatroom_def.chatroom_def.NIMChatRoomMsgType)

消息类型

#### Defined in

ts/chatroom_def/chatroom_def.ts:257

___

### msg\_attach\_

• `Optional` **msg\_attach\_**: `string`

消息内容,长度限制2048,json结构, 文本消息和其他消息保持一致

#### Defined in

ts/chatroom_def/chatroom_def.ts:259

___

### client\_msg\_id\_

• `Optional` **client\_msg\_id\_**: `string`

客户端消息id

#### Defined in

ts/chatroom_def/chatroom_def.ts:261

___

### msg\_body\_

• `Optional` **msg\_body\_**: `string`

文本消息内容（聊天室机器人文本消息）

#### Defined in

ts/chatroom_def/chatroom_def.ts:263

___

### msg\_setting\_

• `Optional` **msg\_setting\_**: [`ChatRoomMessageSetting`](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting)

消息属性设置

#### Defined in

ts/chatroom_def/chatroom_def.ts:265

___

### sub\_type\_

• `Optional` **sub\_type\_**: `number`

消息的子类型，客户端定义，服务器透传

#### Defined in

ts/chatroom_def/chatroom_def.ts:267

___

### local\_res\_path\_

• `Optional` **local\_res\_path\_**: `string`

媒体文件本地绝对路径（客户端）

#### Defined in

ts/chatroom_def/chatroom_def.ts:269

___

### local\_res\_id\_

• `Optional` **local\_res\_id\_**: `string`

媒体文件ID（客户端）

#### Defined in

ts/chatroom_def/chatroom_def.ts:271
