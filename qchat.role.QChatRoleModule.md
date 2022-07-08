# Class: QChatRoleModule

[qchat/role](../wiki/qchat.role).QChatRoleModule

## Hierarchy

- `EventEmitter`

  ↳ **`QChatRoleModule`**

## Table of contents

### Methods

- [once](../wiki/qchat.role.QChatRoleModule#once)
- [on](../wiki/qchat.role.QChatRoleModule#on)
- [listenerCount](../wiki/qchat.role.QChatRoleModule#listenercount)
- [getEventListeners](../wiki/qchat.role.QChatRoleModule#geteventlisteners)
- [addListener](../wiki/qchat.role.QChatRoleModule#addlistener)
- [on](../wiki/qchat.role.QChatRoleModule#on-1)
- [once](../wiki/qchat.role.QChatRoleModule#once-1)
- [removeListener](../wiki/qchat.role.QChatRoleModule#removelistener)
- [off](../wiki/qchat.role.QChatRoleModule#off)
- [removeAllListeners](../wiki/qchat.role.QChatRoleModule#removealllisteners)
- [setMaxListeners](../wiki/qchat.role.QChatRoleModule#setmaxlisteners)
- [getMaxListeners](../wiki/qchat.role.QChatRoleModule#getmaxlisteners)
- [listeners](../wiki/qchat.role.QChatRoleModule#listeners)
- [rawListeners](../wiki/qchat.role.QChatRoleModule#rawlisteners)
- [emit](../wiki/qchat.role.QChatRoleModule#emit)
- [listenerCount](../wiki/qchat.role.QChatRoleModule#listenercount-1)
- [prependListener](../wiki/qchat.role.QChatRoleModule#prependlistener)
- [prependOnceListener](../wiki/qchat.role.QChatRoleModule#prependoncelistener)
- [eventNames](../wiki/qchat.role.QChatRoleModule#eventnames)
- [initEventHandlers](../wiki/qchat.role.QChatRoleModule#initeventhandlers)
- [createServerRole](../wiki/qchat.role.QChatRoleModule#createserverrole)
- [updateServerRole](../wiki/qchat.role.QChatRoleModule#updateserverrole)
- [updateServerRolePriorities](../wiki/qchat.role.QChatRoleModule#updateserverrolepriorities)
- [deleteServerRole](../wiki/qchat.role.QChatRoleModule#deleteserverrole)
- [getServerRoles](../wiki/qchat.role.QChatRoleModule#getserverroles)
- [addMembersToServerRole](../wiki/qchat.role.QChatRoleModule#addmemberstoserverrole)
- [removeMembersFromServerRole](../wiki/qchat.role.QChatRoleModule#removemembersfromserverrole)
- [getMembersFromServerRole](../wiki/qchat.role.QChatRoleModule#getmembersfromserverrole)
- [addChannelRole](../wiki/qchat.role.QChatRoleModule#addchannelrole)
- [updateChannelRole](../wiki/qchat.role.QChatRoleModule#updatechannelrole)
- [removeChannelRole](../wiki/qchat.role.QChatRoleModule#removechannelrole)
- [getChannelRoles](../wiki/qchat.role.QChatRoleModule#getchannelroles)
- [addMemberRole](../wiki/qchat.role.QChatRoleModule#addmemberrole)
- [updateMemberRole](../wiki/qchat.role.QChatRoleModule#updatememberrole)
- [removeMemberRole](../wiki/qchat.role.QChatRoleModule#removememberrole)
- [getMemberRoles](../wiki/qchat.role.QChatRoleModule#getmemberroles)
- [getRolesByAccid](../wiki/qchat.role.QChatRoleModule#getrolesbyaccid)
- [getExistingServerRolesByAccids](../wiki/qchat.role.QChatRoleModule#getexistingserverrolesbyaccids)
- [getExistingChannelRolesByServerRoleIds](../wiki/qchat.role.QChatRoleModule#getexistingchannelrolesbyserverroleids)
- [getExistingAccidsOfMemberRoles](../wiki/qchat.role.QChatRoleModule#getexistingaccidsofmemberroles)
- [getExistingAccidsInServerRole](../wiki/qchat.role.QChatRoleModule#getexistingaccidsinserverrole)
- [checkPermission](../wiki/qchat.role.QChatRoleModule#checkpermission)
- [addChannelCategoryRole](../wiki/qchat.role.QChatRoleModule#addchannelcategoryrole)
- [removeChannelCategoryRole](../wiki/qchat.role.QChatRoleModule#removechannelcategoryrole)
- [updateChannelCategoryRole](../wiki/qchat.role.QChatRoleModule#updatechannelcategoryrole)
- [getChannelCategoryRolesPage](../wiki/qchat.role.QChatRoleModule#getchannelcategoryrolespage)
- [addChannelCategoryMemberRole](../wiki/qchat.role.QChatRoleModule#addchannelcategorymemberrole)
- [removeChannelCategoryMemberRole](../wiki/qchat.role.QChatRoleModule#removechannelcategorymemberrole)
- [updateChannelCategoryMemberRole](../wiki/qchat.role.QChatRoleModule#updatechannelcategorymemberrole)
- [getChannelCategoryMemberRolesPage](../wiki/qchat.role.QChatRoleModule#getchannelcategorymemberrolespage)

### Properties

- [errorMonitor](../wiki/qchat.role.QChatRoleModule#errormonitor)
- [captureRejectionSymbol](../wiki/qchat.role.QChatRoleModule#capturerejectionsymbol)
- [captureRejections](../wiki/qchat.role.QChatRoleModule#capturerejections)
- [defaultMaxListeners](../wiki/qchat.role.QChatRoleModule#defaultmaxlisteners)
- [instance](../wiki/qchat.role.QChatRoleModule#instance)

### Constructors

- [constructor](../wiki/qchat.role.QChatRoleModule#constructor)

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

▸ **addListener**(`eventName`, `listener`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.addListener

___

### on

▸ **on**(`eventName`, `listener`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.on

___

### once

▸ **once**(`eventName`, `listener`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**(`eventName`, `listener`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

Alias for `emitter.removeListener()`.

**`Since`**

v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.removeAllListeners

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.setMaxListeners

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/qchat.role.QChatRoleModule#defaultmaxlisteners).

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

▸ **prependListener**(`eventName`, `listener`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.prependListener

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

### createServerRole

▸ **createServerRole**(`param`): `Promise`<[`QChatCreateServerRoleResp`](../wiki/qchat_def.role_def.QChatCreateServerRoleResp)\>

**`Fn`**

createServerRole(param: QChatCreateServerRoleParam)

**`Brief`**

在服务器中创建一个身份组

**`See`**

QChatCreateServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatCreateServerRoleParam`](../wiki/qchat_def.role_def.QChatCreateServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatCreateServerRoleResp`](../wiki/qchat_def.role_def.QChatCreateServerRoleResp)\>

___

### updateServerRole

▸ **updateServerRole**(`param`): `Promise`<[`QChatUpdateServerRoleResp`](../wiki/qchat_def.role_def.QChatUpdateServerRoleResp)\>

**`Fn`**

updateServerRole(param: QChatUpdateServerRoleParam)

**`Brief`**

更新服务器中指定身份组

**`See`**

QChatUpdateServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateServerRoleParam`](../wiki/qchat_def.role_def.QChatUpdateServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatUpdateServerRoleResp`](../wiki/qchat_def.role_def.QChatUpdateServerRoleResp)\>

___

### updateServerRolePriorities

▸ **updateServerRolePriorities**(`param`): `Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

**`Fn`**

updateServerRolePriorities(param: QChatUpdateServerRolePrioritiesParam)

**`Brief`**

批量更新服务器身份组优先级，如果具备修改身份组优先级权限，则服务器会应用您传递的参数中身份组优先级列表所有的内容
如在 UI 展示中，允许拖拽对身份组优先级进行排序，则在排序完成后将最终的排序列表传递到参数中即可。

**`See`**

QChatUpdateServerRolePrioritiesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateServerRolePrioritiesParam`](../wiki/qchat_def.role_def.QChatUpdateServerRolePrioritiesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

___

### deleteServerRole

▸ **deleteServerRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

deleteServerRole(param: QChatDeleteServerRoleParam)

**`Brief`**

从服务器中删除指定身份组

**`See`**

QChatDeleteServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatDeleteServerRoleParam`](../wiki/qchat_def.role_def.QChatDeleteServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

___

### getServerRoles

▸ **getServerRoles**(`param`): `Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

**`Fn`**

getServerRoles(param: QChatGetServerRolesParam)

**`Brief`**

获取指定服务器下已创建的身份组列表

**`See`**

QChatGetServerRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetServerRolesParam`](../wiki/qchat_def.role_def.QChatGetServerRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

___

### addMembersToServerRole

▸ **addMembersToServerRole**(`param`): `Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

**`Fn`**

addMembersToServerRole(param: QChatAddMembersToServerRoleParam)

**`Brief`**

添加部分成员到服务器指定的身份组中

**`See`**

QChatAddMembersToServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddMembersToServerRoleParam`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

___

### removeMembersFromServerRole

▸ **removeMembersFromServerRole**(`param`): `Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

**`Fn`**

removeMembersFromServerRole(param: QChatRemoveMembersFromServerRoleParam)

**`Brief`**

从服务器指定身份组移除部分成员

**`See`**

QChatRemoveMembersFromServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveMembersFromServerRoleParam`](../wiki/qchat_def.role_def.QChatRemoveMembersFromServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

___

### getMembersFromServerRole

▸ **getMembersFromServerRole**(`param`): `Promise`<[`QChatGetMembersFromServerRoleResp`](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleResp)\>

**`Fn`**

getMembersFromServerRole(param: QChatGetMembersFromServerRoleParam)

**`Brief`**

分页从服务器指定身份组中查询成员列表

**`See`**

QChatGetMembersFromServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMembersFromServerRoleParam`](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetMembersFromServerRoleResp`](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleResp)\>

___

### addChannelRole

▸ **addChannelRole**(`param`): `Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

**`Fn`**

addChannelRole(param: QChatAddChannelRoleParam)

**`Brief`**

添加一个身份组到频道

**`See`**

QChatAddChannelRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddChannelRoleParam`](../wiki/qchat_def.role_def.QChatAddChannelRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

___

### updateChannelRole

▸ **updateChannelRole**(`param`): `Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

**`Fn`**

updateChannelRole(param: QChatUpdateChannelRoleParam)

**`Brief`**

更新频道中指定身份组的信息

**`See`**

QChatUpdateChannelRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateChannelRoleParam`](../wiki/qchat_def.role_def.QChatUpdateChannelRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

___

### removeChannelRole

▸ **removeChannelRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeChannelRole(param: QChatRemoveChannelRoleParam)

**`Brief`**

从频道中移除指定身份组

**`See`**

QChatRemoveChannelRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveChannelRoleParam`](../wiki/qchat_def.role_def.QChatRemoveChannelRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

___

### getChannelRoles

▸ **getChannelRoles**(`param`): `Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

**`Fn`**

getChannelRoles(param: QChatGetChannelRolesParam)

**`Brief`**

获取频道下所有已分配的身份组信息

**`See`**

QChatGetChannelRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetChannelRolesParam`](../wiki/qchat_def.role_def.QChatGetChannelRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

___

### addMemberRole

▸ **addMemberRole**(`param`): `Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

**`Fn`**

addMemberRole(param: QChatAddMemberRoleParam)

**`Brief`**

在频道中添加针对指定人的特殊权限配置

**`See`**

QChatAddMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddMemberRoleParam`](../wiki/qchat_def.role_def.QChatAddMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

___

### updateMemberRole

▸ **updateMemberRole**(`param`): `Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

**`Fn`**

updateMemberRole(param: QChatUpdateMemberRoleParam)

**`Brief`**

更新频道中指定人的特殊权限配置

**`See`**

QChatUpdateMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateMemberRoleParam`](../wiki/qchat_def.role_def.QChatUpdateMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

___

### removeMemberRole

▸ **removeMemberRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeMemberRole(param: QChatRemoveMemberRoleParam)

**`Brief`**

从频道中移除指定人的特殊权限配置

**`See`**

QChatRemoveMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveMemberRoleParam`](../wiki/qchat_def.role_def.QChatRemoveMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

___

### getMemberRoles

▸ **getMemberRoles**(`param`): `Promise`<[`QChatGetMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetMemberRolesResp)\>

**`Fn`**

getMemberRoles(param: QChatGetMemberRolesParam)

**`Brief`**

分页获取频道下所有针对人的特殊权限配置列表

**`See`**

QChatGetMemberRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMemberRolesParam`](../wiki/qchat_def.role_def.QChatGetMemberRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetMemberRolesResp)\>

___

### getRolesByAccid

▸ **getRolesByAccid**(`param`): `Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

**`Fn`**

getRolesByAccid(param: QChatGetRolesByAccidParam)

**`Brief`**

根据用户 ID 获取其已经分配的身份组列表

**`See`**

QChatGetRolesByAccidParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetRolesByAccidParam`](../wiki/qchat_def.role_def.QChatGetRolesByAccidParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

___

### getExistingServerRolesByAccids

▸ **getExistingServerRolesByAccids**(`param`): `Promise`<[`QChatGetExistingServerRolesByAccidsResp`](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsResp)\>

**`Fn`**

getExistingServerRolesByAccids(param: QChatGetExistingServerRolesByAccidsParam)

**`Brief`**

根据一组用户列表查询该列表下所有用户的身份组列表信息

**`See`**

QChatGetExistingServerRolesByAccidsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingServerRolesByAccidsParam`](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetExistingServerRolesByAccidsResp`](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsResp)\>

___

### getExistingChannelRolesByServerRoleIds

▸ **getExistingChannelRolesByServerRoleIds**(`param`): `Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

**`Fn`**

getExistingChannelRolesByServerRoleIds(param: QChatGetExistingChannelRolesByServerRoleIdsParam)

**`Brief`**

根据一组身份组列表查询频道中已经存在的身份组

**`See`**

QChatGetExistingChannelRolesByServerRoleIdsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingChannelRolesByServerRoleIdsParam`](../wiki/qchat_def.role_def.QChatGetExistingChannelRolesByServerRoleIdsParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

___

### getExistingAccidsOfMemberRoles

▸ **getExistingAccidsOfMemberRoles**(`param`): `Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

**`Fn`**

getExistingAccidsOfMemberRoles(param: QChatGetExistingAccidsOfMemberRolesParam)

**`Brief`**

根据一组用户 ID 查询指定频道下的定制权限信息

**`See`**

QChatGetExistingAccidsOfMemberRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingAccidsOfMemberRolesParam`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

___

### getExistingAccidsInServerRole

▸ **getExistingAccidsInServerRole**(`param`): `Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

void GetExistingAccidsInServerRole(const QChatGetExistingAccidsInServerRoleParam& param)

**`Brief`**

查询服务器某身份组是否包含指定成员

**`See`**

QChatGetExistingAccidsInServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingAccidsInServerRoleParam`](../wiki/qchat_def.role_def.QChatGetExistingAccidsInServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

___

### checkPermission

▸ **checkPermission**(`param`): `Promise`<[`QChatCheckPermissionResp`](../wiki/qchat_def.role_def.QChatCheckPermissionResp)\>

**`Fn`**

checkPermission(param: QChatCheckPermissionParam)

**`Brief`**

查询当前登录用户是否拥有特定权限

**`See`**

QChatGetRolesByAccidParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatCheckPermissionParam`](../wiki/qchat_def.role_def.QChatCheckPermissionParam) | 参数见 |

#### Returns

`Promise`<[`QChatCheckPermissionResp`](../wiki/qchat_def.role_def.QChatCheckPermissionResp)\>

___

### addChannelCategoryRole

▸ **addChannelCategoryRole**(`param`): `Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

**`Fn`**

addChannelCategoryRole(param: QChatAddChannelCategoryRoleParam)

**`Brief`**

添加一个身份组到频道分组

**`See`**

QChatAddChannelCategoryRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddChannelCategoryRoleParam`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

___

### removeChannelCategoryRole

▸ **removeChannelCategoryRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeChannelCategoryRole(param: QChatRemoveChannelCategoryRoleParam)

**`Brief`**

从频道分组中移除身份组

**`See`**

QChatRemoveChannelCategoryRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveChannelCategoryRoleParam`](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

___

### updateChannelCategoryRole

▸ **updateChannelCategoryRole**(`param`): `Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

**`Fn`**

updateChannelCategoryRole(param: QChatUpdateChannelCategoryRoleParam)

**`Brief`**

更新频道分组中的身份组

**`See`**

QChatUpdateChannelCategoryRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateChannelCategoryRoleParam`](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

___

### getChannelCategoryRolesPage

▸ **getChannelCategoryRolesPage**(`param`): `Promise`<[`QChatGetChannelCategoryRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageResp)\>

**`Fn`**

getChannelCategoryRolesPage(param: QChatGetChannelCategoryRolesPageParam)

**`Brief`**

分页获取频道分组下的身份组列表

**`See`**

QChatGetChannelCategoryRolesPageParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetChannelCategoryRolesPageParam`](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelCategoryRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageResp)\>

___

### addChannelCategoryMemberRole

▸ **addChannelCategoryMemberRole**(`param`): `Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

**`Fn`**

addChannelCategoryMemberRole(param: QChatAddChannelCategoryMemberRoleParam)

**`Brief`**

定制指定成员在频道分组中的权限

**`See`**

QChatAddChannelCategoryMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddChannelCategoryMemberRoleParam`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

___

### removeChannelCategoryMemberRole

▸ **removeChannelCategoryMemberRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeChannelCategoryMemberRole(param: QChatRemoveChannelCategoryMemberRoleParam)

**`Brief`**

取消指定成员在频道分组中的权限

**`See`**

QChatRemoveChannelCategoryMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveChannelCategoryMemberRoleParam`](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

___

### updateChannelCategoryMemberRole

▸ **updateChannelCategoryMemberRole**(`param`): `Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

**`Fn`**

updateChannelCategoryMemberRole(param: QChatUpdateChannelCategoryMemberRoleParam)

**`Brief`**

更新指定成员在频道分组中的权限

**`See`**

QChatUpdateChannelCategoryMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateChannelCategoryMemberRoleParam`](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

___

### getChannelCategoryMemberRolesPage

▸ **getChannelCategoryMemberRolesPage**(`param`): `Promise`<[`QChatGetChannelCategoryMemberRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageResp)\>

**`Fn`**

getChannelCategoryMemberRolesPage(param: QChatGetChannelCategoryMemberRolesPageParam)

**`Brief`**

分页获取频道分组下的成员权限列表

**`See`**

QChatGetChannelCategoryMemberRolesPageParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetChannelCategoryMemberRolesPageParam`](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelCategoryMemberRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageResp)\>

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

[ts/qchat/role.ts:69](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/qchat/role.ts#L69)

## Constructors

### constructor

• **new QChatRoleModule**()

#### Overrides

EventEmitter.constructor
