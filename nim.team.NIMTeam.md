# Class: NIMTeam

[nim/team](../wiki/nim.team).NIMTeam

## Hierarchy

- `EventEmitter`

  ↳ **`NIMTeam`**

## Table of contents

### Methods

- [once](../wiki/nim.team.NIMTeam#once)
- [on](../wiki/nim.team.NIMTeam#on)
- [listenerCount](../wiki/nim.team.NIMTeam#listenercount)
- [getEventListeners](../wiki/nim.team.NIMTeam#geteventlisteners)
- [addListener](../wiki/nim.team.NIMTeam#addlistener)
- [removeListener](../wiki/nim.team.NIMTeam#removelistener)
- [off](../wiki/nim.team.NIMTeam#off)
- [removeAllListeners](../wiki/nim.team.NIMTeam#removealllisteners)
- [setMaxListeners](../wiki/nim.team.NIMTeam#setmaxlisteners)
- [getMaxListeners](../wiki/nim.team.NIMTeam#getmaxlisteners)
- [listeners](../wiki/nim.team.NIMTeam#listeners)
- [rawListeners](../wiki/nim.team.NIMTeam#rawlisteners)
- [emit](../wiki/nim.team.NIMTeam#emit)
- [listenerCount](../wiki/nim.team.NIMTeam#listenercount-1)
- [prependListener](../wiki/nim.team.NIMTeam#prependlistener)
- [prependOnceListener](../wiki/nim.team.NIMTeam#prependoncelistener)
- [eventNames](../wiki/nim.team.NIMTeam#eventnames)
- [on](../wiki/nim.team.NIMTeam#on-1)
- [once](../wiki/nim.team.NIMTeam#once-1)
- [initEventHandlers](../wiki/nim.team.NIMTeam#initeventhandlers)
- [createTeamAsync](../wiki/nim.team.NIMTeam#createteamasync)
- [inviteAsync](../wiki/nim.team.NIMTeam#inviteasync)
- [kickAsync](../wiki/nim.team.NIMTeam#kickasync)
- [leaveAsync](../wiki/nim.team.NIMTeam#leaveasync)
- [dismissAsync](../wiki/nim.team.NIMTeam#dismissasync)
- [updateTeamInfoAsync](../wiki/nim.team.NIMTeam#updateteaminfoasync)
- [applyJoinAsync](../wiki/nim.team.NIMTeam#applyjoinasync)
- [passJoinApplyAsync](../wiki/nim.team.NIMTeam#passjoinapplyasync)
- [rejectJoinApplyAsync](../wiki/nim.team.NIMTeam#rejectjoinapplyasync)
- [addManagersAsync](../wiki/nim.team.NIMTeam#addmanagersasync)
- [removeManagersAsync](../wiki/nim.team.NIMTeam#removemanagersasync)
- [transferTeamAsync](../wiki/nim.team.NIMTeam#transferteamasync)
- [updateMyPropertyAsync](../wiki/nim.team.NIMTeam#updatemypropertyasync)
- [updateOtherNickAsync](../wiki/nim.team.NIMTeam#updateothernickasync)
- [acceptInvitationAsync](../wiki/nim.team.NIMTeam#acceptinvitationasync)
- [rejectInvitationAsync](../wiki/nim.team.NIMTeam#rejectinvitationasync)
- [queryAllMyTeamsAsync](../wiki/nim.team.NIMTeam#queryallmyteamsasync)
- [queryAllMyTeamsInfoAsync](../wiki/nim.team.NIMTeam#queryallmyteamsinfoasync)
- [queryMyAllMemberInfosAsync](../wiki/nim.team.NIMTeam#querymyallmemberinfosasync)
- [queryTeamMembersAsync](../wiki/nim.team.NIMTeam#queryteammembersasync)
- [queryTeamMemberAsync](../wiki/nim.team.NIMTeam#queryteammemberasync)
- [queryTeamInfoAsync](../wiki/nim.team.NIMTeam#queryteaminfoasync)
- [queryTeamInfoOnlineAsync](../wiki/nim.team.NIMTeam#queryteaminfoonlineasync)
- [muteMemberAsync](../wiki/nim.team.NIMTeam#mutememberasync)
- [queryMuteListOnlineAsync](../wiki/nim.team.NIMTeam#querymutelistonlineasync)
- [muteAsync](../wiki/nim.team.NIMTeam#muteasync)
- [teamMsgAckRead](../wiki/nim.team.NIMTeam#teammsgackread)
- [teamMsgQueryUnreadList](../wiki/nim.team.NIMTeam#teammsgqueryunreadlist)
- [queryTeamMembersInvitor](../wiki/nim.team.NIMTeam#queryteammembersinvitor)
- [queryTeamInfoByKeywordAsync](../wiki/nim.team.NIMTeam#queryteaminfobykeywordasync)
- [updateTInfoLocal](../wiki/nim.team.NIMTeam#updatetinfolocal)
- [getTeamInfoBatchTrans](../wiki/nim.team.NIMTeam#getteaminfobatchtrans)
- [getTeaminfoList](../wiki/nim.team.NIMTeam#getteaminfolist)

### Properties

- [errorMonitor](../wiki/nim.team.NIMTeam#errormonitor)
- [captureRejectionSymbol](../wiki/nim.team.NIMTeam#capturerejectionsymbol)
- [captureRejections](../wiki/nim.team.NIMTeam#capturerejections)
- [defaultMaxListeners](../wiki/nim.team.NIMTeam#defaultmaxlisteners)
- [team](../wiki/nim.team.NIMTeam#team)

### Constructors

- [constructor](../wiki/nim.team.NIMTeam#constructor)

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

▸ **addListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

Alias for `emitter.on(eventName, listener)`.

**`Since`**

v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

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

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### off

▸ **off**(`eventName`, `listener`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

Alias for `emitter.removeListener()`.

**`Since`**

v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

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

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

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

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/nim.team.NIMTeam#defaultmaxlisteners).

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

▸ **prependListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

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

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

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

[`NIMTeam`](../wiki/nim.team.NIMTeam)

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

▸ **on**(`event`, `listener`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"teamEvent"`` |
| `listener` | (`result`: [`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)) => `void` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### once

▸ **once**(`event`, `listener`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"teamEvent"`` |
| `listener` | (`result`: [`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)) => `void` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

___

### createTeamAsync

▸ **createTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `jsonExtension`): `boolean`

创建群组

**`Note`**

<pre>
200:成功
810:如果创建的是高级群，返回810表示邀请成功并带上tinfo
414:成员不足
801:成员数超限制
404:成员中有非法用户
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) | - |
| `ids` | `string`[] | 邀请对象id |
| `invitationPostscript` | `string` | - |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 群通知的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### inviteAsync

▸ **inviteAsync**(`tid`, `ids`, `invitationPostscript`, `invitationAttachment`, `cb`, `jsonExtension`): `boolean`

邀请

**`Note`**

<pre>
200:成功
810:如果是高级群，返回810表示邀请成功并带上timetag
404:非法用户
801:群人数超限
802:没有权限
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `ids` | `string`[] | 邀请对象id |
| `invitationPostscript` | `string` | - |
| `invitationAttachment` | `string` | - |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### kickAsync

▸ **kickAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

踢人

**`Note`**

<pre>
200:成功
403:无超大群功能
414:踢人数量超限
802:群人数超限、不能踢自己
803:群不存在
804:用户不在群里面
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `ids` | `string`[] | 被踢对象id |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### leaveAsync

▸ **leaveAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

离开群

**`Note`**

<pre>
200:成功
403:无超大群功能
802:没有群权限、群主不能退群
803:群不存在
804:用户不在群里
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 离开群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### dismissAsync

▸ **dismissAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

解散群

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 解散群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### updateTeamInfoAsync

▸ **updateTeamInfoAsync**(`tid`, `info`, `cb`, `jsonExtension`): `boolean`

更新群信息

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) | - |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 更新群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### applyJoinAsync

▸ **applyJoinAsync**(`tid`, `reason`, `cb`, `jsonExtension`): `boolean`

申请入群

**`Note`**

<pre>
200:成功
802:群验证方式为拒绝所有人申请
808:申请成功，等待验证
809:已经在群里
801:人数限制
803:群不存在
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `reason` | `string` | 附言 |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 申请入群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### passJoinApplyAsync

▸ **passJoinApplyAsync**(`tid`, `applicantId`, `cb`, `jsonExtension`): `boolean`

同意入群申请

**`Note`**

<pre>
200:成功
509:操作已失效
809:已经在群里
801:人数限制
802:没有权限
803:群不存在
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `applicantId` | `string` | - |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 同意入群申请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### rejectJoinApplyAsync

▸ **rejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `jsonExtension`): `boolean`

拒绝入群申请

**`Note`**

<pre>
200:成功，如果用户处于申请状态则会通知申请用户被拒绝
509:操作已失效
802:没有权限
803:群不存在
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `applicantId` | `string` | - |
| `reason` | `string` | 附言 |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 拒绝入群申请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### addManagersAsync

▸ **addManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

添加管理员

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `ids` | `string`[] | 管理员id |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 添加管理员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### removeManagersAsync

▸ **removeManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

删除管理员

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `ids` | `string`[] | 管理员id |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 删除管理员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### transferTeamAsync

▸ **transferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `jsonExtension`): `boolean`

移交群主

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
805:群类型不对
806:群数量上限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `newOwnerId` | `string` | - |
| `isLeave` | `boolean` | - |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 移交群主的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### updateMyPropertyAsync

▸ **updateMyPropertyAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

更新自己的群属性

**`Note`**

<pre>
200:成功
803:群不存在
804:不在群里
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) | 群成员属性 |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 更新自己的群属性的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### updateOtherNickAsync

▸ **updateOtherNickAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

修改别人的群昵称

**`Note`**

<pre>
200:成功
803:群不存在
804:不在群里
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) | 群成员属性 |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 修改别人的群昵称的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### acceptInvitationAsync

▸ **acceptInvitationAsync**(`tid`, `inviterId`, `cb`, `jsonExtension`): `boolean`

接受邀请

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `inviterId` | `string` | - |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 接受邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### rejectInvitationAsync

▸ **rejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `jsonExtension`): `boolean`

拒绝邀请

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `inviterId` | `string` | - |
| `reason` | `string` | 附言 |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 拒绝邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### queryAllMyTeamsAsync

▸ **queryAllMyTeamsAsync**(`cb`, `jsonExtension`): `void`

查询所有群

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`QueryAllMyTeamsCallback`](../wiki/nim_def.team_def#queryallmyteamscallback) | 查询所有群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### queryAllMyTeamsInfoAsync

▸ **queryAllMyTeamsInfoAsync**(`cb`, `jsonExtension`): `void`

查询所有群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`QueryAllMyTeamsInfoCallback`](../wiki/nim_def.team_def#queryallmyteamsinfocallback) | 查询所有群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### queryMyAllMemberInfosAsync

▸ **queryMyAllMemberInfosAsync**(`cb`, `jsonExtension`): `void`

查询所有群里我的成员信息（使用场景：获取了所有群列表后，需要查询自己在每个群里自己的成员信息，使用成员信息里的bits字段，可以判断当某个群发来消息后，是否做消息通知）

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`QueryTeamMyAllMemberInfosCallback`](../wiki/nim_def.team_def#queryteammyallmemberinfoscallback) | 查询所有群里我的成员信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### queryTeamMembersAsync

▸ **queryTeamMembersAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

查询群成员

**`Note`**

<pre>
200:成功
406:没有变化
802:没有权限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`QueryTeamMembersCallback`](../wiki/nim_def.team_def#queryteammemberscallback) | 查询群成员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### queryTeamMemberAsync

▸ **queryTeamMemberAsync**(`tid`, `id`, `cb`, `jsonExtension`): `void`

查询(单个)群成员信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `id` | `string` | 群成员id |
| `cb` | [`QueryTeamMemberCallback`](../wiki/nim_def.team_def#queryteammembercallback) | 查询群成员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

boolean 检查参数如果不符合要求则返回失败

___

### queryTeamInfoAsync

▸ **queryTeamInfoAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

查询群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`QueryTeamInfoCallback`](../wiki/nim_def.team_def#queryteaminfocallback) | 查询群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### queryTeamInfoOnlineAsync

▸ **queryTeamInfoOnlineAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

获取群信息（从服务器获取）

**`Note`**

<pre>
200:成功
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 获取群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### muteMemberAsync

▸ **muteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `jsonExtension`): `boolean`

禁言/解除禁言

**`Note`**

<pre>
200:成功
404:禁言对象不存在
414:参数错误
803:群不存在
802:没有权限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `member_id` | `string` | 操作对象id |
| `set_mute` | `boolean` | 禁言/解除禁言 |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### queryMuteListOnlineAsync

▸ **queryMuteListOnlineAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

获取群禁言成员列表

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`QueryTeamMembersOnlineCallback`](../wiki/nim_def.team_def#queryteammembersonlinecallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### muteAsync

▸ **muteAsync**(`tid`, `set_mute`, `cb`, `jsonExtension`): `boolean`

群禁言/解除群禁言

**`Note`**

<pre>
200:成功
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `set_mute` | `boolean` | 禁言/解除禁言 |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败.

___

### teamMsgAckRead

▸ **teamMsgAckRead**(`tid`, `msgs`, `cb`, `jsonExtension`): `void`

群消息回执

**`Note`**

<pre>
200:成功
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `msgs` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[] | 需要发送消息回执的群消息 |
| `cb` | [`TeamMsgAckReadCallback`](../wiki/nim_def.team_def#teammsgackreadcallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### teamMsgQueryUnreadList

▸ **teamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `jsonExtension`): `void`

根据指定 ID 获取群组消息已读未读情况

**`Note`**

<pre>
200:成功
414:参数错误
</pre>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `accids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

void 无返回值

___

### queryTeamMembersInvitor

▸ **queryTeamMembersInvitor**(`tid`, `members`, `cb`): `void`

查询群成员的邀请人 accid 由接口 原 TeamQueryTeamMembersInvitor方法

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `members` | `string`[] | 要查询 的群成员accid列表 |
| `cb` | [`QueryTeamMembersInvitorCallback`](../wiki/nim_def.team_def#queryteammembersinvitorcallback) | 回调函数 |

#### Returns

`void`

void 无返回值

___

### queryTeamInfoByKeywordAsync

▸ **queryTeamInfoByKeywordAsync**(`keyword`, `cb`, `jsonExtension`): `boolean`

查询群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyword` | `string` | 要查询的关键字 |
| `cb` | [`QueryTeamsInfoCallback`](../wiki/nim_def.team_def#queryteamsinfocallback) | 查询群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

boolean 检查参数如果不符合要求则返回失败

___

### updateTInfoLocal

▸ **updateTInfoLocal**(`infos`, `cb`, `jsonExtension`): `void`

更新群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `infos` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] | - |
| `cb` | [`UpdateTInfoLocalCallback`](../wiki/nim_def.team_def#updatetinfolocalcallback) | 更新群信息的回调函数,回调中会指明更新成功与失败的群ID |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void

___

### getTeamInfoBatchTrans

▸ **getTeamInfoBatchTrans**(`cb`, `time_tag`, `jsonExtension`): `void`

查询所有群

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`GetTeamInfoBatchSFTransCallback`](../wiki/nim_def.team_def#getteaminfobatchsftranscallback) | 查询所有群的回调函数 |
| `time_tag` | `number` | 时间戳，没有特殊需求此参数赋0 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

___

### getTeaminfoList

▸ **getTeaminfoList**(`tids`, `cb`): `void`

查询给定的一组群ID详细信息

**`Note`**

<pre>
200:成功
414:参数错误
816:部分成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tids` | `string`[] | - |
| `cb` | [`GetTeamInfoListCallback`](../wiki/nim_def.team_def#getteaminfolistcallback) | 查询给定的一组群ID详细信息的回调模板 |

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

### team

• **team**: [`NIMTeamAPI`](../wiki/nim_def.team_def.NIMTeamAPI)

#### Defined in

[ts/nim/team.ts:32](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim/team.ts#L32)

## Constructors

### constructor

• **new NIMTeam**()
