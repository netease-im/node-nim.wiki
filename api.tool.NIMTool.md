# Class: NIMTool

[api/tool](../wiki/api.tool).NIMTool

## Hierarchy

- `EventEmitter`

  ↳ **`NIMTool`**

## Table of contents

### Methods

- [once](../wiki/api.tool.NIMTool#once)
- [on](../wiki/api.tool.NIMTool#on)
- [listenerCount](../wiki/api.tool.NIMTool#listenercount)
- [getEventListeners](../wiki/api.tool.NIMTool#geteventlisteners)
- [addListener](../wiki/api.tool.NIMTool#addlistener)
- [on](../wiki/api.tool.NIMTool#on)
- [once](../wiki/api.tool.NIMTool#once)
- [removeListener](../wiki/api.tool.NIMTool#removelistener)
- [off](../wiki/api.tool.NIMTool#off)
- [removeAllListeners](../wiki/api.tool.NIMTool#removealllisteners)
- [setMaxListeners](../wiki/api.tool.NIMTool#setmaxlisteners)
- [getMaxListeners](../wiki/api.tool.NIMTool#getmaxlisteners)
- [listeners](../wiki/api.tool.NIMTool#listeners)
- [rawListeners](../wiki/api.tool.NIMTool#rawlisteners)
- [emit](../wiki/api.tool.NIMTool#emit)
- [listenerCount](../wiki/api.tool.NIMTool#listenercount)
- [prependListener](../wiki/api.tool.NIMTool#prependlistener)
- [prependOnceListener](../wiki/api.tool.NIMTool#prependoncelistener)
- [eventNames](../wiki/api.tool.NIMTool#eventnames)
- [initEventHandlers](../wiki/api.tool.NIMTool#initeventhandlers)
- [getUserAppdataDir](../wiki/api.tool.NIMTool#getuserappdatadir)
- [getSpecificAppdataDir](../wiki/api.tool.NIMTool#getspecificappdatadir)
- [getLocalAppdataDir](../wiki/api.tool.NIMTool#getlocalappdatadir)
- [getCurModuleDir](../wiki/api.tool.NIMTool#getcurmoduledir)
- [getMd5](../wiki/api.tool.NIMTool#getmd5)
- [getFileMd5](../wiki/api.tool.NIMTool#getfilemd5)
- [getUuid](../wiki/api.tool.NIMTool#getuuid)
- [getAudioTextAsync](../wiki/api.tool.NIMTool#getaudiotextasync)
- [filterClientAntispam](../wiki/api.tool.NIMTool#filterclientantispam)

### Properties

- [errorMonitor](../wiki/api.tool.NIMTool#errormonitor)
- [captureRejectionSymbol](../wiki/api.tool.NIMTool#capturerejectionsymbol)
- [captureRejections](../wiki/api.tool.NIMTool#capturerejections)
- [defaultMaxListeners](../wiki/api.tool.NIMTool#defaultmaxlisteners)
- [tool](../wiki/api.tool.NIMTool#tool)

### Constructors

- [constructor](../wiki/api.tool.NIMTool#constructor)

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

### addListener

▸ **addListener**(`eventName`, `listener`): [`NIMTool`](../wiki/api.tool.NIMTool)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.addListener

#### Defined in

node_modules/@types/node/events.d.ts:299

___

### on

▸ **on**(`eventName`, `listener`): [`NIMTool`](../wiki/api.tool.NIMTool)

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

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:330

___

### once

▸ **once**(`eventName`, `listener`): [`NIMTool`](../wiki/api.tool.NIMTool)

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

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:359

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMTool`](../wiki/api.tool.NIMTool)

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

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.removeListener

#### Defined in

node_modules/@types/node/events.d.ts:439

___

### off

▸ **off**(`eventName`, `listener`): [`NIMTool`](../wiki/api.tool.NIMTool)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.off

#### Defined in

node_modules/@types/node/events.d.ts:444

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMTool`](../wiki/api.tool.NIMTool)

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

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.removeAllListeners

#### Defined in

node_modules/@types/node/events.d.ts:455

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMTool`](../wiki/api.tool.NIMTool)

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

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/api.tool.NIMTool#defaultmaxlisteners).

**`since`** v1.0.0

#### Returns

`number`

#### Inherited from

ev.EventEmitter.getMaxListeners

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

#### Inherited from

ev.EventEmitter.listeners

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

#### Inherited from

ev.EventEmitter.rawListeners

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

#### Inherited from

ev.EventEmitter.emit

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

#### Inherited from

ev.EventEmitter.listenerCount

#### Defined in

node_modules/@types/node/events.d.ts:561

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`NIMTool`](../wiki/api.tool.NIMTool)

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

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.prependListener

#### Defined in

node_modules/@types/node/events.d.ts:579

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMTool`](../wiki/api.tool.NIMTool)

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

[`NIMTool`](../wiki/api.tool.NIMTool)

#### Inherited from

ev.EventEmitter.prependOnceListener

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

#### Inherited from

ev.EventEmitter.eventNames

#### Defined in

node_modules/@types/node/events.d.ts:614

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

[ts/api/tool.ts:13](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L13)

___

### getUserAppdataDir

▸ **getUserAppdataDir**(`appAccount`): `string`

获取SDK里app account对应的app data目录（各个帐号拥有独立的目录，其父目录相同）

#### Parameters

| Name | Type |
| :------ | :------ |
| `appAccount` | `string` |

#### Returns

`string`

std::string 返回的目录路径(UTF8)

#### Defined in

[ts/api/tool.ts:21](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L21)

___

### getSpecificAppdataDir

▸ **getSpecificAppdataDir**(`appAccount`, `appdataType`): `string`

获取SDK里app account对应的具体类型的app data目录（如图片消息文件存放目录，语音消息文件存放目录等），需要调用nim_free_buf(void *data)释放内存

#### Parameters

| Name | Type |
| :------ | :------ |
| `appAccount` | `string` |
| `appdataType` | [`NIMAppDataType`](../wiki/def.tool_def.NIMAppDataType) |

#### Returns

`string`

std::string返回的目录路径（目录可能未生成，需要app自行判断是否已生成）

#### Defined in

[ts/api/tool.ts:30](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L30)

___

### getLocalAppdataDir

▸ **getLocalAppdataDir**(): `string`

获取本地存储路径

#### Returns

`string`

std::string 返回的目录路径(UTF8)

#### Defined in

[ts/api/tool.ts:37](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L37)

___

### getCurModuleDir

▸ **getCurModuleDir**(): `string`

获取安装目录（SDK DLL所在的当前目录）

#### Returns

`string`

std::string 返回的目录路径(UTF8)

#### Defined in

[ts/api/tool.ts:44](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L44)

___

### getMd5

▸ **getMd5**(`input`): `string`

计算md5

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input` | `string` | 需要计算md5的内容 |

#### Returns

`string`

std::string 返回的md5

#### Defined in

[ts/api/tool.ts:52](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L52)

___

### getFileMd5

▸ **getFileMd5**(`filePath`): `string`

计算文件的md5

#### Parameters

| Name | Type |
| :------ | :------ |
| `filePath` | `string` |

#### Returns

`string`

std::string 返回的md5

#### Defined in

[ts/api/tool.ts:60](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L60)

___

### getUuid

▸ **getUuid**(): `string`

生成UUID

#### Returns

`string`

std::string 返回的UUID

#### Defined in

[ts/api/tool.ts:67](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L67)

___

### getAudioTextAsync

▸ **getAudioTextAsync**(`audioInfo`, `cb`, `json_extension`): `boolean`

语音转文字

**`note`**
<pre>
200:成功
403:没有权限
414:参数错误
500:未知错误
6101:语音转码解析失败
6102:语音时长过长（超过60s
6103:服务不可用
6104:audioUrl不合法
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `audioInfo` | [`AudioInfo`](../wiki/def.tool_def.AudioInfo) | - |
| `cb` | [`GetAudioTextCallback`](../wiki/def.tool_def#getaudiotextcallback) | 语音转文字回调 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/tool.ts:88](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L88)

___

### filterClientAntispam

▸ **filterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

客户端本地反垃圾

**`note`**
<pre>
回调函数ret
1：敏感词已被替换；
2：含有敏感词不允许发送；
3：需要将内容设置在消息结构的反垃圾字段里，由服务器过滤
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `text` | `string` | 文本内容，UTF-8 |
| `replaceString` | `string` | - |
| `libName` | `string` | - |
| `cb` | [`FilterClientAntispamCallback`](../wiki/def.tool_def#filterclientantispamcallback) | - |

#### Returns

`void`

#### Defined in

[ts/api/tool.ts:106](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L106)

## Properties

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

### tool

• **tool**: [`NIMToolAPI`](../wiki/def.tool_def.NIMToolAPI)

#### Defined in

[ts/api/tool.ts:6](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L6)

## Constructors

### constructor

• **new NIMTool**()

#### Overrides

ev.EventEmitter.constructor

#### Defined in

[ts/api/tool.ts:7](https://github.com/netease-im/node-nim/blob/4a1615b/ts/api/tool.ts#L7)
