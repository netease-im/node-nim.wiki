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
- [enterAsVisitor](../wiki/qchat.server.QChatServerModule#enterasvisitor)
- [leaveAsVisitor](../wiki/qchat.server.QChatServerModule#leaveasvisitor)
- [subscribe](../wiki/qchat.server.QChatServerModule#subscribe)
- [subscribeAsVisitor](../wiki/qchat.server.QChatServerModule#subscribeasvisitor)
- [subscribeAllChannel](../wiki/qchat.server.QChatServerModule#subscribeallchannel)
- [markRead](../wiki/qchat.server.QChatServerModule#markread)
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

#### Defined in

node_modules/eventemitter3/index.d.ts:15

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

#### Defined in

node_modules/eventemitter3/index.d.ts:20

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

#### Defined in

node_modules/eventemitter3/index.d.ts:27

___

### emit

▸ **emit**<`T`\>(`event`, `...args`): `boolean`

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

#### Defined in

node_modules/eventemitter3/index.d.ts:32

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

#### Defined in

node_modules/eventemitter3/index.d.ts:40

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

#### Defined in

node_modules/eventemitter3/index.d.ts:45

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

#### Defined in

node_modules/eventemitter3/index.d.ts:54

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

#### Defined in

node_modules/eventemitter3/index.d.ts:63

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

#### Defined in

node_modules/eventemitter3/index.d.ts:69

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

#### Defined in

node_modules/eventemitter3/index.d.ts:79

___

### initEventHandlers

▸ **initEventHandlers**(): `void`

注册全局回调

#### Returns

`void`

#### Defined in

ts/qchat/server.ts:81

___

### createServer

▸ **createServer**(`param`): `Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

**`Fn`**

createServer(param: QChatServerCreateParam)
创建服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerCreateParam`](../wiki/qchat_def.server_def.QChatServerCreateParam) |

#### Returns

`Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

void

#### Defined in

ts/qchat/server.ts:89

___

### deleteServer

▸ **deleteServer**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

deleteServer(param: QChatServerDeleteParam)
删除服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerDeleteParam`](../wiki/qchat_def.server_def.QChatServerDeleteParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:104

___

### updateServer

▸ **updateServer**(`param`): `Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

**`Fn`**

updateServer(param: QChatServerUpdateParam)
更新服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerUpdateParam`](../wiki/qchat_def.server_def.QChatServerUpdateParam) |

#### Returns

`Promise`<[`QChatServerCreateResp`](../wiki/qchat_def.server_def.QChatServerCreateResp)\>

void

#### Defined in

ts/qchat/server.ts:119

___

### enterAsVisitor

▸ **enterAsVisitor**(`param`): `Promise`<[`QChatServerEnterAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorResp)\>

**`Fn`**

enterAsVisitor(param: QChatServerEnterAsVisitorParam)
以游客身份进入服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerEnterAsVisitorParam`](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorParam) |

#### Returns

`Promise`<[`QChatServerEnterAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerEnterAsVisitorResp)\>

void

#### Defined in

ts/qchat/server.ts:134

___

### leaveAsVisitor

▸ **leaveAsVisitor**(`param`): `Promise`<[`QChatServerLeaveAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorResp)\>

**`Fn`**

leaveAsVisitor(param: QChatServerLeaveAsVisitorParam)
以游客身份离开服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerLeaveAsVisitorParam`](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorParam) |

#### Returns

`Promise`<[`QChatServerLeaveAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerLeaveAsVisitorResp)\>

void

#### Defined in

ts/qchat/server.ts:149

___

### subscribe

▸ **subscribe**(`param`): `Promise`<[`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp)\>

**`Fn`**

subscribe(param: QChatServerSubscribeParam)
订阅指定服务器下的系统通知消息
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerSubscribeParam`](../wiki/qchat_def.server_def.QChatServerSubscribeParam) |

#### Returns

`Promise`<[`QChatServerSubscribeResp`](../wiki/qchat_def.server_def.QChatServerSubscribeResp)\>

void

#### Defined in

ts/qchat/server.ts:164

___

### subscribeAsVisitor

▸ **subscribeAsVisitor**(`param`): `Promise`<[`QChatServerSubscribeAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerSubscribeAsVisitorResp)\>

**`Fn`**

subscribeAsVisitor(param: QChatServerSubscribeAsVisitorParam)
以游客模式订阅服务器下的系统通知消息
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerSubscribeAsVisitorParam`](../wiki/qchat_def.server_def.QChatServerSubscribeAsVisitorParam) |

#### Returns

`Promise`<[`QChatServerSubscribeAsVisitorResp`](../wiki/qchat_def.server_def.QChatServerSubscribeAsVisitorResp)\>

void

#### Defined in

ts/qchat/server.ts:179

___

### subscribeAllChannel

▸ **subscribeAllChannel**(`param`): `Promise`<[`QChatServerSubscribeAllChannelResp`](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelResp)\>

**`Fn`**

subscribeAllChannel(param: QChatServerSubscribeAllChannelParam)
订阅服务器下所有频道的消息
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerSubscribeAllChannelParam`](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelParam) |

#### Returns

`Promise`<[`QChatServerSubscribeAllChannelResp`](../wiki/qchat_def.server_def.QChatServerSubscribeAllChannelResp)\>

void

#### Defined in

ts/qchat/server.ts:194

___

### markRead

▸ **markRead**(`param`): `Promise`<[`QChatServerMarkReadResp`](../wiki/qchat_def.server_def.QChatServerMarkReadResp)\>

**`Fn`**

void MarkRead(const QChatServerMarkReadParam& param)
标记服务器下所有频道的消息为已读
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerMarkReadParam`](../wiki/qchat_def.server_def.QChatServerMarkReadParam) |

#### Returns

`Promise`<[`QChatServerMarkReadResp`](../wiki/qchat_def.server_def.QChatServerMarkReadResp)\>

void

#### Defined in

ts/qchat/server.ts:209

___

### getServers

▸ **getServers**(`param`): `Promise`<[`QChatServerGetServersResp`](../wiki/qchat_def.server_def.QChatServerGetServersResp)\>

**`Fn`**

getServers(param: QChatServerGetServersParam)
查询服务器列表
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetServersParam`](../wiki/qchat_def.server_def.QChatServerGetServersParam) |

#### Returns

`Promise`<[`QChatServerGetServersResp`](../wiki/qchat_def.server_def.QChatServerGetServersResp)\>

void

#### Defined in

ts/qchat/server.ts:224

___

### getServersByPage

▸ **getServersByPage**(`param`): `Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

**`Fn`**

getServersByPage(param: QChatServerGetServersPageParam)
查询服务器列表(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetServersPageParam`](../wiki/qchat_def.server_def.QChatServerGetServersPageParam) |

#### Returns

`Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

void

#### Defined in

ts/qchat/server.ts:239

___

### invite

▸ **invite**(`param`): `Promise`<[`QChatServerInviteResp`](../wiki/qchat_def.server_def.QChatServerInviteResp)\>

**`Fn`**

invite(param: QChatServerInviteParam)
邀请用户加入服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerInviteParam`](../wiki/qchat_def.server_def.QChatServerInviteParam) |

#### Returns

`Promise`<[`QChatServerInviteResp`](../wiki/qchat_def.server_def.QChatServerInviteResp)\>

void

#### Defined in

ts/qchat/server.ts:254

___

### acceptInvite

▸ **acceptInvite**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

acceptInvite(param: QChatServerAcceptInviteParam)
接受加入服务器邀请
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerAcceptInviteParam`](../wiki/qchat_def.server_def.QChatServerAcceptInviteParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:269

___

### rejectInvite

▸ **rejectInvite**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

rejectInvite(param: QChatServerRejectInviteParam)
拒绝加入服务器邀请
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerRejectInviteParam`](../wiki/qchat_def.server_def.QChatServerRejectInviteParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:284

___

### apply

▸ **apply**(`param`): `Promise`<[`QChatServerApplyResp`](../wiki/qchat_def.server_def.QChatServerApplyResp)\>

**`Fn`**

apply(param: QChatServerApplyParam)
申请加入服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerApplyParam`](../wiki/qchat_def.server_def.QChatServerApplyParam) |

#### Returns

`Promise`<[`QChatServerApplyResp`](../wiki/qchat_def.server_def.QChatServerApplyResp)\>

void

#### Defined in

ts/qchat/server.ts:299

___

### acceptApply

▸ **acceptApply**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

acceptApply(param: QChatServerAcceptApplyParam)
同意加入服务器申请
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerAcceptApplyParam`](../wiki/qchat_def.server_def.QChatServerAcceptApplyParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:314

___

### rejectApply

▸ **rejectApply**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

rejectApply(param: QChatServerRejectApplyParam)
拒绝加入服务器申请
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerRejectApplyParam`](../wiki/qchat_def.server_def.QChatServerRejectApplyParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:329

___

### kick

▸ **kick**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

kick(param: QChatServerKickParam)
将指定用户踢出服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerKickParam`](../wiki/qchat_def.server_def.QChatServerKickParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:344

___

### leave

▸ **leave**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

leave(param: QChatServerLeaveParam)
离开指定服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerLeaveParam`](../wiki/qchat_def.server_def.QChatServerLeaveParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:359

___

### updateMemberInfo

▸ **updateMemberInfo**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

updateMemberInfo(param: QChatServerUpdateMemberInfoParam)
更新服务器成员信息
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerUpdateMemberInfoParam`](../wiki/qchat_def.server_def.QChatServerUpdateMemberInfoParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:374

___

### getServerMembers

▸ **getServerMembers**(`param`): `Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

**`Fn`**

getServerMembers(param: QChatServerGetMembersParam)
查询服务器成员列表
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetMembersParam`](../wiki/qchat_def.server_def.QChatServerGetMembersParam) |

#### Returns

`Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

void

#### Defined in

ts/qchat/server.ts:389

___

### getServerMembersByPage

▸ **getServerMembersByPage**(`param`): `Promise`<[`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)\>

**`Fn`**

getServerMembersByPage(param: QChatServerGetMembersPageParam)
查询服务器成员列表(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetMembersPageParam`](../wiki/qchat_def.server_def.QChatServerGetMembersPageParam) |

#### Returns

`Promise`<[`QChatServerGetMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetMembersPageResp)\>

void

#### Defined in

ts/qchat/server.ts:404

___

### banMember

▸ **banMember**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

banMember(param: QChatServerBanMemberParam)
封禁服务器成员
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerBanMemberParam`](../wiki/qchat_def.server_def.QChatServerBanMemberParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:419

___

### unbanMember

▸ **unbanMember**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

unbanMember(param: QChatServerUnbanMemberParam)
解封服务器成员
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerUnbanMemberParam`](../wiki/qchat_def.server_def.QChatServerUnbanMemberParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:434

___

### getBannedMembersByPage

▸ **getBannedMembersByPage**(`param`): `Promise`<[`QChatServerGetBannedMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)\>

**`Fn`**

getBannedMembersByPage(param: QChatServerGetBannedMembersPageParam)
查询服务器封禁成员列表(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetBannedMembersPageParam`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageParam) |

#### Returns

`Promise`<[`QChatServerGetBannedMembersPageResp`](../wiki/qchat_def.server_def.QChatServerGetBannedMembersPageResp)\>

void

#### Defined in

ts/qchat/server.ts:449

___

### serverSearchByPage

▸ **serverSearchByPage**(`param`): `Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

**`Fn`**

serverSearchByPage(param: QChatServerSearchPageParam)
根据关键字搜索服务器(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerSearchPageParam`](../wiki/qchat_def.server_def.QChatServerSearchPageParam) |

#### Returns

`Promise`<[`QChatServerGetServersPageResp`](../wiki/qchat_def.server_def.QChatServerGetServersPageResp)\>

void

#### Defined in

ts/qchat/server.ts:464

___

### serverMemberSearch

▸ **serverMemberSearch**(`param`): `Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

**`Fn`**

serverMemberSearch(param: QChatServerMemberSearchParam)
根据关键字搜索服务器成员
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerMemberSearchParam`](../wiki/qchat_def.server_def.QChatServerMemberSearchParam) |

#### Returns

`Promise`<[`QChatServerGetMembersResp`](../wiki/qchat_def.server_def.QChatServerGetMembersResp)\>

void

#### Defined in

ts/qchat/server.ts:479

___

### generateInviteCode

▸ **generateInviteCode**(`param`): `Promise`<[`QChatServerGenerateInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)\>

**`Fn`**

generateInviteCode(param: QChatServerGenerateInviteCodeParam)
生成服务器邀请码
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGenerateInviteCodeParam`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeParam) |

#### Returns

`Promise`<[`QChatServerGenerateInviteCodeResp`](../wiki/qchat_def.server_def.QChatServerGenerateInviteCodeResp)\>

void

#### Defined in

ts/qchat/server.ts:494

___

### joinByInviteCode

▸ **joinByInviteCode**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

joinByInviteCode(param: QChatServerJoinByInviteCodeParam)
通过邀请码加入服务器
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerJoinByInviteCodeParam`](../wiki/qchat_def.server_def.QChatServerJoinByInviteCodeParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/server.ts:509

___

### getInviteApplyRecordOfServer

▸ **getInviteApplyRecordOfServer**(`param`): `Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

**`Fn`**

getInviteApplyRecordOfServer(param: QChatServerGetInviteApplyRecordOfServerParam)
查询服务器下邀请申请历史
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetInviteApplyRecordOfServerParam`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerParam) |

#### Returns

`Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

void

#### Defined in

ts/qchat/server.ts:524

___

### getInviteApplyRecordOfSelf

▸ **getInviteApplyRecordOfSelf**(`param`): `Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

**`Fn`**

getInviteApplyRecordOfSelf(param: QChatServerGetInviteApplyRecordOfSelfParam)
查询自己邀请申请历史
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatServerGetInviteApplyRecordOfSelfParam`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfSelfParam) |

#### Returns

`Promise`<[`QChatServerGetInviteApplyRecordOfServerResp`](../wiki/qchat_def.server_def.QChatServerGetInviteApplyRecordOfServerResp)\>

void

#### Defined in

ts/qchat/server.ts:539

## Properties

### instance

• **instance**: `any`

#### Defined in

ts/qchat/server.ts:75

## Constructors

### constructor

• **new QChatServerModule**()

#### Overrides

EventEmitter&lt;QChatServerEvents\&gt;.constructor

#### Defined in

ts/qchat/server.ts:76
