# Class: NIMSubscribeEvent

[nim/subscribe_event](../wiki/nim.subscribe_event).NIMSubscribeEvent

## Hierarchy

- `EventEmitter`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>

  ↳ **`NIMSubscribeEvent`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.subscribe_event.NIMSubscribeEvent#eventnames)
- [listeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#listeners)
- [listenerCount](../wiki/nim.subscribe_event.NIMSubscribeEvent#listenercount)
- [emit](../wiki/nim.subscribe_event.NIMSubscribeEvent#emit)
- [on](../wiki/nim.subscribe_event.NIMSubscribeEvent#on)
- [addListener](../wiki/nim.subscribe_event.NIMSubscribeEvent#addlistener)
- [once](../wiki/nim.subscribe_event.NIMSubscribeEvent#once)
- [removeListener](../wiki/nim.subscribe_event.NIMSubscribeEvent#removelistener)
- [off](../wiki/nim.subscribe_event.NIMSubscribeEvent#off)
- [removeAllListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#removealllisteners)
- [initEventHandlers](../wiki/nim.subscribe_event.NIMSubscribeEvent#initeventhandlers)
- [publish](../wiki/nim.subscribe_event.NIMSubscribeEvent#publish)
- [subscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#subscribe)
- [unSubscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#unsubscribe)
- [batchUnSubscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#batchunsubscribe)
- [querySubscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#querysubscribe)

### Properties

- [subscribeEvent](../wiki/nim.subscribe_event.NIMSubscribeEvent#subscribeevent)

### Constructors

- [constructor](../wiki/nim.subscribe_event.NIMSubscribeEvent#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>]) => `void`[]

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
| `event` | keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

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
| `T` | extends keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>[`Extract`<`T`, keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`NIMSubscribeEventEvents`](../wiki/nim.subscribe_event.NIMSubscribeEventEvents) |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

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

ts/nim/subscribe_event.ts:34

___

### publish

▸ **publish**(`data`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)]\>

发布事件

**`Note`**

<pre>
200:成功
403:应用没开通事件服务
404:禁用了特定事件
414:参数错误
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | [`EventData`](../wiki/nim_def.subscribe_event_def.EventData) | - |
| `cb` | ``null`` \| [`PublishEventCallback`](../wiki/nim_def.subscribe_event_def#publisheventcallback) | 发布事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/subscribe_event.ts:52

___

### subscribe

▸ **subscribe**(`eventType`, `ttl`, `syncType`, `accids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `string`[]]\>

订阅事件

**`Note`**

<pre>
200:成功
414:参数错误
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) | - |
| `ttl` | `number` | 订阅有效期，单位：秒，范围：60s到30天 |
| `syncType` | [`NIMEventSubscribeSyncEventType`](../wiki/nim_def.subscribe_event_def.NIMEventSubscribeSyncEventType) | - |
| `accids` | `string`[] | - |
| `cb` | ``null`` \| [`SubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#subscribeeventcallback) | 订阅事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `string`[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/subscribe_event.ts:82

___

### unSubscribe

▸ **unSubscribe**(`eventType`, `accids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `string`[]]\>

按账号取消指定事件的订阅关系

**`Note`**

<pre>
200:成功
414:参数错误
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) | - |
| `accids` | `string`[] | - |
| `cb` | ``null`` \| [`UnSubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#unsubscribeeventcallback) | 取消订阅事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `string`[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/subscribe_event.ts:124

___

### batchUnSubscribe

▸ **batchUnSubscribe**(`eventType`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

取消指定事件的全部订阅关系

**`Note`**

<pre>
200:成功
414:参数错误
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) | - |
| `cb` | ``null`` \| [`BatchUnSubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#batchunsubscribeeventcallback) | 取消订阅事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/subscribe_event.ts:161

___

### querySubscribe

▸ **querySubscribe**(`eventType`, `accids`, `cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`EventSubscribeData`](../wiki/nim_def.subscribe_event_def.EventSubscribeData)[]]\>

按账号查询指定事件订阅关系

**`Note`**

<pre>
200:成功
414:参数错误
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventType` | [`NIMEventType`](../wiki/nim_def.subscribe_event_def.NIMEventType) | - |
| `accids` | `string`[] | - |
| `cb` | ``null`` \| [`QuerySubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#querysubscribeeventcallback) | 查询订阅关系回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`EventSubscribeData`](../wiki/nim_def.subscribe_event_def.EventSubscribeData)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/subscribe_event.ts:193

## Properties

### subscribeEvent

• **subscribeEvent**: [`NIMSubscribeEventAPI`](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI)

#### Defined in

ts/nim/subscribe_event.ts:27

## Constructors

### constructor

• **new NIMSubscribeEvent**()

#### Overrides

EventEmitter&lt;NIMSubscribeEventEvents\&gt;.constructor

#### Defined in

ts/nim/subscribe_event.ts:28
