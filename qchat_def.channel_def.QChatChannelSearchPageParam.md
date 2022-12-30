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

• `Optional` **server\_id**: `number`

服务器 id, 若为空则表示在所有服务器下可见频道中搜索

#### Defined in

ts/qchat_def/channel_def.ts:558

___

### keyword

• `Optional` **keyword**: `string`

搜索内容

#### Defined in

ts/qchat_def/channel_def.ts:560

___

### start\_time

• `Optional` **start\_time**: `number`

起始时间

#### Defined in

ts/qchat_def/channel_def.ts:562

___

### end\_time

• `Optional` **end\_time**: `number`

结束时间

#### Defined in

ts/qchat_def/channel_def.ts:564

___

### order

• `Optional` **order**: [`NIMQChatSearchOrder`](../wiki/qchat_def.public_def.NIMQChatSearchOrder)

排序规则

#### Defined in

ts/qchat_def/channel_def.ts:566

___

### sort

• `Optional` **sort**: [`NIMQChatChannelSearchSort`](../wiki/qchat_def.public_def.NIMQChatChannelSearchSort)

排序条件

#### Defined in

ts/qchat_def/channel_def.ts:568

___

### limit

• `Optional` **limit**: `number`

查询条数

#### Defined in

ts/qchat_def/channel_def.ts:570

___

### cursor

• `Optional` **cursor**: `string`

查询游标, 查询的起始位置

#### Defined in

ts/qchat_def/channel_def.ts:572
