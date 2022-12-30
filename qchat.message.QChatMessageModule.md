# Class: QChatMessageModule

[qchat/message](../wiki/qchat.message).QChatMessageModule

## Hierarchy

- `EventEmitter`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>

  ↳ **`QChatMessageModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.message.QChatMessageModule#eventnames)
- [listeners](../wiki/qchat.message.QChatMessageModule#listeners)
- [listenerCount](../wiki/qchat.message.QChatMessageModule#listenercount)
- [emit](../wiki/qchat.message.QChatMessageModule#emit)
- [on](../wiki/qchat.message.QChatMessageModule#on)
- [addListener](../wiki/qchat.message.QChatMessageModule#addlistener)
- [once](../wiki/qchat.message.QChatMessageModule#once)
- [removeListener](../wiki/qchat.message.QChatMessageModule#removelistener)
- [off](../wiki/qchat.message.QChatMessageModule#off)
- [removeAllListeners](../wiki/qchat.message.QChatMessageModule#removealllisteners)
- [initEventHandlers](../wiki/qchat.message.QChatMessageModule#initeventhandlers)
- [send](../wiki/qchat.message.QChatMessageModule#send)
- [update](../wiki/qchat.message.QChatMessageModule#update)
- [revoke](../wiki/qchat.message.QChatMessageModule#revoke)
- [delete](../wiki/qchat.message.QChatMessageModule#delete)
- [getMessages](../wiki/qchat.message.QChatMessageModule#getmessages)
- [getMessagesCache](../wiki/qchat.message.QChatMessageModule#getmessagescache)
- [getLastMessages](../wiki/qchat.message.QChatMessageModule#getlastmessages)
- [markRead](../wiki/qchat.message.QChatMessageModule#markread)
- [reply](../wiki/qchat.message.QChatMessageModule#reply)
- [getMessageHistoryByIds](../wiki/qchat.message.QChatMessageModule#getmessagehistorybyids)
- [getReferMessages](../wiki/qchat.message.QChatMessageModule#getrefermessages)
- [getThreadMessages](../wiki/qchat.message.QChatMessageModule#getthreadmessages)
- [getThreadRootMessagesMeta](../wiki/qchat.message.QChatMessageModule#getthreadrootmessagesmeta)
- [getMentionedMeMessages](../wiki/qchat.message.QChatMessageModule#getmentionedmemessages)
- [areMentionedMeMessages](../wiki/qchat.message.QChatMessageModule#arementionedmemessages)
- [addQuickComment](../wiki/qchat.message.QChatMessageModule#addquickcomment)
- [removeQuickComment](../wiki/qchat.message.QChatMessageModule#removequickcomment)
- [getQuickComments](../wiki/qchat.message.QChatMessageModule#getquickcomments)
- [searchMsgByPage](../wiki/qchat.message.QChatMessageModule#searchmsgbypage)

### Properties

- [instance](../wiki/qchat.message.QChatMessageModule#instance)

### Constructors

- [constructor](../wiki/qchat.message.QChatMessageModule#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

#### Defined in

node_modules/eventemitter3/index.d.ts:20

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>[`Extract`<`T`, keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`QChatMessageEvents`](../wiki/qchat.message.QChatMessageEvents) |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.removeAllListeners

#### Defined in

node_modules/eventemitter3/index.d.ts:79

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

ts/qchat/message.ts:58

___

### send

▸ **send**(`param`): `Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

**`Fn`**

send(param: QChatSendMessageParam)
发送消息
@param[in] param 接口参数

**`See`**

QChatSendMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatSendMessageParam`](../wiki/qchat_def.message_def.QChatSendMessageParam) |

#### Returns

`Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

void

#### Defined in

ts/qchat/message.ts:66

___

### update

▸ **update**(`param`): `Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

**`Fn`**

update(param: QChatUpdateMessageParam)
更新消息
@param[in] param 接口参数

**`See`**

QChatUpdateMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatUpdateMessageParam`](../wiki/qchat_def.message_def.QChatUpdateMessageParam) |

#### Returns

`Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

#### Defined in

ts/qchat/message.ts:80

___

### revoke

▸ **revoke**(`param`): `Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

**`Fn`**

revoke(param: QChatRevokeMessageParam)
撤回消息，撤回未读消息不影响未读数
@param[in] param 接口参数

**`See`**

QChatRevokeMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatRevokeMessageParam`](../wiki/qchat_def.message_def.QChatRevokeMessageParam) |

#### Returns

`Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

void

#### Defined in

ts/qchat/message.ts:95

___

### delete

