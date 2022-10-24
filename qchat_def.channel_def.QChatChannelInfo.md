# Interface: QChatChannelInfo

[qchat_def/channel_def](../wiki/qchat_def.channel_def).QChatChannelInfo

## Table of contents

### Properties

- [server\_id](../wiki/qchat_def.channel_def.QChatChannelInfo#server_id)
- [channel\_id](../wiki/qchat_def.channel_def.QChatChannelInfo#channel_id)
- [name](../wiki/qchat_def.channel_def.QChatChannelInfo#name)
- [topic](../wiki/qchat_def.channel_def.QChatChannelInfo#topic)
- [custom](../wiki/qchat_def.channel_def.QChatChannelInfo#custom)
- [type](../wiki/qchat_def.channel_def.QChatChannelInfo#type)
- [owner](../wiki/qchat_def.channel_def.QChatChannelInfo#owner)
- [view\_mode](../wiki/qchat_def.channel_def.QChatChannelInfo#view_mode)
- [valid\_flag](../wiki/qchat_def.channel_def.QChatChannelInfo#valid_flag)
- [create\_time](../wiki/qchat_def.channel_def.QChatChannelInfo#create_time)
- [update\_time](../wiki/qchat_def.channel_def.QChatChannelInfo#update_time)
- [category\_id](../wiki/qchat_def.channel_def.QChatChannelInfo#category_id)
- [sync\_mode](../wiki/qchat_def.channel_def.QChatChannelInfo#sync_mode)
- [reorder\_weight](../wiki/qchat_def.channel_def.QChatChannelInfo#reorder_weight)

## Properties

### server\_id

• `Optional` **server\_id**: `number`

server id

#### Defined in

ts/qchat_def/channel_def.ts:24

___

### channel\_id

• `Optional` **channel\_id**: `number`

channel id

#### Defined in

ts/qchat_def/channel_def.ts:26

___

### name

• `Optional` **name**: `string`

名称

#### Defined in

ts/qchat_def/channel_def.ts:28

___

### topic

• `Optional` **topic**: `string`

主题

#### Defined in

ts/qchat_def/channel_def.ts:30

___

### custom

• `Optional` **custom**: `string`

自定义字段

#### Defined in

ts/qchat_def/channel_def.ts:32

___

### type

• `Optional` **type**: [`NIMQChatChannelType`](../wiki/qchat_def.public_def.NIMQChatChannelType)

频道类型，0:消息频道

#### Defined in

ts/qchat_def/channel_def.ts:34

___

### owner

• `Optional` **owner**: `string`

拥有者

#### Defined in

ts/qchat_def/channel_def.ts:36

___

### view\_mode

• `Optional` **view\_mode**: [`NIMQChatChannelViewMode`](../wiki/qchat_def.public_def.NIMQChatChannelViewMode)

查看模式，只有在category_id为0或sync_mode为kNIMQChatChannelSyncModeNoSync时有效

#### Defined in

ts/qchat_def/channel_def.ts:38

___

### valid\_flag

• `Optional` **valid\_flag**: `boolean`

有效标记，false:无效 true:有效

#### Defined in

ts/qchat_def/channel_def.ts:40

___

### create\_time

• `Optional` **create\_time**: `number`

创建时间

#### Defined in

ts/qchat_def/channel_def.ts:42

___

### update\_time

• `Optional` **update\_time**: `number`

更新时间

#### Defined in

ts/qchat_def/channel_def.ts:44

___

### category\_id

• `Optional` **category\_id**: `number`

频道分组ID

#### Defined in

ts/qchat_def/channel_def.ts:46

___

### sync\_mode

• `Optional` **sync\_mode**: [`NIMQChatChannelSyncMode`](../wiki/qchat_def.public_def.NIMQChatChannelSyncMode)

频道分组同步模式

#### Defined in

ts/qchat_def/channel_def.ts:48

___

### reorder\_weight

• `Optional` **reorder\_weight**: `number`

自定义排序权重值

#### Defined in

ts/qchat_def/channel_def.ts:50
