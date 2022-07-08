# Class: QChatMessageModule

[qchat/message](../wiki/qchat.message).QChatMessageModule

## Hierarchy

- `EventEmitter`

  ↳ **`QChatMessageModule`**

## Table of contents

### Methods

- [once](../wiki/qchat.message.QChatMessageModule#once)
- [on](../wiki/qchat.message.QChatMessageModule#on)
- [listenerCount](../wiki/qchat.message.QChatMessageModule#listenercount)
- [getEventListeners](../wiki/qchat.message.QChatMessageModule#geteventlisteners)
- [addListener](../wiki/qchat.message.QChatMessageModule#addlistener)
- [on](../wiki/qchat.message.QChatMessageModule#on-1)
- [once](../wiki/qchat.message.QChatMessageModule#once-1)
- [removeListener](../wiki/qchat.message.QChatMessageModule#removelistener)
- [off](../wiki/qchat.message.QChatMessageModule#off)
- [removeAllListeners](../wiki/qchat.message.QChatMessageModule#removealllisteners)
- [setMaxListeners](../wiki/qchat.message.QChatMessageModule#setmaxlisteners)
- [getMaxListeners](../wiki/qchat.message.QChatMessageModule#getmaxlisteners)
- [listeners](../wiki/qchat.message.QChatMessageModule#listeners)
- [rawListeners](../wiki/qchat.message.QChatMessageModule#rawlisteners)
- [emit](../wiki/qchat.message.QChatMessageModule#emit)
- [listenerCount](../wiki/qchat.message.QChatMessageModule#listenercount-1)
- [prependListener](../wiki/qchat.message.QChatMessageModule#prependlistener)
- [prependOnceListener](../wiki/qchat.message.QChatMessageModule#prependoncelistener)
- [eventNames](../wiki/qchat.message.QChatMessageModule#eventnames)
- [initEventHandlers](../wiki/qchat.message.QChatMessageModule#initeventhandlers)
- [send](../wiki/qchat.message.QChatMessageModule#send)
- [update](../wiki/qchat.message.QChatMessageModule#update)
- [revoke](../wiki/qchat.message.QChatMessageModule#revoke)
- [delete](../wiki/qchat.message.QChatMessageModule#delete)
- [getMessages](../wiki/qchat.message.QChatMessageModule#getmessages)
- [getMessagesCache](../wiki/qchat.message.QChatMessageModule#getmessagescache)
- [getLastMessages](../wiki/qchat.message.QChatMessageModule#getlastmessages)
- [markRead](../wiki/qchat.message.QChatMessageModule#markread)
- [reply](../wiki/qchat.message.QChatMessageModule#reply)
- [getMessageHistoryByIds](../wiki/qchat.message.QChatMessageModule#getmessagehistorybyids)
- [getReferMessages](../wiki/qchat.message.QChatMessageModule#getrefermessages)
- [getThreadMessages](../wiki/qchat.message.QChatMessageModule#getthreadmessages)
- [getThreadRootMessagesMeta](../wiki/qchat.message.QChatMessageModule#getthreadrootmessagesmeta)
- [addQuickComment](../wiki/qchat.message.QChatMessageModule#addquickcomment)
- [removeQuickComment](../wiki/qchat.message.QChatMessageModule#removequickcomment)
- [getQuickComments](../wiki/qchat.message.QChatMessageModule#getquickcomments)

### Properties

- [errorMonitor](../wiki/qchat.message.QChatMessageModule#errormonitor)
- [captureRejectionSymbol](../wiki/qchat.message.QChatMessageModule#capturerejectionsymbol)
- [captureRejections](../wiki/qchat.message.QChatMessageModule#capturerejections)
- [defaultMaxListeners](../wiki/qchat.message.QChatMessageModule#defaultmaxlisteners)
- [instance](../wiki/qchat.message.QChatMessageModule#instance)

### Constructors

- [constructor](../wiki/qchat.message.QChatMessageModule#constructor)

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

#### Inherited from

EventEmitter.once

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

EventEmitter.once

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

#### Inherited from

EventEmitter.on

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

#### Inherited from

EventEmitter.listenerCount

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

#### Inherited from

EventEmitter.getEventListeners

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.addListener

___

### on

▸ **on**(`eventName`, `listener`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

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

**`Since`**

v0.1.101

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.on

___

### once

▸ **once**(`eventName`, `listener`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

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

**`Since`**

v0.3.0

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `eventName` | `string` \| `symbol` | The name of the event. |
| `listener` | (...`args`: `any`[]) => `void` | The callback function |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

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

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**(`eventName`, `listener`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

Alias for `emitter.removeListener()`.

**`Since`**

v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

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

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.removeAllListeners

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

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

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.setMaxListeners

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/qchat.message.QChatMessageModule#defaultmaxlisteners).

**`Since`**

v1.0.0

#### Returns

`number`

#### Inherited from

EventEmitter.getMaxListeners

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

#### Inherited from

EventEmitter.listeners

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

#### Inherited from

EventEmitter.rawListeners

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

#### Inherited from

EventEmitter.emit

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

#### Inherited from

EventEmitter.listenerCount

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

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

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.prependListener

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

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

[`QChatMessageModule`](../wiki/qchat.message.QChatMessageModule)

#### Inherited from

EventEmitter.prependOnceListener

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

#### Inherited from

EventEmitter.eventNames

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

___

### send

▸ **send**(`param`): `Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

**`Fn`**

send(param: QChatSendMessageParam)
发送消息

**`See`**

QChatSendMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatSendMessageParam`](../wiki/qchat_def.message_def.QChatSendMessageParam) |

#### Returns

`Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

void

___

### update

▸ **update**(`param`): `Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

**`Fn`**

update(param: QChatUpdateMessageParam)
更新消息

**`See`**

QChatUpdateMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatUpdateMessageParam`](../wiki/qchat_def.message_def.QChatUpdateMessageParam) |

#### Returns

`Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

___

### revoke

▸ **revoke**(`param`): `Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

**`Fn`**

revoke(param: QChatRevokeMessageParam)
撤回消息，撤回未读消息不影响未读数

**`See`**

QChatRevokeMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatRevokeMessageParam`](../wiki/qchat_def.message_def.QChatRevokeMessageParam) |

#### Returns

`Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

void

___

### delete

▸ **delete**(`param`): `Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

**`Fn`**

delete(param: QChatDeleteMessageParam)
删除消息，删除未读消息影响未读数

**`See`**

QChatDeleteMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatDeleteMessageParam`](../wiki/qchat_def.message_def.QChatDeleteMessageParam) |

#### Returns

`Promise`<[`QChatUpdateMessageResp`](../wiki/qchat_def.message_def.QChatUpdateMessageResp)\>

void

___

### getMessages

▸ **getMessages**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getMessages(param: QChatGetMessagesParam)
查询历史消息

**`See`**

QChatGetMessagesParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatGetMessagesParam`](../wiki/qchat_def.message_def.QChatGetMessagesParam) |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

void

___

### getMessagesCache

▸ **getMessagesCache**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getMessagesCache(param: QChatGetMessagesCacheParam)

**`Brief`**

查询本地消息历史缓存, 仅用于无网络情况或加速页面显示时使用，恢复通信后应使用GetMessages的结果进行覆盖

**`See`**

QChatGetMessagesCacheParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMessagesCacheParam`](../wiki/qchat_def.message_def.QChatGetMessagesCacheParam) | 要查询的服务器、频道信息 |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

void

___

### getLastMessages

▸ **getLastMessages**(`param`): `Promise`<[`QChatGetLastMessagesResp`](../wiki/qchat_def.message_def.QChatGetLastMessagesResp)\>

**`Fn`**

getLastMessages(param: QChatGetLastMessagesParam)
查询频道最后一条消息

**`See`**

QChatGetLastMessagesParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatGetLastMessagesParam`](../wiki/qchat_def.message_def.QChatGetLastMessagesParam) |

#### Returns

`Promise`<[`QChatGetLastMessagesResp`](../wiki/qchat_def.message_def.QChatGetLastMessagesResp)\>

void

___

### markRead

▸ **markRead**(`param`): `Promise`<[`QChatMarkMessageReadResp`](../wiki/qchat_def.message_def.QChatMarkMessageReadResp)\>

**`Fn`**

markRead(param: QChatMarkMessageReadParam)
标记消息已读

**`See`**

QChatMarkMessageReadParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatMarkMessageReadParam`](../wiki/qchat_def.message_def.QChatMarkMessageReadParam) |

#### Returns

`Promise`<[`QChatMarkMessageReadResp`](../wiki/qchat_def.message_def.QChatMarkMessageReadResp)\>

void

___

### reply

▸ **reply**(`param`): `Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

**`Fn`**

reply(param: QChatReplyMessageParam)

**`Brief`**

回复指定消息

**`Since`**

v9.1.0

**`See`**

QChatReplyMessageParam

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatReplyMessageParam`](../wiki/qchat_def.message_def.QChatReplyMessageParam) |

#### Returns

`Promise`<[`QChatSendMessageResp`](../wiki/qchat_def.message_def.QChatSendMessageResp)\>

___

### getMessageHistoryByIds

▸ **getMessageHistoryByIds**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getMessageHistoryByIds(param: QChatGetMessageHistoryByIdsParam)

**`Brief`**

通过一组消息 ID 查询消息详情

**`Since`**

v9.1.0

**`See`**

QChatGetMessageHistoryByIdsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMessageHistoryByIdsParam`](../wiki/qchat_def.message_def.QChatGetMessageHistoryByIdsParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

___

### getReferMessages

▸ **getReferMessages**(`param`): `Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

**`Fn`**

getReferMessages(param: QChatGetReferMessagesParam)

**`Brief`**

获取指定消息的引用消息内容

**`Since`**

v9.1.0

**`See`**

QChatGetReferMessagesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetReferMessagesParam`](../wiki/qchat_def.message_def.QChatGetReferMessagesParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetMessagesResp`](../wiki/qchat_def.message_def.QChatGetMessagesResp)\>

___

### getThreadMessages

▸ **getThreadMessages**(`param`): `Promise`<[`QChatGetThreadMessagesResp`](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp)\>

**`Fn`**

getThreadMessages(param: QChatGetThreadMessagesParam)

**`Brief`**

分页获取一个 thread 消息得详细回复消息列表

**`Since`**

v9.1.0

**`See`**

QChatGetThreadMessagesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetThreadMessagesParam`](../wiki/qchat_def.message_def.QChatGetThreadMessagesParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetThreadMessagesResp`](../wiki/qchat_def.message_def.QChatGetThreadMessagesResp)\>

___

### getThreadRootMessagesMeta

▸ **getThreadRootMessagesMeta**(`param`): `Promise`<[`QChatGetThreadRootMessagesMetaResp`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp)\>

**`Fn`**

getThreadRootMessagesMeta(param: QChatGetThreadRootMessagesMetaParam)

**`Brief`**

获取一批 thread root 消息的基本信息（回复次数，最后回复时间）

**`Since`**

v9.1.0

**`See`**

QChatGetThreadRootMessagesMetaParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetThreadRootMessagesMetaParam`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetThreadRootMessagesMetaResp`](../wiki/qchat_def.message_def.QChatGetThreadRootMessagesMetaResp)\>

___

### addQuickComment

▸ **addQuickComment**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

addQuickComment(param: QChatAddQuickCommentParam)

**`Brief`**

对指定消息添加快捷评论

**`Since`**

v9.1.0

**`See`**

QChatAddQuickCommentParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddQuickCommentParam`](../wiki/qchat_def.message_def.QChatAddQuickCommentParam) | 接口参数 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

___

### removeQuickComment

▸ **removeQuickComment**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeQuickComment(param: QChatRemoveQuickCommentParam)

**`Brief`**

从某个消息上移除快捷评论

**`Since`**

v9.1.0

**`See`**

QChatRemoveQuickComm entParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveQuickCommentParam`](../wiki/qchat_def.message_def.QChatRemoveQuickCommentParam) | 接口参数 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

___

### getQuickComments

▸ **getQuickComments**(`param`): `Promise`<[`QChatGetQuickCommentsResp`](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp)\>

**`Fn`**

getQuickComments(param: QChatGetQuickCommentsParam)

**`Brief`**

获取指定消息包含的快捷评论列表

**`Since`**

v9.1.0

**`See`**

QChatGetQuickCommentsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetQuickCommentsParam`](../wiki/qchat_def.message_def.QChatGetQuickCommentsParam) | 接口参数 |

#### Returns

`Promise`<[`QChatGetQuickCommentsResp`](../wiki/qchat_def.message_def.QChatGetQuickCommentsResp)\>

## Properties

### errorMonitor

▪ `Static` `Readonly` **errorMonitor**: typeof [`errorMonitor`](../wiki/chatroom.chatroom.ChatRoomModule#errormonitor)

This symbol shall be used to install a listener for only monitoring `'error'`
events. Listeners installed using this symbol are called before the regular
`'error'` listeners are called.

Installing a listener using this symbol does not change the behavior once an
`'error'` event is emitted, therefore the process will still crash if no
regular `'error'` listener is installed.

#### Inherited from

EventEmitter.errorMonitor

#### Defined in

node_modules/@types/node/events.d.ts:272

___

### captureRejectionSymbol

▪ `Static` `Readonly` **captureRejectionSymbol**: typeof [`captureRejectionSymbol`](../wiki/chatroom.chatroom.ChatRoomModule#capturerejectionsymbol)

#### Inherited from

EventEmitter.captureRejectionSymbol

#### Defined in

node_modules/@types/node/events.d.ts:273

___

### captureRejections

▪ `Static` **captureRejections**: `boolean`

Sets or gets the default captureRejection value for all emitters.

#### Inherited from

EventEmitter.captureRejections

#### Defined in

node_modules/@types/node/events.d.ts:278

___

### defaultMaxListeners

▪ `Static` **defaultMaxListeners**: `number`

#### Inherited from

EventEmitter.defaultMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:279

___

### instance

• **instance**: `any`

#### Defined in

[ts/qchat/message.ts:39](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat/message.ts#L39)

## Constructors

### constructor

• **new QChatMessageModule**()

#### Overrides

EventEmitter.constructor
