# Interface: QChatMessageSearchPageParam

[qchat_def/message_def](../wiki/qchat_def.message_def).QChatMessageSearchPageParam

**`Interface`**

QChatMessageSearchPageParam

## Table of contents

### Properties

- [keyword](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#keyword)
- [server\_id](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#server_id)
- [channel\_id](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#channel_id)
- [from\_accid](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#from_accid)
- [from\_time](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#from_time)
- [to\_time](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#to_time)
- [msg\_types](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#msg_types)
- [sub\_types](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#sub_types)
- [include\_self](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#include_self)
- [order](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#order)
- [sort](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#sort)
- [limit](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#limit)
- [cursor](../wiki/qchat_def.message_def.QChatMessageSearchPageParam#cursor)

## Properties

### keyword

• `Optional` **keyword**: `string`

搜索关键字

#### Defined in

ts/qchat_def/message_def.ts:635

___

### server\_id

• `Optional` **server\_id**: `number`

服务器 ID

#### Defined in

ts/qchat_def/message_def.ts:637

___

### channel\_id

• `Optional` **channel\_id**: `number`

频道 ID

#### Defined in

ts/qchat_def/message_def.ts:639

___

### from\_accid

• `Optional` **from\_accid**: `string`

消息发送者ID

#### Defined in

ts/qchat_def/message_def.ts:641

___

### from\_time

• `Optional` **from\_time**: `number`

搜索的开始时间

#### Defined in

ts/qchat_def/message_def.ts:643

___

### to\_time

• `Optional` **to\_time**: `number`

搜索的结束时间

#### Defined in

ts/qchat_def/message_def.ts:645

___

### msg\_types

• `Optional` **msg\_types**: [`NIMQChatMsgType`](../wiki/qchat_def.public_def.NIMQChatMsgType)[]

搜索消息类型

#### Defined in

ts/qchat_def/message_def.ts:647

___

### sub\_types

• `Optional` **sub\_types**: `number`[]

搜索消息类型

#### Defined in

ts/qchat_def/message_def.ts:649

___

### include\_self

• `Optional` **include\_self**: `boolean`

是否包含自己的消息

#### Defined in

ts/qchat_def/message_def.ts:651

___

### order

• `Optional` **order**: [`NIMQChatSearchOrder`](../wiki/qchat_def.public_def.NIMQChatSearchOrder)

排序顺序

#### Defined in

ts/qchat_def/message_def.ts:653

___

### sort

• `Optional` **sort**: [`kNIMQChatMessageSearchSortCreateTime`](../wiki/qchat_def.public_def.NIMQChatMessageSearchSort#knimqchatmessagesearchsortcreatetime)

排序规则

#### Defined in

ts/qchat_def/message_def.ts:655

___

### limit

• `Optional` **limit**: `number`

查询条数

#### Defined in

ts/qchat_def/message_def.ts:657

___

### cursor

• `Optional` **cursor**: `string`

查询游标, 查询的起始位置

#### Defined in

ts/qchat_def/message_def.ts:659
