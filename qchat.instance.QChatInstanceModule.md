# Class: QChatInstanceModule

[qchat/instance](../wiki/qchat.instance).QChatInstanceModule

## Hierarchy

- `EventEmitter`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>

  ↳ **`QChatInstanceModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.instance.QChatInstanceModule#eventnames)
- [listeners](../wiki/qchat.instance.QChatInstanceModule#listeners)
- [listenerCount](../wiki/qchat.instance.QChatInstanceModule#listenercount)
- [emit](../wiki/qchat.instance.QChatInstanceModule#emit)
- [on](../wiki/qchat.instance.QChatInstanceModule#on)
- [addListener](../wiki/qchat.instance.QChatInstanceModule#addlistener)
- [once](../wiki/qchat.instance.QChatInstanceModule#once)
- [removeListener](../wiki/qchat.instance.QChatInstanceModule#removelistener)
- [off](../wiki/qchat.instance.QChatInstanceModule#off)
- [removeAllListeners](../wiki/qchat.instance.QChatInstanceModule#removealllisteners)
- [initEventHandlers](../wiki/qchat.instance.QChatInstanceModule#initeventhandlers)
- [init](../wiki/qchat.instance.QChatInstanceModule#init)
- [cleanup](../wiki/qchat.instance.QChatInstanceModule#cleanup)
- [login](../wiki/qchat.instance.QChatInstanceModule#login)
- [logout](../wiki/qchat.instance.QChatInstanceModule#logout)
- [kickOtherClients](../wiki/qchat.instance.QChatInstanceModule#kickotherclients)

### Properties

- [instance](../wiki/qchat.instance.QChatInstanceModule#instance)

### Constructors

- [constructor](../wiki/qchat.instance.QChatInstanceModule#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>]) => `void`[]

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
| `event` | keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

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
| `T` | extends keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>[`Extract`<`T`, keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`QChatInstanceEvents`](../wiki/qchat.instance.QChatInstanceEvents) |

#### Returns

[`QChatInstanceModule`](../wiki/qchat.instance.QChatInstanceModule)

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

ts/qchat/instance.ts:32

___

### init

▸ **init**(`param`): `boolean`

**`Fn`**

init(param: QChatInitParam)
圈组模块初始化(SDK初始化时调用一次)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatInitParam`](../wiki/qchat_def.instance_def.QChatInitParam) |

#### Returns

`boolean`

boolean 模块加载结果

#### Defined in

ts/qchat/instance.ts:40

___

### cleanup

▸ **cleanup**(`param`): `boolean`

**`Fn`**

cleanup(param: QChatCleanupParam)
圈组模块清理(卸载SDK时调用一次)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatCleanupParam`](../wiki/qchat_def.instance_def.QChatCleanupParam) |

#### Returns

`boolean`

boolean 模块清理结果

#### Defined in

ts/qchat/instance.ts:49

___

### login

▸ **login**(`param`): `Promise`<[`QChatLoginResp`](../wiki/qchat_def.instance_def.QChatLoginResp)\>

**`Fn`**

login(param: QChatLoginParam)
登录圈组
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatLoginParam`](../wiki/qchat_def.instance_def.QChatLoginParam) |

#### Returns

`Promise`<[`QChatLoginResp`](../wiki/qchat_def.instance_def.QChatLoginResp)\>

void

#### Defined in

ts/qchat/instance.ts:58

___

### logout

▸ **logout**(`param`): `Promise`<[`QChatLogoutResp`](../wiki/qchat_def.instance_def.QChatLogoutResp)\>

**`Fn`**

logout(param: QChatLogoutParam)
登出圈组
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatLogoutParam`](../wiki/qchat_def.instance_def.QChatLogoutParam) |

#### Returns

`Promise`<[`QChatLogoutResp`](../wiki/qchat_def.instance_def.QChatLogoutResp)\>

void

#### Defined in

ts/qchat/instance.ts:77

___

### kickOtherClients

▸ **kickOtherClients**(`param`): `Promise`<[`QChatKickResp`](../wiki/qchat_def.instance_def.QChatKickResp)\>

**`Fn`**

kickOtherClients(param: QChatKickParam)
踢掉自己指定的一个其他端
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatKickParam`](../wiki/qchat_def.instance_def.QChatKickParam) |

#### Returns

`Promise`<[`QChatKickResp`](../wiki/qchat_def.instance_def.QChatKickResp)\>

void

#### Defined in

ts/qchat/instance.ts:96

## Properties

### instance

• **instance**: `any`

#### Defined in

ts/qchat/instance.ts:26

## Constructors

### constructor

• **new QChatInstanceModule**()

#### Overrides

EventEmitter&lt;QChatInstanceEvents\&gt;.constructor

#### Defined in

ts/qchat/instance.ts:27
