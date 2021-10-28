# Class: NIMSignaling

[api/signaling](../wiki/api.signaling).NIMSignaling

## Hierarchy

- `EventEmitter`

  ↳ **`NIMSignaling`**

## Table of contents

### Constructors

- [constructor](../wiki/api.signaling.NIMSignaling#constructor)

### Properties

- [signaling](../wiki/api.signaling.NIMSignaling#signaling)
- [captureRejectionSymbol](../wiki/api.signaling.NIMSignaling#capturerejectionsymbol)
- [captureRejections](../wiki/api.signaling.NIMSignaling#capturerejections)
- [defaultMaxListeners](../wiki/api.signaling.NIMSignaling#defaultmaxlisteners)
- [errorMonitor](../wiki/api.signaling.NIMSignaling#errormonitor)

### Methods

- [accept](../wiki/api.signaling.NIMSignaling#accept)
- [addListener](../wiki/api.signaling.NIMSignaling#addlistener)
- [call](../wiki/api.signaling.NIMSignaling#call)
- [cancelInvite](../wiki/api.signaling.NIMSignaling#cancelinvite)
- [control](../wiki/api.signaling.NIMSignaling#control)
- [emit](../wiki/api.signaling.NIMSignaling#emit)
- [eventNames](../wiki/api.signaling.NIMSignaling#eventnames)
- [getMaxListeners](../wiki/api.signaling.NIMSignaling#getmaxlisteners)
- [initEventHandler](../wiki/api.signaling.NIMSignaling#initeventhandler)
- [invite](../wiki/api.signaling.NIMSignaling#invite)
- [join](../wiki/api.signaling.NIMSignaling#join)
- [leave](../wiki/api.signaling.NIMSignaling#leave)
- [listenerCount](../wiki/api.signaling.NIMSignaling#listenercount)
- [listeners](../wiki/api.signaling.NIMSignaling#listeners)
- [off](../wiki/api.signaling.NIMSignaling#off)
- [on](../wiki/api.signaling.NIMSignaling#on)
- [once](../wiki/api.signaling.NIMSignaling#once)
- [prependListener](../wiki/api.signaling.NIMSignaling#prependlistener)
- [prependOnceListener](../wiki/api.signaling.NIMSignaling#prependoncelistener)
- [queryChannelInfo](../wiki/api.signaling.NIMSignaling#querychannelinfo)
- [rawListeners](../wiki/api.signaling.NIMSignaling#rawlisteners)
- [reject](../wiki/api.signaling.NIMSignaling#reject)
- [removeAllListeners](../wiki/api.signaling.NIMSignaling#removealllisteners)
- [removeListener](../wiki/api.signaling.NIMSignaling#removelistener)
- [setMaxListeners](../wiki/api.signaling.NIMSignaling#setmaxlisteners)
- [signalingClose](../wiki/api.signaling.NIMSignaling#signalingclose)
- [signalingCreate](../wiki/api.signaling.NIMSignaling#signalingcreate)
- [getEventListeners](../wiki/api.signaling.NIMSignaling#geteventlisteners)
- [listenerCount](../wiki/api.signaling.NIMSignaling#listenercount)
- [on](../wiki/api.signaling.NIMSignaling#on)
- [once](../wiki/api.signaling.NIMSignaling#once)

## Constructors

### constructor

• **new NIMSignaling**()

#### Overrides

ev.EventEmitter.constructor

#### Defined in

[ts/api/signaling.ts:7](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L7)

## Properties

### signaling

• **signaling**: [`NIMSignalingAPI`](../wiki/def.signaling_def.NIMSignalingAPI)

#### Defined in

[ts/api/signaling.ts:6](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L6)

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

### accept

▸ **accept**(`param`, `cb`): `void`

独立信令 接受邀请接口

**`note`** 不开自动加入开关：该接口只接受邀请并告知邀请者，并同步通知自己的其他在线设备，但不会主动加入频道，需要单独调用加入接口
打开自动加入开关：该接口为组合接口，等同于先调用接受邀请，成功后再加入频道。
该接口在打开自动加入开关后是组合接口，对应的通知会有2个，接收邀请通知和加入通知

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10408:邀请不存在或已过期
10409:邀请已经拒绝
10410:邀请已经接受了
10201:对方不在线
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingAcceptParam`](../wiki/def.signaling_def.SignalingAcceptParam) | 接受邀请的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingAcceptResParam，在不自动加入时SignalingAcceptResParam无效 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:252](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L252)

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.addListener

#### Defined in

node_modules/@types/node/events.d.ts:299

___

### call

▸ **call**(`param`, `cb`): `void`

独立信令 呼叫接口

**`note`** 用于用户新开一个频道并邀请对方加入频道，如果返回码不是200、10201、10202时，sdk会主动关闭频道，标记接口调用失败
该接口为组合接口，等同于用户先创建频道，成功后加入频道并邀请对方

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10405:频道已存在
10201:对方云信不在线，如果打开存离线开关，可认为发送成功，对方可收到离线消息
10202:对方推送亦不可达，如果打开存离线开关，可认为发送成功，对方可收到离线消息
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingCallParam`](../wiki/def.signaling_def.SignalingCallParam) | 呼叫的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingCallResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:166](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L166)

___

### cancelInvite

▸ **cancelInvite**(`param`, `cb`): `void`

独立信令 取消邀请接口

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10408:邀请不存在或已过期
10409:邀请已经拒绝
10410:邀请已经接受了
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingCancelInviteParam`](../wiki/def.signaling_def.SignalingCancelInviteParam) | 取消邀请的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingCancelInviteResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:208](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L208)

___

### control

▸ **control**(`param`, `cb`): `void`

独立信令 用户自定义控制指令接口

**`note`** 该接口用于在频道中透传一些自定义指令，协助频道管理。该接口允许非频道内成员调用，但接收者必须是频道内成员或创建者

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10406:不在频道内
10201:对方不在线
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingControlParam`](../wiki/def.signaling_def.SignalingControlParam) | 控制通知的传入参数，接收方to_填空为群发，只支持在线通知 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingControlResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:271](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L271)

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

### initEventHandler

▸ **initEventHandler**(): `void`

#### Returns

`void`

#### Defined in

[ts/api/signaling.ts:13](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L13)

___

### invite

▸ **invite**(`param`, `cb`): `void`

独立信令 邀请接口

**`note`** 该接口用于邀请对方加入频道，邀请者必须是创建者或者是频道中成员。
如果需要对离线成员邀请，可以打开离线邀请开关并填写推送信息。被邀请者在线后通过离线通知接收到该邀请，并通过频道信息中的invalid_字段判断频道的有效性，也可以对所有离线消息处理后判断该邀请是否被取消。

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10406:不在频道内（自己）
10407:已经在频道内（对方）
10419:频道人数超限
10201:对方云信不在线，如果打开存离线开关，可认为发送成功，对方可收到离线消息;
10202:对方推送亦不可达，如果打开存离线开关，可认为发送成功，对方可收到离线消息;
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingInviteParam`](../wiki/def.signaling_def.SignalingInviteParam) | 邀请的传入参数，其中邀请标识由用户生成，在取消邀请和邀请通知及接受拒绝时做对应 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingInviteResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:189](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L189)

___

### join

▸ **join**(`param`, `cb`): `void`

独立信令 加入频道接口

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10407:已经在频道内
10417:uid冲突
10419:频道人数超限
10420:已经在频道内（自己的其他端）
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingJoinParam`](../wiki/def.signaling_def.SignalingJoinParam) | 加入频道的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingJoinResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:113](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L113)

___

### leave

▸ **leave**(`param`, `cb`): `void`

独立信令 离开频道接口

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10406:不在频道内
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingLeaveParam`](../wiki/def.signaling_def.SignalingLeaveParam) | 离开频道的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingLeaveResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:130](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L130)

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

▸ **off**(`eventName`, `listener`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.off

#### Defined in

node_modules/@types/node/events.d.ts:444

___

### on

▸ **on**(`eventName`, `listener`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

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

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:330

___

### once

▸ **once**(`eventName`, `listener`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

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

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:359

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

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

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.prependListener

#### Defined in

node_modules/@types/node/events.d.ts:579

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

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

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.prependOnceListener

#### Defined in

node_modules/@types/node/events.d.ts:595

___

### queryChannelInfo

▸ **queryChannelInfo**(`param`, `cb`): `void`

独立信令 查询频道接口

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingQueryChannelInfoParam`](../wiki/def.signaling_def.SignalingQueryChannelInfoParam) | 查询频道的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingQueryChannelInfoResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:146](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L146)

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

### reject

▸ **reject**(`param`, `cb`): `void`

独立信令 拒绝邀请接口

**`note`** 拒绝邀请后用户也可以通过加入频道接口加入频道，接口的使用由用户的业务决定

**`note`**
<pre>
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10408:邀请不存在或已过期
10409:邀请已经拒绝
10410:邀请已经接受了
10201:对方不在线
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingRejectParam`](../wiki/def.signaling_def.SignalingRejectParam) | 拒绝邀请的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingRejectResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:229](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L229)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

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

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.removeAllListeners

#### Defined in

node_modules/@types/node/events.d.ts:455

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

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

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.removeListener

#### Defined in

node_modules/@types/node/events.d.ts:439

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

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

[`NIMSignaling`](../wiki/api.signaling.NIMSignaling)

#### Inherited from

ev.EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### signalingClose

▸ **signalingClose**(`param`, `cb`): `void`

独立信令 关闭销毁频道

**`note`**
<pre>
整个通话结束，如果只单人退出请调用Leave接口。
该接口可以由创建者和频道内所有成员调用，无权限限制。
调用该接口成功后，其他所有频道内的成员都回收到频道结束的通知，被动离开频道。此时其他成员不需要调用离开接口，也不会收到别人的离开通知。
200:成功
0:接口服务异常
408:超时
10404:频道不存在
10406:不在频道内
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingCloseParam`](../wiki/def.signaling_def.SignalingCloseParam) | 创建频道的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingCloseResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:93](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L93)

___

### signalingCreate

▸ **signalingCreate**(`param`, `cb`): `void`

独立信令 创建频道

**`note`**
<pre>
该接口用户创建频道，同一时刻频道名互斥，不能重复创建。但如果频道名缺省，服务器会自动分配频道id。
对于频道在创建后如果没人加入，有效期2小时，当有成员加入后会自动延续频道有效期。当主动关闭频道或者最后一个成员退出后2小时后频道销毁。
200:成功
0:接口服务异常
408:超时
10405:频道已存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`SignalingCreateParam`](../wiki/def.signaling_def.SignalingCreateParam) | 创建频道的传入参数 |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) | 结果回调见nim_signaling_helper.h，返回SignalingCreateResParam |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/signaling.ts:73](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling.ts#L73)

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
