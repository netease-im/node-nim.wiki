# Class: NIMClient

[api/client](../wiki/api.client).NIMClient

## Hierarchy

- `EventEmitter`

  ↳ **`NIMClient`**

## Table of contents

### Constructors

- [constructor](../wiki/api.client.NIMClient#constructor)

### Properties

- [client](../wiki/api.client.NIMClient#client)
- [captureRejectionSymbol](../wiki/api.client.NIMClient#capturerejectionsymbol)
- [captureRejections](../wiki/api.client.NIMClient#capturerejections)
- [defaultMaxListeners](../wiki/api.client.NIMClient#defaultmaxlisteners)
- [errorMonitor](../wiki/api.client.NIMClient#errormonitor)

### Methods

- [addListener](../wiki/api.client.NIMClient#addlistener)
- [cleanUp](../wiki/api.client.NIMClient#cleanup)
- [emit](../wiki/api.client.NIMClient#emit)
- [eventNames](../wiki/api.client.NIMClient#eventnames)
- [getCurrentUserAccount](../wiki/api.client.NIMClient#getcurrentuseraccount)
- [getLoginState](../wiki/api.client.NIMClient#getloginstate)
- [getMaxListeners](../wiki/api.client.NIMClient#getmaxlisteners)
- [getMultiportPushConfigAsync](../wiki/api.client.NIMClient#getmultiportpushconfigasync)
- [getSDKConfig](../wiki/api.client.NIMClient#getsdkconfig)
- [getSDKVersion](../wiki/api.client.NIMClient#getsdkversion)
- [getServerCurrentTime](../wiki/api.client.NIMClient#getservercurrenttime)
- [init](../wiki/api.client.NIMClient#init)
- [initEventHandler](../wiki/api.client.NIMClient#initeventhandler)
- [kickOtherClient](../wiki/api.client.NIMClient#kickotherclient)
- [listenerCount](../wiki/api.client.NIMClient#listenercount)
- [listeners](../wiki/api.client.NIMClient#listeners)
- [login](../wiki/api.client.NIMClient#login)
- [loginCustomDataToJson](../wiki/api.client.NIMClient#logincustomdatatojson)
- [logout](../wiki/api.client.NIMClient#logout)
- [off](../wiki/api.client.NIMClient#off)
- [on](../wiki/api.client.NIMClient#on)
- [once](../wiki/api.client.NIMClient#once)
- [prependListener](../wiki/api.client.NIMClient#prependlistener)
- [prependOnceListener](../wiki/api.client.NIMClient#prependoncelistener)
- [rawListeners](../wiki/api.client.NIMClient#rawlisteners)
- [relogin](../wiki/api.client.NIMClient#relogin)
- [removeAllListeners](../wiki/api.client.NIMClient#removealllisteners)
- [removeListener](../wiki/api.client.NIMClient#removelistener)
- [setMaxListeners](../wiki/api.client.NIMClient#setmaxlisteners)
- [setMultiportPushConfigAsync](../wiki/api.client.NIMClient#setmultiportpushconfigasync)
- [getEventListeners](../wiki/api.client.NIMClient#geteventlisteners)
- [listenerCount](../wiki/api.client.NIMClient#listenercount)
- [on](../wiki/api.client.NIMClient#on)
- [once](../wiki/api.client.NIMClient#once)

## Constructors

### constructor

• **new NIMClient**()

#### Overrides

ev.EventEmitter.constructor

#### Defined in

[ts/api/client.ts:20](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L20)

## Properties

### client

• **client**: [`NIMClientAPI`](../wiki/def.client_def.NIMClientAPI)

#### Defined in

[ts/api/client.ts:19](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L19)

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

## Methods

### addListener

▸ **addListener**(`eventName`, `listener`): [`NIMClient`](../wiki/api.client.NIMClient)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.addListener

#### Defined in

node_modules/@types/node/events.d.ts:299

___

### cleanUp

▸ **cleanUp**(`json_extension`): `void`

NIM SDK清理

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/client.ts:168](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L168)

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

### getCurrentUserAccount

▸ **getCurrentUserAccount**(): `string`

获取当前登录的用户账号(accid)

**`note`** 没有登录时将返回空字符串

#### Returns

`string`

string 当前登录的用户账号(accid)

#### Defined in

[ts/api/client.ts:262](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L262)

___

### getLoginState

▸ **getLoginState**(`json_extension`): [`NIMLoginState`](../wiki/def.client_def.NIMLoginState)

获取客户端登录状态

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

[`NIMLoginState`](../wiki/def.client_def.NIMLoginState)

NIMLoginState 登录状态

#### Defined in

[ts/api/client.ts:192](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L192)

___

### getMaxListeners

▸ **getMaxListeners**(): `number`

Returns the current max listener value for the `EventEmitter` which is either
set by `emitter.setMaxListeners(n)` or defaults to [defaultMaxListeners](../wiki/api.client.NIMClient#defaultmaxlisteners).

**`since`** v1.0.0

#### Returns

`number`

#### Inherited from

ev.EventEmitter.getMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:471

___

### getMultiportPushConfigAsync

▸ **getMultiportPushConfigAsync**(`cb`, `json_extension`): `void`

获得多端推送设置

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/def.client_def.NIMSyncMultiportPushConfigCallback) | 回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void

#### Defined in

[ts/api/client.ts:233](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L233)

___

### getSDKConfig

▸ **getSDKConfig**(): [`NIMSDKConfig`](../wiki/def.client_def.NIMSDKConfig)

获取SDK配置

#### Returns

[`NIMSDKConfig`](../wiki/def.client_def.NIMSDKConfig)

SDKConfig 返回值SDKConfig的引用 const类型，不可试图修改

#### Defined in

[ts/api/client.ts:175](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L175)

___

### getSDKVersion

▸ **getSDKVersion**(): `string`

获取SDK版本号

#### Returns

`string`

string 版本号

#### Defined in

[ts/api/client.ts:240](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L240)

___

### getServerCurrentTime

▸ **getServerCurrentTime**(`cb`, `calcLocal`): `void`

获取当前服务器时间

**`note`**
<pre>
由于网络上/下行的原因，返回的时间会存在一定误差，
当 calc_local == false 时,如果跟上次调用该方法的时间间隔小于1000ms，SDK会采用 calc_local == true
时的方案以减少服务端的压力，并会在回调中指明返回的时间是由本地计算的。 如果返回 code != 200,同样会返回一个本地计算结果
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`NIMGetServerCurrentTimeCallback`](../wiki/def.client_def.NIMGetServerCurrentTimeCallback) | 操作结果的回调函数 |
| `calcLocal` | `boolean` | - |

#### Returns

`void`

void

#### Defined in

[ts/api/client.ts:255](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L255)

___

### init

▸ **init**(`appKey`, `appDataDir`, `appInstallDir`, `config`): `boolean`

NIM SDK初始化

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `appKey` | `string` | 应用注册的APP KEY |
| `appDataDir` | `string` | 推荐用户目录放置在系统目录{AppData\Local}，默认只需要传入目录名，SDK会默认在系统目录下创建该级用户目录。如果要使用其他自定义路径，需传入绝对路径路径，并确保该目录有正确的读写权限。 |
| `appInstallDir` | `string` | SDK动态库所在的目录全路径（如果传入为空，则按照默认规则搜索该动态库） |
| `config` | [`NIMSDKConfig`](../wiki/def.client_def.NIMSDKConfig) | 初始化参数 |

#### Returns

`boolean`

bool 返回值true: 成功， false: 失败

#### Defined in

[ts/api/client.ts:113](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L113)

___

### initEventHandler

▸ **initEventHandler**(): `void`

#### Returns

`void`

#### Defined in

[ts/api/client.ts:26](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L26)

___

### kickOtherClient

▸ **kickOtherClient**(`clients`): `void`

将本帐号的其他端踢下线

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `clients` | `string`[] | 设备标识 |

#### Returns

`void`

bool 检查参数如果不符合要求则返回失败, 接口调用成功后的结果通过注册RegKickOtherClientCb回调得到

#### Defined in

[ts/api/client.ts:208](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L208)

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

### login

▸ **login**(`appKey`, `account`, `password`, `cb`, `json_extension`): `boolean`

NIM客户端登录

**`note`**
<pre>
200:成功
302:账号或密码错误
403:禁止操作
408:请求超时
414:参数错误
415:网络连接出现错误
416:频率超限
422:账号被禁用
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `appKey` | `string` |  |
| `account` | `string` | 帐号 |
| `password` | `string` | 密码 |
| `cb` | [`NIMLoginCallback`](../wiki/def.client_def.NIMLoginCallback) | 登录流程的回调函数 |
| `json_extension` | `string` | json扩展参数（v5.7.0 项目增加自定义参数字段） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/client.ts:139](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L139)

___

### loginCustomDataToJson

▸ **loginCustomDataToJson**(`customData`): `string`

将login 自定义数据 转换到 LoginParams json格式字符串

**`param[out]`** loginParams json 格式字符串

#### Parameters

| Name | Type |
| :------ | :------ |
| `customData` | `string` |

#### Returns

`string`

json 格式字符串

#### Defined in

[ts/api/client.ts:184](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L184)

___

### logout

▸ **logout**(`logoutType`, `cb`, `json_extension`): `void`

NIM客户端注销/退出

**`note`**
<pre>
200:成功
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `logoutType` | [`NIMLogoutType`](../wiki/def.client_def.NIMLogoutType) | Logout操作类型，其定义见nim_client_def.h |
| `cb` | [`NIMLogoutCallback`](../wiki/def.client_def.NIMLogoutCallback) | 注销/退出的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/client.ts:158](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L158)

___

### off

▸ **off**(`eventName`, `listener`): [`NIMClient`](../wiki/api.client.NIMClient)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.off

#### Defined in

node_modules/@types/node/events.d.ts:444

___

### on

▸ **on**(`eventName`, `listener`): [`NIMClient`](../wiki/api.client.NIMClient)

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

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:330

___

### once

▸ **once**(`eventName`, `listener`): [`NIMClient`](../wiki/api.client.NIMClient)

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

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:359

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`NIMClient`](../wiki/api.client.NIMClient)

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

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.prependListener

#### Defined in

node_modules/@types/node/events.d.ts:579

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMClient`](../wiki/api.client.NIMClient)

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

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.prependOnceListener

#### Defined in

node_modules/@types/node/events.d.ts:595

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

### relogin

▸ **relogin**(`json_extension`): `void`

NIM客户端手动重连（注意 APP需要统一处理自动重连/手动重连的回调，因为如果处于某次自动重连的过程中调用手动重连接口，不起作用！）

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/client.ts:200](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L200)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMClient`](../wiki/api.client.NIMClient)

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

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.removeAllListeners

#### Defined in

node_modules/@types/node/events.d.ts:455

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMClient`](../wiki/api.client.NIMClient)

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

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.removeListener

#### Defined in

node_modules/@types/node/events.d.ts:439

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMClient`](../wiki/api.client.NIMClient)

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

[`NIMClient`](../wiki/api.client.NIMClient)

#### Inherited from

ev.EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### setMultiportPushConfigAsync

▸ **setMultiportPushConfigAsync**(`switch_on`, `cb`, `json_extension`): `void`

(全局回调)设置多端推送

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `switch_on` | `boolean` | 开关 |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/def.client_def.NIMSyncMultiportPushConfigCallback) | 回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void

#### Defined in

[ts/api/client.ts:222](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client.ts#L222)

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
