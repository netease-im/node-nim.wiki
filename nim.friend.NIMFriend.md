# Class: NIMFriend

[nim/friend](../wiki/nim.friend).NIMFriend

## Hierarchy

- `EventEmitter`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>

  ↳ **`NIMFriend`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.friend.NIMFriend#eventnames)
- [listeners](../wiki/nim.friend.NIMFriend#listeners)
- [listenerCount](../wiki/nim.friend.NIMFriend#listenercount)
- [emit](../wiki/nim.friend.NIMFriend#emit)
- [on](../wiki/nim.friend.NIMFriend#on)
- [addListener](../wiki/nim.friend.NIMFriend#addlistener)
- [once](../wiki/nim.friend.NIMFriend#once)
- [removeListener](../wiki/nim.friend.NIMFriend#removelistener)
- [off](../wiki/nim.friend.NIMFriend#off)
- [removeAllListeners](../wiki/nim.friend.NIMFriend#removealllisteners)
- [initEventHandlers](../wiki/nim.friend.NIMFriend#initeventhandlers)
- [request](../wiki/nim.friend.NIMFriend#request)
- [delete](../wiki/nim.friend.NIMFriend#delete)
- [update](../wiki/nim.friend.NIMFriend#update)
- [getList](../wiki/nim.friend.NIMFriend#getlist)
- [getFriendProfile](../wiki/nim.friend.NIMFriend#getfriendprofile)
- [queryFriendListByKeyword](../wiki/nim.friend.NIMFriend#queryfriendlistbykeyword)

### Properties

- [friend](../wiki/nim.friend.NIMFriend#friend)

### Constructors

- [constructor](../wiki/nim.friend.NIMFriend#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"change"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"change"``[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

#### Defined in

node_modules/eventemitter3/index.d.ts:20

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"change"`` |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMFriend`](../wiki/nim.friend.NIMFriend)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMFriend`](../wiki/nim.friend.NIMFriend)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMFriend`](../wiki/nim.friend.NIMFriend)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"change"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMFriendEvents`](../wiki/nim.friend.NIMFriendEvents)\>[`Extract`<`T`, ``"change"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMFriend`](../wiki/nim.friend.NIMFriend)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"change"`` |

#### Returns

[`NIMFriend`](../wiki/nim.friend.NIMFriend)

#### Inherited from

EventEmitter.removeAllListeners

#### Defined in

node_modules/eventemitter3/index.d.ts:79

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

ts/nim/friend.ts:28

___

### request

▸ **request**(`accid`, `verify_type`, `msg`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

添加、验证好友

**`Note`**

<pre>
200:成功
404:用户不存在
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 对方帐号 |
| `verify_type` | [`NIMVerifyType`](../wiki/nim_def.friend_def.NIMVerifyType) | 好友验证类型 |
| `msg` | `string` | 接口扩展字段 |
| `cb` | ``null`` \| [`FriendOptCallback`](../wiki/nim_def.friend_def#friendoptcallback) | 好友请求回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/friend.ts:46

___

### delete

▸ **delete**(`accid`, `option`, `cb`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

删除好友

**`Note`**

<pre>
200:成功
404:用户不存在
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 对方帐号 |
| `option` | [`DeleteFriendOption`](../wiki/nim_def.friend_def.DeleteFriendOption) | 删除好友选项，目前仅有是否删除备注信息选项 |
| `cb` | ``null`` \| [`FriendOptCallback`](../wiki/nim_def.friend_def#friendoptcallback) | 删除好友回调函数 |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/friend.ts:79

___

### update

▸ **update**(`profile`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

更新好友资料

**`Note`**

<pre>
200:成功
404:用户不存在
500:未知错误
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `profile` | [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile) | 好友资料 |
| `cb` | ``null`` \| [`FriendOptCallback`](../wiki/nim_def.friend_def#friendoptcallback) | 更新好友资料回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/friend.ts:106

___

### getList

▸ **getList**(`cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[]]\>

增量获取好友列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`GetFriendsListCallback`](../wiki/nim_def.friend_def#getfriendslistcallback) | 获取好友列表回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[]]\>

void 无返回值

#### Defined in

ts/nim/friend.ts:134

___

### getFriendProfile

▸ **getFriendProfile**(`accid`, `cb`, `jsonExtension`): `Promise`<[`string`, [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)]\>

获取好友信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 对方帐号 |
| `cb` | ``null`` \| [`GetFriendProfileCallback`](../wiki/nim_def.friend_def#getfriendprofilecallback) | 获取好友信息回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`string`, [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)]\>

void 无返回值

#### Defined in

ts/nim/friend.ts:151

___

### queryFriendListByKeyword

▸ **queryFriendListByKeyword**(`keyword`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[]]\>

增量获取好友列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyword` | `string` | 要查询的关键字 |
| `cb` | ``null`` \| [`GetFriendsListCallback`](../wiki/nim_def.friend_def#getfriendslistcallback) | 获取好友列表回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[]]\>

boolean 返回 true 表示发送查询请求成功，返回 false 表示关键字为空

#### Defined in

ts/nim/friend.ts:176

## Properties

### friend

• **friend**: [`NIMFriendAPI`](../wiki/nim_def.friend_def.NIMFriendAPI)

#### Defined in

ts/nim/friend.ts:21

## Constructors

### constructor

• **new NIMFriend**()

#### Overrides

EventEmitter&lt;NIMFriendEvents\&gt;.constructor

#### Defined in

ts/nim/friend.ts:22