▸ **delete**(`param`): `Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

**`Fn`**

delete(param: QChatDeleteMessageParam)
删除消息，删除未读消息影响未读数
@param[in] param 接口参数

**`See`**

QChatDeleteMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatDeleteMessageParam`](../wiki/qchat_def.message_def.QChatDeleteMessageParam) |

#### Returns

`Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

void

#### Defined in

ts/qchat/message.ts:110

___

### getMessages

▸ **getMessages**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getMessages(param: QChatGetMessagesParam)
查询历史消息
@param[in] param 接口参数

**`See`**

QChatGetMessagesParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatGetMessagesParam`](../wiki/qchat_def.message_def.QChatGetMessagesParam) |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

void

#### Defined in

ts/qchat/message.ts:125

___

### getMessagesCache

▸ **getMessagesCache**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getMessagesCache(param: QChatGetMessagesCacheParam)

**`Brief`**

查询本地消息历史缓存, 仅用于无网络情况或加速页面显示时使用，恢复通信后应使用GetMessages的结果进行覆盖

**`See`**

QChatGetMessagesCacheParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMessagesCacheParam`](../wiki/qchat_def.message_def.QChatGetMessagesCacheParam) | 要查询的服务器、频道信息 |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

void

#### Defined in

ts/qchat/message.ts:141

___

### getLastMessages

▸ **getLastMessages**(`param`): `Promise`<[`QChatGetLastMessagesResp`](../wiki/qchat_def.message_def.QChatGetLastMessagesResp)\>

**`Fn`**

getLastMessages(param: QChatGetLastMessagesParam)
查询频道最后一条消息
@param[in] param 接口参数

**`See`**

QChatGetLastMessagesParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatGetLastMessagesParam`](../wiki/qchat_def.message_def.QChatGetLastMessagesParam) |

#### Returns

`Promise`<[`QChatGetLastMessagesResp`](../wiki/qchat_def.message_def.QChatGetLastMessagesResp)\>

void

#### Defined in

ts/qchat/message.ts:156

___

### markRead

▸ **markRead**(`param`): `Promise`<[`QChatMarkMessageReadResp`](../wiki/qchat_def.message_def.QChatMarkMessageReadResp)\>

**`Fn`**

markRead(param: QChatMarkMessageReadParam)
标记消息已读
@param[in] param 接口参数

**`See`**

QChatMarkMessageReadParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatMarkMessageReadParam`](../wiki/qchat_def.message_def.QChatMarkMessageReadParam) |

#### Returns

`Promise`<[`QChatMarkMessageReadResp`](../wiki/qchat_def.message_def.QChatMarkMessageReadResp)\>

void

#### Defined in

ts/qchat/message.ts:171

___

### reply

▸ **reply**(`param`): `Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

**`Fn`**

reply(param: QChatReplyMessageParam)

**`Brief`**

回复指定消息

**`Since`**

v9.1.0
@param[in] param 接口参数

**`See`**

QChatReplyMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatReplyMessageParam`](../wiki/qchat_def.message_def.QChatReplyMessageParam) |

#### Returns

`Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

#### Defined in

ts/qchat/message.ts:186

___

### getMessageHistoryByIds

▸ **getMessageHistoryByIds**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getMessageHistoryByIds(param: QChatGetMessageHistoryByIdsParam)

**`Brief`**

通过一组消息 ID 查询消息详情

**`Since`**

v9.1.0

**`See`**

QChatGetMessageHistoryByIdsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMessageHistoryByIdsParam`](../wiki/qchat_def.message_def.QChatGetMessageHistoryByIdsParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

#### Defined in

ts/qchat/message.ts:201

___

### getReferMessages

▸ **getReferMessages**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getReferMessages(param: QChatGetReferMessagesParam)

**`Brief`**

获取指定消息的引用消息内容

**`Since`**

v9.1.0

**`See`**

QChatGetReferMessagesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetReferMessagesParam`](../wiki/qchat_def.message_def.QChatGetReferMessagesParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

#### Defined in

ts/qchat/message.ts:216

___

### getThreadMessages

▸ **getThreadMessages**(`param`): `Promise`<[`QChatGetThreadMessagesResp`](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp)\>

**`Fn`**

getThreadMessages(param: QChatGetThreadMessagesParam)

**`Brief`**

分页获取一个 thread 消息得详细回复消息列表

**`Since`**

v9.1.0

**`See`**

QChatGetThreadMessagesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetThreadMessagesParam`](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetThreadMessagesResp`](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp)\>

#### Defined in

ts/qchat/message.ts:231

