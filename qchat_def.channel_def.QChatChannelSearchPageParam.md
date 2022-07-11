# Interface: QChatChannelSearchPageParam

[qchat_def/channel_def](../wiki/qchat_def.channel_def).QChatChannelSearchPageParam

**`Interface`**

QChatChannelSearchPageParam

## Table of contents

### Properties

- [server\_id](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#server_id)
- [keyword](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#keyword)
- [start\_time](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#start_time)
- [end\_time](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#end_time)
- [order](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#order)
- [sort](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#sort)
- [limit](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#limit)
- [cursor](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam#cursor)

## Properties

### server\_id

• **server\_id**: `number`

服务器 id, 若为空则表示在所有服务器下可见频道中搜索

#### Defined in

[ts/qchat_def/channel_def.ts:534](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L534)

___

### keyword

• **keyword**: `string`

搜索内容

#### Defined in

[ts/qchat_def/channel_def.ts:536](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L536)

___

### start\_time

• **start\_time**: `number`

起始时间

#### Defined in

[ts/qchat_def/channel_def.ts:538](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L538)

___

### end\_time

• **end\_time**: `number`

结束时间

#### Defined in

[ts/qchat_def/channel_def.ts:540](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L540)

___

### order

• **order**: [`NIMQChatSearchOrder`](../wiki/qchat_def.public_def.NIMQChatSearchOrder)

排序规则

#### Defined in

[ts/qchat_def/channel_def.ts:542](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L542)

___

### sort

• **sort**: [`NIMQChatChannelSearchSort`](../wiki/qchat_def.public_def.NIMQChatChannelSearchSort)

排序条件

#### Defined in

[ts/qchat_def/channel_def.ts:544](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L544)

___

### limit

• **limit**: `number`

查询条数

#### Defined in

[ts/qchat_def/channel_def.ts:546](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L546)

___

### cursor

• **cursor**: `string`

查询游标, 查询的起始位置

#### Defined in

[ts/qchat_def/channel_def.ts:548](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L548)
