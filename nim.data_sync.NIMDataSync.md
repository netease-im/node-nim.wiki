# Class: NIMDataSync

[nim/data_sync](../wiki/nim.data_sync).NIMDataSync

## Hierarchy

- `EventEmitter`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>

  ↳ **`NIMDataSync`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.data_sync.NIMDataSync#eventnames)
- [listeners](../wiki/nim.data_sync.NIMDataSync#listeners)
- [listenerCount](../wiki/nim.data_sync.NIMDataSync#listenercount)
- [emit](../wiki/nim.data_sync.NIMDataSync#emit)
- [on](../wiki/nim.data_sync.NIMDataSync#on)
- [addListener](../wiki/nim.data_sync.NIMDataSync#addlistener)
- [once](../wiki/nim.data_sync.NIMDataSync#once)
- [removeListener](../wiki/nim.data_sync.NIMDataSync#removelistener)
- [off](../wiki/nim.data_sync.NIMDataSync#off)
- [removeAllListeners](../wiki/nim.data_sync.NIMDataSync#removealllisteners)
- [initEventHandlers](../wiki/nim.data_sync.NIMDataSync#initeventhandlers)

### Properties

- [dataSync](../wiki/nim.data_sync.NIMDataSync#datasync)

### Constructors

- [constructor](../wiki/nim.data_sync.NIMDataSync#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"complete"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"complete"``[]

#### Inherited from

EventEmitter.eventNames

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"complete"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"complete"`` |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"complete"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"complete"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Inherited from

EventEmitter.on

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"complete"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Inherited from

EventEmitter.addListener

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"complete"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"complete"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"complete"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMDataSyncEvents`](../wiki/nim.data_sync.NIMDataSyncEvents)\>[`Extract`<`T`, ``"complete"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"complete"`` |

#### Returns

[`NIMDataSync`](../wiki/nim.data_sync.NIMDataSync)

#### Inherited from

EventEmitter.removeAllListeners

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

## Properties

### dataSync

• **dataSync**: [`NIMDataSyncAPI`](../wiki/nim_def.data_sync_def.NIMDataSyncAPI)

#### Defined in

[ts/nim/data_sync.ts:11](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/data_sync.ts#L11)

## Constructors

### constructor

• **new NIMDataSync**()

#### Overrides

EventEmitter&lt;NIMDataSyncEvents\&gt;.constructor
