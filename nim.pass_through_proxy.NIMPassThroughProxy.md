# Class: NIMPassThroughProxy

[nim/pass_through_proxy](../wiki/nim.pass_through_proxy).NIMPassThroughProxy

## Hierarchy

- `EventEmitter`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>

  ↳ **`NIMPassThroughProxy`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#eventnames)
- [listeners](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#listeners)
- [listenerCount](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#listenercount)
- [emit](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#emit)
- [on](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#on)
- [addListener](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#addlistener)
- [once](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#once)
- [removeListener](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#removelistener)
- [off](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#off)
- [removeAllListeners](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#removealllisteners)
- [initEventHandlers](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#initeventhandlers)
- [sendHttpRequest](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#sendhttprequest)

### Properties

- [proxy](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#proxy)

### Constructors

- [constructor](../wiki/nim.pass_through_proxy.NIMPassThroughProxy#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"receiveHttpMsg"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"receiveHttpMsg"``[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"receiveHttpMsg"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>]) => `void`[]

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
| `event` | ``"receiveHttpMsg"`` |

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
| `T` | extends ``"receiveHttpMsg"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"receiveHttpMsg"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"receiveHttpMsg"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"receiveHttpMsg"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"receiveHttpMsg"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"receiveHttpMsg"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMPassThroughProxyEvents`](../wiki/nim.pass_through_proxy.NIMPassThroughProxyEvents)\>[`Extract`<`T`, ``"receiveHttpMsg"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"receiveHttpMsg"`` |

#### Returns

[`NIMPassThroughProxy`](../wiki/nim.pass_through_proxy.NIMPassThroughProxy)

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

ts/nim/pass_through_proxy.ts:19

___

### sendHttpRequest

▸ **sendHttpRequest**(`host`, `path`, `method`, `headers`, `body`, `jsonExtension`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `string`, `string`]\>

发送一个透传 HTTP 请求

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `host` | `string` | 要发送的 HTTP 请求 Host 地址 |
| `path` | `string` | URL 中除了 Host 的 Path |
| `method` | [`NIMSendHttpRequestMethods`](../wiki/nim_def.pass_through_proxy_def.NIMSendHttpRequestMethods) | 要发送的 HTTP 请求方式 |
| `headers` | `string` | - |
| `body` | `string` | 要发送的 HTTP 请求 Body 内容 |
| `jsonExtension` | `string` | 拓展字段，暂时无用 |
| `cb` | ``null`` \| [`SendHttpRequestCallback`](../wiki/nim_def.pass_through_proxy_def#sendhttprequestcallback) | 发送请求后的数据回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `string`, `string`]\>

void 无返回值

#### Defined in

ts/nim/pass_through_proxy.ts:33

## Properties

### proxy

• **proxy**: [`NIMPassThroughProxyAPI`](../wiki/nim_def.pass_through_proxy_def.NIMPassThroughProxyAPI)

#### Defined in

ts/nim/pass_through_proxy.ts:12

## Constructors

### constructor

• **new NIMPassThroughProxy**()

#### Overrides

EventEmitter&lt;NIMPassThroughProxyEvents\&gt;.constructor

#### Defined in

ts/nim/pass_through_proxy.ts:13
