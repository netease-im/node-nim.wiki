# Class: QChatChannelModule

[qchat/channel](../wiki/qchat.channel).QChatChannelModule

## Hierarchy

- `EventEmitter`

  ↳ **`QChatChannelModule`**

## Table of contents

### Methods

- [once](../wiki/qchat.channel.QChatChannelModule#once)
- [on](../wiki/qchat.channel.QChatChannelModule#on)
- [listenerCount](../wiki/qchat.channel.QChatChannelModule#listenercount)
- [getEventListeners](../wiki/qchat.channel.QChatChannelModule#geteventlisteners)
- [addListener](../wiki/qchat.channel.QChatChannelModule#addlistener)
- [on](../wiki/qchat.channel.QChatChannelModule#on-1)
- [once](../wiki/qchat.channel.QChatChannelModule#once-1)
- [removeListener](../wiki/qchat.channel.QChatChannelModule#removelistener)
- [off](../wiki/qchat.channel.QChatChannelModule#off)
- [removeAllListeners](../wiki/qchat.channel.QChatChannelModule#removealllisteners)
- [setMaxListeners](../wiki/qchat.channel.QChatChannelModule#setmaxlisteners)
- [getMaxListeners](../wiki/qchat.channel.QChatChannelModule#getmaxlisteners)
- [listeners](../wiki/qchat.channel.QChatChannelModule#listeners)
- [rawListeners](../wiki/qchat.channel.QChatChannelModule#rawlisteners)
- [emit](../wiki/qchat.channel.QChatChannelModule#emit)
- [listenerCount](../wiki/qchat.channel.QChatChannelModule#listenercount-1)
- [prependListener](../wiki/qchat.channel.QChatChannelModule#prependlistener)
- [prependOnceListener](../wiki/qchat.channel.QChatChannelModule#prependoncelistener)
- [eventNames](../wiki/qchat.channel.QChatChannelModule#eventnames)
- [initEventHandlers](../wiki/qchat.channel.QChatChannelModule#initeventhandlers)
- [createChannel](../wiki/qchat.channel.QChatChannelModule#createchannel)
- [deleteChannel](../wiki/qchat.channel.QChatChannelModule#deletechannel)
- [updateChannel](../wiki/qchat.channel.QChatChannelModule#updatechannel)
- [updateCategoryInfo](../wiki/qchat.channel.QChatChannelModule#updatecategoryinfo)
- [subscribe](../wiki/qchat.channel.QChatChannelModule#subscribe)
- [queryUnreadInfo](../wiki/qchat.channel.QChatChannelModule#queryunreadinfo)
- [getChannels](../wiki/qchat.channel.QChatChannelModule#getchannels)
- [getChannelsByPage](../wiki/qchat.channel.QChatChannelModule#getchannelsbypage)
- [getMembersByPage](../wiki/qchat.channel.QChatChannelModule#getmembersbypage)
- [updateWhiteBlackRole](../wiki/qchat.channel.QChatChannelModule#updatewhiteblackrole)
- [updateWhiteBlackMembers](../wiki/qchat.channel.QChatChannelModule#updatewhiteblackmembers)
- [getWhiteBlackRolesPage](../wiki/qchat.channel.QChatChannelModule#getwhiteblackrolespage)
- [getWhiteBlackMembersPage](../wiki/qchat.channel.QChatChannelModule#getwhiteblackmemberspage)
- [getExistingWhiteBlackRoles](../wiki/qchat.channel.QChatChannelModule#getexistingwhiteblackroles)
- [getExistingWhiteBlackMembers](../wiki/qchat.channel.QChatChannelModule#getexistingwhiteblackmembers)
- [channelSearchByPage](../wiki/qchat.channel.QChatChannelModule#channelsearchbypage)
- [channelMemberSearch](../wiki/qchat.channel.QChatChannelModule#channelmembersearch)
- [updateRTCInfo](../wiki/qchat.channel.QChatChannelModule#updatertcinfo)
- [getRTCInfo](../wiki/qchat.channel.QChatChannelModule#getrtcinfo)
- [getRTCOnlineMembers](../wiki/qchat.channel.QChatChannelModule#getrtconlinemembers)

### Properties

- [errorMonitor](../wiki/qchat.channel.QChatChannelModule#errormonitor)
- [captureRejectionSymbol](../wiki/qchat.channel.QChatChannelModule#capturerejectionsymbol)
- [captureRejections](../wiki/qchat.channel.QChatChannelModule#capturerejections)
- [defaultMaxListeners](../wiki/qchat.channel.QChatChannelModule#defaultmaxlisteners)
- [instance](../wiki/qchat.channel.QChatChannelModule#instance)

### Constructors

- [constructor](../wiki/qchat.channel.QChatChannelModule#constructor)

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

▸ **addListener**(`eventName`, `listener`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.addListener

___

### on

▸ **on**(`eventName`, `listener`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.on

___

### once

▸ **once**(`eventName`, `listener`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**(`eventName`, `listener`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

Alias for `emitter.removeListener()`.

**`Since`**

v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.removeAllListeners

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.setMaxListeners

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/qchat.channel.QChatChannelModule#defaultmaxlisteners).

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

▸ **prependListener**(`eventName`, `listener`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.prependListener

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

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

### createChannel

▸ **createChannel**(`param`): `Promise`<[`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)\>

**`Fn`**

createChannel(param: QChatChannelCreateParam)
创建频道

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCreateParam`](../wiki/qchat_def.channel_def.QChatChannelCreateParam) |

#### Returns

`Promise`<[`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)\>

void

___

### deleteChannel

▸ **deleteChannel**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

deleteChannel(param: QChatChannelDeleteParam)
删除频道

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelDeleteParam`](../wiki/qchat_def.channel_def.QChatChannelDeleteParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### updateChannel

▸ **updateChannel**(`param`): `Promise`<[`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)\>

**`Fn`**

updateChannel(param: QChatChannelUpdateParam)
更新频道

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelUpdateParam`](../wiki/qchat_def.channel_def.QChatChannelUpdateParam) |

#### Returns

`Promise`<[`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)\>

void

___

### updateCategoryInfo

▸ **updateCategoryInfo**(`param`): `Promise`<[`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)\>

**`Fn`**

updateCategoryInfo(param: QChatChannelUpdateCategoryInfoParam)
更新频道的分组信息

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelUpdateCategoryInfoParam`](../wiki/qchat_def.channel_def.QChatChannelUpdateCategoryInfoParam) |

#### Returns

`Promise`<[`QChatChannelCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCreateResp)\>

void

___

### subscribe

▸ **subscribe**(`param`): `Promise`<[`QChatChannelSubscribeResp`](../wiki/qchat_def.channel_def.QChatChannelSubscribeResp)\>

**`Fn`**

subscribe(param: QChatChannelSubscribeParam)
订阅频道未读状态、未读数或未读消息、事件

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelSubscribeParam`](../wiki/qchat_def.channel_def.QChatChannelSubscribeParam) |

#### Returns

`Promise`<[`QChatChannelSubscribeResp`](../wiki/qchat_def.channel_def.QChatChannelSubscribeResp)\>

void

___

### queryUnreadInfo

▸ **queryUnreadInfo**(`param`): `Promise`<[`QChatChannelQueryUnreadInfoResp`](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoResp)\>

**`Fn`**

queryUnreadInfo(param: QChatChannelQueryUnreadInfoParam)
查询消息未读数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelQueryUnreadInfoParam`](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoParam) |

#### Returns

`Promise`<[`QChatChannelQueryUnreadInfoResp`](../wiki/qchat_def.channel_def.QChatChannelQueryUnreadInfoResp)\>

void

___

### getChannels

▸ **getChannels**(`param`): `Promise`<[`QChatChannelGetChannelsResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsResp)\>

**`Fn`**

getChannels(param: QChatChannelGetChannelsParam)
查询频道列表

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetChannelsParam`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsParam) |

#### Returns

`Promise`<[`QChatChannelGetChannelsResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsResp)\>

void

___

### getChannelsByPage

▸ **getChannelsByPage**(`param`): `Promise`<[`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)\>

**`Fn`**

getChannelsByPage(param: QChatChannelGetChannelsPageParam)
查询频道列表(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetChannelsPageParam`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageParam) |

#### Returns

`Promise`<[`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)\>

void

___

### getMembersByPage

▸ **getMembersByPage**(`param`): `Promise`<[`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)\>

**`Fn`**

getMembersByPage(param: QChatChannelGetMembersPageParam)
查询频道用户列表(分页)，与查询服务器成员不同，查询频道成员指可以查看该频道的成员信息，取决于频道的白/黑名单设置
私有频道设置的白名单用户为该频道下的成员，公共频道除了黑名单中的成员均可以访问该频道

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetMembersPageParam`](../wiki/qchat_def.channel_def.QChatChannelGetMembersPageParam) |

#### Returns

`Promise`<[`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)\>

void

___

### updateWhiteBlackRole

▸ **updateWhiteBlackRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

updateWhiteBlackRole(param: QChatChannelUpdateWhiteBlackRoleParam)
更新频道白/黑名单身份组，公开频道:黑名单，私有频道:白名单

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelUpdateWhiteBlackRoleParam`](../wiki/qchat_def.channel_def.QChatChannelUpdateWhiteBlackRoleParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### updateWhiteBlackMembers

▸ **updateWhiteBlackMembers**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

updateWhiteBlackMembers(param: QChatChannelUpdateWhiteBlackMembersParam)
更新频道白/黑名单成员，公开频道:黑名单，私有频道:白名单

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelUpdateWhiteBlackMembersParam`](../wiki/qchat_def.channel_def.QChatChannelUpdateWhiteBlackMembersParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### getWhiteBlackRolesPage

▸ **getWhiteBlackRolesPage**(`param`): `Promise`<[`QChatChannelGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageResp)\>

**`Fn`**

getWhiteBlackRolesPage(param: QChatChannelGetWhiteBlackRolesPageParam)
查询频道白/黑名单身份组列表(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetWhiteBlackRolesPageParam`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageParam) |

#### Returns

`Promise`<[`QChatChannelGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackRolesPageResp)\>

void

___

### getWhiteBlackMembersPage

▸ **getWhiteBlackMembersPage**(`param`): `Promise`<[`QChatChannelGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageResp)\>

**`Fn`**

getWhiteBlackMembersPage(param: QChatChannelGetWhiteBlackMembersPageParam)
查询频道白/黑名单成员列表(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetWhiteBlackMembersPageParam`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageParam) |

#### Returns

`Promise`<[`QChatChannelGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetWhiteBlackMembersPageResp)\>

void

___

### getExistingWhiteBlackRoles

▸ **getExistingWhiteBlackRoles**(`param`): `Promise`<[`QChatChannelGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesResp)\>

**`Fn`**

getExistingWhiteBlackRoles(param: QChatChannelGetExistingWhiteBlackRolesParam)
根据身份组ID查询已存在的白/黑名单身份组

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetExistingWhiteBlackRolesParam`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesParam) |

#### Returns

`Promise`<[`QChatChannelGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackRolesResp)\>

void

___

### getExistingWhiteBlackMembers

▸ **getExistingWhiteBlackMembers**(`param`): `Promise`<[`QChatChannelGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersResp)\>

**`Fn`**

getExistingWhiteBlackMembers(param: QChatChannelGetExistingWhiteBlackMembersParam)
根据成员ID查询已存在的白/黑名单成员

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetExistingWhiteBlackMembersParam`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersParam) |

#### Returns

`Promise`<[`QChatChannelGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetExistingWhiteBlackMembersResp)\>

void

___

### channelSearchByPage

▸ **channelSearchByPage**(`param`): `Promise`<[`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)\>

**`Fn`**

channelSearchByPage(param: QChatChannelSearchByPageParam)
根据关键字搜索频道列表(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelSearchPageParam`](../wiki/qchat_def.channel_def.QChatChannelSearchPageParam) |

#### Returns

`Promise`<[`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)\>

void

___

### channelMemberSearch

▸ **channelMemberSearch**(`param`): `Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

**`Fn`**

channelMemberSearch(param: QChatChannelMemberSearchParam)
根据关键字搜索频道成员列表

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelMemberSearchParam`](../wiki/qchat_def.channel_def.QChatChannelMemberSearchParam) |

#### Returns

`Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

void

___

### updateRTCInfo

▸ **updateRTCInfo**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

updateRTCInfo(param: QChatChannelUpdateRTCInfoParam)
更新频道RTC信息

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelUpdateRTCInfoParam`](../wiki/qchat_def.channel_def.QChatChannelUpdateRTCInfoParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### getRTCInfo

▸ **getRTCInfo**(`param`): `Promise`<[`QChatChannelGetRTCInfoResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoResp)\>

**`Fn`**

getRTCInfo(param: QChatChannelGetRTCInfoParam)
查询频道RTC信息

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetRTCInfoParam`](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoParam) |

#### Returns

`Promise`<[`QChatChannelGetRTCInfoResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCInfoResp)\>

void

___

### getRTCOnlineMembers

▸ **getRTCOnlineMembers**(`param`): `Promise`<[`QChatChannelGetRTCOnlineMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersResp)\>

**`Fn`**

getRTCOnlineMembers(param: QChatChannelGetRTCOnlineMembersParam)
查询频道RTC在线成员列表

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetRTCOnlineMembersParam`](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersParam) |

#### Returns

`Promise`<[`QChatChannelGetRTCOnlineMembersResp`](../wiki/qchat_def.channel_def.QChatChannelGetRTCOnlineMembersResp)\>

void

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

[ts/qchat/channel.ts:49](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat/channel.ts#L49)

## Constructors

### constructor

• **new QChatChannelModule**()

#### Overrides

EventEmitter.constructor