___

### getThreadRootMessagesMeta

▸ **getThreadRootMessagesMeta**(`param`): `Promise`<[`QChatGetThreadRootMessagesMetaResp`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp)\>

**`Fn`**

getThreadRootMessagesMeta(param: QChatGetThreadRootMessagesMetaParam)

**`Brief`**

获取一批 thread root 消息的基本信息（回复次数，最后回复时间）

**`Since`**

v9.1.0

**`See`**

QChatGetThreadRootMessagesMetaParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetThreadRootMessagesMetaParam`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetThreadRootMessagesMetaResp`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp)\>

#### Defined in

ts/qchat/message.ts:246

___

### getMentionedMeMessages

▸ **getMentionedMeMessages**(`param`): `Promise`<[`QChatMessageSearchPageResp`](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)\>

**`Fn`**

getMentionedMeMessages(param: QChatGetMentionedMeMessagesParam)

**`Brief`**

查询未读消息中 @ 当前用户的消息

**`Since`**

v9.9.0

**`See`**

QChatGetMentionedMeMessagesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMentionedMeMessagesParam`](../wiki/qchat_def.message_def.QChatGetMentionedMeMessagesParam) | 接口参数 |

#### Returns

`Promise`<[`QChatMessageSearchPageResp`](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)\>

#### Defined in

ts/qchat/message.ts:261

___

### areMentionedMeMessages

▸ **areMentionedMeMessages**(`param`): `Promise`<[`QChatAreMentionedMeMessagesResp`](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp)\>

**`Fn`**

areMentionedMeMessages(param: QChatAreMentionedMeMessagesParam)

**`Brief`**

查询指定消息中是否有 @ 当前用户的消息

**`Since`**

v9.9.0

**`See`**

QChatAreMentionedMeMessagesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAreMentionedMeMessagesParam`](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesParam) | 接口参数 |

#### Returns

`Promise`<[`QChatAreMentionedMeMessagesResp`](../wiki/qchat_def.message_def.QChatAreMentionedMeMessagesResp)\>

#### Defined in

ts/qchat/message.ts:276

___

### addQuickComment

▸ **addQuickComment**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

addQuickComment(param: QChatAddQuickCommentParam)

**`Brief`**

对指定消息添加快捷评论

**`Since`**

v9.1.0

**`See`**

QChatAddQuickCommentParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddQuickCommentParam`](../wiki/qchat_def.message_def.QChatAddQuickCommentParam) | 接口参数 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

#### Defined in

ts/qchat/message.ts:291

___

### removeQuickComment

▸ **removeQuickComment**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeQuickComment(param: QChatRemoveQuickCommentParam)

**`Brief`**

从某个消息上移除快捷评论

**`Since`**

v9.1.0

**`See`**

QChatRemoveQuickComm entParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveQuickCommentParam`](../wiki/qchat_def.message_def.QChatRemoveQuickCommentParam) | 接口参数 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

#### Defined in

ts/qchat/message.ts:306

___

### getQuickComments

▸ **getQuickComments**(`param`): `Promise`<[`QChatGetQuickCommentsResp`](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp)\>

**`Fn`**

getQuickComments(param: QChatGetQuickCommentsParam)

**`Brief`**

获取指定消息包含的快捷评论列表

**`Since`**

v9.1.0

**`See`**

QChatGetQuickCommentsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetQuickCommentsParam`](../wiki/qchat_def.message_def.QChatGetQuickCommentsParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetQuickCommentsResp`](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp)\>

#### Defined in

ts/qchat/message.ts:321

___

### searchMsgByPage

▸ **searchMsgByPage**(`param`): `Promise`<[`QChatMessageSearchPageResp`](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)\>

**`Fn`**

searchMsgByPage(param: QChatMessageSearchPageParam)

**`Brief`**

分页搜索消息

**`Since`**

v9.4.0

**`See`**

QChatSearchMsgByPageParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatMessageSearchPageParam`](../wiki/qchat_def.message_def.QChatMessageSearchPageParam) | 接口参数 |

#### Returns

`Promise`<[`QChatMessageSearchPageResp`](../wiki/qchat_def.message_def.QChatMessageSearchPageResp)\>

#### Defined in

ts/qchat/message.ts:336

## Properties

### instance

• **instance**: `any`

#### Defined in

ts/qchat/message.ts:52

## Constructors

### constructor

• **new QChatMessageModule**()

#### Overrides

EventEmitter&lt;QChatMessageEvents\&gt;.constructor

#### Defined in

ts/qchat/message.ts:53
