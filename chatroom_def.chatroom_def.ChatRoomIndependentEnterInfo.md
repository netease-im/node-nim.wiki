# Interface: ChatRoomIndependentEnterInfo

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomIndependentEnterInfo

## Table of contents

### Properties

- [address\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#address_)
- [app\_data\_file\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#app_data_file_)
- [sdk\_log\_level\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#sdk_log_level_)
- [app\_key\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#app_key_)
- [accid\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#accid_)
- [token\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#token_)
- [login\_tags\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#login_tags_)
- [notify\_tags\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#notify_tags_)
- [location\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#location_)
- [enable\_location\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#enable_location_)
- [auth\_type\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#auth_type_)
- [login\_ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#login_ext_)
- [anti\_spam\_business\_id\_](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo#anti_spam_business_id_)

## Properties

### address\_

• `Optional` **address\_**: `string`[]

聊天室地址，地址通过应用服务器接口获取

#### Defined in

ts/chatroom_def/chatroom_def.ts:121

___

### app\_data\_file\_

• `Optional` **app\_data\_file\_**: `string`

应用数据目录

#### Defined in

ts/chatroom_def/chatroom_def.ts:123

___

### sdk\_log\_level\_

• `Optional` **sdk\_log\_level\_**: `number`

匿名登录时选填,定义见NIMSDKLogLevel（选填，SDK默认的内置级别为kNIMSDKLogLevelPro）

#### Defined in

ts/chatroom_def/chatroom_def.ts:125

___

### app\_key\_

• `Optional` **app\_key\_**: `string`

应用appkey，匿名登录时必填

#### Defined in

ts/chatroom_def/chatroom_def.ts:127

___

### accid\_

• `Optional` **accid\_**: `string`

登录聊天室的账号

#### Defined in

ts/chatroom_def/chatroom_def.ts:129

___

### token\_

• `Optional` **token\_**: `string`

登录聊天室的密码

#### Defined in

ts/chatroom_def/chatroom_def.ts:131

___

### login\_tags\_

• `Optional` **login\_tags\_**: `string`[]

登录标签，可以设置多个

#### Defined in

ts/chatroom_def/chatroom_def.ts:133

___

### notify\_tags\_

• `Optional` **notify\_tags\_**: `string`

登录登出通知的目标标签

#### Defined in

ts/chatroom_def/chatroom_def.ts:135

___

### location\_

• `Optional` **location\_**: [`NIMChatRoomLocation`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLocation)

位置坐标描述

#### Defined in

ts/chatroom_def/chatroom_def.ts:137

___

### enable\_location\_

• `Optional` **enable\_location\_**: `boolean`

是否启用空间消息能力，true 为启用，false 为关闭，SDK 不解析 location 相关信息

#### Defined in

ts/chatroom_def/chatroom_def.ts:139

___

### auth\_type\_

• `Optional` **auth\_type\_**: `number`

鉴权方式，0表示最初的loginToken的校验方式，1表示基于appSecret计算的token鉴权方式，2表示基于第三方回调的token鉴权方式，默认0

#### Defined in

ts/chatroom_def/chatroom_def.ts:141

___

### login\_ext\_

• `Optional` **login\_ext\_**: `string`

登录自定义字段

#### Defined in

ts/chatroom_def/chatroom_def.ts:143

___

### anti\_spam\_business\_id\_

• `Optional` **anti\_spam\_business\_id\_**: `string`

反垃圾相关业务id

#### Defined in

ts/chatroom_def/chatroom_def.ts:145
