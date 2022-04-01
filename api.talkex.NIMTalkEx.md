# Class: NIMTalkEx

[api/talkex](../wiki/api.talkex).NIMTalkEx

## Hierarchy

- `EventEmitter`

  ↳ **`NIMTalkEx`**

## Table of contents

### Methods

- [once](../wiki/api.talkex.NIMTalkEx#once)
- [on](../wiki/api.talkex.NIMTalkEx#on)
- [listenerCount](../wiki/api.talkex.NIMTalkEx#listenercount)
- [getEventListeners](../wiki/api.talkex.NIMTalkEx#geteventlisteners)
- [addListener](../wiki/api.talkex.NIMTalkEx#addlistener)
- [removeListener](../wiki/api.talkex.NIMTalkEx#removelistener)
- [off](../wiki/api.talkex.NIMTalkEx#off)
- [removeAllListeners](../wiki/api.talkex.NIMTalkEx#removealllisteners)
- [setMaxListeners](../wiki/api.talkex.NIMTalkEx#setmaxlisteners)
- [getMaxListeners](../wiki/api.talkex.NIMTalkEx#getmaxlisteners)
- [listeners](../wiki/api.talkex.NIMTalkEx#listeners)
- [rawListeners](../wiki/api.talkex.NIMTalkEx#rawlisteners)
- [emit](../wiki/api.talkex.NIMTalkEx#emit)
- [listenerCount](../wiki/api.talkex.NIMTalkEx#listenercount)
- [prependListener](../wiki/api.talkex.NIMTalkEx#prependlistener)
- [prependOnceListener](../wiki/api.talkex.NIMTalkEx#prependoncelistener)
- [eventNames](../wiki/api.talkex.NIMTalkEx#eventnames)
- [on](../wiki/api.talkex.NIMTalkEx#on)
- [once](../wiki/api.talkex.NIMTalkEx#once)
- [initEventHandlers](../wiki/api.talkex.NIMTalkEx#initeventhandlers)
- [addCollect](../wiki/api.talkex.NIMTalkEx#addcollect)
- [removeCollects](../wiki/api.talkex.NIMTalkEx#removecollects)
- [updateCollectExt](../wiki/api.talkex.NIMTalkEx#updatecollectext)
- [queryCollectList](../wiki/api.talkex.NIMTalkEx#querycollectlist)
- [addQuickComment](../wiki/api.talkex.NIMTalkEx#addquickcomment)
- [removeQuickComment](../wiki/api.talkex.NIMTalkEx#removequickcomment)
- [queryQuickCommentList](../wiki/api.talkex.NIMTalkEx#queryquickcommentlist)
- [addPinMessage](../wiki/api.talkex.NIMTalkEx#addpinmessage)
- [unPinMessage](../wiki/api.talkex.NIMTalkEx#unpinmessage)
- [updatePinMessage](../wiki/api.talkex.NIMTalkEx#updatepinmessage)
- [queryAllPinMessage](../wiki/api.talkex.NIMTalkEx#queryallpinmessage)

### Properties

- [errorMonitor](../wiki/api.talkex.NIMTalkEx#errormonitor)
- [captureRejectionSymbol](../wiki/api.talkex.NIMTalkEx#capturerejectionsymbol)
- [captureRejections](../wiki/api.talkex.NIMTalkEx#capturerejections)
- [defaultMaxListeners](../wiki/api.talkex.NIMTalkEx#defaultmaxlisteners)
- [talkex](../wiki/api.talkex.NIMTalkEx#talkex)

### Constructors

- [constructor](../wiki/api.talkex.NIMTalkEx#constructor)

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

**`since`** v11.13.0, v10.16.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `emitter` | `NodeEventTarget` |
| `eventName` | `string` \| `symbol` |
| `options?` | `StaticEventEmitterOptions` |

#### Returns

`Promise`<`any`[]\>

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

#### Defined in

node_modules/@types/node/events.d.ts:158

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

#### Defined in

node_modules/@types/node/events.d.ts:217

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

#### Defined in

node_modules/@types/node/events.d.ts:234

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

#### Defined in

node_modules/@types/node/events.d.ts:262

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

#### Defined in

node_modules/@types/node/events.d.ts:299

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

#### Defined in

node_modules/@types/node/events.d.ts:439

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

#### Defined in

node_modules/@types/node/events.d.ts:444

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

#### Defined in

node_modules/@types/node/events.d.ts:455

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

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/api.talkex.NIMTalkEx#defaultmaxlisteners).

**`since`** v1.0.0

#### Returns

`number`

#### Defined in

node_modules/@types/node/events.d.ts:471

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

#### Defined in

node_modules/@types/node/events.d.ts:484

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

#### Defined in

node_modules/@types/node/events.d.ts:514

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

#### Defined in

node_modules/@types/node/events.d.ts:555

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

#### Defined in

node_modules/@types/node/events.d.ts:561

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

#### Defined in

node_modules/@types/node/events.d.ts:595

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

#### Defined in

node_modules/@types/node/events.d.ts:614

___

### on

▸ **on**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"addQuickComment"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:18](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L18)

▸ **on**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"removeQuickComment"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:19](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L19)

▸ **on**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"pin"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:20](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L20)

▸ **on**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"unpin"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:21](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L21)

▸ **on**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"updatePin"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:22](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L22)

___

### once

▸ **once**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"addQuickComment"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:23](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L23)

▸ **once**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"removeQuickComment"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:24](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L24)

▸ **once**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"pin"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:25](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L25)

▸ **once**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"unpin"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:26](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L26)

▸ **once**(`event`, `listener`): [`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"updatePin"`` |
| `listener` | () => `void` |

#### Returns

[`NIMTalkEx`](../wiki/api.talkex.NIMTalkEx)

#### Defined in

[ts/api/talkex.ts:27](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L27)

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

[ts/api/talkex.ts:38](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L38)

___

### addCollect

▸ **addCollect**(`collect_info`, `cb`): `void`

添加收藏

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_info` | [`CollectInfo`](../wiki/def.talkex_def.CollectInfo) | 收藏内容 |
| `cb` | [`AddCollectCallback`](../wiki/def.talkex_def#addcollectcallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:48](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L48)

___

### removeCollects

▸ **removeCollects**(`collect_list`, `cb`): `void`

批量删除收藏

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_list` | [`RemoveCollectsParm`](../wiki/def.talkex_def.RemoveCollectsParm) | 要删除的收藏列表 |
| `cb` | [`RemoveCollectsCallback`](../wiki/def.talkex_def#removecollectscallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:57](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L57)

___

### updateCollectExt

▸ **updateCollectExt**(`collect_match_param`, `ext`, `cb`): `void`

更新收藏扩展字段

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `collect_match_param` | [`MatchCollectParm`](../wiki/def.talkex_def.MatchCollectParm) | 根据收藏的id 与 create time去匹配收藏内容 |
| `ext` | `string` | 收藏的扩展字段内容 |
| `cb` | [`UpdateCollectCallback`](../wiki/def.talkex_def#updatecollectcallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:67](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L67)

___

### queryCollectList

▸ **queryCollectList**(`query_collect_list_param`, `cb`): `void`

分页查询收藏列表

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query_collect_list_param` | [`QueryCollectsParm`](../wiki/def.talkex_def.QueryCollectsParm) | 查询参数 |
| `cb` | [`QueryCollectsCallback`](../wiki/def.talkex_def#querycollectscallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:76](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L76)

___

### addQuickComment

▸ **addQuickComment**(`msg`, `info`, `cb`): `void`

添加快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) | 被回复的消息 |
| `info` | [`QuickCommentInfo`](../wiki/def.talkex_def.QuickCommentInfo) | 回复的内容及设置 |
| `cb` | [`AddQuickCommentCallback`](../wiki/def.talkex_def#addquickcommentcallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:86](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L86)

___

### removeQuickComment

▸ **removeQuickComment**(`msg`, `param`, `cb`): `void`

删除快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) | 被删除的消息 |
| `param` | [`RemoveQuickCommentParam`](../wiki/def.talkex_def.RemoveQuickCommentParam) | 删除设置 |
| `cb` | [`RemoveQuickCommentCallback`](../wiki/def.talkex_def#removequickcommentcallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:96](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L96)

___

### queryQuickCommentList

▸ **queryQuickCommentList**(`query_param`, `cb`): `void`

查询快捷回复

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query_param` | [`QueryQuickCommentsParam`](../wiki/def.talkex_def.QueryQuickCommentsParam) | 查询参数，一次最多只能查询20条消息的快捷回复 |
| `cb` | [`QueryQuickCommentCallback`](../wiki/def.talkex_def#queryquickcommentcallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:105](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L105)

___

### addPinMessage

▸ **addPinMessage**(`msg`, `info`, `cb`): `void`

Pin某条消息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) | 要Pin的消息 |
| `info` | [`PinMessageInfo`](../wiki/def.talkex_def.PinMessageInfo) | - |
| `cb` | [`PinMessageCallback`](../wiki/def.talkex_def#pinmessagecallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:116](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L116)

___

### unPinMessage

▸ **unPinMessage**(`modify_param`, `cb`): `void`

取消Pin某条消息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) | UnPin Message 参数 |
| `cb` | [`UnPinMessageCallback`](../wiki/def.talkex_def#unpinmessagecallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:125](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L125)

___

### updatePinMessage

▸ **updatePinMessage**(`modify_param`, `cb`): `void`

更新 Pin Message ext字段

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `modify_param` | [`ModifyPinMessageParam`](../wiki/def.talkex_def.ModifyPinMessageParam) | 更新 Pin Message 参数 |
| `cb` | [`UpdatePinMessageCallback`](../wiki/def.talkex_def#updatepinmessagecallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:134](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L134)

___

### queryAllPinMessage

▸ **queryAllPinMessage**(`session`, `to_type`, `cb`): `void`

查询会话的所有 Pin Message

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `session` | `string` | 会话ID |
| `to_type` | `number` | 会话类型 |
| `cb` | [`QueryPinMessageCallback`](../wiki/def.talkex_def#querypinmessagecallback) | 执行结果回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/talkex.ts:144](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L144)

## Properties

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/api.client.NIMClient#errormonitor)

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

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/api.client.NIMClient#capturerejectionsymbol)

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

### talkex

• **talkex**: [`NIMTalkExAPI`](../wiki/def.talkex_def.NIMTalkExAPI)

#### Defined in

[ts/api/talkex.ts:31](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L31)

## Constructors

### constructor

• **new NIMTalkEx**()

#### Defined in

[ts/api/talkex.ts:32](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/talkex.ts#L32)
