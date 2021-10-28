# Class: NIMTeam

[api/team](../wiki/api.team).NIMTeam

## Hierarchy

- `EventEmitter`

  ↳ **`NIMTeam`**

## Table of contents

### Constructors

- [constructor](../wiki/api.team.NIMTeam#constructor)

### Properties

- [team](../wiki/api.team.NIMTeam#team)
- [captureRejectionSymbol](../wiki/api.team.NIMTeam#capturerejectionsymbol)
- [captureRejections](../wiki/api.team.NIMTeam#capturerejections)
- [defaultMaxListeners](../wiki/api.team.NIMTeam#defaultmaxlisteners)
- [errorMonitor](../wiki/api.team.NIMTeam#errormonitor)

### Methods

- [acceptInvitationAsync](../wiki/api.team.NIMTeam#acceptinvitationasync)
- [addListener](../wiki/api.team.NIMTeam#addlistener)
- [addManagersAsync](../wiki/api.team.NIMTeam#addmanagersasync)
- [applyJoinAsync](../wiki/api.team.NIMTeam#applyjoinasync)
- [createTeamAsync](../wiki/api.team.NIMTeam#createteamasync)
- [dismissAsync](../wiki/api.team.NIMTeam#dismissasync)
- [emit](../wiki/api.team.NIMTeam#emit)
- [eventNames](../wiki/api.team.NIMTeam#eventnames)
- [getMaxListeners](../wiki/api.team.NIMTeam#getmaxlisteners)
- [getTeamInfoBatchTrans](../wiki/api.team.NIMTeam#getteaminfobatchtrans)
- [getTeaminfoList](../wiki/api.team.NIMTeam#getteaminfolist)
- [initEventHandler](../wiki/api.team.NIMTeam#initeventhandler)
- [inviteAsync](../wiki/api.team.NIMTeam#inviteasync)
- [kickAsync](../wiki/api.team.NIMTeam#kickasync)
- [leaveAsync](../wiki/api.team.NIMTeam#leaveasync)
- [listenerCount](../wiki/api.team.NIMTeam#listenercount)
- [listeners](../wiki/api.team.NIMTeam#listeners)
- [muteAsync](../wiki/api.team.NIMTeam#muteasync)
- [muteMemberAsync](../wiki/api.team.NIMTeam#mutememberasync)
- [off](../wiki/api.team.NIMTeam#off)
- [on](../wiki/api.team.NIMTeam#on)
- [once](../wiki/api.team.NIMTeam#once)
- [passJoinApplyAsync](../wiki/api.team.NIMTeam#passjoinapplyasync)
- [prependListener](../wiki/api.team.NIMTeam#prependlistener)
- [prependOnceListener](../wiki/api.team.NIMTeam#prependoncelistener)
- [queryAllMyTeamsAsync](../wiki/api.team.NIMTeam#queryallmyteamsasync)
- [queryAllMyTeamsInfoAsync](../wiki/api.team.NIMTeam#queryallmyteamsinfoasync)
- [queryMuteListOnlineAsync](../wiki/api.team.NIMTeam#querymutelistonlineasync)
- [queryMyAllMemberInfosAsync](../wiki/api.team.NIMTeam#querymyallmemberinfosasync)
- [queryTeamInfoAsync](../wiki/api.team.NIMTeam#queryteaminfoasync)
- [queryTeamInfoByKeywordAsync](../wiki/api.team.NIMTeam#queryteaminfobykeywordasync)
- [queryTeamInfoOnlineAsync](../wiki/api.team.NIMTeam#queryteaminfoonlineasync)
- [queryTeamMemberAsync](../wiki/api.team.NIMTeam#queryteammemberasync)
- [queryTeamMembersAsync](../wiki/api.team.NIMTeam#queryteammembersasync)
- [queryTeamMembersInvitor](../wiki/api.team.NIMTeam#queryteammembersinvitor)
- [rawListeners](../wiki/api.team.NIMTeam#rawlisteners)
- [rejectInvitationAsync](../wiki/api.team.NIMTeam#rejectinvitationasync)
- [rejectJoinApplyAsync](../wiki/api.team.NIMTeam#rejectjoinapplyasync)
- [removeAllListeners](../wiki/api.team.NIMTeam#removealllisteners)
- [removeListener](../wiki/api.team.NIMTeam#removelistener)
- [removeManagersAsync](../wiki/api.team.NIMTeam#removemanagersasync)
- [setMaxListeners](../wiki/api.team.NIMTeam#setmaxlisteners)
- [teamMsgAckRead](../wiki/api.team.NIMTeam#teammsgackread)
- [teamMsgQueryUnreadList](../wiki/api.team.NIMTeam#teammsgqueryunreadlist)
- [transferTeamAsync](../wiki/api.team.NIMTeam#transferteamasync)
- [updateMyPropertyAsync](../wiki/api.team.NIMTeam#updatemypropertyasync)
- [updateOtherNickAsync](../wiki/api.team.NIMTeam#updateothernickasync)
- [updateTInfoLocal](../wiki/api.team.NIMTeam#updatetinfolocal)
- [updateTeamInfoAsync](../wiki/api.team.NIMTeam#updateteaminfoasync)
- [getEventListeners](../wiki/api.team.NIMTeam#geteventlisteners)
- [listenerCount](../wiki/api.team.NIMTeam#listenercount)
- [on](../wiki/api.team.NIMTeam#on)
- [once](../wiki/api.team.NIMTeam#once)

## Constructors

### constructor

• **new NIMTeam**()

#### Overrides

ev.EventEmitter.constructor

#### Defined in

[ts/api/team.ts:8](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L8)

## Properties

### team

• **team**: [`NIMTeamAPI`](../wiki/def.team_def.NIMTeamAPI)

#### Defined in

[ts/api/team.ts:7](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L7)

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

### acceptInvitationAsync

▸ **acceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

接受邀请

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 接受邀请的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:347](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L347)

___

### addListener

▸ **addListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/api.team.NIMTeam)

Alias for `emitter.on(eventName, listener)`.

**`since`** v0.1.26

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.addListener

#### Defined in

node_modules/@types/node/events.d.ts:299

___

### addManagersAsync

▸ **addManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

添加管理员

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 添加管理员的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:243](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L243)

___

### applyJoinAsync

▸ **applyJoinAsync**(`tid`, `reason`, `cb`, `json_extension`): `boolean`

申请入群

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 申请入群的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:174](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L174)

___

### createTeamAsync

▸ **createTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `json_extension`): `boolean`

创建群组

**`note`**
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
| `info` | [`NIMTeamInfo`](../wiki/def.team_def.NIMTeamInfo) | - |
| `ids` | `string`[] | 邀请对象id |
| `invitationPostscript` | `string` | - |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 群通知的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:41](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L41)

___

### dismissAsync

▸ **dismissAsync**(`tid`, `cb`, `json_extension`): `boolean`

解散群

**`note`**
<pre>
200:成功
802:没有权限
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 解散群的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:131](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L131)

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

### getTeamInfoBatchTrans

▸ **getTeamInfoBatchTrans**(`cb`, `time_tag`, `json_extension`): `void`

查询所有群

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`NIMGetTeamInfoBatchSFTransCallback`](../wiki/def.team_def.NIMGetTeamInfoBatchSFTransCallback) | 查询所有群的回调函数 |
| `time_tag` | `number` | 时间戳，没有特殊需求此参数赋0 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:604](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L604)

___

### getTeaminfoList

▸ **getTeaminfoList**(`tids`, `cb`): `void`

查询给定的一组群ID详细信息

**`note`**
<pre>
200:成功
414:参数错误
816:部分成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tids` | `string`[] | - |
| `cb` | [`NIMGetTeamInfoListCallback`](../wiki/def.team_def.NIMGetTeamInfoListCallback) | 查询给定的一组群ID详细信息的回调模板 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:619](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L619)

___

### initEventHandler

▸ **initEventHandler**(): `void`

#### Returns

`void`

#### Defined in

[ts/api/team.ts:14](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L14)

___

### inviteAsync

▸ **inviteAsync**(`tid`, `ids`, `invitationPostscript`, `invitationAttachment`, `cb`, `json_extension`): `boolean`

邀请

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 邀请的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:67](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L67)

___

### kickAsync

▸ **kickAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

踢人

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 踢人的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:92](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L92)

___

### leaveAsync

▸ **leaveAsync**(`tid`, `cb`, `json_extension`): `boolean`

离开群

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 离开群的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:113](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L113)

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

### muteAsync

▸ **muteAsync**(`tid`, `set_mute`, `cb`, `json_extension`): `boolean`

群禁言/解除群禁言

**`note`**
<pre>
200:成功
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `set_mute` | `boolean` | 禁言/解除禁言 |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 踢人的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败.

#### Defined in

[ts/api/team.ts:511](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L511)

___

### muteMemberAsync

▸ **muteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `json_extension`): `boolean`

禁言/解除禁言

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 踢人的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:475](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L475)

___

### off

▸ **off**(`eventName`, `listener`): [`NIMTeam`](../wiki/api.team.NIMTeam)

Alias for `emitter.removeListener()`.

**`since`** v10.0.0

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` \| `symbol` |
| `listener` | (...`args`: `any`[]) => `void` |

#### Returns

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.off

#### Defined in

node_modules/@types/node/events.d.ts:444

___

### on

▸ **on**(`eventName`, `listener`): [`NIMTeam`](../wiki/api.team.NIMTeam)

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

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.on

#### Defined in

node_modules/@types/node/events.d.ts:330

___

### once

▸ **once**(`eventName`, `listener`): [`NIMTeam`](../wiki/api.team.NIMTeam)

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

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.once

#### Defined in

node_modules/@types/node/events.d.ts:359

___

### passJoinApplyAsync

▸ **passJoinApplyAsync**(`tid`, `applicantId`, `cb`, `json_extension`): `boolean`

同意入群申请

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 同意入群申请的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:198](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L198)

___

### prependListener

▸ **prependListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/api.team.NIMTeam)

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

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.prependListener

#### Defined in

node_modules/@types/node/events.d.ts:579

___

### prependOnceListener

▸ **prependOnceListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/api.team.NIMTeam)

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

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.prependOnceListener

#### Defined in

node_modules/@types/node/events.d.ts:595

___

### queryAllMyTeamsAsync

▸ **queryAllMyTeamsAsync**(`cb`, `json_extension`): `void`

查询所有群

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsCallback`](../wiki/def.team_def.NIMQueryAllMyTeamsCallback) | 查询所有群的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:382](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L382)

___

### queryAllMyTeamsInfoAsync

▸ **queryAllMyTeamsInfoAsync**(`cb`, `json_extension`): `void`

查询所有群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](../wiki/def.team_def.NIMQueryAllMyTeamsInfoCallback) | 查询所有群信息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:391](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L391)

___

### queryMuteListOnlineAsync

▸ **queryMuteListOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

获取群禁言成员列表

**`note`**
<pre>
200:成功
802:没有权限
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`NIMQueryTeamMembersOnlineCallback`](../wiki/def.team_def.NIMQueryTeamMembersOnlineCallback) | 回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:495](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L495)

___

### queryMyAllMemberInfosAsync

▸ **queryMyAllMemberInfosAsync**(`cb`, `json_extension`): `void`

查询所有群里我的成员信息（使用场景：获取了所有群列表后，需要查询自己在每个群里自己的成员信息，使用成员信息里的bits字段，可以判断当某个群发来消息后，是否做消息通知）

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](../wiki/def.team_def.NIMQueryMyAllMemberInfosCallback) | 查询所有群里我的成员信息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:400](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L400)

___

### queryTeamInfoAsync

▸ **queryTeamInfoAsync**(`tid`, `cb`, `json_extension`): `boolean`

查询群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`NIMQueryTeamInfoCallback`](../wiki/def.team_def.NIMQueryTeamInfoCallback) | 查询群信息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:440](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L440)

___

### queryTeamInfoByKeywordAsync

▸ **queryTeamInfoByKeywordAsync**(`keyword`, `cb`, `json_extension`): `boolean`

查询群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyword` | `string` | 要查询的关键字 |
| `cb` | [`NIMQueryTeamsInfoCallback`](../wiki/def.team_def.NIMQueryTeamsInfoCallback) | 查询群信息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:580](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L580)

___

### queryTeamInfoOnlineAsync

▸ **queryTeamInfoOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

获取群信息（从服务器获取）

**`note`**
<pre>
200:成功
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 获取群信息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:455](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L455)

___

### queryTeamMemberAsync

▸ **queryTeamMemberAsync**(`tid`, `id`, `cb`, `json_extension`): `void`

查询(单个)群成员信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `id` | `string` | 群成员id |
| `cb` | [`NIMQueryTeamMemberCallback`](../wiki/def.team_def.NIMQueryTeamMemberCallback) | 查询群成员的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:427](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L427)

___

### queryTeamMembersAsync

▸ **queryTeamMembersAsync**(`tid`, `cb`, `json_extension`): `boolean`

查询群成员

**`note`**
<pre>
200:成功
406:没有变化
802:没有权限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | [`NIMQueryTeamMembersCallback`](../wiki/def.team_def.NIMQueryTeamMembersCallback) | 查询群成员的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:416](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L416)

___

### queryTeamMembersInvitor

▸ **queryTeamMembersInvitor**(`tid`, `members`, `cb`): `void`

查询群成员的邀请人 accid 由接口 原 TeamQueryTeamMembersInvitor方法

**`note`**
<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `members` | `string`[] | 要查询 的群成员accid列表 |
| `cb` | [`NIMQueryTeamMembersInvitorCallback`](../wiki/def.team_def.NIMQueryTeamMembersInvitorCallback) | 回调函数 |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:568](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L568)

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

### rejectInvitationAsync

▸ **rejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `json_extension`): `boolean`

拒绝邀请

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 拒绝邀请的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:369](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L369)

___

### rejectJoinApplyAsync

▸ **rejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `json_extension`): `boolean`

拒绝入群申请

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 拒绝入群申请的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:221](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L221)

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMTeam`](../wiki/api.team.NIMTeam)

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

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.removeAllListeners

#### Defined in

node_modules/@types/node/events.d.ts:455

___

### removeListener

▸ **removeListener**(`eventName`, `listener`): [`NIMTeam`](../wiki/api.team.NIMTeam)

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

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.removeListener

#### Defined in

node_modules/@types/node/events.d.ts:439

___

### removeManagersAsync

▸ **removeManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

删除管理员

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 删除管理员的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:264](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L264)

___

### setMaxListeners

▸ **setMaxListeners**(`n`): [`NIMTeam`](../wiki/api.team.NIMTeam)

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

[`NIMTeam`](../wiki/api.team.NIMTeam)

#### Inherited from

ev.EventEmitter.setMaxListeners

#### Defined in

node_modules/@types/node/events.d.ts:465

___

### teamMsgAckRead

▸ **teamMsgAckRead**(`tid`, `msgs`, `cb`, `json_extension`): `void`

群消息回执

**`note`**
<pre>
200:成功
414:参数错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `msgs` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage)[] | 需要发送消息回执的群消息 |
| `cb` | [`NIMTeamMsgAckReadCallback`](../wiki/def.team_def.NIMTeamMsgAckReadCallback) | 回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:530](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L530)

___

### teamMsgQueryUnreadList

▸ **teamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `json_extension`): `void`

根据指定 ID 获取群组消息已读未读情况

**`param[in]`** tid		群组id

**`param[in]`** msg		群消息

**`param[in]`** accids    要查询的 ID 列表

**`param[in]`** json_extension json扩展参数（备用，目前不需要）

**`param[in]`** cb		回调函数

**`note`**
<pre>
200:成功
414:参数错误
</pre>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `accids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

void 无返回值

#### Defined in

[ts/api/team.ts:550](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L550)

___

### transferTeamAsync

▸ **transferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `json_extension`): `boolean`

移交群主

**`note`**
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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 移交群主的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:287](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L287)

___

### updateMyPropertyAsync

▸ **updateMyPropertyAsync**(`prop`, `cb`, `json_extension`): `boolean`

更新自己的群属性

**`note`**
<pre>
200:成功
803:群不存在
804:不在群里
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `prop` | [`NIMTeamMemberProperty`](../wiki/def.team_def.NIMTeamMemberProperty) | 群成员属性 |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 更新自己的群属性的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:308](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L308)

___

### updateOtherNickAsync

▸ **updateOtherNickAsync**(`prop`, `cb`, `json_extension`): `boolean`

修改别人的群昵称

**`note`**
<pre>
200:成功
803:群不存在
804:不在群里
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `prop` | [`NIMTeamMemberProperty`](../wiki/def.team_def.NIMTeamMemberProperty) | 群成员属性 |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 修改别人的群昵称的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:327](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L327)

___

### updateTInfoLocal

▸ **updateTInfoLocal**(`infos`, `cb`, `json_extension`): `void`

更新群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `infos` | [`NIMTeamInfo`](../wiki/def.team_def.NIMTeamInfo)[] | - |
| `cb` | [`NIMUpdateTInfoLocalCallback`](../wiki/def.team_def.NIMUpdateTInfoLocalCallback) | 更新群信息的回调函数,回调中会指明更新成功与失败的群ID |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`void`

void

#### Defined in

[ts/api/team.ts:594](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L594)

___

### updateTeamInfoAsync

▸ **updateTeamInfoAsync**(`tid`, `info`, `cb`, `json_extension`): `boolean`

更新群信息

**`note`**
<pre>
200:成功
802:没有权限
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `info` | [`NIMTeamInfo`](../wiki/def.team_def.NIMTeamInfo) | - |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) | 更新群信息的回调函数 |
| `json_extension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`boolean`

bool 检查参数如果不符合要求则返回失败

#### Defined in

[ts/api/team.ts:150](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team.ts#L150)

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
