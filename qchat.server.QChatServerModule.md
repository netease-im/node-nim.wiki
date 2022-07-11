# Class: QChatServerModule

[qchat/server](../wiki/qchat.server).QChatServerModule

## Hierarchy

- `EventEmitter`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>

  ↳ **`QChatServerModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.server.QChatServerModule#eventnames)
- [listeners](../wiki/qchat.server.QChatServerModule#listeners)
- [listenerCount](../wiki/qchat.server.QChatServerModule#listenercount)
- [emit](../wiki/qchat.server.QChatServerModule#emit)
- [on](../wiki/qchat.server.QChatServerModule#on)
- [addListener](../wiki/qchat.server.QChatServerModule#addlistener)
- [once](../wiki/qchat.server.QChatServerModule#once)
- [removeListener](../wiki/qchat.server.QChatServerModule#removelistener)
- [off](../wiki/qchat.server.QChatServerModule#off)
- [removeAllListeners](../wiki/qchat.server.QChatServerModule#removealllisteners)
- [initEventHandlers](../wiki/qchat.server.QChatServerModule#initeventhandlers)
- [createServer](../wiki/qchat.server.QChatServerModule#createserver)
- [deleteServer](../wiki/qchat.server.QChatServerModule#deleteserver)
- [updateServer](../wiki/qchat.server.QChatServerModule#updateserver)
- [subscribe](../wiki/qchat.server.QChatServerModule#subscribe)
- [getServers](../wiki/qchat.server.QChatServerModule#getservers)
- [getServersByPage](../wiki/qchat.server.QChatServerModule#getserversbypage)
- [invite](../wiki/qchat.server.QChatServerModule#invite)
- [acceptInvite](../wiki/qchat.server.QChatServerModule#acceptinvite)
- [rejectInvite](../wiki/qchat.server.QChatServerModule#rejectinvite)
- [apply](../wiki/qchat.server.QChatServerModule#apply)
- [acceptApply](../wiki/qchat.server.QChatServerModule#acceptapply)
- [rejectApply](../wiki/qchat.server.QChatServerModule#rejectapply)
- [kick](../wiki/qchat.server.QChatServerModule#kick)
- [leave](../wiki/qchat.server.QChatServerModule#leave)
- [updateMemberInfo](../wiki/qchat.server.QChatServerModule#updatememberinfo)
- [getServerMembers](../wiki/qchat.server.QChatServerModule#getservermembers)
- [getServerMembersByPage](../wiki/qchat.server.QChatServerModule#getservermembersbypage)
- [banMember](../wiki/qchat.server.QChatServerModule#banmember)
- [unbanMember](../wiki/qchat.server.QChatServerModule#unbanmember)
- [getBannedMembersByPage](../wiki/qchat.server.QChatServerModule#getbannedmembersbypage)
- [serverSearchByPage](../wiki/qchat.server.QChatServerModule#serversearchbypage)
- [serverMemberSearch](../wiki/qchat.server.QChatServerModule#servermembersearch)
- [generateInviteCode](../wiki/qchat.server.QChatServerModule#generateinvitecode)
- [joinByInviteCode](../wiki/qchat.server.QChatServerModule#joinbyinvitecode)
- [getInviteApplyRecordOfServer](../wiki/qchat.server.QChatServerModule#getinviteapplyrecordofserver)
- [getInviteApplyRecordOfSelf](../wiki/qchat.server.QChatServerModule#getinviteapplyrecordofself)

### Properties

- [instance](../wiki/qchat.server.QChatServerModule#instance)

### Constructors

- [constructor](../wiki/qchat.server.QChatServerModule#constructor)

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

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void`[]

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

(...`args`: `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void`[]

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
| `...args` | `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Inherited from

EventEmitter.on

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Inherited from

EventEmitter.addListener

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Inherited from

EventEmitter.once

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Inherited from

EventEmitter.removeListener

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"unread"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatServerEvents`](../wiki/qchat.server.QChatServerEvents)\>[`Extract`<`T`, ``"unread"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Inherited from

EventEmitter.off

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"unread"`` |

#### Returns

[`QChatServerModule`](../wiki/qchat.server.QChatServerModule)

#### Inherited from

EventEmitter.removeAllListeners

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

___

### createServer

▸ **createServer**(`param`): `Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

**`Fn`**

createServer(param: QChatServerCreateParam)
创建服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerCreateParam`](../wiki/qchat_def.server_def.QChatServerCreateParam) |

