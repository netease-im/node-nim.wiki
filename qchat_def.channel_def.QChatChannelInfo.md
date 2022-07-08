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

• **server\_id**: `number`

server id

#### Defined in

[ts/qchat_def/channel_def.ts:24](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L24)

___

### channel\_id

• **channel\_id**: `number`

channel id

#### Defined in

[ts/qchat_def/channel_def.ts:26](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L26)

___

### name

• **name**: `string`

名称

#### Defined in

[ts/qchat_def/channel_def.ts:28](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L28)

___

### topic

• **topic**: `string`

主题

#### Defined in

[ts/qchat_def/channel_def.ts:30](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L30)

___

### custom

• **custom**: `string`

自定义字段

#### Defined in

[ts/qchat_def/channel_def.ts:32](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L32)

___

### type

• **type**: [`NIMQChatChannelType`](../wiki/qchat_def.public_def.NIMQChatChannelType)

频道类型，0:消息频道

#### Defined in

[ts/qchat_def/channel_def.ts:34](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L34)

___

### owner

• **owner**: `string`

拥有者

#### Defined in

[ts/qchat_def/channel_def.ts:36](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L36)

___

### view\_mode

• **view\_mode**: [`NIMQChatChannelViewMode`](../wiki/qchat_def.public_def.NIMQChatChannelViewMode)

查看模式，只有在category_id为0或sync_mode为kNIMQChatChannelSyncModeNoSync时有效

#### Defined in

[ts/qchat_def/channel_def.ts:38](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L38)

___

### valid\_flag

• **valid\_flag**: `boolean`

有效标记，false:无效 true:有效

#### Defined in

[ts/qchat_def/channel_def.ts:40](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L40)

___

### create\_time

• **create\_time**: `number`

创建时间

#### Defined in

[ts/qchat_def/channel_def.ts:42](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L42)

___

### update\_time

• **update\_time**: `number`

更新时间

#### Defined in

[ts/qchat_def/channel_def.ts:44](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L44)

___

### category\_id

• **category\_id**: `number`

频道分组ID

#### Defined in

[ts/qchat_def/channel_def.ts:46](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L46)

___

### sync\_mode

• **sync\_mode**: [`NIMQChatChannelSyncMode`](../wiki/qchat_def.public_def.NIMQChatChannelSyncMode)

频道分组同步模式

#### Defined in

[ts/qchat_def/channel_def.ts:48](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L48)

___

### reorder\_weight

• **reorder\_weight**: `number`

自定义排序权重值

#### Defined in

[ts/qchat_def/channel_def.ts:50](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat_def/channel_def.ts#L50)
