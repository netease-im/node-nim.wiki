# Class: QChatChannelModule

[qchat/channel](../wiki/qchat.channel).QChatChannelModule

## Hierarchy

- `EventEmitter`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>

  ↳ **`QChatChannelModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.channel.QChatChannelModule#eventnames)
- [listeners](../wiki/qchat.channel.QChatChannelModule#listeners)
- [listenerCount](../wiki/qchat.channel.QChatChannelModule#listenercount)
- [emit](../wiki/qchat.channel.QChatChannelModule#emit)
- [on](../wiki/qchat.channel.QChatChannelModule#on)
- [addListener](../wiki/qchat.channel.QChatChannelModule#addlistener)
- [once](../wiki/qchat.channel.QChatChannelModule#once)
- [removeListener](../wiki/qchat.channel.QChatChannelModule#removelistener)
- [off](../wiki/qchat.channel.QChatChannelModule#off)
- [removeAllListeners](../wiki/qchat.channel.QChatChannelModule#removealllisteners)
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

- [instance](../wiki/qchat.channel.QChatChannelModule#instance)

### Constructors

- [constructor](../wiki/qchat.channel.QChatChannelModule#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"unread"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"unread"``[]

#### Inherited from

EventEmitter.eventNames

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void`[]

#### Inherited from

EventEmitter.listeners

___

### listenerCount

▸ **listenerCount**(`event`): `number`

Return the number of listeners listening to a given event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"unread"`` |

#### Returns

`number`

#### Inherited from

EventEmitter.listenerCount

___

### emit

▸ **emit**<`T`\>(`event`, ...`args`): `boolean`

Calls each of the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.on

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.addListener

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatChannelEvents`](../wiki/qchat.channel.QChatChannelEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"unread"`` |

#### Returns

[`QChatChannelModule`](../wiki/qchat.channel.QChatChannelModule)

#### Inherited from

EventEmitter.removeAllListeners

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

### instance

• **instance**: `any`

#### Defined in

[ts/qchat/channel.ts:53](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat/channel.ts#L53)

## Constructors

### constructor

• **new QChatChannelModule**()

#### Overrides

EventEmitter&lt;QChatChannelEvents\&gt;.constructor
