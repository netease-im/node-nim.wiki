# Interface: QChatChannelCategoryUpdateWhiteBlackMembersParam

[qchat_def/channel_def](../wiki/qchat_def.channel_def).QChatChannelCategoryUpdateWhiteBlackMembersParam

**`Interface`**

QChatChannelCategoryUpdateWhiteBlackMembersParam

## Table of contents

### Properties

- [cb](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam#cb)
- [server\_id](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam#server_id)
- [category\_id](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam#category_id)
- [accids](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam#accids)
- [type](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam#type)
- [ope\_type](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam#ope_type)

## Properties

### cb

• `Optional` **cb**: [`ChannelCategoryUpdateWhiteBlackMembersCallback`](../wiki/qchat_def.channel_def#channelcategoryupdatewhiteblackmemberscallback)

更新频道分组白/黑名单成员回调

#### Defined in

ts/qchat_def/channel_def.ts:708

___

### server\_id

• `Optional` **server\_id**: `number`

服务器 ID

#### Defined in

ts/qchat_def/channel_def.ts:710

___

### category\_id

• `Optional` **category\_id**: `number`

分组ID

#### Defined in

ts/qchat_def/channel_def.ts:712

___

### accids

• `Optional` **accids**: `string`[]

成员ID列表

#### Defined in

ts/qchat_def/channel_def.ts:714

___

### type

• `Optional` **type**: [`NIMQChatChannelWhiteBlackType`](../wiki/qchat_def.public_def.NIMQChatChannelWhiteBlackType)

白/黑名单类型

#### Defined in

ts/qchat_def/channel_def.ts:716

___

### ope\_type

• `Optional` **ope\_type**: [`NIMQChatChannelWhiteBlackOpeType`](../wiki/qchat_def.public_def.NIMQChatChannelWhiteBlackOpeType)

操作类型

#### Defined in

ts/qchat_def/channel_def.ts:718
