# Class: NIMSession

[nim/session](../wiki/nim.session).NIMSession

## Hierarchy

- `EventEmitter`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>

  ↳ **`NIMSession`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.session.NIMSession#eventnames)
- [listeners](../wiki/nim.session.NIMSession#listeners)
- [listenerCount](../wiki/nim.session.NIMSession#listenercount)
- [emit](../wiki/nim.session.NIMSession#emit)
- [on](../wiki/nim.session.NIMSession#on)
- [addListener](../wiki/nim.session.NIMSession#addlistener)
- [once](../wiki/nim.session.NIMSession#once)
- [removeListener](../wiki/nim.session.NIMSession#removelistener)
- [off](../wiki/nim.session.NIMSession#off)
- [removeAllListeners](../wiki/nim.session.NIMSession#removealllisteners)
- [initEventHandlers](../wiki/nim.session.NIMSession#initeventhandlers)
- [queryStickTopSessionList](../wiki/nim.session.NIMSession#querysticktopsessionlist)
- [setToStickTopSession](../wiki/nim.session.NIMSession#settosticktopsession)
- [updateToStickTopSession](../wiki/nim.session.NIMSession#updatetosticktopsession)
- [cancelToStickTopSession](../wiki/nim.session.NIMSession#canceltosticktopsession)
- [queryLastFewSessionAsync](../wiki/nim.session.NIMSession#querylastfewsessionasync)
- [queryAllRecentSessionAsync](../wiki/nim.session.NIMSession#queryallrecentsessionasync)
- [deleteRecentSession](../wiki/nim.session.NIMSession#deleterecentsession)
- [deleteAllRecentSession](../wiki/nim.session.NIMSession#deleteallrecentsession)
- [deleteSessionRoamingMessage](../wiki/nim.session.NIMSession#deletesessionroamingmessage)
- [setUnreadCountZeroAsync](../wiki/nim.session.NIMSession#setunreadcountzeroasync)
- [setMultiUnreadCountZeroAsync](../wiki/nim.session.NIMSession#setmultiunreadcountzeroasync)
- [setSessionTop](../wiki/nim.session.NIMSession#setsessiontop)
- [setSessionExtendData](../wiki/nim.session.NIMSession#setsessionextenddata)
- [setAllUnreadCountZeroAsync](../wiki/nim.session.NIMSession#setallunreadcountzeroasync)
- [querySessionDataById](../wiki/nim.session.NIMSession#querysessiondatabyid)
- [queryHasmoreRoammsg](../wiki/nim.session.NIMSession#queryhasmoreroammsg)
- [queryAllHasmoreRoammsg](../wiki/nim.session.NIMSession#queryallhasmoreroammsg)
- [updateHasmoreRoammsg](../wiki/nim.session.NIMSession#updatehasmoreroammsg)
- [deleteHasmoreRoammsg](../wiki/nim.session.NIMSession#deletehasmoreroammsg)

### Properties

- [session](../wiki/nim.session.NIMSession#session)

### Constructors

- [constructor](../wiki/nim.session.NIMSession#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>]) => `void`[]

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
| `event` | keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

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
| `T` | extends keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMSession`](../wiki/nim.session.NIMSession)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMSession`](../wiki/nim.session.NIMSession)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSession`](../wiki/nim.session.NIMSession)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>[`Extract`<`T`, keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMSession`](../wiki/nim.session.NIMSession)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`NIMSessionEvents`](../wiki/nim.session.NIMSessionEvents) |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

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

ts/nim/session.ts:46

___

### queryStickTopSessionList

▸ **queryStickTopSessionList**(`cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

查询置顶会话列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QueryStickTopSessionListCallback`](../wiki/nim_def.session_def#querysticktopsessionlistcallback) | 置顶会话列表查询结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

void 无返回值

#### Defined in

ts/nim/session.ts:58

___

### setToStickTopSession

▸ **setToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

设置置顶会话

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `ext` | `string` | 扩展字段 |
| `cb` | ``null`` \| [`SetToStickTopSessionCallback`](../wiki/nim_def.session_def#settosticktopsessioncallback) | 置顶会话设置结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

void 无返回值

#### Defined in

ts/nim/session.ts:80

___

### updateToStickTopSession

▸ **updateToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

更新置顶会话列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `ext` | `string` | 扩展字段 |
| `cb` | ``null`` \| [`UpdateStickTopSessionCallback`](../wiki/nim_def.session_def#updatesticktopsessioncallback) | 更新置顶会话设置结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`]\>

void 无返回值

#### Defined in

ts/nim/session.ts:102

___

### cancelToStickTopSession

▸ **cancelToStickTopSession**(`session_id`, `to_type`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

取消置顶会话列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `cb` | ``null`` \| [`CancelToStickTopSessionCallback`](../wiki/nim_def.session_def#canceltosticktopsessioncallback) | 取消置顶会话设置结果的回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)]\>

void 无返回值

#### Defined in

ts/nim/session.ts:123

___

### queryLastFewSessionAsync

▸ **queryLastFewSessionAsync**(`limit`, `cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionDataList`](../wiki/nim_def.session_def.SessionDataList)]\>

查询指定数量的最后会话数据

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `limit` | `number` | 要返回的最大数量 |
| `cb` | ``null`` \| [`QuerySessionListCallback`](../wiki/nim_def.session_def#querysessionlistcallback) | 查询会话列表的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionDataList`](../wiki/nim_def.session_def.SessionDataList)]\>

void 无返回值

#### Defined in

ts/nim/session.ts:140

___

### queryAllRecentSessionAsync

▸ **queryAllRecentSessionAsync**(`msg_excluded_type_list`, `cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionDataList`](../wiki/nim_def.session_def.SessionDataList)]\>

查询会话列表,可指定最后一条会话消息要排除掉的类型(列表)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_excluded_type_list` | [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType)[] | 最后一条会话消息要排除掉的类型(列表),如果不排除任何消息,传入空列表 |
| `cb` | ``null`` \| [`QuerySessionListCallback`](../wiki/nim_def.session_def#querysessionlistcallback) | 查询会话列表的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionDataList`](../wiki/nim_def.session_def.SessionDataList)]\>

void 无返回值

#### Defined in

ts/nim/session.ts:161

___

### deleteRecentSession

▸ **deleteRecentSession**(`type`, `id`, `cb`, `delete_roaming`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

删除最近联系人

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `delete_roaming` | `boolean` | 是否同时删除漫游消息 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/session.ts:191

___

### deleteAllRecentSession

▸ **deleteAllRecentSession**(`cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

删除全部最近联系人

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

void 无返回值

#### Defined in

ts/nim/session.ts:221

___

### deleteSessionRoamingMessage

▸ **deleteSessionRoamingMessage**(`to_type`, `session_id`, `cb`, `ext`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `string`]\>

删除某会话的漫游消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to_type` | `number` | 会话类型，双人0，群组1 (nim_msglog_def.h) |
| `session_id` | `string` | - |
| `cb` | ``null`` \| [`DeleteSessionRoamingMessageCallback`](../wiki/nim_def.session_def#deletesessionroamingmessagecallback) | 删除结果 回调回调函数 |
| `ext` | `string` | - |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `string`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/session.ts:243

___

### setUnreadCountZeroAsync

▸ **setUnreadCountZeroAsync**(`type`, `id`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

最近联系人项未读数清零

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/session.ts:275

___

### setMultiUnreadCountZeroAsync

▸ **setMultiUnreadCountZeroAsync**(`is_super_team`, `zero_list`, `cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData)[], `number`]\>

最近联系人项未读数清零

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `is_super_team` | `boolean` | 会话列表中的会话是否是超大群会话 |
| `zero_list` | [`MultiUnreadCountZeroInfo`](../wiki/nim_def.session_def.MultiUnreadCountZeroInfo)[] | 清零的会话信息列表。 |
| `cb` | ``null`` \| [`SetMultiUnreadCountZeroAsyncCallback`](../wiki/nim_def.session_def#setmultiunreadcountzeroasynccallback) | 最近会话列表项变更的回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData)[], `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/session.ts:310

___

### setSessionTop

▸ **setSessionTop**(`type`, `id`, `top`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

设置会话项是否置顶(置顶属性只保存在本地)

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `top` | `boolean` | true - 置顶 false - 取消置顶 |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/session.ts:341

___

### setSessionExtendData

▸ **setSessionExtendData**(`type`, `id`, `data`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

设置会话项扩展数据(扩展数据只保存在本地)

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `data` | `string` | 扩展数据,建议使用灵活可扩展的数据结构,例如Json |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/session.ts:380

___

### setAllUnreadCountZeroAsync

▸ **setAllUnreadCountZeroAsync**(`cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

最近联系人项全部未读数清零

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData), `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/session.ts:416

___

### querySessionDataById

▸ **querySessionDataById**(`type`, `id`, `cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData)]\>

根据给定的id查询相应会话的信息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `cb` | ``null`` \| [`QuerySessionDataCallback`](../wiki/nim_def.session_def#querysessiondatacallback) | 会话信息查询结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionData`](../wiki/nim_def.session_def.SessionData)]\>

void 无返回值

#### Defined in

ts/nim/session.ts:442

___

### queryHasmoreRoammsg

▸ **queryHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionRoamMsgHasMoreTagInfo`](../wiki/nim_def.session_def.SessionRoamMsgHasMoreTagInfo)]\>

查询会话是漫游消息未拉取信息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `cb` | ``null`` \| [`QueryHasmoreRoammsgCallback`](../wiki/nim_def.session_def#queryhasmoreroammsgcallback) | 查询会话是漫游消息未拉取信息回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionRoamMsgHasMoreTagInfo`](../wiki/nim_def.session_def.SessionRoamMsgHasMoreTagInfo)]\>

void 无返回值

#### Defined in

ts/nim/session.ts:468

___

### queryAllHasmoreRoammsg

▸ **queryAllHasmoreRoammsg**(`cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionRoamMsgHasMoreTagInfo`](../wiki/nim_def.session_def.SessionRoamMsgHasMoreTagInfo)[]]\>

查询所有漫游消息未拉取完全的会话

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QueryAllHasmoreRoammsgCallback`](../wiki/nim_def.session_def#queryallhasmoreroammsgcallback) | 结果回调 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionRoamMsgHasMoreTagInfo`](../wiki/nim_def.session_def.SessionRoamMsgHasMoreTagInfo)[]]\>

void 无返回值

#### Defined in

ts/nim/session.ts:483

___

### updateHasmoreRoammsg

▸ **updateHasmoreRoammsg**(`msg`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

更新会话是漫游消息未拉取信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 对应的消息内容 |
| `cb` | ``null`` \| [`UpdateHasmoreRoammsgCallback`](../wiki/nim_def.session_def#updatehasmoreroammsgcallback) | 结果回调 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void 无返回值

#### Defined in

ts/nim/session.ts:499

___

### deleteHasmoreRoammsg

▸ **deleteHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

删除会话是漫游消息未拉取信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型 |
| `cb` | ``null`` \| [`DeleteHasmoreRoammsgCallback`](../wiki/nim_def.session_def#deletehasmoreroammsgcallback) | 结果回调 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void 无返回值

#### Defined in

ts/nim/session.ts:516

## Properties

### session

• **session**: [`NIMSessionAPI`](../wiki/nim_def.session_def.NIMSessionAPI)

#### Defined in

ts/nim/session.ts:39

## Constructors

### constructor

• **new NIMSession**()

#### Overrides

EventEmitter&lt;NIMSessionEvents\&gt;.constructor

#### Defined in

ts/nim/session.ts:40
