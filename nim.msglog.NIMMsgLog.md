# Class: NIMMsgLog

[nim/msglog](../wiki/nim.msglog).NIMMsgLog

## Hierarchy

- `EventEmitter`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>

  ↳ **`NIMMsgLog`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.msglog.NIMMsgLog#eventnames)
- [listeners](../wiki/nim.msglog.NIMMsgLog#listeners)
- [listenerCount](../wiki/nim.msglog.NIMMsgLog#listenercount)
- [emit](../wiki/nim.msglog.NIMMsgLog#emit)
- [on](../wiki/nim.msglog.NIMMsgLog#on)
- [addListener](../wiki/nim.msglog.NIMMsgLog#addlistener)
- [once](../wiki/nim.msglog.NIMMsgLog#once)
- [removeListener](../wiki/nim.msglog.NIMMsgLog#removelistener)
- [off](../wiki/nim.msglog.NIMMsgLog#off)
- [removeAllListeners](../wiki/nim.msglog.NIMMsgLog#removealllisteners)
- [initEventHandlers](../wiki/nim.msglog.NIMMsgLog#initeventhandlers)
- [queryMsgByIDAysnc](../wiki/nim.msglog.NIMMsgLog#querymsgbyidaysnc)
- [queryMsgAsync](../wiki/nim.msglog.NIMMsgLog#querymsgasync)
- [getMessagesDynamically](../wiki/nim.msglog.NIMMsgLog#getmessagesdynamically)
- [queryMsgOnlineAsync](../wiki/nim.msglog.NIMMsgLog#querymsgonlineasync)
- [queryMsgByKeywordOnlineAsync](../wiki/nim.msglog.NIMMsgLog#querymsgbykeywordonlineasync)
- [queryMsgOfSpecifiedTypeInASessionAsync](../wiki/nim.msglog.NIMMsgLog#querymsgofspecifiedtypeinasessionasync)
- [queryMsgByOptionsAsync](../wiki/nim.msglog.NIMMsgLog#querymsgbyoptionsasync)
- [batchStatusReadAsync](../wiki/nim.msglog.NIMMsgLog#batchstatusreadasync)
- [batchStatusDeleteAsync](../wiki/nim.msglog.NIMMsgLog#batchstatusdeleteasync)
- [setStatusAsync](../wiki/nim.msglog.NIMMsgLog#setstatusasync)
- [setSubStatusAsync](../wiki/nim.msglog.NIMMsgLog#setsubstatusasync)
- [writeMsglogToLocalAsync](../wiki/nim.msglog.NIMMsgLog#writemsglogtolocalasync)
- [deleteBySessionTypeAsync](../wiki/nim.msglog.NIMMsgLog#deletebysessiontypeasync)
- [deleteAsync](../wiki/nim.msglog.NIMMsgLog#deleteasync)
- [deleteAllAsync](../wiki/nim.msglog.NIMMsgLog#deleteallasync)
- [deleteMsgByTimeAsync](../wiki/nim.msglog.NIMMsgLog#deletemsgbytimeasync)
- [exportDbAsync](../wiki/nim.msglog.NIMMsgLog#exportdbasync)
- [importDbAsync](../wiki/nim.msglog.NIMMsgLog#importdbasync)
- [sendReceiptAsync](../wiki/nim.msglog.NIMMsgLog#sendreceiptasync)
- [querySentMessageBeReaded](../wiki/nim.msglog.NIMMsgLog#querysentmessagebereaded)
- [queryReceivedMsgReceiptSent](../wiki/nim.msglog.NIMMsgLog#queryreceivedmsgreceiptsent)
- [updateLocalExtAsync](../wiki/nim.msglog.NIMMsgLog#updatelocalextasync)
- [readAllAsync](../wiki/nim.msglog.NIMMsgLog#readallasync)
- [exportBackupToRemote](../wiki/nim.msglog.NIMMsgLog#exportbackuptoremote)
- [importBackupToRemote](../wiki/nim.msglog.NIMMsgLog#importbackuptoremote)
- [cancelImportBackupFromRemote](../wiki/nim.msglog.NIMMsgLog#cancelimportbackupfromremote)
- [cancelExportBackupToRemote](../wiki/nim.msglog.NIMMsgLog#cancelexportbackuptoremote)
- [deleteHistoryOnlineAsync](../wiki/nim.msglog.NIMMsgLog#deletehistoryonlineasync)
- [deleteHistoryOnlineAsyncEx](../wiki/nim.msglog.NIMMsgLog#deletehistoryonlineasyncex)
- [deleteMessageSelfAsync](../wiki/nim.msglog.NIMMsgLog#deletemessageselfasync)
- [queryMessageIsThreadRoot](../wiki/nim.msglog.NIMMsgLog#querymessageisthreadroot)
- [queryMessageOnline](../wiki/nim.msglog.NIMMsgLog#querymessageonline)
- [queryThreadHistoryMsg](../wiki/nim.msglog.NIMMsgLog#querythreadhistorymsg)
- [fullTextSearchOnlineAsync](../wiki/nim.msglog.NIMMsgLog#fulltextsearchonlineasync)

### Properties

- [msglog](../wiki/nim.msglog.NIMMsgLog#msglog)

### Constructors

- [constructor](../wiki/nim.msglog.NIMMsgLog#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>]) => `void`[]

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
| `event` | keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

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
| `T` | extends keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>[`Extract`<`T`, keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`NIMMsgLogEvents`](../wiki/nim.msglog.NIMMsgLogEvents) |

#### Returns

[`NIMMsgLog`](../wiki/nim.msglog.NIMMsgLog)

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

ts/nim/msglog.ts:60

___

### queryMsgByIDAysnc

▸ **queryMsgByIDAysnc**(`clientMsgId`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)]\>

根据消息ID查询本地（单条）消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `clientMsgId` | `string` | 客户端消息ID |
| `cb` | ``null`` \| [`QuerySingleMsgCallback`](../wiki/nim_def.msglog_def#querysinglemsgcallback) | 查询本地消息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:74

___

### queryMsgAsync

▸ **queryMsgAsync**(`accid`, `to_type`, `limit_count`, `anchor_msg_time`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

查询本地消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 查询id，account_id/uid或者tid |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `limit_count` | `number` | 一次查询数量，建议20 |
| `anchor_msg_time` | `number` | 作为此次查询的定位点的消息历史的消息时间戳（上次查询最后一条消息的时间戳，按指定的时间的顺序起查，默认为逆序，2.4.0之前命名为last_name） |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) | 查询本地消息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:107

___

### getMessagesDynamically

▸ **getMessagesDynamically**(`session_id`, `to_type`, `from_time`, `to_time`, `limit_count`, `anchor_client_msg_id`, `anchor_server_msg_id`, `direction`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`GetMessagesResult`](../wiki/nim_def.msglog_def.GetMessagesResult)]\>

查询历史消息，基于本地可信时间段信息来动态判断获取消息的途径
@param[in] session_id                会话id
@param[in] to_type                   会话类型, 双人0，群组1, 超大群5
@param[in] from_time                 开始时间, 包含
@param[in] to_time                   结束时间, 大于from_time, 0表示当前时间; 只有在direction为kForward且anchor_client_msg_id不为空时才包含
@param[in] limit_count               查询数量
@param[in] anchor_client_msg_id      查询起始的客户端消息id, 查询结果不包括这条消息
@param[in] anchor_server_msg_id      查询起始的服务器消息id, 查询结果不包括这条消息
@param[in] direction                 查询方向
@param[in] cb                        查询消息的回调函数
@param[in] json_extension            json扩展参数（备用，目前不需要）

**`Note`**

错误码  200:成功

#### Parameters

| Name | Type |
| :------ | :------ |
| `session_id` | `string` |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) |
| `from_time` | `number` |
| `to_time` | `number` |
| `limit_count` | `number` |
| `anchor_client_msg_id` | `string` |
| `anchor_server_msg_id` | `number` |
| `direction` | [`NIMMsglogSearchDirection`](../wiki/nim_def.msglog_def.NIMMsglogSearchDirection) |
| `cb` | ``null`` \| [`GetMessagesDynamicallyCallback`](../wiki/nim_def.msglog_def#getmessagesdynamicallycallback) |
| `jsonExtension` | `string` |

#### Returns

`Promise`<``null`` \| [[`GetMessagesResult`](../wiki/nim_def.msglog_def.GetMessagesResult)]\>

void

#### Defined in

ts/nim/msglog.ts:150

___

### queryMsgOnlineAsync

▸ **queryMsgOnlineAsync**(`param`, `cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

在线查询消息（不包括系统消息）

**`Note`**

<pre>
200:成功
403:禁止访问(不在该群,只针对群组会话)
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QueryMsgOnlineAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgOnlineAsyncParam) | 查询参数 |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) | 在线查询消息的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:194

___

### queryMsgByKeywordOnlineAsync

▸ **queryMsgByKeywordOnlineAsync**(`param`, `cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

在线查询消息（不包括系统消息）

**`Note`**

<pre>
200:成功
403:禁止访问(不在该群,只针对群组会话)
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QueryMsgByKeywordOnlineParam`](../wiki/nim_def.msglog_def.QueryMsgByKeywordOnlineParam) | 查询参数 |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) | 在线查询消息的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:220

___

### queryMsgOfSpecifiedTypeInASessionAsync

▸ **queryMsgOfSpecifiedTypeInASessionAsync**(`to_type`, `id`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

根据指定条件在一个会话中查询指定单个或多个类型的本地消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (nim_msglog_def.h) |
| `id` | `string` | 查询id，对方的account id或者群组tid。 |
| `limit_count` | `number` | 本次查询的消息条数上限(最多100条) |
| `fromTime` | `number` | 起始时间点，单位：毫秒 |
| `endTime` | `number` | 结束时间点，单位：毫秒 |
| `endClientMsgId` | `string` | 结束查询的最后一条消息的end_client_msg_id(不包含在查询结果中) |
| `reverse` | `boolean` | true：反向查询(按时间正序起查，正序排列)，false：按时间逆序起查，逆序排列（建议默认为false） |
| `msgType` | [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType)[] | 检索的消息类型 |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) | 在线查询消息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:255

___

### queryMsgByOptionsAsync

▸ **queryMsgByOptionsAsync**(`param`, `cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

根据指定条件查询本地消息,使用此接口可以完成全局搜索等功能,具体请参阅开发手册

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QueryMsgByOptionsAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgByOptionsAsyncParam) | 查询参数 |
| `cb` | ``null`` \| [`QueryMsgCallback`](../wiki/nim_def.msglog_def#querymsgcallback) | 在线查询消息的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

boolean  检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:301

___

### batchStatusReadAsync

▸ **batchStatusReadAsync**(`accid`, `to_type`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

批量设置已读状态

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 查询id，account_id/uid或者tid |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `cb` | ``null`` \| [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:330

___

### batchStatusDeleteAsync

▸ **batchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

删除某个会话的全部聊天记录

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 要删除会话的id，account_id/uid或者tid |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `cb` | ``null`` \| [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:367

___

### setStatusAsync

▸ **setStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

设置消息状态

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `status` | [`NIMMsgLogStatus`](../wiki/nim_def.msglog_def.NIMMsgLogStatus) | 消息状态枚举值 |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:405

___

### setSubStatusAsync

▸ **setSubStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

设置消息子状态

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `status` | [`NIMMsgLogSubStatus`](../wiki/nim_def.msglog_def.NIMMsgLogSubStatus) | 消息子状态枚举值 |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:441

___

### writeMsglogToLocalAsync

▸ **writeMsglogToLocalAsync**(`talkId`, `msg`, `needUpdateSession`, `composeLastMsg`, `excludeMsgType`, `cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

只往本地消息历史数据库里写入一条消息（如果已存在这条消息，则更新。通常是APP的本地自定义消息，并不会发给服务器）

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `talkId` | `string` | 会话id，对方的account id或者群组tid |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 消息内容 |
| `needUpdateSession` | `boolean` | 是否更新会话列表（一般最新一条消息有这个需求） |
| `composeLastMsg` | `boolean` | 如果消息历史中有该会话的消息，是否将该会话最后一条消息随会话变更上报，true 为携带，否则不携带 |
| `excludeMsgType` | `number`[] | 如果 compose_last_msg = true，则可根据需要排除指定最后一条消息的类型 |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) | 操作结果的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:479

___

### deleteBySessionTypeAsync

▸ **deleteBySessionTypeAsync**(`delSessions`, `to_type`, `revert_by_query_online`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

删除指定会话类型的所有消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `delSessions` | `boolean` | 是否删除会话 |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型 |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `cb` | ``null`` \| [`ModifyMultipleMsglogCallback`](../wiki/nim_def.msglog_def#modifymultiplemsglogcallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:513

___

### deleteAsync

▸ **deleteAsync**(`session_id`, `to_type`, `msg_id`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

删除指定一条消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id，对方的account id或者群组tid |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型 |
| `msg_id` | `string` | 消息id |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:552

___

### deleteAllAsync

▸ **deleteAllAsync**(`del_session`, `revert_by_query_online`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

删除全部消息历史

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `del_session` | `boolean` | 是否删除所有会话列表项（即全部最近联系人）。   ture则删除，并通过nim_session_reg_change_cb注册的回调通知上层kNIMSessionCommandRemoveAll事件（不会触发每个会话项的kNIMSessionCommandRemove事件）；   false则不删除，并将所有会话项的最后一条消息的状态kNIMSessionMsgStatus设置为已删除状态，并通过nim_session_reg_change_cb注册的回调通知上层kNIMSession     CommandAllMsgDeleted事件（不会触发每个会话项的kNIMSessionCommandUpdate事件，避免频繁通知上层）。 |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:593

___

### deleteMsgByTimeAsync

▸ **deleteMsgByTimeAsync**(`session_id`, `to_type`, `revert_by_query_online`, `timestamp1`, `timestamp2`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

根据时间段删除部分会话的历史消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 要删除消息的会话ID |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 要删除消息的会话类型 |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `timestamp1` | `number` | 单位ms timestamp1 与 timestamp2 组成一个时间段，SDK 内部会判断大小调整入参顺序 |
| `timestamp2` | `number` | 单位ms timestamp2 与 timestamp1 组成一个时间段，SDK 内部会判断大小调整入参顺序 |
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:627

___

### exportDbAsync

▸ **exportDbAsync**(`dst_path`, `cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

导出整个消息历史DB文件（不包括系统消息历史）

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dst_path` | `string` | 导出时保存的目标全路径（UTF-8编码）。 |
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:668

___

### importDbAsync

▸ **importDbAsync**(`src_path`, `cb`, `prg_cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

导入消息历史DB文件（不包括系统消息历史）。先验证是否自己的消息历史文件和DB加密密钥(见nim_client_def.h里的kNIMDataBaseEncryptKey），如果验证不通过，则不导入。

**`Note`**

<pre>
200:成功
10600:导入消息历史时验证身份和加密密钥不通过
10601:导入消息历史时写记录失败
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src_path` | `string` | 导入源文件的全路径（UTF-8编码）。 |
| `cb` | [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) | 操作结果的回调函数 |
| `prg_cb` | ``null`` \| [`ImportDbPrgCallback`](../wiki/nim_def.msglog_def#importdbprgcallback) | 导入进度的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:696

___

### sendReceiptAsync

▸ **sendReceiptAsync**(`msg`, `cb`): `Promise`<[[`MessageStatusChangedResult`](../wiki/nim_def.msglog_def.MessageStatusChangedResult)]\>

发送消息已读回执

**`Note`**

<pre>
200:成功
403:服务器关闭此功能，或者应用没权限
404:请求的目标（用户或对象）不存在
10414:本地错误码，参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 已读消息 |
| `cb` | ``null`` \| [`MessageStatusChangedCallback`](../wiki/nim_def.msglog_def#messagestatuschangedcallback) | 操作结果的回调函数 |

#### Returns

`Promise`<[[`MessageStatusChangedResult`](../wiki/nim_def.msglog_def.MessageStatusChangedResult)]\>

void 无返回值

#### Defined in

ts/nim/msglog.ts:724

___

### querySentMessageBeReaded

▸ **querySentMessageBeReaded**(`msg`): `boolean`

查询自己发送的消息是否被对方已读

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 消息。 |

#### Returns

`boolean`

boolean 是否被已读

#### Defined in

ts/nim/msglog.ts:739

___

### queryReceivedMsgReceiptSent

▸ **queryReceivedMsgReceiptSent**(`msg`): `boolean`

查询收到的消息是否已经发送过已读回执

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 消息。 |

#### Returns

`boolean`

boolean 是否已发送过

#### Defined in

ts/nim/msglog.ts:747

___

### updateLocalExtAsync

▸ **updateLocalExtAsync**(`msg_id`, `local_ext`, `cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

更新本地消息扩展字段内容

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `local_ext` | `string` | 本地扩展字段内容 |
| `cb` | ``null`` \| [`ModifySingleMsglogCallback`](../wiki/nim_def.msglog_def#modifysinglemsglogcallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:762

___

### readAllAsync

▸ **readAllAsync**(`cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

全部未读消息历史标记为已读

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`DBFunctionCallback`](../wiki/nim_def.msglog_def#dbfunctioncallback) | 操作结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/msglog.ts:787

___

### exportBackupToRemote

▸ **exportBackupToRemote**(`export_info`): `boolean`

导出本地消息记录到云端

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `export_info` | [`LogsBackupExportInfo`](../wiki/nim_def.msglog_def.LogsBackupExportInfo) | 导出需要的参数参考LogsBackupExportInfo定义 |

#### Returns

`boolean`

boolean false : 当前有导入/导出操作正在进行中

#### Defined in

ts/nim/msglog.ts:802

___

### importBackupToRemote

▸ **importBackupToRemote**(`export_info`): `boolean`

导入已备份在云端的消息记录

#### Parameters

| Name | Type |
| :------ | :------ |
| `export_info` | [`LogsBackupImportInfo`](../wiki/nim_def.msglog_def.LogsBackupImportInfo) |

#### Returns

`boolean`

boolean false : 当前有导入/导出操作正在进行中

#### Defined in

ts/nim/msglog.ts:810

___

### cancelImportBackupFromRemote

▸ **cancelImportBackupFromRemote**(): `void`

取消导入已备份在云端的消息记录

#### Returns

`void`

void

#### Defined in

ts/nim/msglog.ts:817

___

### cancelExportBackupToRemote

▸ **cancelExportBackupToRemote**(): `void`

取消导出本地消息记录到云端

#### Returns

`void`

void

#### Defined in

ts/nim/msglog.ts:824

___

### deleteHistoryOnlineAsync

▸ **deleteHistoryOnlineAsync**(`accid`, `del_remote`, `jsonExtension`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

删除与某账号的所有云端历史记录与漫游消息(p2p)

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 对方的accid |
| `del_remote` | `boolean` | 是否同时删除所有的漫游消息 true : 是 false : 否 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |
| `cb` | ``null`` \| [`DeleteHistoryOnLineAsyncCallback`](../wiki/nim_def.msglog_def#deletehistoryonlineasynccallback) | 操作结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

void

#### Defined in

ts/nim/msglog.ts:839

___

### deleteHistoryOnlineAsyncEx

▸ **deleteHistoryOnlineAsyncEx**(`accid`, `to_type`, `needs_notify_self`, `jsonExtension`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, `number`, `string`]\>

删除某一会话的云端的历史记录[v8.0.0]

**`Note`**

错误码	200:成功

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 对方的accid(p2p:accid team:tid) |
| `to_type` | `number` | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `needs_notify_self` | `boolean` | 是否通知其它终端 |
| `jsonExtension` | `string` | 扩展字段 |
| `cb` | ``null`` \| [`DeleteHistoryOnLineAsyncExCallback`](../wiki/nim_def.msglog_def#deletehistoryonlineasyncexcallback) | 操作结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `number`, `number`, `string`]\>

void

#### Defined in

ts/nim/msglog.ts:864

___

### deleteMessageSelfAsync

▸ **deleteMessageSelfAsync**(`msg`, `ext`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

单向删除某条消息记录(同时删除本地与云端)

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 要删除的消息 |
| `ext` | `string` | - |
| `cb` | ``null`` \| [`DeleteMessageSelfAsyncCallback`](../wiki/nim_def.msglog_def#deletemessageselfasynccallback) | 操作结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void 无返回值

#### Defined in

ts/nim/msglog.ts:891

___

### queryMessageIsThreadRoot

▸ **queryMessageIsThreadRoot**(`client_id`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `boolean`]\>

查询某条消息是否为thread聊天的根消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `client_id` | `string` | 要查询的消息的客户端ID |
| `cb` | ``null`` \| [`QueryMessageIsThreadRootCallback`](../wiki/nim_def.msglog_def#querymessageisthreadrootcallback) | 操作结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `boolean`]\>

void 无返回值

#### Defined in

ts/nim/msglog.ts:911

___

### queryMessageOnline

▸ **queryMessageOnline**(`param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)]\>

查询某条消息的具体内容一般用在thread talk 场景中

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QueryMsgAsyncParam`](../wiki/nim_def.msglog_def.QueryMsgAsyncParam) | 要查询的消息的相关参数，可以在msglog.threadinfo中得到 |
| `cb` | ``null`` \| [`QueryMessageOnlineCallback`](../wiki/nim_def.msglog_def#querymessageonlinecallback) | 查询结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)]\>

void 无返回值

#### Defined in

ts/nim/msglog.ts:931

___

### queryThreadHistoryMsg

▸ **queryThreadHistoryMsg**(`msg`, `param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage), `number`, `number`, [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[]]\>

分页查询thread talk消息历史

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 要查询的消息 |
| `param` | [`QueryThreadHistoryMsgAsyncParam`](../wiki/nim_def.msglog_def.QueryThreadHistoryMsgAsyncParam) | 要查询的消息的相关参数，可以在msglog.threadinfo中得到 |
| `cb` | ``null`` \| [`QueryThreadHistoryMsgCallback`](../wiki/nim_def.msglog_def#querythreadhistorymsgcallback) | 查询结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage), `number`, `number`, [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[]]\>

void 无返回值

#### Defined in

ts/nim/msglog.ts:952

___

### fullTextSearchOnlineAsync

▸ **fullTextSearchOnlineAsync**(`param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

在线全文检索

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`FullTextSearchOnlineAsyncParam`](../wiki/nim_def.msglog_def.FullTextSearchOnlineAsyncParam) | 全文检索参数 |
| `cb` | ``null`` \| [`FullTextSearchOnlineAsyncCallback`](../wiki/nim_def.msglog_def#fulltextsearchonlineasynccallback) | 全文检索结果回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`QueryMsglogResult`](../wiki/nim_def.msglog_def.QueryMsglogResult)]\>

void 无返回值

#### Defined in

ts/nim/msglog.ts:976

## Properties

### msglog

• **msglog**: [`NIMMsgLogAPI`](../wiki/nim_def.msglog_def.NIMMsgLogAPI)

#### Defined in

ts/nim/msglog.ts:53

## Constructors

### constructor

• **new NIMMsgLog**()

#### Overrides

EventEmitter&lt;NIMMsgLogEvents\&gt;.constructor

#### Defined in

ts/nim/msglog.ts:54
