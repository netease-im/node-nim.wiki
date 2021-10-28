# Class: NIMTalkEx

[api/talkex](../wiki/api.talkex).NIMTalkEx

## Hierarchy

- `EventEmitter`

  ↳ **`NIMTalkEx`**

## Table of contents

### Constructors

- [constructor](../wiki/api.talkex.NIMTalkEx#constructor)

### Properties

- [talkex](../wiki/api.talkex.NIMTalkEx#talkex)
- [captureRejectionSymbol](../wiki/api.talkex.NIMTalkEx#capturerejectionsymbol)
- [captureRejections](../wiki/api.talkex.NIMTalkEx#capturerejections)
- [defaultMaxListeners](../wiki/api.talkex.NIMTalkEx#defaultmaxlisteners)
- [errorMonitor](../wiki/api.talkex.NIMTalkEx#errormonitor)

### Methods

- [addCollect](../wiki/api.talkex.NIMTalkEx#addcollect)
- [addListener](../wiki/api.talkex.NIMTalkEx#addlistener)
- [addPinMessage](../wiki/api.talkex.NIMTalkEx#addpinmessage)
- [addQuickComment](../wiki/api.talkex.NIMTalkEx#addquickcomment)
- [emit](../wiki/api.talkex.NIMTalkEx#emit)
- [eventNames](../wiki/api.talkex.NIMTalkEx#eventnames)
- [getMaxListeners](../wiki/api.talkex.NIMTalkEx#getmaxlisteners)
- [initEventHandler](../wiki/api.talkex.NIMTalkEx#initeventhandler)
- [listenerCount](../wiki/api.talkex.NIMTalkEx#listenercount)
- [listeners](../wiki/api.talkex.NIMTalkEx#listeners)
- [off](../wiki/api.talkex.NIMTalkEx#off)
- [on](../wiki/api.talkex.NIMTalkEx#on)
- [once](../wiki/api.talkex.NIMTalkEx#once)
- [prependListener](../wiki/api.talkex.NIMTalkEx#prependlistener)
- [prependOnceListener](../wiki/api.talkex.NIMTalkEx#prependoncelistener)
- [queryAllPinMessage](../wiki/api.talkex.NIMTalkEx#queryallpinmessage)
- [queryCollectList](../wiki/api.talkex.NIMTalkEx#querycollectlist)
- [queryQuickCommentList](../wiki/api.talkex.NIMTalkEx#queryquickcommentlist)
- [rawListeners](../wiki/api.talkex.NIMTalkEx#rawlisteners)
- [removeAllListeners](../wiki/api.talkex.NIMTalkEx#removealllisteners)
- [removeCollects](../wiki/api.talkex.NIMTalkEx#removecollects)
- [removeListener](../wiki/api.talkex.NIMTalkEx#removelistener)
- [removeQuickComment](../wiki/api.talkex.NIMTalkEx#removequickcomment)
- [setMaxListeners](../wiki/api.talkex.NIMTalkEx#setmaxlisteners)
- [unPinMessage](../wiki/api.talkex.NIMTalkEx#unpinmessage)
- [updateCollectExt](../wiki/api.talkex.NIMTalkEx#updatecollectext)
- [updatePinMessage](../wiki/api.talkex.NIMTalkEx#updatepinmessage)
- [getEventListeners](../wiki/api.talkex.NIMTalkEx#geteventlisteners)
- [listenerCount](../wiki/api.talkex.NIMTalkEx#listenercount)
- [on](../wiki/api.talkex.NIMTalkEx#on)
- [once](../wiki/api.talkex.NIMTalkEx#once)

## Constructors

### constructor

• **new NIMTalkEx**()

#### Overrides

ev.EventEmitter.constructor

#### Defined in

[ts/api/talkex.ts:9](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L9)

## Properties

### talkex

• **talkex**: [`NIMTalkExAPI`](../wiki/def.talkex_def.NIMTalkExAPI)

#### Defined in

[ts/api/talkex.ts:8](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L8)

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

### addCollect

▸ **addCollect**(`collect_info`, `cb`): `void`

添加收藏

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/def.talkex_def.CollectInfo) | 收藏内容 |
| `cb` | [`AddCollectCallback`](../wiki/def.talkex_def.AddCollectCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:63](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L63)

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.addListener

#### Defined in

node_modules/@types/node/events.d.ts:299

___

### addPinMessage

▸ **addPinMessage**(`msg`, `info`, `cb`): `void`

Pin某条消息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 要Pin的消息 |
| `info` | [`PinMessageInfo`](../wiki/def.talkex_def.PinMessageInfo) | - |
| `cb` | [`PinMessageCallback`](../wiki/def.talkex_def.PinMessageCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:131](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L131)

___

### addQuickComment

▸ **addQuickComment**(`msg`, `info`, `cb`): `void`

添加快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 被回复的消息 |
| `info` | [`QuickCommentInfo`](../wiki/def.talkex_def.QuickCommentInfo) | 回复的内容及设置 |
| `cb` | [`AddQuickCommentCallback`](../wiki/def.talkex_def.AddQuickCommentCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:101](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L101)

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

[ts/api/talkex.ts:15](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L15)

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

▸ **off**(`eventName`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.off

#### Defined in

node_modules/@types/node/events.d.ts:444

___

### on

▸ **on**(`eventName`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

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

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:330

___

### once

▸ **once**(`eventName`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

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

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:359

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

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

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.prependListener

#### Defined in

node_modules/@types/node/events.d.ts:579

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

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

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.prependOnceListener

#### Defined in

node_modules/@types/node/events.d.ts:595

___

### queryAllPinMessage

▸ **queryAllPinMessage**(`session`, `to_type`, `cb`): `void`

查询会话的所有 Pin Message

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session` | `string` | 会话ID |
| `to_type` | `number` | 会话类型 |
| `cb` | [`QueryPinMessageCallback`](../wiki/def.talkex_def.QueryPinMessageCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:159](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L159)

___

### queryCollectList

▸ **queryCollectList**(`query_collect_list_param`, `cb`): `void`

分页查询收藏列表

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/def.talkex_def.QueryCollectsParm) | 查询参数 |
| `cb` | [`QueryCollectsCallback`](../wiki/def.talkex_def.QueryCollectsCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:91](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L91)

___

### queryQuickCommentList

▸ **queryQuickCommentList**(`query_param`, `cb`): `void`

查询快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query_param` | [`QueryQuickCommentsParam`](../wiki/def.talkex_def.QueryQuickCommentsParam) | 查询参数，一次最多只能查询20条消息的快捷回复 |
| `cb` | [`QueryQuickCommentCallback`](../wiki/def.talkex_def.QueryQuickCommentCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:120](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L120)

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

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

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

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.removeAllListeners

#### Defined in

node_modules/@types/node/events.d.ts:455

___

### removeCollects

▸ **removeCollects**(`collect_list`, `cb`): `void`

批量删除收藏

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_list` | [`RemoveCollectsParm`](../wiki/def.talkex_def.RemoveCollectsParm) | 要删除的收藏列表 |
| `cb` | [`RemoveCollectsCallback`](../wiki/def.talkex_def.RemoveCollectsCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:72](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L72)

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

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

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.removeListener

#### Defined in

node_modules/@types/node/events.d.ts:439

___

### removeQuickComment

▸ **removeQuickComment**(`msg`, `param`, `cb`): `void`

删除快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) | 被删除的消息 |
| `param` | [`RemoveQuickCommentParam`](../wiki/def.talkex_def.RemoveQuickCommentParam) | 删除设置 |
| `cb` | [`RemoveQuickCommentCallback`](../wiki/def.talkex_def.RemoveQuickCommentCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:111](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L111)

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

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

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Inherited from

ev.EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### unPinMessage

▸ **unPinMessage**(`modify_param`, `cb`): `void`

取消Pin某条消息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) | UnPin Message 参数 |
| `cb` | [`UnPinMessageCallback`](../wiki/def.talkex_def.UnPinMessageCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:140](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L140)

___

### updateCollectExt

▸ **updateCollectExt**(`collect_match_param`, `ext`, `cb`): `void`

更新收藏扩展字段

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_match_param` | [`MatchCollectParm`](../wiki/def.talkex_def.MatchCollectParm) | 根据收藏的id 与 create time去匹配收藏内容 |
| `ext` | `string` | 收藏的扩展字段内容 |
| `cb` | [`UpdateCollectCallback`](../wiki/def.talkex_def.UpdateCollectCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:82](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L82)

___

### updatePinMessage

▸ **updatePinMessage**(`modify_param`, `cb`): `void`

更新 Pin Message ext字段

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) | 更新 Pin Message 参数 |
| `cb` | [`UpdatePinMessageCallback`](../wiki/def.talkex_def.UpdatePinMessageCallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:149](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talkex.ts#L149)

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
