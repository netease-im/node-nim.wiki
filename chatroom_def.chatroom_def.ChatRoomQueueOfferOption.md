# Interface: ChatRoomQueueOfferOption

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).ChatRoomQueueOfferOption

## Table of contents

### Properties

- [transient\_](../wiki/chatroom_def.chatroom_def.ChatRoomQueueOfferOption#transient_)
- [element\_accid\_](../wiki/chatroom_def.chatroom_def.ChatRoomQueueOfferOption#element_accid_)

## Properties

### transient\_

• **transient\_**: `boolean`

true 表示当提交这个新元素的用户从聊天室掉线或退出的时候，需要删除这个元素；默认 false 表示不删除

#### Defined in

[ts/chatroom_def/chatroom_def.ts:378](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L378)

___

### element\_accid\_

• **element\_accid\_**: `string`

队列元素所属账号，默认不传表示队列元素属于当前操作人，管理员可以指定队列元素归属于其他合法账号

#### Defined in

[ts/chatroom_def/chatroom_def.ts:380](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L380)
