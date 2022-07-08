# Class: NIMSession

[nim/session](../wiki/nim.session).NIMSession

## Hierarchy

- `EventEmitter`

  ↳ **`NIMSession`**

## Table of contents

### Methods

- [once](../wiki/nim.session.NIMSession#once)
- [on](../wiki/nim.session.NIMSession#on)
- [listenerCount](../wiki/nim.session.NIMSession#listenercount)
- [getEventListeners](../wiki/nim.session.NIMSession#geteventlisteners)
- [addListener](../wiki/nim.session.NIMSession#addlistener)
- [removeListener](../wiki/nim.session.NIMSession#removelistener)
- [off](../wiki/nim.session.NIMSession#off)
- [removeAllListeners](../wiki/nim.session.NIMSession#removealllisteners)
- [setMaxListeners](../wiki/nim.session.NIMSession#setmaxlisteners)
- [getMaxListeners](../wiki/nim.session.NIMSession#getmaxlisteners)
- [listeners](../wiki/nim.session.NIMSession#listeners)
- [rawListeners](../wiki/nim.session.NIMSession#rawlisteners)
- [emit](../wiki/nim.session.NIMSession#emit)
- [listenerCount](../wiki/nim.session.NIMSession#listenercount-1)
- [prependListener](../wiki/nim.session.NIMSession#prependlistener)
- [prependOnceListener](../wiki/nim.session.NIMSession#prependoncelistener)
- [eventNames](../wiki/nim.session.NIMSession#eventnames)
- [on](../wiki/nim.session.NIMSession#on-1)
- [once](../wiki/nim.session.NIMSession#once-1)
- [initEventHandlers](../wiki/nim.session.NIMSession#initeventhandlers)
- [queryStickTopSessionList](../wiki/nim.session.NIMSession#querysticktopsessionlist)
- [setToStickTopSession](../wiki/nim.session.NIMSession#settosticktopsession)
- [updateToStickTopSession](../wiki/nim.session.NIMSession#updatetosticktopsession)
- [cancelToStickTopSession](../wiki/nim.session.NIMSession#canceltosticktopsession)
- [queryLastFewSessionAsync](../wiki/nim.session.NIMSession#querylastfewsessionasync)
- [queryAllRecentSessionAsync](../wiki/nim.session.NIMSession#queryallrecentsessionasync)
- [deleteRecentSession](../wiki/nim.session.NIMSession#deleterecentsession)
- [deleteAllRecentSession](../wiki/nim.session.NIMSession#deleteallrecentsession)
- [deleteSessionRoamingMessage](../wiki/nim.session.NIMSession#deletesessionroamingmessage)
- [setUnreadCountZeroAsync](../wiki/nim.session.NIMSession#setunreadcountzeroasync)
- [setMultiUnreadCountZeroAsync](../wiki/nim.session.NIMSession#setmultiunreadcountzeroasync)
- [setSessionTop](../wiki/nim.session.NIMSession#setsessiontop)
- [setSessionExtendData](../wiki/nim.session.NIMSession#setsessionextenddata)
- [setAllUnreadCountZeroAsync](../wiki/nim.session.NIMSession#setallunreadcountzeroasync)
- [querySessionDataById](../wiki/nim.session.NIMSession#querysessiondatabyid)
- [queryHasmoreRoammsg](../wiki/nim.session.NIMSession#queryhasmoreroammsg)
- [queryAllHasmoreRoammsg](../wiki/nim.session.NIMSession#queryallhasmoreroammsg)
- [updateHasmoreRoammsg](../wiki/nim.session.NIMSession#updatehasmoreroammsg)
- [deleteHasmoreRoammsg](../wiki/nim.session.NIMSession#deletehasmoreroammsg)

### Properties

- [errorMonitor](../wiki/nim.session.NIMSession#errormonitor)
- [captureRejectionSymbol](../wiki/nim.session.NIMSession#capturerejectionsymbol)
- [captureRejections](../wiki/nim.session.NIMSession#capturerejections)
- [defaultMaxListeners](../wiki/nim.session.NIMSession#defaultmaxlisteners)
- [session](../wiki/nim.session.NIMSession#session)

### Constructors

- [constructor](../wiki/nim.session.NIMSession#constructor)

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

▸ **addListener**(`eventName`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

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

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### off

▸ **off**(`eventName`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

Alias for `emitter.removeListener()`.

**`Since`**

v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMSession`](../wiki/nim.session.NIMSession)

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

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMSession`](../wiki/nim.session.NIMSession)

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

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/nim.session.NIMSession#defaultmaxlisteners).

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

▸ **prependListener**(`eventName`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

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

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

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

[`NIMSession`](../wiki/nim.session.NIMSession)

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

▸ **on**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"change"`` |
| `listener` | (`rescode`: `number`, `result`: [`SessionData`](../wiki/nim_def.session_def.SessionData), `count`: `number`) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

▸ **on**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"stickTop"`` |
| `listener` | (`result`: `string`) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

▸ **on**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"cancelStickTop"`` |
| `listener` | (`session_id`: `string`, `session_type`: [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

▸ **on**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"updateStickTop"`` |
| `listener` | (`result`: `string`) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### once

▸ **once**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"change"`` |
| `listener` | (`rescode`: `number`, `result`: [`SessionData`](../wiki/nim_def.session_def.SessionData), `count`: `number`) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

▸ **once**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"stickTop"`` |
| `listener` | (`result`: `string`) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

▸ **once**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"cancelStickTop"`` |
| `listener` | (`session_id`: `string`, `session_type`: [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType)) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

▸ **once**(`event`, `listener`): [`NIMSession`](../wiki/nim.session.NIMSession)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"updateStickTop"`` |
| `listener` | (`result`: `string`) => `void` |

#### Returns

[`NIMSession`](../wiki/nim.session.NIMSession)

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

___

### queryStickTopSessionList

▸ **queryStickTopSessionList**(`cb`): `void`

查询置顶会话列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`QueryStickTopSessionListCallback`](../wiki/nim_def.session_def#querysticktopsessionlistcallback) | 置顶会话列表查询结果的回调函数 |

#### Returns

`void`

void 无返回值

___

### setToStickTopSession

▸ **setToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

设置置顶会话

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `ext` | `string` | 扩展字段 |
| `cb` | [`SetToStickTopSessionCallback`](../wiki/nim_def.session_def#settosticktopsessioncallback) | 置顶会话设置结果的回调函数 |

#### Returns

`void`

void 无返回值

___

### updateToStickTopSession

▸ **updateToStickTopSession**(`session_id`, `to_type`, `ext`, `cb`): `void`

更新置顶会话列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `ext` | `string` | 扩展字段 |
| `cb` | [`UpdateStickTopSessionCallback`](../wiki/nim_def.session_def#updatesticktopsessioncallback) | 更新置顶会话设置结果的回调函数 |

#### Returns

`void`

void 无返回值

___

### cancelToStickTopSession

▸ **cancelToStickTopSession**(`session_id`, `to_type`, `cb`): `void`

取消置顶会话列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `cb` | [`CancelToStickTopSessionCallback`](../wiki/nim_def.session_def#canceltosticktopsessioncallback) | 取消置顶会话设置结果的回调函数 |

#### Returns

`void`

void 无返回值

___

### queryLastFewSessionAsync

▸ **queryLastFewSessionAsync**(`limit`, `cb`, `jsonExtension`): `void`

查询指定数量的最后会话数据

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `limit` | `number` | 要返回的最大数量 |
| `cb` | [`QuerySessionListCallback`](../wiki/nim_def.session_def#querysessionlistcallback) | 查询会话列表的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### queryAllRecentSessionAsync

▸ **queryAllRecentSessionAsync**(`msg_excluded_type_list`, `cb`, `jsonExtension`): `void`

查询会话列表,可指定最后一条会话消息要排除掉的类型(列表)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg_excluded_type_list` | [`NIMMessageType`](../wiki/nim_def.msglog_def.NIMMessageType)[] | 最后一条会话消息要排除掉的类型(列表),如果不排除任何消息,传入空列表 |
| `cb` | [`QuerySessionListCallback`](../wiki/nim_def.session_def#querysessionlistcallback) | 查询会话列表的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### deleteRecentSession

▸ **deleteRecentSession**(`type`, `id`, `cb`, `delete_roaming`): `void`

删除最近联系人

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `cb` | [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `delete_roaming` | `boolean` | 是否同时删除漫游消息 |

#### Returns

`void`

boolean 检查参数如果不符合要求则返回失败

___

### deleteAllRecentSession

▸ **deleteAllRecentSession**(`cb`, `jsonExtension`): `void`

删除全部最近联系人

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### deleteSessionRoamingMessage

▸ **deleteSessionRoamingMessage**(`to_type`, `session_id`, `cb`, `ext`): `boolean`

删除某会话的漫游消息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `to_type` | `number` | 会话类型，双人0，群组1 (nim_msglog_def.h) |
| `session_id` | `string` | - |
| `cb` | [`DeleteSessionRoamingMessageCallback`](../wiki/nim_def.session_def#deletesessionroamingmessagecallback) | 删除结果 回调回调函数 |
| `ext` | `string` | - |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### setUnreadCountZeroAsync

▸ **setUnreadCountZeroAsync**(`type`, `id`, `cb`, `jsonExtension`): `boolean`

最近联系人项未读数清零

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `cb` | [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### setMultiUnreadCountZeroAsync

▸ **setMultiUnreadCountZeroAsync**(`is_super_team`, `zero_list`, `cb`): `boolean`

最近联系人项未读数清零

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `is_super_team` | `boolean` | 会话列表中的会话是否是超大群会话 |
| `zero_list` | [`MultiUnreadCountZeroInfo`](../wiki/nim_def.session_def.MultiUnreadCountZeroInfo)[] | 清零的会话信息列表。 |
| `cb` | [`SetMultiUnreadCountZeroAsyncCallback`](../wiki/nim_def.session_def#setmultiunreadcountzeroasynccallback) | 最近会话列表项变更的回调函数 |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### setSessionTop

▸ **setSessionTop**(`type`, `id`, `top`, `cb`, `jsonExtension`): `boolean`

设置会话项是否置顶(置顶属性只保存在本地)

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `top` | `boolean` | true - 置顶 false - 取消置顶 |
| `cb` | [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### setSessionExtendData

▸ **setSessionExtendData**(`type`, `id`, `data`, `cb`, `jsonExtension`): `boolean`

设置会话项扩展数据(扩展数据只保存在本地)

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `data` | `string` | 扩展数据,建议使用灵活可扩展的数据结构,例如Json |
| `cb` | [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### setAllUnreadCountZeroAsync

▸ **setAllUnreadCountZeroAsync**(`cb`, `jsonExtension`): `boolean`

最近联系人项全部未读数清零

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`SessionChangeCallback`](../wiki/nim_def.session_def#sessionchangecallback) | 最近会话列表项变更的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### querySessionDataById

▸ **querySessionDataById**(`type`, `id`, `cb`, `jsonExtension`): `void`

根据给定的id查询相应会话的信息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | - |
| `id` | `string` | 对方的account id或者群组tid。 |
| `cb` | [`QuerySessionDataCallback`](../wiki/nim_def.session_def#querysessiondatacallback) | 会话信息查询结果的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### queryHasmoreRoammsg

▸ **queryHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

查询会话是漫游消息未拉取信息

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | `number` | 会话类型 |
| `cb` | [`QueryHasmoreRoammsgCallback`](../wiki/nim_def.session_def#queryhasmoreroammsgcallback) | 查询会话是漫游消息未拉取信息回调函数 |

#### Returns

`void`

void 无返回值

___

### queryAllHasmoreRoammsg

▸ **queryAllHasmoreRoammsg**(`cb`): `void`

查询所有漫游消息未拉取完全的会话

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`QueryAllHasmoreRoammsgCallback`](../wiki/nim_def.session_def#queryallhasmoreroammsgcallback) | 结果回调 |

#### Returns

`void`

void 无返回值

___

### updateHasmoreRoammsg

▸ **updateHasmoreRoammsg**(`msg`, `cb`): `void`

更新会话是漫游消息未拉取信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) | 对应的消息内容 |
| `cb` | [`UpdateHasmoreRoammsgCallback`](../wiki/nim_def.session_def#updatehasmoreroammsgcallback) | 结果回调 |

#### Returns

`void`

void 无返回值

___

### deleteHasmoreRoammsg

▸ **deleteHasmoreRoammsg**(`session_id`, `to_type`, `cb`): `void`

删除会话是漫游消息未拉取信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session_id` | `string` | 会话id |
| `to_type` | [`NIMSessionType`](../wiki/nim_def.session_def.NIMSessionType) | 会话类型 |
| `cb` | [`DeleteHasmoreRoammsgCallback`](../wiki/nim_def.session_def#deletehasmoreroammsgcallback) | 结果回调 |

#### Returns

`void`

void 无返回值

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

### session

• **session**: [`NIMSessionAPI`](../wiki/nim_def.session_def.NIMSessionAPI)

#### Defined in

[ts/nim/session.ts:40](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim/session.ts#L40)

## Constructors

### constructor

• **new NIMSession**()
