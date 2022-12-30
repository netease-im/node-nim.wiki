# Module: qchat\_def/message\_def

## Table of contents

### Interfaces

- [QChatMessageUpdateInfo](../wiki/qchat_def.message_def.QChatMessageUpdateInfo)
- [QChatMessageAntiSpamInfo](../wiki/qchat_def.message_def.QChatMessageAntiSpamInfo)
- [QChatMessageThreadInfo](../wiki/qchat_def.message_def.QChatMessageThreadInfo)
- [QChatMessageSend](../wiki/qchat_def.message_def.QChatMessageSend)
- [QChatMessageUpdateContent](../wiki/qchat_def.message_def.QChatMessageUpdateContent)
- [QChatMessageUpdateOpeInfo](../wiki/qchat_def.message_def.QChatMessageUpdateOpeInfo)
- [QChatMessage](../wiki/qchat_def.message_def.QChatMessage)
- [QChatRecvMsgResp](../wiki/qchat_def.message_def.QChatRecvMsgResp)
- [QChatMsgUpdatedResp](../wiki/qchat_def.message_def.QChatMsgUpdatedResp)
- [QChatSendMessageResp](../wiki/qchat_def.message_def.QChatSendMessageResp)
- [QChatUpdateMessageResp](../wiki/qchat_def.message_def.QChatUpdateMessageResp)
- [QChatGetMessagesResp](../wiki/qchat_def.message_def.QChatGetMessagesResp)
- [QChatGetLastMessagesResp](../wiki/qchat_def.message_def.QChatGetLastMessagesResp)
- [QChatMarkMessageReadResp](../wiki/qchat_def.message_def.QChatMarkMessageReadResp)
- [NIMQChatThreadMessageMetaInfo](../wiki/qchat_def.message_def.NIMQChatThreadMessageMetaInfo)
- [QChatGetThreadMessagesResp](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp)
- [QChatGetThreadRootMessagesMetaResp](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp)
- [QChatQuickCommentDetail](../wiki/qchat_def.message_def.QChatQuickCommentDetail)
- [QChatQuickCommentInfo](../wiki/qchat_def.message_def.QChatQuickCommentInfo)
- [QChatGetQuickCommentsResp](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp)
- [QChatMessageSearchPageResp](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)
- [QChatAreMentionedMeMessagesResp](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp)
- [QChatSendMessageParam](../wiki/qchat_def.message_def.QChatSendMessageParam)
- [QChatUpdateMessageParam](../wiki/qchat_def.message_def.QChatUpdateMessageParam)
- [QChatRevokeMessageParam](../wiki/qchat_def.message_def.QChatRevokeMessageParam)
- [QChatDeleteMessageParam](../wiki/qchat_def.message_def.QChatDeleteMessageParam)
- [QChatGetMessagesParam](../wiki/qchat_def.message_def.QChatGetMessagesParam)
- [QChatGetLastMessagesParam](../wiki/qchat_def.message_def.QChatGetLastMessagesParam)
- [QChatGetMessagesCacheParam](../wiki/qchat_def.message_def.QChatGetMessagesCacheParam)
- [QChatMarkMessageReadParam](../wiki/qchat_def.message_def.QChatMarkMessageReadParam)
- [QChatReplyMessageParam](../wiki/qchat_def.message_def.QChatReplyMessageParam)
- [NIMQChatGetMessageColumns](../wiki/qchat_def.message_def.NIMQChatGetMessageColumns)
- [QChatGetMessageHistoryByIdsParam](../wiki/qchat_def.message_def.QChatGetMessageHistoryByIdsParam)
- [QChatGetReferMessagesParam](../wiki/qchat_def.message_def.QChatGetReferMessagesParam)
- [QChatGetThreadMessagesParam](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam)
- [QChatGetMentionedMeMessagesParam](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam)
- [QChatAreMentionedMeMessagesParam](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesParam)
- [QChatAddQuickCommentParam](../wiki/qchat_def.message_def.QChatAddQuickCommentParam)
- [QChatRemoveQuickCommentParam](../wiki/qchat_def.message_def.QChatRemoveQuickCommentParam)
- [QChatGetThreadRootMessagesMetaParam](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaParam)
- [QChatGetQuickCommentsParam](../wiki/qchat_def.message_def.QChatGetQuickCommentsParam)
- [QChatMessageSearchPageParam](../wiki/qchat_def.message_def.QChatMessageSearchPageParam)

### Type Aliases

