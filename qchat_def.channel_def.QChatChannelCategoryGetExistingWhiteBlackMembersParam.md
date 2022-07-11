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

• **cb**: [`ChannelCategoryGetExistingWhiteBlackMembersCallback`](../wiki/qchat_def.channel_def#channelcategorygetexistingwhiteblackmemberscallback)

获取频道分组白/黑名单成员回调

#### Defined in

[ts/qchat_def/channel_def.ts:716](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L716)

___

### server\_id

• **server\_id**: `number`

服务器 ID

#### Defined in

[ts/qchat_def/channel_def.ts:718](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L718)

___

### category\_id

• **category\_id**: `number`

分组ID

#### Defined in

[ts/qchat_def/channel_def.ts:720](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L720)

___

### type

• **type**: [`NIMQChatChannelWhiteBlackType`](../wiki/qchat_def.public_def.NIMQChatChannelWhiteBlackType)

白/黑名单类型

#### Defined in

[ts/qchat_def/channel_def.ts:722](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L722)

___

### accids

• **accids**: `string`[]

成员ID列表

#### Defined in

[ts/qchat_def/channel_def.ts:724](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat_def/channel_def.ts#L724)
