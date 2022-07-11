# Interface: QChatServerSearchPageParam

[qchat_def/server_def](../wiki/qchat_def.server_def).QChatServerSearchPageParam

**`Interface`**

QChatServerSearchPageParam

## Table of contents

### Properties

- [keyword](../wiki/qchat_def.server_def.QChatServerSearchPageParam#keyword)
- [start\_time](../wiki/qchat_def.server_def.QChatServerSearchPageParam#start_time)
- [end\_time](../wiki/qchat_def.server_def.QChatServerSearchPageParam#end_time)
- [order](../wiki/qchat_def.server_def.QChatServerSearchPageParam#order)
- [sort](../wiki/qchat_def.server_def.QChatServerSearchPageParam#sort)
- [server\_types](../wiki/qchat_def.server_def.QChatServerSearchPageParam#server_types)
- [search\_type](../wiki/qchat_def.server_def.QChatServerSearchPageParam#search_type)
- [limit](../wiki/qchat_def.server_def.QChatServerSearchPageParam#limit)
- [cursor](../wiki/qchat_def.server_def.QChatServerSearchPageParam#cursor)

## Properties

### keyword

• **keyword**: `string`

搜索内容

#### Defined in

[ts/qchat_def/server_def.ts:488](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L488)

___

### start\_time

• **start\_time**: `number`

起始时间

#### Defined in

[ts/qchat_def/server_def.ts:490](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L490)

___

### end\_time

• **end\_time**: `number`

结束时间

#### Defined in

[ts/qchat_def/server_def.ts:492](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L492)

___

### order

• **order**: [`NIMQChatSearchOrder`](../wiki/qchat_def.public_def.NIMQChatSearchOrder)

排序规则

#### Defined in

[ts/qchat_def/server_def.ts:494](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L494)

___

### sort

• **sort**: [`NIMQChatServerSearchSort`](../wiki/qchat_def.public_def.NIMQChatServerSearchSort)

排序条件

#### Defined in

[ts/qchat_def/server_def.ts:496](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L496)

___

### server\_types

• **server\_types**: `number`[]

搜索的服务器类型, 为空表示搜索所有类型

#### Defined in

[ts/qchat_def/server_def.ts:498](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L498)

___

### search\_type

• **search\_type**: [`NIMQChatServerSearchType`](../wiki/qchat_def.public_def.NIMQChatServerSearchType)

搜索类型

#### Defined in

[ts/qchat_def/server_def.ts:500](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L500)

___

### limit

• **limit**: `number`

查询条数

#### Defined in

[ts/qchat_def/server_def.ts:502](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L502)

___

### cursor

• **cursor**: `string`

查询游标, 查询的起始位置

#### Defined in

[ts/qchat_def/server_def.ts:504](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/server_def.ts#L504)
