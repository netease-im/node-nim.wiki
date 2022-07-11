# Interface: ChatRoomAnoymityEnterInfo

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomAnoymityEnterInfo

## Table of contents

### Properties

- [address\_](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo#address_)
- [app\_data\_file\_](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo#app_data_file_)
- [sdk\_log\_level\_](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo#sdk_log_level_)
- [app\_key\_](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo#app_key_)
- [random\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo#random_id_)
- [accid\_](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo#accid_)
- [token\_](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo#token_)

## Properties

### address\_

• **address\_**: `string`[]

聊天室地址，地址通过应用服务器接口获取

#### Defined in

[ts/chatroom_def/chatroom_def.ts:149](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L149)

___

### app\_data\_file\_

• **app\_data\_file\_**: `string`

应用数据目录，匿名登录时必填,使用默认路径时只需传入单个目录名（不以反斜杠结尾)，使用自定义路径时需传入完整路径（以反斜杠结尾，并确保有正确的读写权限！）

#### Defined in

[ts/chatroom_def/chatroom_def.ts:151](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L151)

___

### sdk\_log\_level\_

• **sdk\_log\_level\_**: `number`

匿名登录时选填,定义见NIMSDKLogLevel（选填，SDK默认的内置级别为kNIMSDKLogLevelPro）

#### Defined in

[ts/chatroom_def/chatroom_def.ts:153](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L153)

___

### app\_key\_

• **app\_key\_**: `string`

应用appkey，匿名登录时必填

#### Defined in

[ts/chatroom_def/chatroom_def.ts:155](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L155)

___

### random\_id\_

• **random\_id\_**: `boolean`

是否开启随机ID模式，默认为关闭(false)，建议默认值

#### Defined in

[ts/chatroom_def/chatroom_def.ts:157](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L157)

___

### accid\_

• **accid\_**: `string`

使用自定义用户 ID，一旦指定，SDK 不会自动生成随机 ID，random 参数将无效

#### Defined in

[ts/chatroom_def/chatroom_def.ts:159](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L159)

___

### token\_

• **token\_**: `string`

登录聊天室的密码

#### Defined in

[ts/chatroom_def/chatroom_def.ts:161](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L161)
