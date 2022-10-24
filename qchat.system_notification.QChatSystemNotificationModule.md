# Class: QChatSystemNotificationModule

[qchat/system_notification](../wiki/qchat.system_notification).QChatSystemNotificationModule

## Hierarchy

- `EventEmitter`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>

  ↳ **`QChatSystemNotificationModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.system_notification.QChatSystemNotificationModule#eventnames)
- [listeners](../wiki/qchat.system_notification.QChatSystemNotificationModule#listeners)
- [listenerCount](../wiki/qchat.system_notification.QChatSystemNotificationModule#listenercount)
- [emit](../wiki/qchat.system_notification.QChatSystemNotificationModule#emit)
- [on](../wiki/qchat.system_notification.QChatSystemNotificationModule#on)
- [addListener](../wiki/qchat.system_notification.QChatSystemNotificationModule#addlistener)
- [once](../wiki/qchat.system_notification.QChatSystemNotificationModule#once)
- [removeListener](../wiki/qchat.system_notification.QChatSystemNotificationModule#removelistener)
- [off](../wiki/qchat.system_notification.QChatSystemNotificationModule#off)
- [removeAllListeners](../wiki/qchat.system_notification.QChatSystemNotificationModule#removealllisteners)
- [initEventHandlers](../wiki/qchat.system_notification.QChatSystemNotificationModule#initeventhandlers)
- [send](../wiki/qchat.system_notification.QChatSystemNotificationModule#send)
- [update](../wiki/qchat.system_notification.QChatSystemNotificationModule#update)
- [markSystemNotificationsRead](../wiki/qchat.system_notification.QChatSystemNotificationModule#marksystemnotificationsread)
- [sendTypingEvent](../wiki/qchat.system_notification.QChatSystemNotificationModule#sendtypingevent)

### Properties

- [instance](../wiki/qchat.system_notification.QChatSystemNotificationModule#instance)

### Constructors

- [constructor](../wiki/qchat.system_notification.QChatSystemNotificationModule#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>]) => `void`[]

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
| `event` | keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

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
| `T` | extends keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>[`Extract`<`T`, keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`QChatSystemNotificationEvents`](../wiki/qchat.system_notification.QChatSystemNotificationEvents) |

#### Returns

[`QChatSystemNotificationModule`](../wiki/qchat.system_notification.QChatSystemNotificationModule)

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

ts/qchat/system_notification.ts:33

___

### send

▸ **send**(`param`): `Promise`<[`QChatSendSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationResp)\>

**`Fn`**

send(param: QChatSendSystemNotificationParam)
发送系统消息
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatSendSystemNotificationParam`](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationParam) |

#### Returns

`Promise`<[`QChatSendSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatSendSystemNotificationResp)\>

void

#### Defined in

ts/qchat/system_notification.ts:41

___

### update

▸ **update**(`param`): `Promise`<[`QChatUpdateSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationResp)\>

**`Fn`**

update(param: QChatUpdateSystemNotificationParam)

**`Brief`**

更新系统消息
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatUpdateSystemNotificationParam`](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationParam) |

#### Returns

`Promise`<[`QChatUpdateSystemNotificationResp`](../wiki/qchat_def.system_notification_def.QChatUpdateSystemNotificationResp)\>

#### Defined in

ts/qchat/system_notification.ts:59

___

### markSystemNotificationsRead

▸ **markSystemNotificationsRead**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

markSystemNotificationsRead(param: QChatMarkSystemNotificationsReadParam)

**`Brief`**

标记系统通知消息已读

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatMarkSystemNotificationsReadParam`](../wiki/qchat_def.system_notification_def.QChatMarkSystemNotificationsReadParam) | 接口参数 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/system_notification.ts:78

___

### sendTypingEvent

▸ **sendTypingEvent**(`param`): `Promise`<[`QChatSendTypingEventResp`](../wiki/qchat_def.system_notification_def.QChatSendTypingEventResp)\>

**`Fn`**

sendTypingEvent(param: QChatSendTypingEventParam)

**`Brief`**

发送正在输入事件

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatSendTypingEventParam`](../wiki/qchat_def.system_notification_def.QChatSendTypingEventParam) | 接口参数 |

#### Returns

`Promise`<[`QChatSendTypingEventResp`](../wiki/qchat_def.system_notification_def.QChatSendTypingEventResp)\>

void

#### Defined in

ts/qchat/system_notification.ts:97

## Properties

### instance

• **instance**: `any`

#### Defined in

ts/qchat/system_notification.ts:27

## Constructors

### constructor

• **new QChatSystemNotificationModule**()

#### Overrides

EventEmitter&lt;QChatSystemNotificationEvents\&gt;.constructor

#### Defined in

ts/qchat/system_notification.ts:28
