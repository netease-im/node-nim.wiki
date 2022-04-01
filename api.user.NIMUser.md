# Class: NIMUser

[api/user](../wiki/api.user).NIMUser

## Hierarchy

- `EventEmitter`

  ↳ **`NIMUser`**

## Table of contents

### Methods

- [once](../wiki/api.user.NIMUser#once)
- [on](../wiki/api.user.NIMUser#on)
- [listenerCount](../wiki/api.user.NIMUser#listenercount)
- [getEventListeners](../wiki/api.user.NIMUser#geteventlisteners)
- [addListener](../wiki/api.user.NIMUser#addlistener)
- [removeListener](../wiki/api.user.NIMUser#removelistener)
- [off](../wiki/api.user.NIMUser#off)
- [removeAllListeners](../wiki/api.user.NIMUser#removealllisteners)
- [setMaxListeners](../wiki/api.user.NIMUser#setmaxlisteners)
- [getMaxListeners](../wiki/api.user.NIMUser#getmaxlisteners)
- [listeners](../wiki/api.user.NIMUser#listeners)
- [rawListeners](../wiki/api.user.NIMUser#rawlisteners)
- [emit](../wiki/api.user.NIMUser#emit)
- [listenerCount](../wiki/api.user.NIMUser#listenercount)
- [prependListener](../wiki/api.user.NIMUser#prependlistener)
- [prependOnceListener](../wiki/api.user.NIMUser#prependoncelistener)
- [eventNames](../wiki/api.user.NIMUser#eventnames)
- [on](../wiki/api.user.NIMUser#on)
- [once](../wiki/api.user.NIMUser#once)
- [initEventHandlers](../wiki/api.user.NIMUser#initeventhandlers)
- [setBlack](../wiki/api.user.NIMUser#setblack)
- [setMute](../wiki/api.user.NIMUser#setmute)
- [getMutelist](../wiki/api.user.NIMUser#getmutelist)
- [getBlacklist](../wiki/api.user.NIMUser#getblacklist)
- [getUserNameCard](../wiki/api.user.NIMUser#getusernamecard)
- [getUserNameCardOnline](../wiki/api.user.NIMUser#getusernamecardonline)
- [updateMyUserNameCard](../wiki/api.user.NIMUser#updatemyusernamecard)
- [queryUserListByKeyword](../wiki/api.user.NIMUser#queryuserlistbykeyword)
- [updatePushToken](../wiki/api.user.NIMUser#updatepushtoken)

### Properties

- [errorMonitor](../wiki/api.user.NIMUser#errormonitor)
- [captureRejectionSymbol](../wiki/api.user.NIMUser#capturerejectionsymbol)
- [captureRejections](../wiki/api.user.NIMUser#capturerejections)
- [defaultMaxListeners](../wiki/api.user.NIMUser#defaultmaxlisteners)
- [user](../wiki/api.user.NIMUser#user)

### Constructors

- [constructor](../wiki/api.user.NIMUser#constructor)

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

▸ **addListener**(`eventName`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

node_modules/@types/node/events.d.ts:299

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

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

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

node_modules/@types/node/events.d.ts:439

___

### off

▸ **off**(`eventName`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

node_modules/@types/node/events.d.ts:444

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMUser`](../wiki/api.user.NIMUser)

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

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

node_modules/@types/node/events.d.ts:455

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMUser`](../wiki/api.user.NIMUser)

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

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/api.user.NIMUser#defaultmaxlisteners).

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

▸ **prependListener**(`eventName`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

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

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

node_modules/@types/node/events.d.ts:579

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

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

[`NIMUser`](../wiki/api.user.NIMUser)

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

▸ **on**(`event`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"specialRelationChange"`` |
| `listener` | () => `void` |

#### Returns

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

[ts/api/user.ts:11](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L11)

▸ **on**(`event`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"userNameCardChange"`` |
| `listener` | () => `void` |

#### Returns

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

[ts/api/user.ts:12](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L12)

___

### once

▸ **once**(`event`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"specialRelationChange"`` |
| `listener` | () => `void` |

#### Returns

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

[ts/api/user.ts:13](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L13)

▸ **once**(`event`, `listener`): [`NIMUser`](../wiki/api.user.NIMUser)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"userNameCardChange"`` |
| `listener` | () => `void` |

#### Returns

[`NIMUser`](../wiki/api.user.NIMUser)

#### Defined in

[ts/api/user.ts:14](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L14)

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

[ts/api/user.ts:25](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L25)

___

### setBlack

▸ **setBlack**(`accid`, `setBlack`, `cb`, `json_extension`): `boolean`

设置、取消设置黑名单

**`note`**
<pre>
200:成功
419:黑名单数量超过上限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 好友id |
| `setBlack` | `boolean` | - |
| `cb` | [`SetRelationCallback`](../wiki/def.user_def#setrelationcallback) |  |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/user.ts:41](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L41)

___

### setMute

▸ **setMute**(`accid`, `set_mute`, `cb`, `json_extension`): `boolean`

设置、取消设置静音名单

**`note`**
<pre>
200:成功
419:静音列表数量超过上限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 好友id |
| `set_mute` | `boolean` | 取消或设置 |
| `cb` | [`SetRelationCallback`](../wiki/def.user_def#setrelationcallback) |  |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/user.ts:57](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L57)

___

### getMutelist

▸ **getMutelist**(`cb`, `json_extension`): `void`

获得静音名单列表

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`GetSpecialListCallback`](../wiki/def.user_def#getspeciallistcallback) |  |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/user.ts:70](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L70)

___

### getBlacklist

▸ **getBlacklist**(`cb`, `json_extension`): `void`

获得黑名单名单

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`GetSpecialListCallback`](../wiki/def.user_def#getspeciallistcallback) |  |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/user.ts:79](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L79)

___

### getUserNameCard

▸ **getUserNameCard**(`accids`, `cb`, `json_extension`): `boolean`

获取本地的指定帐号的用户名片

**`note`**
<pre>
200:成功
414:参数错误
20000:还未初始化或初始化未正常完成
20001:还未登陆或登录未完成
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accids` | `string`[] |  |
| `cb` | [`GetUserNameCardCallback`](../wiki/def.user_def#getusernamecardcallback) | 操作结果回调 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

void 无返回值

#### Defined in

[ts/api/user.ts:96](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L96)

___

### getUserNameCardOnline

▸ **getUserNameCardOnline**(`accids`, `cb`, `json_extension`): `boolean`

在线查询指定帐号的用户名片

**`note`**
<pre>
200:成功
414:参数错误
20000:还未初始化或初始化未正常完成
20001:还未登陆或登录未完成
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accids` | `string`[] |  |
| `cb` | [`GetUserNameCardCallback`](../wiki/def.user_def#getusernamecardcallback) | 操作结果回调 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/user.ts:113](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L113)

___

### updateMyUserNameCard

▸ **updateMyUserNameCard**(`nameCard`, `cb`, `json_extension`): `boolean`

更新自己的用户名片

**`note`**
<pre>
200:成功
400:非法参数
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameCard` | [`UserNameCard`](../wiki/def.user_def.UserNameCard) | - |
| `cb` | [`UpdateMyUserNameCardCallback`](../wiki/def.user_def#updatemyusernamecardcallback) | 操作结果回调 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/user.ts:128](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L128)

___

### queryUserListByKeyword

▸ **queryUserListByKeyword**(`keyword`, `cb`, `json_extension`): `boolean`

获取本地的指定帐号的用户名片

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyword` | `string` | 要查询的关键字 |
| `cb` | [`GetUserNameCardCallback`](../wiki/def.user_def#getusernamecardcallback) | 操作结果回调 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/user.ts:138](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L138)

___

### updatePushToken

▸ **updatePushToken**(`cerName`, `token`, `type`): `void`

更新推送证书

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cerName` | `string` | - |
| `token` | `string` | 设备token |
| `type` | [`NINPushType`](../wiki/def.user_def.NINPushType) | 1： pushkit (仅iOS) 其他 apns 默认填0 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/user.ts:148](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L148)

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

### user

• **user**: [`NIMUserAPI`](../wiki/def.user_def.NIMUserAPI)

#### Defined in

[ts/api/user.ts:18](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L18)

## Constructors

### constructor

• **new NIMUser**()

#### Defined in

[ts/api/user.ts:19](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/user.ts#L19)