- [QChatReplyMessageResp](../wiki/qchat_def.message_def#qchatreplymessageresp)
- [QChatGetMessagesCacheResp](../wiki/qchat_def.message_def#qchatgetmessagescacheresp)
- [QChatGetMessageHistoryByIdsResp](../wiki/qchat_def.message_def#qchatgetmessagehistorybyidsresp)
- [QChatGetReferMessagesResp](../wiki/qchat_def.message_def#qchatgetrefermessagesresp)
- [QChatAddQuickCommentResp](../wiki/qchat_def.message_def#qchataddquickcommentresp)
- [QChatRemoveQuickCommentResp](../wiki/qchat_def.message_def#qchatremovequickcommentresp)
- [QChatGetMentionedMeMessagesResp](../wiki/qchat_def.message_def#qchatgetmentionedmemessagesresp)
- [RecvMsgCallback](../wiki/qchat_def.message_def#recvmsgcallback)
- [SendMsgCallback](../wiki/qchat_def.message_def#sendmsgcallback)
- [UpdateMsgCallback](../wiki/qchat_def.message_def#updatemsgcallback)
- [MsgUpdatedCallback](../wiki/qchat_def.message_def#msgupdatedcallback)
- [GetMessagesCallback](../wiki/qchat_def.message_def#getmessagescallback)
- [GetLastMessagesCallback](../wiki/qchat_def.message_def#getlastmessagescallback)
- [GetMessagesCacheCallback](../wiki/qchat_def.message_def#getmessagescachecallback)
- [MarkMessageReadCallback](../wiki/qchat_def.message_def#markmessagereadcallback)
- [ReplyMessageCallback](../wiki/qchat_def.message_def#replymessagecallback)
- [GetMessageHistoryByIdsCallback](../wiki/qchat_def.message_def#getmessagehistorybyidscallback)
- [GetReferMessagesCallback](../wiki/qchat_def.message_def#getrefermessagescallback)
- [GetThreadMessagesCallback](../wiki/qchat_def.message_def#getthreadmessagescallback)
- [GetThreadRootMessagesMetaCallback](../wiki/qchat_def.message_def#getthreadrootmessagesmetacallback)
- [QuickCommentCallback](../wiki/qchat_def.message_def#quickcommentcallback)
- [GetQuickCommentsCallback](../wiki/qchat_def.message_def#getquickcommentscallback)
- [MessageSearchPageCallback](../wiki/qchat_def.message_def#messagesearchpagecallback)
- [GetMentionedMeMessagesCallback](../wiki/qchat_def.message_def#getmentionedmemessagescallback)
- [AreMentionedMeMessagesCallback](../wiki/qchat_def.message_def#arementionedmemessagescallback)

## Type Aliases

### QChatReplyMessageResp

Ƭ **QChatReplyMessageResp**: [`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)

**`Interface`**

QChatReplyMessageResp

#### Defined in

ts/qchat_def/message_def.ts:249

___

### QChatGetMessagesCacheResp

Ƭ **QChatGetMessagesCacheResp**: [`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)

**`Interface`**

QChatGetMessagesCacheResp

#### Defined in

ts/qchat_def/message_def.ts:276

___

### QChatGetMessageHistoryByIdsResp

Ƭ **QChatGetMessageHistoryByIdsResp**: [`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)

**`Interface`**

QChatGetMessageHistoryByIdsResp

#### Defined in

ts/qchat_def/message_def.ts:279

___

### QChatGetReferMessagesResp

Ƭ **QChatGetReferMessagesResp**: [`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)

**`Interface`**

QChatGetReferMessagesResp

#### Defined in

ts/qchat_def/message_def.ts:282

___

### QChatAddQuickCommentResp

Ƭ **QChatAddQuickCommentResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatAddQuickCommentResp

#### Defined in

ts/qchat_def/message_def.ts:325

___

### QChatRemoveQuickCommentResp

Ƭ **QChatRemoveQuickCommentResp**: [`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)

**`Interface`**

QChatRemoveQuickCommentResp

#### Defined in

ts/qchat_def/message_def.ts:328

___

### QChatGetMentionedMeMessagesResp

Ƭ **QChatGetMentionedMeMessagesResp**: [`QChatMessageSearchPageResp`](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)

**`Interface`**

QChatGetMentionedMeMessagesResp

#### Defined in

ts/qchat_def/message_def.ts:377

___

### RecvMsgCallback

Ƭ **RecvMsgCallback**: (`resp`: [`QChatRecvMsgResp`](../wiki/qchat_def.message_def.QChatRecvMsgResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

接收消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatRecvMsgResp`](../wiki/qchat_def.message_def.QChatRecvMsgResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:388

___

### SendMsgCallback

Ƭ **SendMsgCallback**: (`resp`: [`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

发送消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:390

___

### UpdateMsgCallback

Ƭ **UpdateMsgCallback**: (`resp`: [`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

更新消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:392

___

### MsgUpdatedCallback

Ƭ **MsgUpdatedCallback**: (`resp`: [`QChatMsgUpdatedResp`](../wiki/qchat_def.message_def.QChatMsgUpdatedResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

消息更新回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatMsgUpdatedResp`](../wiki/qchat_def.message_def.QChatMsgUpdatedResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:394

___

### GetMessagesCallback

Ƭ **GetMessagesCallback**: (`resp`: [`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询历史消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:396

___

### GetLastMessagesCallback

Ƭ **GetLastMessagesCallback**: (`resp`: [`QChatGetLastMessagesResp`](../wiki/qchat_def.message_def.QChatGetLastMessagesResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询频道最后一条消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatGetLastMessagesResp`](../wiki/qchat_def.message_def.QChatGetLastMessagesResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:398

___

### GetMessagesCacheCallback

Ƭ **GetMessagesCacheCallback**: [`GetMessagesCallback`](../wiki/qchat_def.message_def#getmessagescallback)

本地获取消息回调

#### Defined in

ts/qchat_def/message_def.ts:400

___

### MarkMessageReadCallback

Ƭ **MarkMessageReadCallback**: (`resp`: [`QChatMarkMessageReadResp`](../wiki/qchat_def.message_def.QChatMarkMessageReadResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

消息已读标记回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatMarkMessageReadResp`](../wiki/qchat_def.message_def.QChatMarkMessageReadResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:402

___

### ReplyMessageCallback

Ƭ **ReplyMessageCallback**: (`resp`: [`QChatReplyMessageResp`](../wiki/qchat_def.message_def#qchatreplymessageresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

回复消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatReplyMessageResp`](../wiki/qchat_def.message_def#qchatreplymessageresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:404

___

### GetMessageHistoryByIdsCallback

Ƭ **GetMessageHistoryByIdsCallback**: [`GetMessagesCallback`](../wiki/qchat_def.message_def#getmessagescallback)

根据消息 ID 查询消息回调

#### Defined in

ts/qchat_def/message_def.ts:406

___

### GetReferMessagesCallback

Ƭ **GetReferMessagesCallback**: [`GetMessagesCallback`](../wiki/qchat_def.message_def#getmessagescallback)

获取关联消息回调

#### Defined in

ts/qchat_def/message_def.ts:408

___

### GetThreadMessagesCallback

Ƭ **GetThreadMessagesCallback**: (`resp`: [`QChatGetThreadMessagesResp`](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

获取 thread 消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatGetThreadMessagesResp`](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:410

___

### GetThreadRootMessagesMetaCallback

Ƭ **GetThreadRootMessagesMetaCallback**: (`resp`: [`QChatGetThreadRootMessagesMetaResp`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询Thread消息元信息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatGetThreadRootMessagesMetaResp`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:412

___

### QuickCommentCallback

Ƭ **QuickCommentCallback**: [`QChatBaseCallback`](../wiki/qchat_def.public_def#qchatbasecallback)

添加快捷回复回调

#### Defined in

ts/qchat_def/message_def.ts:414

___

### GetQuickCommentsCallback

Ƭ **GetQuickCommentsCallback**: (`resp`: [`QChatGetQuickCommentsResp`](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询快捷回复回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatGetQuickCommentsResp`](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:416

___

### MessageSearchPageCallback

Ƭ **MessageSearchPageCallback**: (`resp`: [`QChatMessageSearchPageResp`](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

消息分页搜索回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatMessageSearchPageResp`](../wiki/qchat_def.message_def.QChatMessageSearchPageResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:418

___

### GetMentionedMeMessagesCallback

Ƭ **GetMentionedMeMessagesCallback**: (`resp`: [`QChatGetMentionedMeMessagesResp`](../wiki/qchat_def.message_def#qchatgetmentionedmemessagesresp)) => `void`

#### Type declaration

▸ (`resp`): `void`

根据消息 ID 查询消息回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatGetMentionedMeMessagesResp`](../wiki/qchat_def.message_def#qchatgetmentionedmemessagesresp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:420

___

### AreMentionedMeMessagesCallback

Ƭ **AreMentionedMeMessagesCallback**: (`resp`: [`QChatAreMentionedMeMessagesResp`](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp)) => `void`

#### Type declaration

▸ (`resp`): `void`

查询消息是否 @ 当前用户回调

##### Parameters

| Name | Type |
| :------ | :------ |
| `resp` | [`QChatAreMentionedMeMessagesResp`](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp) |

##### Returns

`void`

#### Defined in

ts/qchat_def/message_def.ts:422
