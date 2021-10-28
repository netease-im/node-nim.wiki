# Class: NIMMsgLog

[api/msglog](../wiki/api.msglog).NIMMsgLog

## Hierarchy

- `EventEmitter`

  ↳ **`NIMMsgLog`**

## Table of contents

### Constructors

- [constructor](../wiki/api.msglog.NIMMsgLog#constructor)

### Properties

- [msglog](../wiki/api.msglog.NIMMsgLog#msglog)
- [captureRejectionSymbol](../wiki/api.msglog.NIMMsgLog#capturerejectionsymbol)
- [captureRejections](../wiki/api.msglog.NIMMsgLog#capturerejections)
- [defaultMaxListeners](../wiki/api.msglog.NIMMsgLog#defaultmaxlisteners)
- [errorMonitor](../wiki/api.msglog.NIMMsgLog#errormonitor)

### Methods

- [addListener](../wiki/api.msglog.NIMMsgLog#addlistener)
- [batchStatusDeleteAsync](../wiki/api.msglog.NIMMsgLog#batchstatusdeleteasync)
- [batchStatusReadAsync](../wiki/api.msglog.NIMMsgLog#batchstatusreadasync)
- [deleteAllAsync](../wiki/api.msglog.NIMMsgLog#deleteallasync)
- [deleteAsync](../wiki/api.msglog.NIMMsgLog#deleteasync)
- [deleteBySessionTypeAsync](../wiki/api.msglog.NIMMsgLog#deletebysessiontypeasync)
- [deleteHistoryOnlineAsync](../wiki/api.msglog.NIMMsgLog#deletehistoryonlineasync)
- [deleteHistoryOnlineAsyncEx](../wiki/api.msglog.NIMMsgLog#deletehistoryonlineasyncex)
- [deleteMessageSelfAsync](../wiki/api.msglog.NIMMsgLog#deletemessageselfasync)
- [deleteMsgByTimeAsync](../wiki/api.msglog.NIMMsgLog#deletemsgbytimeasync)
- [emit](../wiki/api.msglog.NIMMsgLog#emit)
- [eventNames](../wiki/api.msglog.NIMMsgLog#eventnames)
- [exportDbAsync](../wiki/api.msglog.NIMMsgLog#exportdbasync)
- [fullTextSearchOnlineAsync](../wiki/api.msglog.NIMMsgLog#fulltextsearchonlineasync)
- [getMaxListeners](../wiki/api.msglog.NIMMsgLog#getmaxlisteners)
- [importDbAsync](../wiki/api.msglog.NIMMsgLog#importdbasync)
- [initEventHandler](../wiki/api.msglog.NIMMsgLog#initeventhandler)
- [listenerCount](../wiki/api.msglog.NIMMsgLog#listenercount)
- [listeners](../wiki/api.msglog.NIMMsgLog#listeners)
- [off](../wiki/api.msglog.NIMMsgLog#off)
- [on](../wiki/api.msglog.NIMMsgLog#on)
- [once](../wiki/api.msglog.NIMMsgLog#once)
- [prependListener](../wiki/api.msglog.NIMMsgLog#prependlistener)
- [prependOnceListener](../wiki/api.msglog.NIMMsgLog#prependoncelistener)
- [queryMessageIsThreadRoot](../wiki/api.msglog.NIMMsgLog#querymessageisthreadroot)
- [queryMessageOnline](../wiki/api.msglog.NIMMsgLog#querymessageonline)
- [queryMsgAsync](../wiki/api.msglog.NIMMsgLog#querymsgasync)
- [queryMsgByIDAysnc](../wiki/api.msglog.NIMMsgLog#querymsgbyidaysnc)
- [queryMsgByKeywordOnlineAsync](../wiki/api.msglog.NIMMsgLog#querymsgbykeywordonlineasync)
- [queryMsgByOptionsAsync](../wiki/api.msglog.NIMMsgLog#querymsgbyoptionsasync)
- [queryMsgOfSpecifiedTypeInASessionAsync](../wiki/api.msglog.NIMMsgLog#querymsgofspecifiedtypeinasessionasync)
- [queryMsgOnlineAsync](../wiki/api.msglog.NIMMsgLog#querymsgonlineasync)
- [queryReceivedMsgReceiptSent](../wiki/api.msglog.NIMMsgLog#queryreceivedmsgreceiptsent)
- [querySentMessageBeReaded](../wiki/api.msglog.NIMMsgLog#querysentmessagebereaded)
- [queryThreadHistoryMsg](../wiki/api.msglog.NIMMsgLog#querythreadhistorymsg)
- [rawListeners](../wiki/api.msglog.NIMMsgLog#rawlisteners)
- [readAllAsync](../wiki/api.msglog.NIMMsgLog#readallasync)
- [removeAllListeners](../wiki/api.msglog.NIMMsgLog#removealllisteners)
- [removeListener](../wiki/api.msglog.NIMMsgLog#removelistener)
- [sendReceiptAsync](../wiki/api.msglog.NIMMsgLog#sendreceiptasync)
- [setMaxListeners](../wiki/api.msglog.NIMMsgLog#setmaxlisteners)
- [setStatusAsync](../wiki/api.msglog.NIMMsgLog#setstatusasync)
- [setSubStatusAsync](../wiki/api.msglog.NIMMsgLog#setsubstatusasync)
- [updateLocalExtAsync](../wiki/api.msglog.NIMMsgLog#updatelocalextasync)
- [writeMsglogToLocalAsync](../wiki/api.msglog.NIMMsgLog#writemsglogtolocalasync)
- [getEventListeners](../wiki/api.msglog.NIMMsgLog#geteventlisteners)
- [listenerCount](../wiki/api.msglog.NIMMsgLog#listenercount)
- [on](../wiki/api.msglog.NIMMsgLog#on)
- [once](../wiki/api.msglog.NIMMsgLog#once)

## Constructors

### constructor

• **new NIMMsgLog**()

#### Overrides

ev.EventEmitter.constructor

#### Defined in

[ts/api/msglog.ts:9](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L9)

## Properties

### msglog

• **msglog**: [`NIMMsgLogAPI`](../wiki/def.msglog_def.NIMMsgLogAPI)

#### Defined in

[ts/api/msglog.ts:8](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L8)

___

### captureRejectionSymbol

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/api.client.NIMClient#capturerejectionsymbol)

#### Inherited from

ev.EventEmitter.captureRejectionSymbol

#### Defined in

node_modules/@types/node/events.d.ts:273

___

### captureRejections

▪ `Static` **captureRejections**: `boolean`

Sets or gets the default captureRejection value for all emitters.

#### Inherited from

ev.EventEmitter.captureRejections

#### Defined in

node_modules/@types/node/events.d.ts:278

___

### defaultMaxListeners

▪ `Static` **defaultMaxListeners**: `number`

#### Inherited from

ev.EventEmitter.defaultMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:279

___

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/api.client.NIMClient#errormonitor)

This symbol shall be used to install a listener for only monitoring `'error'`
events. Listeners installed using this symbol are called before the regular
`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an
`'error'` event is emitted, therefore the process will still crash if no
regular `'error'` listener is installed.

#### Inherited from

ev.EventEmitter.errorMonitor

#### Defined in

node_modules/@types/node/events.d.ts:272

## Methods

### addListener

▸ **addListener**(`eventName`, `listener`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.addListener

#### Defined in

node_modules/@types/node/events.d.ts:299

___

### batchStatusDeleteAsync

▸ **batchStatusDeleteAsync**(`accid`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

删除某个会话的全部聊天记录

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 要删除会话的id，account_id/uid或者tid |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/def.msglog_def.NIMModifyMultipleMsglogCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:211](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L211)

___

### batchStatusReadAsync

▸ **batchStatusReadAsync**(`accid`, `to_type`, `cb`, `json_extension`): `boolean`

批量设置已读状态

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 查询id，account_id/uid或者tid |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/def.msglog_def.NIMModifyMultipleMsglogCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:192](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L192)

___

### deleteAllAsync

▸ **deleteAllAsync**(`del_session`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

删除全部消息历史

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `del_session` | `boolean` | 是否删除所有会话列表项（即全部最近联系人）。 ture则删除，并通过nim_session_reg_change_cb注册的回调通知上层kNIMSessionCommandRemoveAll事件（不会触发每个会话项的kNIMSessionCommandRemove事件）； false则不删除，并将所有会话项的最后一条消息的状态kNIMSessionMsgStatus设置为已删除状态，并通过nim_session_reg_change_cb注册的回调通知上层kNIMSessionCommandAllMsgDeleted事件（不会触发每个会话项的kNIMSessionCommandUpdate事件，避免频繁通知上层）。 |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:330](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L330)

___

### deleteAsync

▸ **deleteAsync**(`session_id`, `to_type`, `msg_id`, `cb`, `json_extension`): `boolean`

删除指定一条消息

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id，对方的account id或者群组tid |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) | 会话类型 |
| `msg_id` | `string` | 消息id |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:309](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L309)

___

### deleteBySessionTypeAsync

▸ **deleteBySessionTypeAsync**(`delSessions`, `to_type`, `revert_by_query_online`, `cb`, `json_extension`): `boolean`

删除指定会话类型的所有消息

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `delSessions` | `boolean` | 是否删除会话 |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) | 会话类型 |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `cb` | [`NIMModifyMultipleMsglogCallback`](../wiki/def.msglog_def.NIMModifyMultipleMsglogCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:289](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L289)

___

### deleteHistoryOnlineAsync

▸ **deleteHistoryOnlineAsync**(`accid`, `del_remote`, `json_extension`, `cb`): `void`

删除与某账号的所有云端历史记录与漫游消息(p2p)

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 对方的accid |
| `del_remote` | `boolean` | 是否同时删除所有的漫游消息 true : 是 false : 否 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |
| `cb` | [`NIMDeleteHistoryOnLineAsyncCallback`](../wiki/def.msglog_def.NIMDeleteHistoryOnLineAsyncCallback) | 操作结果的回调函数 |

#### Returns

`void`

void

#### Defined in

[ts/api/msglog.ts:472](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L472)

___

### deleteHistoryOnlineAsyncEx

▸ **deleteHistoryOnlineAsyncEx**(`accid`, `to_type`, `needs_notify_self`, `json_extension`, `cb`): `void`

删除某一会话的云端的历史记录[v8.0.0]

**`note`** 错误码	200:成功

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 对方的accid(p2p:accid team:tid) |
| `to_type` | `number` | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `needs_notify_self` | `boolean` | 是否通知其它终端 |
| `json_extension` | `string` | 扩展字段 |
| `cb` | [`NIMDeleteHistoryOnLineAsyncExCallback`](../wiki/def.msglog_def.NIMDeleteHistoryOnLineAsyncExCallback) | 操作结果的回调函数 |

#### Returns

`void`

void

#### Defined in

[ts/api/msglog.ts:488](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L488)

___

### deleteMessageSelfAsync

▸ **deleteMessageSelfAsync**(`msgs`, `exts`, `cb`): `void`

单向删除某条消息记录(同时删除本地与云端)

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msgs` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage)[] | - |
| `exts` | `string`[] | 用户自定义扩展字段 |
| `cb` | [`NIMDeleteMessageSelfAsyncCallback`](../wiki/def.msglog_def.NIMDeleteMessageSelfAsyncCallback) | 操作结果的回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/msglog.ts:506](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L506)

___

### deleteMsgByTimeAsync

▸ **deleteMsgByTimeAsync**(`session_id`, `to_type`, `revert_by_query_online`, `timestamp1`, `timestamp2`, `cb`, `json_extension`): `boolean`

根据时间段删除部分会话的历史消息

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 要删除消息的会话ID |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) | 要删除消息的会话类型 |
| `revert_by_query_online` | `boolean` | 是否可以通过服务端查询消息记录(含入库选项)进行恢复,true:是,false:否 |
| `timestamp1` | `number` | 单位ms timestamp1 与 timestamp2 组成一个时间段，SDK 内部会判断大小调整入参顺序 |
| `timestamp2` | `number` | 单位ms timestamp2 与 timestamp1 组成一个时间段，SDK 内部会判断大小调整入参顺序 |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:351](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L351)

___

### emit

▸ **emit**(`eventName`, ...`args`): `boolean`

Synchronously calls each of the listeners registered for the event named`eventName`, in the order they were registered, passing the supplied arguments
to each.

Returns `true` if the event had listeners, `false` otherwise.

```js
const EventEmitter = require('events');
const myEmitter = new EventEmitter();

// First listener
myEmitter.on('event', function firstListener() {
  console.log('Helloooo! first listener');
});
// Second listener
myEmitter.on('event', function secondListener(arg1, arg2) {
  console.log(`event with parameters ${arg1}, ${arg2} in second listener`);
});
// Third listener
myEmitter.on('event', function thirdListener(...args) {
  const parameters = args.join(', ');
  console.log(`event with parameters ${parameters} in third listener`);
});

console.log(myEmitter.listeners('event'));

myEmitter.emit('event', 1, 2, 3, 4, 5);

// Prints:
// [
//   [Function: firstListener],
//   [Function: secondListener],
//   [Function: thirdListener]
// ]
// Helloooo! first listener
// event with parameters 1, 2 in second listener
// event with parameters 1, 2, 3, 4, 5 in third listener
```

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `...args` | `any`[] |

#### Returns

`boolean`

#### Inherited from

ev.EventEmitter.emit

#### Defined in

node_modules/@types/node/events.d.ts:555

___

### eventNames

▸ **eventNames**(): (`string` \| `symbol`)[]

Returns an array listing the events for which the emitter has registered
listeners. The values in the array are strings or `Symbol`s.

```js
const EventEmitter = require('events');
const myEE = new EventEmitter();
myEE.on('foo', () => {});
myEE.on('bar', () => {});

const sym = Symbol('symbol');
myEE.on(sym, () => {});

console.log(myEE.eventNames());
// Prints: [ 'foo', 'bar', Symbol(symbol) ]
```

**`since`** v6.0.0

#### Returns

(`string` \| `symbol`)[]

#### Inherited from

ev.EventEmitter.eventNames

#### Defined in

node_modules/@types/node/events.d.ts:614

___

### exportDbAsync

▸ **exportDbAsync**(`dst_path`, `cb`, `json_extension`): `boolean`

导出整个消息历史DB文件（不包括系统消息历史）

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `dst_path` | `string` | 导出时保存的目标全路径（UTF-8编码）。 |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:371](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L371)

___

### fullTextSearchOnlineAsync

▸ **fullTextSearchOnlineAsync**(`param`, `cb`): `void`

在线全文检索

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`NIMFullTextSearchOnlineAsyncParam`](../wiki/def.msglog_def.NIMFullTextSearchOnlineAsyncParam) | 全文检索参数 |
| `cb` | [`NIMFullTextSearchOnlineAsyncCallback`](../wiki/def.msglog_def.NIMFullTextSearchOnlineAsyncCallback) | 全文检索结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/msglog.ts:559](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L559)

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/api.client.NIMClient#defaultmaxlisteners).

**`since`** v1.0.0

#### Returns

`number`

#### Inherited from

ev.EventEmitter.getMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:471

___

### importDbAsync

▸ **importDbAsync**(`src_path`, `cb`, `prg_cb`, `json_extension`): `boolean`

导入消息历史DB文件（不包括系统消息历史）。先验证是否自己的消息历史文件和DB加密密钥(见nim_client_def.h里的kNIMDataBaseEncryptKey），如果验证不通过，则不导入。

**`note`**
<pre>
200:成功
10600:导入消息历史时验证身份和加密密钥不通过
10601:导入消息历史时写记录失败
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `src_path` | `string` | 导入源文件的全路径（UTF-8编码）。 |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) | 操作结果的回调函数 |
| `prg_cb` | [`NIMImportDbPrgCallback`](../wiki/def.msglog_def.NIMImportDbPrgCallback) | 导入进度的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:390](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L390)

___

### initEventHandler

▸ **initEventHandler**(): `void`

#### Returns

`void`

#### Defined in

[ts/api/msglog.ts:15](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L15)

___

### listenerCount

▸ **listenerCount**(`eventName`): `number`

Returns the number of listeners listening to the event named `eventName`.

**`since`** v3.2.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event being listened for |

#### Returns

`number`

#### Inherited from

ev.EventEmitter.listenerCount

#### Defined in

node_modules/@types/node/events.d.ts:561

___

### listeners

▸ **listeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
console.log(util.inspect(server.listeners('connection')));
// Prints: [ [Function] ]
```

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

ev.EventEmitter.listeners

#### Defined in

node_modules/@types/node/events.d.ts:484

___

### off

▸ **off**(`eventName`, `listener`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.off

#### Defined in

node_modules/@types/node/events.d.ts:444

___

### on

▸ **on**(`eventName`, `listener`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Adds the `listener` function to the end of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName`and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.on('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

By default, event listeners are invoked in the order they are added. The`emitter.prependListener()` method can be used as an alternative to add the
event listener to the beginning of the listeners array.

```js
const myEE = new EventEmitter();
myEE.on('foo', () => console.log('a'));
myEE.prependListener('foo', () => console.log('b'));
myEE.emit('foo');
// Prints:
//   b
//   a
```

**`since`** v0.1.101

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:330

___

### once

▸ **once**(`eventName`, `listener`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Adds a **one-time**`listener` function for the event named `eventName`. The
next time `eventName` is triggered, this listener is removed and then invoked.

```js
server.once('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

By default, event listeners are invoked in the order they are added. The`emitter.prependOnceListener()` method can be used as an alternative to add the
event listener to the beginning of the listeners array.

```js
const myEE = new EventEmitter();
myEE.once('foo', () => console.log('a'));
myEE.prependOnceListener('foo', () => console.log('b'));
myEE.emit('foo');
// Prints:
//   b
//   a
```

**`since`** v0.3.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:359

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Adds the `listener` function to the _beginning_ of the listeners array for the
event named `eventName`. No checks are made to see if the `listener` has
already been added. Multiple calls passing the same combination of `eventName`and `listener` will result in the `listener` being added, and called, multiple
times.

```js
server.prependListener('connection', (stream) => {
  console.log('someone connected!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.prependListener

#### Defined in

node_modules/@types/node/events.d.ts:579

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Adds a **one-time**`listener` function for the event named `eventName` to the_beginning_ of the listeners array. The next time `eventName` is triggered, this
listener is removed, and then invoked.

```js
server.prependOnceListener('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.prependOnceListener

#### Defined in

node_modules/@types/node/events.d.ts:595

___

### queryMessageIsThreadRoot

▸ **queryMessageIsThreadRoot**(`client_id`, `cb`): `void`

查询某条消息是否为thread聊天的根消息

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `client_id` | `string` | 要查询的消息的客户端ID |
| `cb` | [`NIMQueryMessageIsThreadRootCallback`](../wiki/def.msglog_def.NIMQueryMessageIsThreadRootCallback) | 操作结果的回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/msglog.ts:519](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L519)

___

### queryMessageOnline

▸ **queryMessageOnline**(`param`, `cb`): `void`

查询某条消息的具体内容一般用在thread talk 场景中

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`NIMQueryMsgAsyncParam`](../wiki/def.msglog_def.NIMQueryMsgAsyncParam) | 要查询的消息的相关参数，可以在msglog.threadinfo中得到 |
| `cb` | [`NIMQueryMessageOnlineCallback`](../wiki/def.msglog_def.NIMQueryMessageOnlineCallback) | 查询结果的回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/msglog.ts:532](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L532)

___

### queryMsgAsync

▸ **queryMsgAsync**(`accid`, `to_type`, `limit_count`, `anchor_msg_time`, `cb`, `json_extension`): `boolean`

查询本地消息

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 查询id，account_id/uid或者tid |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (见nim_msglog_def.h) |
| `limit_count` | `number` | 一次查询数量，建议20 |
| `anchor_msg_time` | `number` | 作为此次查询的定位点的消息历史的消息时间戳（上次查询最后一条消息的时间戳，按指定的时间的顺序起查，默认为逆序，2.4.0之前命名为last_name） |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) | 查询本地消息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:76](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L76)

___

### queryMsgByIDAysnc

▸ **queryMsgByIDAysnc**(`clientMsgId`, `cb`, `json_extension`): `boolean`

根据消息ID查询本地（单条）消息

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `clientMsgId` | `string` | 客户端消息ID |
| `cb` | [`NIMQuerySingleMsgCallback`](../wiki/def.msglog_def.NIMQuerySingleMsgCallback) | 查询本地消息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:56](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L56)

___

### queryMsgByKeywordOnlineAsync

▸ **queryMsgByKeywordOnlineAsync**(`param`, `cb`): `boolean`

在线查询消息（不包括系统消息）

**`note`**
<pre>
200:成功
403:禁止访问(不在该群,只针对群组会话)
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`NIMQueryMsgByKeywordOnlineParam`](../wiki/def.msglog_def.NIMQueryMsgByKeywordOnlineParam) | 查询参数 |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) | 在线查询消息的回调函数 |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:112](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L112)

___

### queryMsgByOptionsAsync

▸ **queryMsgByOptionsAsync**(`queryRange`, `ids`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `searchContent`, `cb`, `json_extension`): `boolean`

根据指定条件查询本地消息,使用此接口可以完成全局搜索等功能,具体请参阅开发手册
http://dev.netease.im/docs/product/IM%E5%8D%B3%E6%97%B6%E9%80%9A%E8%AE%AF/SDK%E5%BC%80%E5%8F%91%E9%9B%86%E6%88%90/Windows%E5%BC%80%E5%8F%91%E9%9B%86%E6%88%90/%E5%8E%86%E5%8F%B2%E8%AE%B0%E5%BD%95

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `queryRange` | [`NIMMsgLogQueryRange`](../wiki/def.msglog_def.NIMMsgLogQueryRange) | 消息历史的检索范围（目前暂不支持某些范围的组合检索，详见NIMMsgLogQueryRange说明） |
| `ids` | `string`[] | 会话id（对方的account id或者群组tid）的集合，目前暂不支持多个的组合检索，详见NIMMsgLogQueryRange说明 |
| `limit_count` | `number` | 本次查询的消息条数上限(最多100条) |
| `fromTime` | `number` | 起始时间点，单位：毫秒 |
| `endTime` | `number` | 结束时间点，单位：毫秒 |
| `endClientMsgId` | `string` | 结束查询的最后一条消息的end_client_msg_id(不包含在查询结果中) |
| `reverse` | `boolean` | true：反向查询(按时间正序起查，正序排列)，false：按时间逆序起查，逆序排列（建议默认为false） |
| `msgType` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType) | 检索的消息类型（目前只支持kNIMMessageTypeText、kNIMMessageTypeImage和kNIMMessageTypeFile这三种类型消息） |
| `searchContent` | `string` | 检索文本（目前只支持kNIMMessageTypeText和kNIMMessageTypeFile这两种类型消息的文本关键字检索，即支持文字消息和文件名的检索。如果合并检索，需使用未知类型消息kNIMMessageTypeUnknown） |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) | 在线查询消息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:167](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L167)

___

### queryMsgOfSpecifiedTypeInASessionAsync

▸ **queryMsgOfSpecifiedTypeInASessionAsync**(`to_type`, `id`, `limit_count`, `fromTime`, `endTime`, `endClientMsgId`, `reverse`, `msgType`, `cb`, `json_extension`): `boolean`

根据指定条件在一个会话中查询指定单个或多个类型的本地消息

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/def.session_def.NIMSessionType) | 会话类型，双人0，群组1 (nim_msglog_def.h) |
| `id` | `string` | 查询id，对方的account id或者群组tid。 |
| `limit_count` | `number` | 本次查询的消息条数上限(最多100条) |
| `fromTime` | `number` | 起始时间点，单位：毫秒 |
| `endTime` | `number` | 结束时间点，单位：毫秒 |
| `endClientMsgId` | `string` | 结束查询的最后一条消息的end_client_msg_id(不包含在查询结果中) |
| `reverse` | `boolean` | true：反向查询(按时间正序起查，正序排列)，false：按时间逆序起查，逆序排列（建议默认为false） |
| `msgType` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType)[] | 检索的消息类型 |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) | 在线查询消息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:134](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L134)

___

### queryMsgOnlineAsync

▸ **queryMsgOnlineAsync**(`param`, `cb`): `boolean`

在线查询消息（不包括系统消息）

**`note`**
<pre>
200:成功
403:禁止访问(不在该群,只针对群组会话)
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`NIMQueryMsgOnlineAsyncParam`](../wiki/def.msglog_def.NIMQueryMsgOnlineAsyncParam) | 查询参数 |
| `cb` | [`NIMQueryMsgCallback`](../wiki/def.msglog_def.NIMQueryMsgCallback) | 在线查询消息的回调函数 |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:96](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L96)

___

### queryReceivedMsgReceiptSent

▸ **queryReceivedMsgReceiptSent**(`msg`): `boolean`

查询收到的消息是否已经发送过已读回执

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 消息。 |

#### Returns

`boolean`

bool 是否已发送过

#### Defined in

[ts/api/msglog.ts:426](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L426)

___

### querySentMessageBeReaded

▸ **querySentMessageBeReaded**(`msg`): `boolean`

查询自己发送的消息是否被对方已读

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 消息。 |

#### Returns

`boolean`

bool 是否被已读

#### Defined in

[ts/api/msglog.ts:418](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L418)

___

### queryThreadHistoryMsg

▸ **queryThreadHistoryMsg**(`msg`, `param`, `cb`): `void`

分页查询thread talk消息历史

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 要查询的消息 |
| `param` | [`NIMQueryThreadHistoryMsgAsyncParam`](../wiki/def.msglog_def.NIMQueryThreadHistoryMsgAsyncParam) | 要查询的消息的相关参数，可以在msglog.threadinfo中得到 |
| `cb` | [`NIMQueryThreadHistoryMsgCallback`](../wiki/def.msglog_def.NIMQueryThreadHistoryMsgCallback) | 查询结果的回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/msglog.ts:546](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L546)

___

### rawListeners

▸ **rawListeners**(`eventName`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`,
including any wrappers (such as those created by `.once()`).

```js
const emitter = new EventEmitter();
emitter.once('log', () => console.log('log once'));

// Returns a new Array with a function `onceWrapper` which has a property
// `listener` which contains the original listener bound above
const listeners = emitter.rawListeners('log');
const logFnWrapper = listeners[0];

// Logs "log once" to the console and does not unbind the `once` event
logFnWrapper.listener();

// Logs "log once" to the console and removes the listener
logFnWrapper();

emitter.on('log', () => console.log('log persistently'));
// Will return a new Array with a single function bound by `.on()` above
const newListeners = emitter.rawListeners('log');

// Logs "log persistently" twice
newListeners[0]();
emitter.emit('log');
```

**`since`** v9.4.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

ev.EventEmitter.rawListeners

#### Defined in

node_modules/@types/node/events.d.ts:514

___

### readAllAsync

▸ **readAllAsync**(`cb`, `json_extension`): `boolean`

全部未读消息历史标记为已读

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`NIMDBFunctionCallback`](../wiki/def.msglog_def.NIMDBFunctionCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:457](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L457)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Removes all listeners, or those of the specified `eventName`.

It is bad practice to remove listeners added elsewhere in the code,
particularly when the `EventEmitter` instance was created by some other
component or module (e.g. sockets or file streams).

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `string` \| `symbol` |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.removeAllListeners

#### Defined in

node_modules/@types/node/events.d.ts:455

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

Removes the specified `listener` from the listener array for the event named`eventName`.

```js
const callback = (stream) => {
  console.log('someone connected!');
};
server.on('connection', callback);
// ...
server.removeListener('connection', callback);
```

`removeListener()` will remove, at most, one instance of a listener from the
listener array. If any single listener has been added multiple times to the
listener array for the specified `eventName`, then `removeListener()` must be
called multiple times to remove each instance.

Once an event is emitted, all listeners attached to it at the
time of emitting are called in order. This implies that any`removeListener()` or `removeAllListeners()` calls _after_ emitting and_before_ the last listener finishes execution will
not remove them from`emit()` in progress. Subsequent events behave as expected.

```js
const myEmitter = new MyEmitter();

const callbackA = () => {
  console.log('A');
  myEmitter.removeListener('event', callbackB);
};

const callbackB = () => {
  console.log('B');
};

myEmitter.on('event', callbackA);

myEmitter.on('event', callbackB);

// callbackA removes listener callbackB but it will still be called.
// Internal listener array at time of emit [callbackA, callbackB]
myEmitter.emit('event');
// Prints:
//   A
//   B

// callbackB is now removed.
// Internal listener array [callbackA]
myEmitter.emit('event');
// Prints:
//   A
```

Because listeners are managed using an internal array, calling this will
change the position indices of any listener registered _after_ the listener
being removed. This will not impact the order in which listeners are called,
but it means that any copies of the listener array as returned by
the `emitter.listeners()` method will need to be recreated.

When a single function has been added as a handler multiple times for a single
event (as in the example below), `removeListener()` will remove the most
recently added instance. In the example the `once('ping')`listener is removed:

```js
const ee = new EventEmitter();

function pong() {
  console.log('pong');
}

ee.on('ping', pong);
ee.once('ping', pong);
ee.removeListener('ping', pong);

ee.emit('ping');
ee.emit('ping');
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.removeListener

#### Defined in

node_modules/@types/node/events.d.ts:439

___

### sendReceiptAsync

▸ **sendReceiptAsync**(`msg`, `cb`): `void`

发送消息已读回执

**`note`**
<pre>
200:成功
403:服务器关闭此功能，或者应用没权限
404:请求的目标（用户或对象）不存在
10414:本地错误码，参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 已读消息 |
| `cb` | [`NIMMessageStatusChangedCallback`](../wiki/def.msglog_def.NIMMessageStatusChangedCallback) | 操作结果的回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/msglog.ts:409](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L409)

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `emitter.setMaxListeners()` method allows the limit to be
modified for this specific `EventEmitter` instance. The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`since`** v0.3.5

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

[`NIMMsgLog`](../wiki/api.msglog.NIMMsgLog)

#### Inherited from

ev.EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### setStatusAsync

▸ **setStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

设置消息状态

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `status` | [`NIMMsgLogStatus`](../wiki/def.msglog_def.NIMMsgLogStatus) | 消息状态枚举值 |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:230](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L230)

___

### setSubStatusAsync

▸ **setSubStatusAsync**(`msg_id`, `status`, `cb`, `json_extension`): `boolean`

设置消息子状态

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `status` | [`NIMMsgLogSubStatus`](../wiki/def.msglog_def.NIMMsgLogSubStatus) | 消息子状态枚举值 |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:248](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L248)

___

### updateLocalExtAsync

▸ **updateLocalExtAsync**(`msg_id`, `local_ext`, `cb`, `json_extension`): `boolean`

更新本地消息扩展字段内容

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `local_ext` | `string` | 本地扩展字段内容 |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) | 操作结果的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:441](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L441)

___

### writeMsglogToLocalAsync

▸ **writeMsglogToLocalAsync**(`talkId`, `msg`, `needUpdateSession`, `composeLastMsg`, `excludeMsgType`, `cb`): `boolean`

只往本地消息历史数据库里写入一条消息（如果已存在这条消息，则更新。通常是APP的本地自定义消息，并不会发给服务器）

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `talkId` | `string` | 会话id，对方的account id或者群组tid |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 消息内容 |
| `needUpdateSession` | `boolean` | 是否更新会话列表（一般最新一条消息有这个需求） |
| `composeLastMsg` | `boolean` | 如果消息历史中有该会话的消息，是否将该会话最后一条消息随会话变更上报，true 为携带，否则不携带 |
| `excludeMsgType` | `number`[] | 如果 compose_last_msg = true，则可根据需要排除指定最后一条消息的类型 |
| `cb` | [`NIMModifySingleMsglogCallback`](../wiki/def.msglog_def.NIMModifySingleMsglogCallback) | 操作结果的回调函数 |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/msglog.ts:268](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/msglog.ts#L268)

___

### getEventListeners

▸ `Static` **getEventListeners**(`emitter`, `name`): `Function`[]

Returns a copy of the array of listeners for the event named `eventName`.

For `EventEmitter`s this behaves exactly the same as calling `.listeners` on
the emitter.

For `EventTarget`s this is the only way to get the event listeners for the
event target. This is useful for debugging and diagnostic purposes.

```js
const { getEventListeners, EventEmitter } = require('events');

{
  const ee = new EventEmitter();
  const listener = () => console.log('Events are fun');
  ee.on('foo', listener);
  getEventListeners(ee, 'foo'); // [listener]
}
{
  const et = new EventTarget();
  const listener = () => console.log('Events are fun');
  et.addEventListener('foo', listener);
  getEventListeners(et, 'foo'); // [listener]
}
```

**`since`** v15.2.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `DOMEventTarget` \| `EventEmitter` |
| `name` | `string` \| `symbol` |

#### Returns

`Function`[]

#### Inherited from

ev.EventEmitter.getEventListeners

#### Defined in

node_modules/@types/node/events.d.ts:262

___

### listenerCount

▸ `Static` **listenerCount**(`emitter`, `eventName`): `number`

A class method that returns the number of listeners for the given `eventName`registered on the given `emitter`.

```js
const { EventEmitter, listenerCount } = require('events');
const myEmitter = new EventEmitter();
myEmitter.on('event', () => {});
myEmitter.on('event', () => {});
console.log(listenerCount(myEmitter, 'event'));
// Prints: 2
```

**`since`** v0.9.12

**`deprecated`** Since v3.2.0 - Use `listenerCount` instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | The emitter to query |
| `eventName` | `string` \| `symbol` | The event name |

#### Returns

`number`

#### Inherited from

ev.EventEmitter.listenerCount

#### Defined in

node_modules/@types/node/events.d.ts:234

___

### on

▸ `Static` **on**(`emitter`, `eventName`, `options?`): `AsyncIterableIterator`<`any`\>

```js
const { on, EventEmitter } = require('events');

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo')) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();
```

Returns an `AsyncIterator` that iterates `eventName` events. It will throw
if the `EventEmitter` emits `'error'`. It removes all listeners when
exiting the loop. The `value` returned by each iteration is an array
composed of the emitted event arguments.

An `AbortSignal` can be used to cancel waiting on events:

```js
const { on, EventEmitter } = require('events');
const ac = new AbortController();

(async () => {
  const ee = new EventEmitter();

  // Emit later on
  process.nextTick(() => {
    ee.emit('foo', 'bar');
    ee.emit('foo', 42);
  });

  for await (const event of on(ee, 'foo', { signal: ac.signal })) {
    // The execution of this inner block is synchronous and it
    // processes one event at a time (even with await). Do not use
    // if concurrent execution is required.
    console.log(event); // prints ['bar'] [42]
  }
  // Unreachable here
})();

process.nextTick(() => ac.abort());
```

**`since`** v13.6.0, v12.16.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | - |
| `eventName` | `string` | The name of the event being listened for |
| `options?` | `StaticEventEmitterOptions` | - |

#### Returns

`AsyncIterableIterator`<`any`\>

that iterates `eventName` events emitted by the `emitter`

#### Inherited from

ev.EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:217

___

### once

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

Creates a `Promise` that is fulfilled when the `EventEmitter` emits the given
event or that is rejected if the `EventEmitter` emits `'error'` while waiting.
The `Promise` will resolve with an array of all the arguments emitted to the
given event.

This method is intentionally generic and works with the web platform [EventTarget](https://dom.spec.whatwg.org/#interface-eventtarget) interface, which has no special`'error'` event
semantics and does not listen to the `'error'` event.

```js
const { once, EventEmitter } = require('events');

async function run() {
  const ee = new EventEmitter();

  process.nextTick(() => {
    ee.emit('myevent', 42);
  });

  const [value] = await once(ee, 'myevent');
  console.log(value);

  const err = new Error('kaboom');
  process.nextTick(() => {
    ee.emit('error', err);
  });

  try {
    await once(ee, 'myevent');
  } catch (err) {
    console.log('error happened', err);
  }
}

run();
```

The special handling of the `'error'` event is only used when `events.once()`is used to wait for another event. If `events.once()` is used to wait for the
'`error'` event itself, then it is treated as any other kind of event without
special handling:

```js
const { EventEmitter, once } = require('events');

const ee = new EventEmitter();

once(ee, 'error')
  .then(([err]) => console.log('ok', err.message))
  .catch((err) => console.log('error', err.message));

ee.emit('error', new Error('boom'));

// Prints: ok boom
```

An `AbortSignal` can be used to cancel waiting for the event:

```js
const { EventEmitter, once } = require('events');

const ee = new EventEmitter();
const ac = new AbortController();

async function foo(emitter, event, signal) {
  try {
    await once(emitter, event, { signal });
    console.log('event emitted!');
  } catch (error) {
    if (error.name === 'AbortError') {
      console.error('Waiting for the event was canceled!');
    } else {
      console.error('There was an error', error.message);
    }
  }
}

foo(ee, 'foo', ac.signal);
ac.abort(); // Abort waiting for the event
ee.emit('foo'); // Prints: Waiting for the event was canceled!
```

**`since`** v11.13.0, v10.16.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `NodeEventTarget` |
| `eventName` | `string` \| `symbol` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:157

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `DOMEventTarget` |
| `eventName` | `string` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:158