#### Returns

`Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

void

___

### deleteServer

▸ **deleteServer**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

deleteServer(param: QChatServerDeleteParam)
删除服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerDeleteParam`](../wiki/qchat_def.server_def.QChatServerDeleteParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### updateServer

▸ **updateServer**(`param`): `Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

**`Fn`**

updateServer(param: QChatServerUpdateParam)
更新服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerUpdateParam`](../wiki/qchat_def.server_def.QChatServerUpdateParam) |

#### Returns

`Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

void

___

### subscribe

▸ **subscribe**(`param`): `Promise`<[`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp)\>

**`Fn`**

subscribe(param: QChatServerSubscribeParam)
订阅指定服务器下的系统通知消息

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerSubscribeParam`](../wiki/qchat_def.server_def.QChatServerSubscribeParam) |

#### Returns

`Promise`<[`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp)\>

void

___

### getServers

▸ **getServers**(`param`): `Promise`<[`QChatServerGetServersResp`](../wiki/qchat_def.server_def.QChatServerGetServersResp)\>

**`Fn`**

getServers(param: QChatServerGetServersParam)
查询服务器列表

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetServersParam`](../wiki/qchat_def.server_def.QChatServerGetServersParam) |

#### Returns

`Promise`<[`QChatServerGetServersResp`](../wiki/qchat_def.server_def.QChatServerGetServersResp)\>

void

___

### getServersByPage

▸ **getServersByPage**(`param`): `Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

**`Fn`**

getServersByPage(param: QChatServerGetServersPageParam)
查询服务器列表(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetServersPageParam`](../wiki/qchat_def.server_def.QChatServerGetServersPageParam) |

#### Returns

`Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

void

___

### invite

▸ **invite**(`param`): `Promise`<[`QChatServerInviteResp`](../wiki/qchat_def.server_def.QChatServerInviteResp)\>

**`Fn`**

invite(param: QChatServerInviteParam)
邀请用户加入服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerInviteParam`](../wiki/qchat_def.server_def.QChatServerInviteParam) |

#### Returns

`Promise`<[`QChatServerInviteResp`](../wiki/qchat_def.server_def.QChatServerInviteResp)\>

void

___

### acceptInvite

▸ **acceptInvite**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

acceptInvite(param: QChatServerAcceptInviteParam)
接受加入服务器邀请

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerAcceptInviteParam`](../wiki/qchat_def.server_def.QChatServerAcceptInviteParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### rejectInvite

▸ **rejectInvite**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

rejectInvite(param: QChatServerRejectInviteParam)
拒绝加入服务器邀请

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerRejectInviteParam`](../wiki/qchat_def.server_def.QChatServerRejectInviteParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### apply

▸ **apply**(`param`): `Promise`<[`QChatServerApplyResp`](../wiki/qchat_def.server_def.QChatServerApplyResp)\>

**`Fn`**

apply(param: QChatServerApplyParam)
申请加入服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerApplyParam`](../wiki/qchat_def.server_def.QChatServerApplyParam) |

#### Returns

`Promise`<[`QChatServerApplyResp`](../wiki/qchat_def.server_def.QChatServerApplyResp)\>

void

___

### acceptApply

▸ **acceptApply**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

