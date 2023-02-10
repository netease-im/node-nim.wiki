# Class: NIMUser

[nim/user](../wiki/nim.user).NIMUser

## Hierarchy

- `EventEmitter`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>

  ↳ **`NIMUser`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.user.NIMUser#eventnames)
- [listeners](../wiki/nim.user.NIMUser#listeners)
- [listenerCount](../wiki/nim.user.NIMUser#listenercount)
- [emit](../wiki/nim.user.NIMUser#emit)
- [on](../wiki/nim.user.NIMUser#on)
- [addListener](../wiki/nim.user.NIMUser#addlistener)
- [once](../wiki/nim.user.NIMUser#once)
- [removeListener](../wiki/nim.user.NIMUser#removelistener)
- [off](../wiki/nim.user.NIMUser#off)
- [removeAllListeners](../wiki/nim.user.NIMUser#removealllisteners)
- [initEventHandlers](../wiki/nim.user.NIMUser#initeventhandlers)
- [setBlack](../wiki/nim.user.NIMUser#setblack)
- [setMute](../wiki/nim.user.NIMUser#setmute)
- [getMutelist](../wiki/nim.user.NIMUser#getmutelist)
- [getBlacklist](../wiki/nim.user.NIMUser#getblacklist)
- [getUserNameCard](../wiki/nim.user.NIMUser#getusernamecard)
- [getUserNameCardOnline](../wiki/nim.user.NIMUser#getusernamecardonline)
- [updateMyUserNameCard](../wiki/nim.user.NIMUser#updatemyusernamecard)
- [queryUserListByKeyword](../wiki/nim.user.NIMUser#queryuserlistbykeyword)
- [updatePushToken](../wiki/nim.user.NIMUser#updatepushtoken)

### Properties

- [user](../wiki/nim.user.NIMUser#user)

### Constructors

- [constructor](../wiki/nim.user.NIMUser#constructor)

## Methods

### eventNames

▸ **eventNames**(): keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>]) => `void`[]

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
| `event` | keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, `...args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMUser`](../wiki/nim.user.NIMUser)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMUser`](../wiki/nim.user.NIMUser)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMUser`](../wiki/nim.user.NIMUser)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMUser`](../wiki/nim.user.NIMUser)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMUser`](../wiki/nim.user.NIMUser)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMUser`](../wiki/nim.user.NIMUser)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMUser`](../wiki/nim.user.NIMUser)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMUser`](../wiki/nim.user.NIMUser)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMUser`](../wiki/nim.user.NIMUser)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>[`Extract`<`T`, keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents)\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMUser`](../wiki/nim.user.NIMUser)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMUser`](../wiki/nim.user.NIMUser)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | keyof [`NIMUserEvents`](../wiki/nim.user.NIMUserEvents) |

#### Returns

[`NIMUser`](../wiki/nim.user.NIMUser)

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

ts/nim/user.ts:31

___

### setBlack

▸ **setBlack**(`accid`, `setBlack`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `boolean`]\>

设置、取消设置黑名单

**`Note`**

<pre>
200:成功
419:黑名单数量超过上限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 好友id |
| `setBlack` | `boolean` | - |
| `cb` | ``null`` \| [`SetRelationCallback`](../wiki/nim_def.user_def#setrelationcallback) |  |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `boolean`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/user.ts:47

___

### setMute

▸ **setMute**(`accid`, `set_mute`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `boolean`]\>

设置、取消设置静音名单

**`Note`**

<pre>
200:成功
419:静音列表数量超过上限
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `accid` | `string` | 好友id |
| `set_mute` | `boolean` | 取消或设置 |
| `cb` | ``null`` \| [`SetRelationCallback`](../wiki/nim_def.user_def#setrelationcallback) |  |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `string`, `boolean`]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/user.ts:79

___

### getMutelist

▸ **getMutelist**(`cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`BlackMuteListInfo`](../wiki/nim_def.user_def.BlackMuteListInfo)[]]\>

获得静音名单列表

**`Note`**

<pre>
200:成功
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`GetSpecialListCallback`](../wiki/nim_def.user_def#getspeciallistcallback) |  |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`BlackMuteListInfo`](../wiki/nim_def.user_def.BlackMuteListInfo)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/user.ts:108

___

### getBlacklist

▸ **getBlacklist**(`cb`, `jsonExtension`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`BlackMuteListInfo`](../wiki/nim_def.user_def.BlackMuteListInfo)[]]\>

获得黑名单名单

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`GetSpecialListCallback`](../wiki/nim_def.user_def#getspeciallistcallback) |  |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`BlackMuteListInfo`](../wiki/nim_def.user_def.BlackMuteListInfo)[]]\>

void 无返回值

#### Defined in

ts/nim/user.ts:124

___

### getUserNameCard

▸ **getUserNameCard**(`accids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]]\>

获取本地的指定帐号的用户名片

**`Note`**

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
| `cb` | ``null`` \| [`GetUserNameCardCallback`](../wiki/nim_def.user_def#getusernamecardcallback) | 操作结果回调 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]]\>

void 无返回值

#### Defined in

ts/nim/user.ts:148

___

### getUserNameCardOnline

▸ **getUserNameCardOnline**(`accids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]]\>

在线查询指定帐号的用户名片

**`Note`**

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
| `cb` | ``null`` \| [`GetUserNameCardCallback`](../wiki/nim_def.user_def#getusernamecardcallback) | 操作结果回调 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/user.ts:180

___

### updateMyUserNameCard

▸ **updateMyUserNameCard**(`nameCard`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

更新自己的用户名片

**`Note`**

<pre>
200:成功
400:非法参数
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `nameCard` | [`UserNameCard`](../wiki/nim_def.user_def.UserNameCard) | - |
| `cb` | ``null`` \| [`UpdateMyUserNameCardCallback`](../wiki/nim_def.user_def#updatemyusernamecardcallback) | 操作结果回调 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/user.ts:210

___

### queryUserListByKeyword

▸ **queryUserListByKeyword**(`keyword`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]]\>

获取本地的指定帐号的用户名片

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyword` | `string` | 要查询的关键字 |
| `cb` | ``null`` \| [`GetUserNameCardCallback`](../wiki/nim_def.user_def#getusernamecardcallback) | 操作结果回调 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`UserNameCard`](../wiki/nim_def.user_def.UserNameCard)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/user.ts:235

___

### updatePushToken

▸ **updatePushToken**(`cerName`, `token`, `type`): `void`

更新推送证书

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cerName` | `string` | - |
| `token` | `string` | 设备token |
| `type` | [`NINPushType`](../wiki/nim_def.user_def.NINPushType) | 1： pushkit (仅iOS) 其他 apns 默认填0 |

#### Returns

`void`

void 无返回值

#### Defined in

ts/nim/user.ts:260

## Properties

### user

• **user**: [`NIMUserAPI`](../wiki/nim_def.user_def.NIMUserAPI)

#### Defined in

ts/nim/user.ts:24

## Constructors

### constructor

• **new NIMUser**()

#### Overrides

EventEmitter&lt;NIMUserEvents\&gt;.constructor

#### Defined in

ts/nim/user.ts:25
