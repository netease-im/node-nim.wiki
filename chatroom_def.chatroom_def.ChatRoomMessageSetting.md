# Interface: ChatRoomMessageSetting

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomMessageSetting

## Table of contents

### Properties

- [resend\_flag\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#resend_flag_)
- [ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#ext_)
- [anti\_spam\_enable\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#anti_spam_enable_)
- [anti\_spam\_content\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#anti_spam_content_)
- [history\_save\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#history_save_)
- [anti\_spam\_bizid\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#anti_spam_bizid_)
- [anti\_spam\_using\_yidun\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#anti_spam_using_yidun_)
- [high\_priority\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#high_priority_)
- [yidun\_anti\_cheating\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#yidun_anti_cheating_)
- [env\_config\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#env_config_)
- [anti\_spam\_ext\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#anti_spam_ext_)
- [location\_](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#location_)
- [to\_accids](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting#to_accids)

## Properties

### resend\_flag\_

• **resend\_flag\_**: `boolean`

消息重发标记位

#### Defined in

[ts/chatroom_def/chatroom_def.ts:196](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L196)

___

### ext\_

• **ext\_**: `string`

第三方扩展字段, 必须为可以解析为json的非格式化的字符串，长度限制4096

#### Defined in

[ts/chatroom_def/chatroom_def.ts:198](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L198)

___

### anti\_spam\_enable\_

• **anti\_spam\_enable\_**: `boolean`

是否需要过易盾反垃圾

#### Defined in

[ts/chatroom_def/chatroom_def.ts:200](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L200)

___

### anti\_spam\_content\_

• **anti\_spam\_content\_**: `string`

(可选)开发者自定义的反垃圾字段,长度限制2048

#### Defined in

[ts/chatroom_def/chatroom_def.ts:202](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L202)

___

### history\_save\_

• **history\_save\_**: `boolean`

(可选)是否存云端消息历史，默认存

#### Defined in

[ts/chatroom_def/chatroom_def.ts:204](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L204)

___

### anti\_spam\_bizid\_

• **anti\_spam\_bizid\_**: `string`

(可选)用户配置的对某些单条消息另外的反垃圾的业务ID

#### Defined in

[ts/chatroom_def/chatroom_def.ts:206](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L206)

___

### anti\_spam\_using\_yidun\_

• **anti\_spam\_using\_yidun\_**: `number`

(可选) 单条消息是否使用易盾反垃圾 0:(在开通易盾的情况下)不过易盾反垃圾而是通用反垃圾,其他都是按照原来的规则

#### Defined in

[ts/chatroom_def/chatroom_def.ts:208](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L208)

___

### high\_priority\_

• **high\_priority\_**: `number`

高优先级消息标记,1:是; 非高优先级消息不带该字段,服务器填写,发送方不需要填写

#### Defined in

[ts/chatroom_def/chatroom_def.ts:210](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L210)

___

### yidun\_anti\_cheating\_

• **yidun\_anti\_cheating\_**: `string`

(可选)String, 易盾反垃圾增强反作弊专属字段, 限制json，长度限制1024

#### Defined in

[ts/chatroom_def/chatroom_def.ts:212](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L212)

___

### env\_config\_

• **env\_config\_**: `string`

(可选) 自定义抄送配置

#### Defined in

[ts/chatroom_def/chatroom_def.ts:214](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L214)

___

### anti\_spam\_ext\_

• **anti\_spam\_ext\_**: `string`

(可选)String, 易盾反垃圾扩展字段，限制json，长度限制1024

#### Defined in

[ts/chatroom_def/chatroom_def.ts:216](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L216)

___

### location\_

• **location\_**: [`NIMChatRoomLocation`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLocation)

(可选)发送消息时附加的位置信息

#### Defined in

[ts/chatroom_def/chatroom_def.ts:218](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L218)

___

### to\_accids

• **to\_accids**: `string`[]

(可选)消息接受者，如果设置了本字段，且不为空，则本消息为聊天室定向消息（聊天室定向消息不会存历史）

#### Defined in

[ts/chatroom_def/chatroom_def.ts:220](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L220)
