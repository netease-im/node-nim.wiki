# Class: NIMOnlineSession

[nim/online_session](../wiki/nim.online_session).NIMOnlineSession

## Hierarchy

- `EventEmitter`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>

  ↳ **`NIMOnlineSession`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.online_session.NIMOnlineSession#eventnames)
- [listeners](../wiki/nim.online_session.NIMOnlineSession#listeners)
- [listenerCount](../wiki/nim.online_session.NIMOnlineSession#listenercount)
- [emit](../wiki/nim.online_session.NIMOnlineSession#emit)
- [on](../wiki/nim.online_session.NIMOnlineSession#on)
- [addListener](../wiki/nim.online_session.NIMOnlineSession#addlistener)
- [once](../wiki/nim.online_session.NIMOnlineSession#once)
- [removeListener](../wiki/nim.online_session.NIMOnlineSession#removelistener)
- [off](../wiki/nim.online_session.NIMOnlineSession#off)
- [removeAllListeners](../wiki/nim.online_session.NIMOnlineSession#removealllisteners)
- [initEventHandlers](../wiki/nim.online_session.NIMOnlineSession#initeventhandlers)
- [querySessionList](../wiki/nim.online_session.NIMOnlineSession#querysessionlist)
- [querySession](../wiki/nim.online_session.NIMOnlineSession#querysession)
- [updateSession](../wiki/nim.online_session.NIMOnlineSession#updatesession)
- [deleteSession](../wiki/nim.online_session.NIMOnlineSession#deletesession)

### Properties

- [session](../wiki/nim.online_session.NIMOnlineSession#session)

### Constructors

- [constructor](../wiki/nim.online_session.NIMOnlineSession#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"change"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"change"``[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void`[]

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
| `event` | ``"change"`` |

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
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMOnlineSessionEvents`](../wiki/nim.online_session.NIMOnlineSessionEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"change"`` |

#### Returns

[`NIMOnlineSession`](../wiki/nim.online_session.NIMOnlineSession)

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

ts/nim/online_session.ts:29

___

### querySessionList

▸ **querySessionList**(`minTime`, `maxTime`, `needLastMsg`, `limit`, `cb`): `Promise`<[[`QuerySessionListResult`](../wiki/nim_def.online_session_def.QuerySessionListResult)]\>

会话服务 查询会话列表

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `minTime` | `number` | 最小时间戳,未知可以填0,表示到最早时间 |
| `maxTime` | `number` | 最大时间戳,未知可以填0,表示从当前时间 |
| `needLastMsg` | `boolean` | 是否需要返回lastMsg，默认true |
| `limit` | `number` | 结果集limit，最大100，缺省值100 |
| `cb` | ``null`` \| [`QueryOnlineSessionListCallback`](../wiki/nim_def.online_session_def#queryonlinesessionlistcallback) | 结果回调  可查看NIMQueryOnlineSessionListCallback定义 |

#### Returns

`Promise`<[[`QuerySessionListResult`](../wiki/nim_def.online_session_def.QuerySessionListResult)]\>

void 无返回值

#### Defined in

ts/nim/online_session.ts:41

___

### querySession

▸ **querySession**(`to_type`, `session_id`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionInfo`](../wiki/nim_def.online_session_def.SessionInfo)]\>

会话服务 查询会话

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型 |
| `session_id` | `string` | 会话ID |
| `cb` | ``null`` \| [`QueryOnlineSessionInfoCallback`](../wiki/nim_def.online_session_def#queryonlinesessioninfocallback) | 结果回调  可查看NIMQuerySessionInfoCallback定义 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`SessionInfo`](../wiki/nim_def.online_session_def.SessionInfo)]\>

void 无返回值

#### Defined in

ts/nim/online_session.ts:64

___

### updateSession

▸ **updateSession**(`to_type`, `session_id`, `ext`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

会话服务 更新会话

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型 |
| `session_id` | `string` | 会话ID |
| `ext` | `string` | 会话的扩展字段 |
| `cb` | ``null`` \| [`UpdateOnlineSessionInfoCallback`](../wiki/nim_def.online_session_def#updateonlinesessioninfocallback) | 结果回调  可查看NIMUpdateSessionInfoCallback定义 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void 无返回值

#### Defined in

ts/nim/online_session.ts:82

___

### deleteSession

▸ **deleteSession**(`param`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

会话服务 删除会话

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`DeleteSessionParam`](../wiki/nim_def.online_session_def.DeleteSessionParam) | 要删除的会话列 |
| `cb` | ``null`` \| [`DeleteOnlineSessionInfoCallback`](../wiki/nim_def.online_session_def#deleteonlinesessioninfocallback) | 结果回调  可查看DeleteSessionInfoCallback定义 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

void 无返回值

#### Defined in

ts/nim/online_session.ts:98

## Properties

### session

• **session**: [`NIMOnlineSessionAPI`](../wiki/nim_def.online_session_def.NIMOnlineSessionAPI)

#### Defined in

ts/nim/online_session.ts:22

## Constructors

### constructor

• **new NIMOnlineSession**()

#### Overrides

EventEmitter&lt;NIMOnlineSessionEvents\&gt;.constructor

#### Defined in

ts/nim/online_session.ts:23
