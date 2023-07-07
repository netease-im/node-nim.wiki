# Class: NIMSysMsg

[nim/sysmsg](../wiki/nim.sysmsg).NIMSysMsg

## Hierarchy

- `EventEmitter`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>

  ↳ **`NIMSysMsg`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.sysmsg.NIMSysMsg#eventnames)
- [listeners](../wiki/nim.sysmsg.NIMSysMsg#listeners)
- [listenerCount](../wiki/nim.sysmsg.NIMSysMsg#listenercount)
- [emit](../wiki/nim.sysmsg.NIMSysMsg#emit)
- [on](../wiki/nim.sysmsg.NIMSysMsg#on)
- [addListener](../wiki/nim.sysmsg.NIMSysMsg#addlistener)
- [once](../wiki/nim.sysmsg.NIMSysMsg#once)
- [removeListener](../wiki/nim.sysmsg.NIMSysMsg#removelistener)
- [off](../wiki/nim.sysmsg.NIMSysMsg#off)
- [removeAllListeners](../wiki/nim.sysmsg.NIMSysMsg#removealllisteners)
- [initEventHandlers](../wiki/nim.sysmsg.NIMSysMsg#initeventhandlers)
- [sendCustomNotificationMsg](../wiki/nim.sysmsg.NIMSysMsg#sendcustomnotificationmsg)
- [queryMsgAsync](../wiki/nim.sysmsg.NIMSysMsg#querymsgasync)
- [queryUnreadCount](../wiki/nim.sysmsg.NIMSysMsg#queryunreadcount)
- [setStatusAsync](../wiki/nim.sysmsg.NIMSysMsg#setstatusasync)
- [readAllAsync](../wiki/nim.sysmsg.NIMSysMsg#readallasync)
- [deleteAsync](../wiki/nim.sysmsg.NIMSysMsg#deleteasync)
- [deleteAllAsync](../wiki/nim.sysmsg.NIMSysMsg#deleteallasync)
- [setStatusByTypeAsync](../wiki/nim.sysmsg.NIMSysMsg#setstatusbytypeasync)
- [deleteByTypeAsync](../wiki/nim.sysmsg.NIMSysMsg#deletebytypeasync)

### Properties

- [sysmsg](../wiki/nim.sysmsg.NIMSysMsg#sysmsg)

### Constructors

- [constructor](../wiki/nim.sysmsg.NIMSysMsg#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>]) => `void`[]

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
| `event` | keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, `...args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>[`Extract`<`T`, keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`NIMSysMsgEvents`](../wiki/nim.sysmsg.NIMSysMsgEvents) |

#### Returns

[`NIMSysMsg`](../wiki/nim.sysmsg.NIMSysMsg)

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

ts/nim/sysmsg.ts:30

___

### sendCustomNotificationMsg

▸ **sendCustomNotificationMsg**(`msg`): `void`

发送自定义通知消息

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage) |

#### Returns

`void`

void 无返回值

#### Defined in

ts/nim/sysmsg.ts:38

___

### queryMsgAsync

▸ **queryMsgAsync**(`limit_count`, `last_time`, `cb`, `jsonExtension`): `Promise`<``null`` \| [`number`, `number`, [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage)[]]\>

查询本地系统消息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `limit_count` | `number` | 一次查询数量，建议20 |
| `last_time` | `number` | 上次查询最后一条消息的时间戳 |
| `cb` | ``null`` \| [`QuerySysmsgCallback`](../wiki/nim_def.sysmsg_def#querysysmsgcallback) | 查询本地系统消息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [`number`, `number`, [`SysMessage`](../wiki/nim_def.sysmsg_def.SysMessage)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/sysmsg.ts:49

___

### queryUnreadCount

▸ **queryUnreadCount**(`cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

查询未读消息数

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) | 查询未读消息数的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

void 无返回值

#### Defined in

ts/nim/sysmsg.ts:83

___

### setStatusAsync

▸ **setStatusAsync**(`msg_id`, `status`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `number`]\>

设置消息状态

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `status` | [`NIMSysMsgStatus`](../wiki/nim_def.sysmsg_def.NIMSysMsgStatus) | 消息状态 |
| `cb` | ``null`` \| [`NotifySingleSysmsgCallback`](../wiki/nim_def.sysmsg_def#notifysinglesysmsgcallback) | 设置消息状态的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `number`]\>

void 无返回值

#### Defined in

ts/nim/sysmsg.ts:105

___

### readAllAsync

▸ **readAllAsync**(`cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

设置全部消息为已读

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) | 设置全部消息为已读的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

void 无返回值

#### Defined in

ts/nim/sysmsg.ts:139

___

### deleteAsync

▸ **deleteAsync**(`msg_id`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `number`]\>

删除消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_id` | `string` | 消息id |
| `cb` | ``null`` \| [`NotifySingleSysmsgCallback`](../wiki/nim_def.sysmsg_def#notifysinglesysmsgcallback) | 删除消息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/sysmsg.ts:160

___

### deleteAllAsync

▸ **deleteAllAsync**(`cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

全部删除

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) | 删除消息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

void 无返回值

#### Defined in

ts/nim/sysmsg.ts:188

___

### setStatusByTypeAsync

▸ **setStatusByTypeAsync**(`type`, `status`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

按类型设置系统通知状态

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/nim_def.sysmsg_def.NIMSysMsgType) | 类型 |
| `status` | [`NIMSysMsgStatus`](../wiki/nim_def.sysmsg_def.NIMSysMsgStatus) | 状态 |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

void 无返回值

#### Defined in

ts/nim/sysmsg.ts:214

___

### deleteByTypeAsync

▸ **deleteByTypeAsync**(`type`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

按类型删除系统通知

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSysMsgType`](../wiki/nim_def.sysmsg_def.NIMSysMsgType) | 类型 |
| `cb` | ``null`` \| [`NotifySysmsgResCallback`](../wiki/nim_def.sysmsg_def#notifysysmsgrescallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

void 无返回值

#### Defined in

ts/nim/sysmsg.ts:249

## Properties

### sysmsg

• **sysmsg**: [`NIMSysMsgAPI`](../wiki/nim_def.sysmsg_def.NIMSysMsgAPI)

#### Defined in

ts/nim/sysmsg.ts:23

## Constructors

### constructor

• **new NIMSysMsg**()

#### Overrides

EventEmitter&lt;NIMSysMsgEvents\&gt;.constructor

#### Defined in

ts/nim/sysmsg.ts:24
