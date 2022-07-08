# Class: ChatRoomModule

[chatroom/chatroom](../wiki/chatroom.chatroom).ChatRoomModule

## Hierarchy

- `EventEmitter`

  ↳ **`ChatRoomModule`**

## Table of contents

### Methods

- [once](../wiki/chatroom.chatroom.ChatRoomModule#once)
- [on](../wiki/chatroom.chatroom.ChatRoomModule#on)
- [listenerCount](../wiki/chatroom.chatroom.ChatRoomModule#listenercount)
- [getEventListeners](../wiki/chatroom.chatroom.ChatRoomModule#geteventlisteners)
- [addListener](../wiki/chatroom.chatroom.ChatRoomModule#addlistener)
- [on](../wiki/chatroom.chatroom.ChatRoomModule#on-1)
- [once](../wiki/chatroom.chatroom.ChatRoomModule#once-1)
- [removeListener](../wiki/chatroom.chatroom.ChatRoomModule#removelistener)
- [off](../wiki/chatroom.chatroom.ChatRoomModule#off)
- [removeAllListeners](../wiki/chatroom.chatroom.ChatRoomModule#removealllisteners)
- [setMaxListeners](../wiki/chatroom.chatroom.ChatRoomModule#setmaxlisteners)
- [getMaxListeners](../wiki/chatroom.chatroom.ChatRoomModule#getmaxlisteners)
- [listeners](../wiki/chatroom.chatroom.ChatRoomModule#listeners)
- [rawListeners](../wiki/chatroom.chatroom.ChatRoomModule#rawlisteners)
- [emit](../wiki/chatroom.chatroom.ChatRoomModule#emit)
- [listenerCount](../wiki/chatroom.chatroom.ChatRoomModule#listenercount-1)
- [prependListener](../wiki/chatroom.chatroom.ChatRoomModule#prependlistener)
- [prependOnceListener](../wiki/chatroom.chatroom.ChatRoomModule#prependoncelistener)
- [eventNames](../wiki/chatroom.chatroom.ChatRoomModule#eventnames)
- [initEventHandlers](../wiki/chatroom.chatroom.ChatRoomModule#initeventhandlers)
- [init](../wiki/chatroom.chatroom.ChatRoomModule#init)
- [cleanup](../wiki/chatroom.chatroom.ChatRoomModule#cleanup)
- [independentEnter](../wiki/chatroom.chatroom.ChatRoomModule#independententer)
- [anonymousEnter](../wiki/chatroom.chatroom.ChatRoomModule#anonymousenter)
- [enter](../wiki/chatroom.chatroom.ChatRoomModule#enter)
- [exit](../wiki/chatroom.chatroom.ChatRoomModule#exit)
- [getLoginState](../wiki/chatroom.chatroom.ChatRoomModule#getloginstate)
- [setMsgsBatchReport](../wiki/chatroom.chatroom.ChatRoomModule#setmsgsbatchreport)
- [sendMsg](../wiki/chatroom.chatroom.ChatRoomModule#sendmsg)
- [getMembersOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmembersonlineasync)
- [getMembersByTagOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmembersbytagonlineasync)
- [getMembersCountByTagOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmemberscountbytagonlineasync)
- [getMessageHistoryOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmessagehistoryonlineasync)
- [setMemberAttributeOnlineAsync](../wiki/chatroom.chatroom.ChatRoomModule#setmemberattributeonlineasync)
- [getInfoAsync](../wiki/chatroom.chatroom.ChatRoomModule#getinfoasync)
- [getMemberInfoByIDsAsync](../wiki/chatroom.chatroom.ChatRoomModule#getmemberinfobyidsasync)
- [kickMemberAsync](../wiki/chatroom.chatroom.ChatRoomModule#kickmemberasync)
- [setProxy](../wiki/chatroom.chatroom.ChatRoomModule#setproxy)
- [tempMuteMemberAsync](../wiki/chatroom.chatroom.ChatRoomModule#tempmutememberasync)
- [tempMuteMemberByTagAsync](../wiki/chatroom.chatroom.ChatRoomModule#tempmutememberbytagasync)
- [updateRoomInfoAsync](../wiki/chatroom.chatroom.ChatRoomModule#updateroominfoasync)
- [updateMyRoomRoleAsync](../wiki/chatroom.chatroom.ChatRoomModule#updatemyroomroleasync)
- [queueOfferAsync](../wiki/chatroom.chatroom.ChatRoomModule#queueofferasync)
- [queuePollAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuepollasync)
- [queueListAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuelistasync)
- [queueHeaderAsync](../wiki/chatroom.chatroom.ChatRoomModule#queueheaderasync)
- [queueDropAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuedropasync)
- [queueBatchUpdateAsync](../wiki/chatroom.chatroom.ChatRoomModule#queuebatchupdateasync)
- [updateLocation](../wiki/chatroom.chatroom.ChatRoomModule#updatelocation)
- [updateTags](../wiki/chatroom.chatroom.ChatRoomModule#updatetags)

### Properties

- [errorMonitor](../wiki/chatroom.chatroom.ChatRoomModule#errormonitor)
- [captureRejectionSymbol](../wiki/chatroom.chatroom.ChatRoomModule#capturerejectionsymbol)
- [captureRejections](../wiki/chatroom.chatroom.ChatRoomModule#capturerejections)
- [defaultMaxListeners](../wiki/chatroom.chatroom.ChatRoomModule#defaultmaxlisteners)
- [chatroom](../wiki/chatroom.chatroom.ChatRoomModule#chatroom)

### Constructors

- [constructor](../wiki/chatroom.chatroom.ChatRoomModule#constructor)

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

▸ **addListener**(`eventName`, `listener`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.addListener

___

### on

▸ **on**(`eventName`, `listener`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.on

___

### once

▸ **once**(`eventName`, `listener`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**(`eventName`, `listener`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

Alias for `emitter.removeListener()`.

**`Since`**

v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.removeAllListeners

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.setMaxListeners

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/chatroom.chatroom.ChatRoomModule#defaultmaxlisteners).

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

▸ **prependListener**(`eventName`, `listener`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

#### Inherited from

EventEmitter.prependListener

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

[`ChatRoomModule`](../wiki/chatroom.chatroom.ChatRoomModule)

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

#### Returns

`void`

___

### init

▸ **init**(`app_install_dir`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `app_install_dir` | `string` |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### cleanup

▸ **cleanup**(`json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

`void`

___

### independentEnter

▸ **independentEnter**(`room_id`, `info`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `info` | [`ChatRoomIndependentEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo) |

#### Returns

`boolean`

___

### anonymousEnter

▸ **anonymousEnter**(`room_id`, `anonymity_info`, `info`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `anonymity_info` | [`ChatRoomAnoymityEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo) |
| `info` | [`ChatRoomEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### enter

▸ **enter**(`room_id`, `request_login_data`, `info`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `request_login_data` | `string` |
| `info` | [`ChatRoomEnterInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### exit

▸ **exit**(`room_id`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `json_extension` | `string` |

#### Returns

`void`

___

### getLoginState

▸ **getLoginState**(`room_id`, `json_extension`): [`NIMChatRoomLoginState`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLoginState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `json_extension` | `string` |

#### Returns

[`NIMChatRoomLoginState`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLoginState)

___

### setMsgsBatchReport

▸ **setMsgsBatchReport**(`set_batch`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `set_batch` | `boolean` |
| `json_extension` | `string` |

#### Returns

`void`

___

### sendMsg

▸ **sendMsg**(`room_id`, `msg`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `msg` | [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### getMembersOnlineAsync

▸ **getMembersOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `callback` | [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMembersByTagOnlineAsync

▸ **getMembersByTagOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `callback` | [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMembersCountByTagOnlineAsync

▸ **getMembersCountByTagOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMembersParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters) |
| `callback` | [`GetMembersCountByTagCallback`](../wiki/chatroom_def.chatroom_def#getmemberscountbytagcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMessageHistoryOnlineAsync

▸ **getMessageHistoryOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomGetMsgHistoryParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryParameters) |
| `callback` | [`GetMsgHistoryCallback`](../wiki/chatroom_def.chatroom_def#getmsghistorycallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### setMemberAttributeOnlineAsync

▸ **setMemberAttributeOnlineAsync**(`room_id`, `parameters`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `parameters` | [`ChatRoomSetMemberAttributeParameters`](../wiki/chatroom_def.chatroom_def.ChatRoomSetMemberAttributeParameters) |
| `callback` | [`SetMemberAttributeCallback`](../wiki/chatroom_def.chatroom_def#setmemberattributecallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getInfoAsync

▸ **getInfoAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`GetChatRoomInfoCallback`](../wiki/chatroom_def.chatroom_def#getchatroominfocallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### getMemberInfoByIDsAsync

▸ **getMemberInfoByIDsAsync**(`room_id`, `ids`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `ids` | `string`[] |
| `callback` | [`GetMembersCallback`](../wiki/chatroom_def.chatroom_def#getmemberscallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### kickMemberAsync

▸ **kickMemberAsync**(`room_id`, `id`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `id` | `string` |
| `notify_ext` | `string` |
| `callback` | [`KickMemberCallback`](../wiki/chatroom_def.chatroom_def#kickmembercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### setProxy

▸ **setProxy**(`type`, `host`, `port`, `user`, `password`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMChatRoomProxyType`](../wiki/chatroom_def.chatroom_def.NIMChatRoomProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |

#### Returns

`void`

___

### tempMuteMemberAsync

▸ **tempMuteMemberAsync**(`room_id`, `accid`, `duration`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `accid` | `string` |
| `duration` | `number` |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`TempMuteMemberCallback`](../wiki/chatroom_def.chatroom_def#tempmutemembercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### tempMuteMemberByTagAsync

▸ **tempMuteMemberByTagAsync**(`room_id`, `target_tag`, `duration`, `need_notify`, `notify_ext`, `callback`, `notify_tags`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `target_tag` | `string` |
| `duration` | `number` |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`TempMuteMemberCallback`](../wiki/chatroom_def.chatroom_def#tempmutemembercallback) |
| `notify_tags` | `string` |
| `json_extension` | `string` |

#### Returns

`void`

___

### updateRoomInfoAsync

▸ **updateRoomInfoAsync**(`room_id`, `room_info`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `room_info` | [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo) |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`UpdateRoomInfoCallback`](../wiki/chatroom_def.chatroom_def#updateroominfocallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### updateMyRoomRoleAsync

▸ **updateMyRoomRoleAsync**(`room_id`, `info`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `info` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo) |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`UpdateMyRoomRoleCallback`](../wiki/chatroom_def.chatroom_def#updatemyroomrolecallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueOfferAsync

▸ **queueOfferAsync**(`room_id`, `element`, `option`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |
| `option` | [`ChatRoomQueueOfferOption`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueOfferOption) |
| `callback` | [`QueueOfferCallback`](../wiki/chatroom_def.chatroom_def#queueoffercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queuePollAsync

▸ **queuePollAsync**(`room_id`, `element_key`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `element_key` | `string` |
| `callback` | [`QueuePollCallback`](../wiki/chatroom_def.chatroom_def#queuepollcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueListAsync

▸ **queueListAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`QueueListCallback`](../wiki/chatroom_def.chatroom_def#queuelistcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueHeaderAsync

▸ **queueHeaderAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`QueueHeaderCallback`](../wiki/chatroom_def.chatroom_def#queueheadercallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueDropAsync

▸ **queueDropAsync**(`room_id`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `callback` | [`QueueDropCallback`](../wiki/chatroom_def.chatroom_def#queuedropcallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### queueBatchUpdateAsync

▸ **queueBatchUpdateAsync**(`room_id`, `batch_elements`, `need_notify`, `notify_ext`, `callback`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `batch_elements` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[] |
| `need_notify` | `boolean` |
| `notify_ext` | `string` |
| `callback` | [`QueueBatchUpdateCallback`](../wiki/chatroom_def.chatroom_def#queuebatchupdatecallback) |
| `json_extension` | `string` |

#### Returns

`void`

___

### updateLocation

▸ **updateLocation**(`room_id`, `location`, `callback`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `location` | [`NIMChatRoomLocation`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLocation) |
| `callback` | [`UpdateLocationCallback`](../wiki/chatroom_def.chatroom_def#updatelocationcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

___

### updateTags

▸ **updateTags**(`room_id`, `tags_info`, `callback`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `tags_info` | [`ChatRoomUpdateTagsInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomUpdateTagsInfo) |
| `callback` | [`UpdateTagsCallback`](../wiki/chatroom_def.chatroom_def#updatetagscallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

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

### chatroom

• **chatroom**: `any`

#### Defined in

[ts/chatroom/chatroom.ts:73](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/chatroom/chatroom.ts#L73)

## Constructors

### constructor

• **new ChatRoomModule**()

#### Overrides

EventEmitter.constructor