acceptApply(param: QChatServerAcceptApplyParam)
同意加入服务器申请

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerAcceptApplyParam`](../wiki/qchat_def.server_def.QChatServerAcceptApplyParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### rejectApply

▸ **rejectApply**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

rejectApply(param: QChatServerRejectApplyParam)
拒绝加入服务器申请

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerRejectApplyParam`](../wiki/qchat_def.server_def.QChatServerRejectApplyParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### kick

▸ **kick**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

kick(param: QChatServerKickParam)
将指定用户踢出服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerKickParam`](../wiki/qchat_def.server_def.QChatServerKickParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### leave

▸ **leave**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

leave(param: QChatServerLeaveParam)
离开指定服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerLeaveParam`](../wiki/qchat_def.server_def.QChatServerLeaveParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### updateMemberInfo

▸ **updateMemberInfo**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

updateMemberInfo(param: QChatServerUpdateMemberInfoParam)
更新服务器成员信息

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerUpdateMemberInfoParam`](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### getServerMembers

▸ **getServerMembers**(`param`): `Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

**`Fn`**

getServerMembers(param: QChatServerGetMembersParam)
查询服务器成员列表

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetMembersParam`](../wiki/qchat_def.server_def.QChatServerGetMembersParam) |

#### Returns

`Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

void

___

### getServerMembersByPage

▸ **getServerMembersByPage**(`param`): `Promise`<[`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)\>

**`Fn`**

getServerMembersByPage(param: QChatServerGetMembersPageParam)
查询服务器成员列表(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetMembersPageParam`](../wiki/qchat_def.server_def.QChatServerGetMembersPageParam) |

#### Returns

`Promise`<[`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)\>

void

___

### banMember

▸ **banMember**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

banMember(param: QChatServerBanMemberParam)
封禁服务器成员

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerBanMemberParam`](../wiki/qchat_def.server_def.QChatServerBanMemberParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### unbanMember

▸ **unbanMember**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

unbanMember(param: QChatServerUnbanMemberParam)
解封服务器成员

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerUnbanMemberParam`](../wiki/qchat_def.server_def.QChatServerUnbanMemberParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### getBannedMembersByPage

▸ **getBannedMembersByPage**(`param`): `Promise`<[`QChatServerGetBannedMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)\>

**`Fn`**

getBannedMembersByPage(param: QChatServerGetBannedMembersPageParam)
查询服务器封禁成员列表(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetBannedMembersPageParam`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageParam) |

#### Returns

`Promise`<[`QChatServerGetBannedMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)\>

void

___

### serverSearchByPage

▸ **serverSearchByPage**(`param`): `Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

**`Fn`**

serverSearchByPage(param: QChatServerSearchPageParam)
根据关键字搜索服务器(分页)

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerSearchPageParam`](../wiki/qchat_def.server_def.QChatServerSearchPageParam) |

#### Returns

`Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

void

___

### serverMemberSearch

▸ **serverMemberSearch**(`param`): `Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

**`Fn`**

serverMemberSearch(param: QChatServerMemberSearchParam)
根据关键字搜索服务器成员

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerMemberSearchParam`](../wiki/qchat_def.server_def.QChatServerMemberSearchParam) |

#### Returns

`Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

void

___

### generateInviteCode

▸ **generateInviteCode**(`param`): `Promise`<[`QChatServerGenerateInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)\>

**`Fn`**

generateInviteCode(param: QChatServerGenerateInviteCodeParam)
生成服务器邀请码

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGenerateInviteCodeParam`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeParam) |

#### Returns

`Promise`<[`QChatServerGenerateInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)\>

void

___

### joinByInviteCode

▸ **joinByInviteCode**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

joinByInviteCode(param: QChatServerJoinByInviteCodeParam)
通过邀请码加入服务器

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerJoinByInviteCodeParam`](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

___

### getInviteApplyRecordOfServer

▸ **getInviteApplyRecordOfServer**(`param`): `Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

**`Fn`**

getInviteApplyRecordOfServer(param: QChatServerGetInviteApplyRecordOfServerParam)
查询服务器下邀请申请历史

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetInviteApplyRecordOfServerParam`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerParam) |

#### Returns

`Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

void

___

### getInviteApplyRecordOfSelf

▸ **getInviteApplyRecordOfSelf**(`param`): `Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

**`Fn`**

getInviteApplyRecordOfSelf(param: QChatServerGetInviteApplyRecordOfSelfParam)
查询自己邀请申请历史

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetInviteApplyRecordOfSelfParam`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfParam) |

#### Returns

`Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

void

## Properties

### instance

• **instance**: `any`

#### Defined in

[ts/qchat/server.ts:65](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/qchat/server.ts#L65)

## Constructors

### constructor

• **new QChatServerModule**()

#### Overrides

EventEmitter&lt;QChatServerEvents\&gt;.constructor
