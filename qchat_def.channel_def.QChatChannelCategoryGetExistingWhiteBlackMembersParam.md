# Interface: QChatChannelCategoryGetExistingWhiteBlackMembersParam

[qchat_def/channel_def](../wiki/qchat_def.channel_def).QChatChannelCategoryGetExistingWhiteBlackMembersParam

**`Interface`**

QChatChannelCategoryGetExistingWhiteBlackMembersParam

## Table of contents

### Properties

- [cb](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam#cb)
- [server\_id](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam#server_id)
- [category\_id](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam#category_id)
- [type](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam#type)
- [accids](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam#accids)

## Properties

### cb

• `Optional` **cb**: [`ChannelCategoryGetExistingWhiteBlackMembersCallback`](../wiki/qchat_def.channel_def#channelcategorygetexistingwhiteblackmemberscallback)

获取频道分组白/黑名单成员回调

#### Defined in

ts/qchat_def/channel_def.ts:740

___

### server\_id

• `Optional` **server\_id**: `number`

服务器 ID

#### Defined in

ts/qchat_def/channel_def.ts:742

___

### category\_id

• `Optional` **category\_id**: `number`

分组ID

#### Defined in

ts/qchat_def/channel_def.ts:744

___

### type

• `Optional` **type**: [`NIMQChatChannelWhiteBlackType`](../wiki/qchat_def.public_def.NIMQChatChannelWhiteBlackType)

白/黑名单类型

#### Defined in

ts/qchat_def/channel_def.ts:746

___

### accids

• `Optional` **accids**: `string`[]

成员ID列表

#### Defined in

ts/qchat_def/channel_def.ts:748
