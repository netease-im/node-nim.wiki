# Class: NIMTeam

[nim/team](../wiki/nim.team).NIMTeam

## Hierarchy

- `EventEmitter`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>

  ↳ **`NIMTeam`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.team.NIMTeam#eventnames)
- [listeners](../wiki/nim.team.NIMTeam#listeners)
- [listenerCount](../wiki/nim.team.NIMTeam#listenercount)
- [emit](../wiki/nim.team.NIMTeam#emit)
- [on](../wiki/nim.team.NIMTeam#on)
- [addListener](../wiki/nim.team.NIMTeam#addlistener)
- [once](../wiki/nim.team.NIMTeam#once)
- [removeListener](../wiki/nim.team.NIMTeam#removelistener)
- [off](../wiki/nim.team.NIMTeam#off)
- [removeAllListeners](../wiki/nim.team.NIMTeam#removealllisteners)
- [initEventHandlers](../wiki/nim.team.NIMTeam#initeventhandlers)
- [createTeamAsync](../wiki/nim.team.NIMTeam#createteamasync)
- [createTeamAsyncEx](../wiki/nim.team.NIMTeam#createteamasyncex)
- [dismissAsync](../wiki/nim.team.NIMTeam#dismissasync)
- [inviteAsync](../wiki/nim.team.NIMTeam#inviteasync)
- [kickAsync](../wiki/nim.team.NIMTeam#kickasync)
- [leaveAsync](../wiki/nim.team.NIMTeam#leaveasync)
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
- [muteAsync](../wiki/nim.team.NIMTeam#muteasync)
- [queryMuteListOnlineAsync](../wiki/nim.team.NIMTeam#querymutelistonlineasync)
- [teamMsgAckRead](../wiki/nim.team.NIMTeam#teammsgackread)
- [teamMsgQueryUnreadList](../wiki/nim.team.NIMTeam#teammsgqueryunreadlist)
- [queryTeamMembersInvitor](../wiki/nim.team.NIMTeam#queryteammembersinvitor)
- [queryTeamInfoByKeywordAsync](../wiki/nim.team.NIMTeam#queryteaminfobykeywordasync)
- [updateTInfoLocal](../wiki/nim.team.NIMTeam#updatetinfolocal)
- [getTeamInfoBatchTrans](../wiki/nim.team.NIMTeam#getteaminfobatchtrans)
- [getTeaminfoList](../wiki/nim.team.NIMTeam#getteaminfolist)

### Properties

- [team](../wiki/nim.team.NIMTeam#team)

### Constructors

- [constructor](../wiki/nim.team.NIMTeam#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"teamEvent"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"teamEvent"``[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"teamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>]) => `void`[]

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
| `event` | ``"teamEvent"`` |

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
| `T` | extends ``"teamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"teamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"teamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"teamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"teamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"teamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMTeamEvents`](../wiki/nim.team.NIMTeamEvents)\>[`Extract`<`T`, ``"teamEvent"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMTeam`](../wiki/nim.team.NIMTeam)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"teamEvent"`` |

#### Returns

[`NIMTeam`](../wiki/nim.team.NIMTeam)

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

ts/nim/team.ts:39

___

### createTeamAsync

▸ **createTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

创建群组

**`Deprecated`**

该接口已过时，请使用 createTeamAsyncEx 创建群组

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 群通知的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:60

___

### createTeamAsyncEx

▸ **createTeamAsyncEx**(`info`, `ids`, `invitationPostscript`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 群通知的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:103

___

### dismissAsync

▸ **dismissAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 解散群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:142

___

### inviteAsync

▸ **inviteAsync**(`tid`, `ids`, `invitationPostscript`, `invitationAttachment`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:179

___

### kickAsync

▸ **kickAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:224

___

### leaveAsync

▸ **leaveAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 离开群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:258

___

### updateTeamInfoAsync

▸ **updateTeamInfoAsync**(`tid`, `info`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

更新群信息

**`Note`**

<pre>
200:成功
802:没有群权限、群主不能退群
803:群不存在
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) | - |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 更新群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:290

___

### applyJoinAsync

▸ **applyJoinAsync**(`tid`, `reason`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 申请入群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:327

___

### passJoinApplyAsync

▸ **passJoinApplyAsync**(`tid`, `applicantId`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 同意入群申请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:364

___

### rejectJoinApplyAsync

▸ **rejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 拒绝入群申请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:400

___

### addManagersAsync

▸ **addManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 添加管理员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:435

___

### removeManagersAsync

▸ **removeManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 删除管理员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:469

___

### transferTeamAsync

▸ **transferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 移交群主的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:505

___

### updateMyPropertyAsync

▸ **updateMyPropertyAsync**(`prop`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 更新自己的群属性的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:539

___

### updateOtherNickAsync

▸ **updateOtherNickAsync**(`prop`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

修改别人的群昵称

**`Note`**

<pre>
200:成功
802:没有权限
803:群不存在
804:不在群里
805:群类型不对
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) | 群成员属性 |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 修改别人的群昵称的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:572

___

### acceptInvitationAsync

▸ **acceptInvitationAsync**(`tid`, `inviterId`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 接受邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:605

___

### rejectInvitationAsync

▸ **rejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 拒绝邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:640

___

### queryAllMyTeamsAsync

▸ **queryAllMyTeamsAsync**(`cb`, `jsonExtension`): `Promise`<[`number`, `string`[]]\>

查询所有群

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMyTeamsCallback`](../wiki/nim_def.team_def#queryallmyteamscallback) | 查询所有群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, `string`[]]\>

void 无返回值

#### Defined in

ts/nim/team.ts:666

___

### queryAllMyTeamsInfoAsync

▸ **queryAllMyTeamsInfoAsync**(`cb`, `jsonExtension`): `Promise`<[`number`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]]\>

查询所有群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMyTeamsInfoCallback`](../wiki/nim_def.team_def#queryallmyteamsinfocallback) | 查询所有群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]]\>

void 无返回值

#### Defined in

ts/nim/team.ts:682

___

### queryMyAllMemberInfosAsync

▸ **queryMyAllMemberInfosAsync**(`cb`, `jsonExtension`): `Promise`<[`number`, [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]]\>

查询所有群里我的成员信息（使用场景：获取了所有群列表后，需要查询自己在每个群里自己的成员信息，使用成员信息里的bits字段，可以判断当某个群发来消息后，是否做消息通知）

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QueryTeamMyAllMemberInfosCallback`](../wiki/nim_def.team_def#queryteammyallmemberinfoscallback) | 查询所有群里我的成员信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]]\>

void 无返回值

#### Defined in

ts/nim/team.ts:698

___

### queryTeamMembersAsync

▸ **queryTeamMembersAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [`string`, `number`, [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]]\>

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
| `cb` | ``null`` \| [`QueryTeamMembersCallback`](../wiki/nim_def.team_def#queryteammemberscallback) | 查询群成员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [`string`, `number`, [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:721

___

### queryTeamMemberAsync

▸ **queryTeamMemberAsync**(`tid`, `id`, `cb`, `jsonExtension`): `Promise`<[[`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)]\>

查询(单个)群成员信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `id` | `string` | 群成员id |
| `cb` | ``null`` \| [`QueryTeamMemberCallback`](../wiki/nim_def.team_def#queryteammembercallback) | 查询群成员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:751

___

### queryTeamInfoAsync

▸ **queryTeamInfoAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [`string`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)]\>

查询群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | ``null`` \| [`QueryTeamInfoCallback`](../wiki/nim_def.team_def#queryteaminfocallback) | 查询群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [`string`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:773

___

### queryTeamInfoOnlineAsync

▸ **queryTeamInfoOnlineAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 获取群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:803

___

### muteMemberAsync

▸ **muteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:838

___

### muteAsync

▸ **muteAsync**(`tid`, `set_mute`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:871

___

### queryMuteListOnlineAsync

▸ **queryMuteListOnlineAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]]\>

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
| `cb` | ``null`` \| [`QueryTeamMembersOnlineCallback`](../wiki/nim_def.team_def#queryteammembersonlinecallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:903

___

### teamMsgAckRead

▸ **teamMsgAckRead**(`tid`, `msgs`, `cb`, `jsonExtension`): `Promise`<[`string`, `string`[], `string`[], `string`[]]\>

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
| `cb` | ``null`` \| [`TeamMsgAckReadCallback`](../wiki/nim_def.team_def#teammsgackreadcallback) | 回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`string`, `string`[], `string`[], `string`[]]\>

void 无返回值

#### Defined in

ts/nim/team.ts:938

___

### teamMsgQueryUnreadList

▸ **teamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `jsonExtension`): `Promise`<[[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

根据指定 ID 获取群组消息已读未读情况
@param[in] tid		群组id
@param[in] msg		群消息
@param[in] accids    要查询的 ID 列表
@param[in] jsonExtension json扩展参数（备用，目前不需要）
@param[in] cb		回调函数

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`Promise`<[[`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)]\>

void 无返回值

#### Defined in

ts/nim/team.ts:972

___

### queryTeamMembersInvitor

▸ **queryTeamMembersInvitor**(`tid`, `members`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `Map`<`string`, `string`\>]\>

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
| `cb` | ``null`` \| [`QueryTeamMembersInvitorCallback`](../wiki/nim_def.team_def#queryteammembersinvitorcallback) | 回调函数 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `number`, `Map`<`string`, `string`\>]\>

void 无返回值

#### Defined in

ts/nim/team.ts:999

___

### queryTeamInfoByKeywordAsync

▸ **queryTeamInfoByKeywordAsync**(`keyword`, `cb`, `jsonExtension`): `Promise`<[`number`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]]\>

查询群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyword` | `string` | 要查询的关键字 |
| `cb` | ``null`` \| [`QueryTeamsInfoCallback`](../wiki/nim_def.team_def#queryteamsinfocallback) | 查询群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/team.ts:1020

___

### updateTInfoLocal

▸ **updateTInfoLocal**(`infos`, `cb`, `jsonExtension`): `Promise`<[`string`[], `string`[]]\>

更新群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `infos` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] | - |
| `cb` | ``null`` \| [`UpdateTInfoLocalCallback`](../wiki/nim_def.team_def#updatetinfolocalcallback) | 更新群信息的回调函数,回调中会指明更新成功与失败的群ID |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`string`[], `string`[]]\>

void

#### Defined in

ts/nim/team.ts:1043

___

### getTeamInfoBatchTrans

▸ **getTeamInfoBatchTrans**(`cb`, `time_tag`, `jsonExtension`): `Promise`<[`number`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]]\>

查询所有群

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`GetTeamInfoBatchSFTransCallback`](../wiki/nim_def.team_def#getteaminfobatchsftranscallback) | 查询所有群的回调函数 |
| `time_tag` | `number` | 时间戳，没有特殊需求此参数赋0 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]]\>

void 无返回值

#### Defined in

ts/nim/team.ts:1064

___

### getTeaminfoList

▸ **getTeaminfoList**(`tids`, `cb`): `Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[], `string`[]]\>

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
| `cb` | ``null`` \| [`GetTeamInfoListCallback`](../wiki/nim_def.team_def#getteaminfolistcallback) | 查询给定的一组群ID详细信息的回调模板 |

#### Returns

`Promise`<[[`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[], `string`[]]\>

void 无返回值

#### Defined in

ts/nim/team.ts:1090

## Properties

### team

• **team**: [`NIMTeamAPI`](../wiki/nim_def.team_def.NIMTeamAPI)

#### Defined in

ts/nim/team.ts:32

## Constructors

### constructor

• **new NIMTeam**()

#### Overrides

EventEmitter&lt;NIMTeamEvents\&gt;.constructor

#### Defined in

ts/nim/team.ts:33
