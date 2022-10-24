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

• `Optional` **keyword**: `string`

搜索内容

#### Defined in

ts/qchat_def/server_def.ts:512

___

### start\_time

• `Optional` **start\_time**: `number`

起始时间

#### Defined in

ts/qchat_def/server_def.ts:514

___

### end\_time

• `Optional` **end\_time**: `number`

结束时间

#### Defined in

ts/qchat_def/server_def.ts:516

___

### order

• `Optional` **order**: [`NIMQChatSearchOrder`](../wiki/qchat_def.public_def.NIMQChatSearchOrder)

排序规则

#### Defined in

ts/qchat_def/server_def.ts:518

___

### sort

• `Optional` **sort**: [`NIMQChatServerSearchSort`](../wiki/qchat_def.public_def.NIMQChatServerSearchSort)

排序条件

#### Defined in

ts/qchat_def/server_def.ts:520

___

### server\_types

• `Optional` **server\_types**: `number`[]

搜索的服务器类型, 为空表示搜索所有类型

#### Defined in

ts/qchat_def/server_def.ts:522

___

### search\_type

• `Optional` **search\_type**: [`NIMQChatServerSearchType`](../wiki/qchat_def.public_def.NIMQChatServerSearchType)

搜索类型

#### Defined in

ts/qchat_def/server_def.ts:524

___

### limit

• `Optional` **limit**: `number`

查询条数

#### Defined in

ts/qchat_def/server_def.ts:526

___

### cursor

• `Optional` **cursor**: `string`

查询游标, 查询的起始位置

#### Defined in

ts/qchat_def/server_def.ts:528
