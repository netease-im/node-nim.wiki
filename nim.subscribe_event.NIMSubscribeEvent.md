# Class: NIMSubscribeEvent

[nim/subscribe_event](../wiki/nim.subscribe_event).NIMSubscribeEvent

## Hierarchy

- `EventEmitter`

  ↳ **`NIMSubscribeEvent`**

## Table of contents

### Methods

- [once](../wiki/nim.subscribe_event.NIMSubscribeEvent#once)
- [on](../wiki/nim.subscribe_event.NIMSubscribeEvent#on)
- [listenerCount](../wiki/nim.subscribe_event.NIMSubscribeEvent#listenercount)
- [getEventListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#geteventlisteners)
- [addListener](../wiki/nim.subscribe_event.NIMSubscribeEvent#addlistener)
- [removeListener](../wiki/nim.subscribe_event.NIMSubscribeEvent#removelistener)
- [off](../wiki/nim.subscribe_event.NIMSubscribeEvent#off)
- [removeAllListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#removealllisteners)
- [setMaxListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#setmaxlisteners)
- [getMaxListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#getmaxlisteners)
- [listeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#listeners)
- [rawListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#rawlisteners)
- [emit](../wiki/nim.subscribe_event.NIMSubscribeEvent#emit)
- [listenerCount](../wiki/nim.subscribe_event.NIMSubscribeEvent#listenercount-1)
- [prependListener](../wiki/nim.subscribe_event.NIMSubscribeEvent#prependlistener)
- [prependOnceListener](../wiki/nim.subscribe_event.NIMSubscribeEvent#prependoncelistener)
- [eventNames](../wiki/nim.subscribe_event.NIMSubscribeEvent#eventnames)
- [on](../wiki/nim.subscribe_event.NIMSubscribeEvent#on-1)
- [once](../wiki/nim.subscribe_event.NIMSubscribeEvent#once-1)
- [initEventHandlers](../wiki/nim.subscribe_event.NIMSubscribeEvent#initeventhandlers)
- [publish](../wiki/nim.subscribe_event.NIMSubscribeEvent#publish)
- [subscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#subscribe)
- [unSubscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#unsubscribe)
- [batchUnSubscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#batchunsubscribe)
- [querySubscribe](../wiki/nim.subscribe_event.NIMSubscribeEvent#querysubscribe)

### Properties

- [errorMonitor](../wiki/nim.subscribe_event.NIMSubscribeEvent#errormonitor)
- [captureRejectionSymbol](../wiki/nim.subscribe_event.NIMSubscribeEvent#capturerejectionsymbol)
- [captureRejections](../wiki/nim.subscribe_event.NIMSubscribeEvent#capturerejections)
- [defaultMaxListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#defaultmaxlisteners)
- [subscribeEvent](../wiki/nim.subscribe_event.NIMSubscribeEvent#subscribeevent)

### Constructors

- [constructor](../wiki/nim.subscribe_event.NIMSubscribeEvent#constructor)

## Methods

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

**`Since`**

v11.13.0, v10.16.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `NodeEventTarget` |
| `eventName` | `string` \| `symbol` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

▸ `Static` **once**(`emitter`, `eventName`, `options?`): `Promise`<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `DOMEventTarget` |
| `eventName` | `string` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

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

**`Since`**

v13.6.0, v12.16.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | - |
| `eventName` | `string` | The name of the event being listened for |
| `options?` | `StaticEventEmitterOptions` | - |

#### Returns

`AsyncIterableIterator`<`any`\>

that iterates `eventName` events emitted by the `emitter`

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

**`Since`**

v0.9.12

**`Deprecated`**

Since v3.2.0 - Use `listenerCount` instead.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | `EventEmitter` | The emitter to query |
| `eventName` | `string` \| `symbol` | The event name |

#### Returns

`number`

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

**`Since`**

v15.2.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `EventEmitter` \| `DOMEventTarget` |
| `name` | `string` \| `symbol` |

#### Returns

`Function`[]

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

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

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### off

▸ **off**(`eventName`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Alias for `emitter.removeListener()`.

**`Since`**

v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Removes all listeners, or those of the specified `eventName`.

It is bad practice to remove listeners added elsewhere in the code,
particularly when the `EventEmitter` instance was created by some other
component or module (e.g. sockets or file streams).

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `string` \| `symbol` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

By default `EventEmitter`s will print a warning if more than `10` listeners are
added for a particular event. This is a useful default that helps finding
memory leaks. The `emitter.setMaxListeners()` method allows the limit to be
modified for this specific `EventEmitter` instance. The value can be set to`Infinity` (or `0`) to indicate an unlimited number of listeners.

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`Since`**

v0.3.5

#### Parameters

| Name | Type |
| :------ | :------ |
| `n` | `number` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/nim.subscribe_event.NIMSubscribeEvent#defaultmaxlisteners).

**`Since`**

v1.0.0

#### Returns

`number`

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

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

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

**`Since`**

v9.4.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |

#### Returns

`Function`[]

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

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `...args` | `any`[] |

#### Returns

`boolean`

___

### listenerCount

▸ **listenerCount**(`eventName`): `number`

Returns the number of listeners listening to the event named `eventName`.

**`Since`**

v3.2.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event being listened for |

#### Returns

`number`

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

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

**`Since`**

v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

Adds a **one-time**`listener` function for the event named `eventName` to the_beginning_ of the listeners array. The next time `eventName` is triggered, this
listener is removed, and then invoked.

```js
server.prependOnceListener('connection', (stream) => {
  console.log('Ah, we have our first user!');
});
```

Returns a reference to the `EventEmitter`, so that calls can be chained.

**`Since`**

v6.0.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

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

**`Since`**

v6.0.0

#### Returns

(`string` \| `symbol`)[]

___

### on

▸ **on**(`event`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"push"`` |
| `listener` | (`rescode`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)) => `void` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

▸ **on**(`event`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"batchPush"`` |
| `listener` | (`rescode`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)[]) => `void` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### once

▸ **once**(`event`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"push"`` |
| `listener` | (`rescode`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)) => `void` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

▸ **once**(`event`, `listener`): [`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"batchPush"`` |
| `listener` | (`rescode`: `number`, `result`: [`EventData`](../wiki/nim_def.subscribe_event_def.EventData)[]) => `void` |

#### Returns

[`NIMSubscribeEvent`](../wiki/nim.subscribe_event.NIMSubscribeEvent)

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

___

### publish

▸ **publish**(`data`, `cb`, `jsonExtension`): `boolean`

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
| `cb` | [`PublishEventCallback`](../wiki/nim_def.subscribe_event_def#publisheventcallback) | 发布事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### subscribe

▸ **subscribe**(`eventType`, `ttl`, `syncType`, `accids`, `cb`, `jsonExtension`): `boolean`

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
| `cb` | [`SubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#subscribeeventcallback) | 订阅事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### unSubscribe

▸ **unSubscribe**(`eventType`, `accids`, `cb`, `jsonExtension`): `boolean`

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
| `cb` | [`UnSubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#unsubscribeeventcallback) | 取消订阅事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### batchUnSubscribe

▸ **batchUnSubscribe**(`eventType`, `cb`, `jsonExtension`): `boolean`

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
| `cb` | [`BatchUnSubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#batchunsubscribeeventcallback) | 取消订阅事件回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### querySubscribe

▸ **querySubscribe**(`eventType`, `accids`, `cb`, `jsonExtension`): `void`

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
| `cb` | [`QuerySubscribeEventCallback`](../wiki/nim_def.subscribe_event_def#querysubscribeeventcallback) | 查询订阅关系回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

boolean 检查参数如果不符合要求则返回失败

## Properties

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/chatroom.chatroom.ChatRoomModule#errormonitor)

This symbol shall be used to install a listener for only monitoring `'error'`
events. Listeners installed using this symbol are called before the regular
`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an
`'error'` event is emitted, therefore the process will still crash if no
regular `'error'` listener is installed.

#### Defined in

node_modules/@types/node/events.d.ts:272

___

### captureRejectionSymbol

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/chatroom.chatroom.ChatRoomModule#capturerejectionsymbol)

#### Defined in

node_modules/@types/node/events.d.ts:273

___

### captureRejections

▪ `Static` **captureRejections**: `boolean`

Sets or gets the default captureRejection value for all emitters.

#### Defined in

node_modules/@types/node/events.d.ts:278

___

### defaultMaxListeners

▪ `Static` **defaultMaxListeners**: `number`

#### Defined in

node_modules/@types/node/events.d.ts:279

___

### subscribeEvent

• **subscribeEvent**: [`NIMSubscribeEventAPI`](../wiki/nim_def.subscribe_event_def.NIMSubscribeEventAPI)

#### Defined in

[ts/nim/subscribe_event.ts:27](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim/subscribe_event.ts#L27)

## Constructors

### constructor

• **new NIMSubscribeEvent**()
