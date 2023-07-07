# Class: NIMSuperTeam

[nim/super_team](../wiki/nim.super_team).NIMSuperTeam

## Hierarchy

- `EventEmitter`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>

  ↳ **`NIMSuperTeam`**

## Table of contents

### Methods

- [eventNames](../wiki/nim.super_team.NIMSuperTeam#eventnames)
- [listeners](../wiki/nim.super_team.NIMSuperTeam#listeners)
- [listenerCount](../wiki/nim.super_team.NIMSuperTeam#listenercount)
- [emit](../wiki/nim.super_team.NIMSuperTeam#emit)
- [on](../wiki/nim.super_team.NIMSuperTeam#on)
- [addListener](../wiki/nim.super_team.NIMSuperTeam#addlistener)
- [once](../wiki/nim.super_team.NIMSuperTeam#once)
- [removeListener](../wiki/nim.super_team.NIMSuperTeam#removelistener)
- [off](../wiki/nim.super_team.NIMSuperTeam#off)
- [removeAllListeners](../wiki/nim.super_team.NIMSuperTeam#removealllisteners)
- [initEventHandlers](../wiki/nim.super_team.NIMSuperTeam#initeventhandlers)
- [inviteAsync](../wiki/nim.super_team.NIMSuperTeam#inviteasync)
- [kickAsync](../wiki/nim.super_team.NIMSuperTeam#kickasync)
- [leaveAsync](../wiki/nim.super_team.NIMSuperTeam#leaveasync)
- [updateSuperTeamInfoAsync](../wiki/nim.super_team.NIMSuperTeam#updatesuperteaminfoasync)
- [applyJoinAsync](../wiki/nim.super_team.NIMSuperTeam#applyjoinasync)
- [passJoinApplyAsync](../wiki/nim.super_team.NIMSuperTeam#passjoinapplyasync)
- [rejectJoinApplyAsync](../wiki/nim.super_team.NIMSuperTeam#rejectjoinapplyasync)
- [addManagersAsync](../wiki/nim.super_team.NIMSuperTeam#addmanagersasync)
- [removeManagersAsync](../wiki/nim.super_team.NIMSuperTeam#removemanagersasync)
- [transferTeamAsync](../wiki/nim.super_team.NIMSuperTeam#transferteamasync)
- [updateMyPropertyAsync](../wiki/nim.super_team.NIMSuperTeam#updatemypropertyasync)
- [updateOtherNickAsync](../wiki/nim.super_team.NIMSuperTeam#updateothernickasync)
- [acceptInvitationAsync](../wiki/nim.super_team.NIMSuperTeam#acceptinvitationasync)
- [rejectInvitationAsync](../wiki/nim.super_team.NIMSuperTeam#rejectinvitationasync)
- [queryAllMySuperTeamsAsync](../wiki/nim.super_team.NIMSuperTeam#queryallmysuperteamsasync)
- [queryAllMySuperTeamsInfoAsync](../wiki/nim.super_team.NIMSuperTeam#queryallmysuperteamsinfoasync)
- [queryMyAllMemberInfosAsync](../wiki/nim.super_team.NIMSuperTeam#querymyallmemberinfosasync)
- [querySuperTeamMembersAsync](../wiki/nim.super_team.NIMSuperTeam#querysuperteammembersasync)
- [querySuperTeamMemberAsync](../wiki/nim.super_team.NIMSuperTeam#querysuperteammemberasync)
- [querySuperTeamInfoAsync](../wiki/nim.super_team.NIMSuperTeam#querysuperteaminfoasync)
- [querySuperTeamInfoOnlineAsync](../wiki/nim.super_team.NIMSuperTeam#querysuperteaminfoonlineasync)
- [muteMemberAsync](../wiki/nim.super_team.NIMSuperTeam#mutememberasync)
- [muteAsync](../wiki/nim.super_team.NIMSuperTeam#muteasync)
- [querySuperTeamsInfoByKeywordAsync](../wiki/nim.super_team.NIMSuperTeam#querysuperteamsinfobykeywordasync)

### Properties

- [team](../wiki/nim.super_team.NIMSuperTeam#team)

### Constructors

- [constructor](../wiki/nim.super_team.NIMSuperTeam#constructor)

## Methods

### eventNames

▸ **eventNames**(): ``"superTeamEvent"``[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

``"superTeamEvent"``[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"superTeamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>]) => `void`[]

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
| `event` | ``"superTeamEvent"`` |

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
| `T` | extends ``"superTeamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"superTeamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"superTeamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"superTeamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>]) => `void` |
| `context?` | `any` |

#### Returns

[`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"superTeamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends ``"superTeamEvent"`` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`NIMSuperTeamEvents`](../wiki/nim.super_team.NIMSuperTeamEvents)\>[`Extract`<`T`, ``"superTeamEvent"``\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | ``"superTeamEvent"`` |

#### Returns

[`NIMSuperTeam`](../wiki/nim.super_team.NIMSuperTeam)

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

ts/nim/super_team.ts:30

___

### inviteAsync

▸ **inviteAsync**(`tid`, `ids`, `invitationPostscript`, `invitationAttachment`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:52

___

### kickAsync

▸ **kickAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:97

___

### leaveAsync

▸ **leaveAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 离开群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:131

___

### updateSuperTeamInfoAsync

▸ **updateSuperTeamInfoAsync**(`tid`, `info`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `info` | [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo) | - |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 更新群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:163

___

### applyJoinAsync

▸ **applyJoinAsync**(`tid`, `reason`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 申请入群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:200

___

### passJoinApplyAsync

▸ **passJoinApplyAsync**(`tid`, `applicantId`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 同意入群申请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:237

___

### rejectJoinApplyAsync

▸ **rejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 拒绝入群申请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:273

___

### addManagersAsync

▸ **addManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 添加管理员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:314

___

### removeManagersAsync

▸ **removeManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 删除管理员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:348

___

### transferTeamAsync

▸ **transferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 移交群主的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:384

___

### updateMyPropertyAsync

▸ **updateMyPropertyAsync**(`prop`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

更新自己的群属性

**`Note`**

<pre>
200:成功
803:群不存在
805:群类型不对s
</pre>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `prop` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty) | 群成员属性 |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 更新自己的群属性的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:423

___

### updateOtherNickAsync

▸ **updateOtherNickAsync**(`prop`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `prop` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty) | 群成员属性 |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 修改别人的群昵称的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:456

___

### acceptInvitationAsync

▸ **acceptInvitationAsync**(`tid`, `inviterId`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 接受邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:489

___

### rejectInvitationAsync

▸ **rejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 拒绝邀请的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:524

___

### queryAllMySuperTeamsAsync

▸ **queryAllMySuperTeamsAsync**(`cb`, `jsonExtension`): `Promise`<[`number`, `string`[]]\>

查询所有群

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMySuperTeamsCallback`](../wiki/nim_def.super_team_def#queryallmysuperteamscallback) | 查询所有群的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, `string`[]]\>

void 无返回值

#### Defined in

ts/nim/super_team.ts:556

___

### queryAllMySuperTeamsInfoAsync

▸ **queryAllMySuperTeamsInfoAsync**(`cb`, `jsonExtension`): `Promise`<[`number`, [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)[]]\>

查询所有群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMySuperTeamsInfoCallback`](../wiki/nim_def.super_team_def#queryallmysuperteamsinfocallback) | 查询所有群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)[]]\>

void 无返回值

#### Defined in

ts/nim/super_team.ts:572

___

### queryMyAllMemberInfosAsync

▸ **queryMyAllMemberInfosAsync**(`cb`, `jsonExtension`): `Promise`<[`number`, [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[]]\>

查询所有群里我的成员信息（使用场景：获取了所有群列表后，需要查询自己在每个群里自己的成员信息，使用成员信息里的bits字段，可以判断当某个群发来消息后，是否做消息通知）

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `cb` | ``null`` \| [`QuerySuperTeamMyAllMemberInfosCallback`](../wiki/nim_def.super_team_def#querysuperteammyallmemberinfoscallback) | 查询所有群里我的成员信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[]]\>

void 无返回值

#### Defined in

ts/nim/super_team.ts:588

___

### querySuperTeamMembersAsync

▸ **querySuperTeamMembersAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [`number`, `string`, `number`, [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[]]\>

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
| `cb` | ``null`` \| [`QuerySuperTeamMembersCallback`](../wiki/nim_def.super_team_def#querysuperteammemberscallback) | 查询群成员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [`number`, `string`, `number`, [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:611

___

### querySuperTeamMemberAsync

▸ **querySuperTeamMemberAsync**(`tid`, `id`, `cb`, `jsonExtension`): `Promise`<[[`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)]\>

查询(单个)群成员信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `id` | `string` | 群成员id |
| `cb` | ``null`` \| [`QuerySuperTeamMemberCallback`](../wiki/nim_def.super_team_def#querysuperteammembercallback) | 查询群成员的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[[`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:641

___

### querySuperTeamInfoAsync

▸ **querySuperTeamInfoAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [`string`, [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)]\>

查询群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tid` | `string` | 群组id |
| `cb` | ``null`` \| [`QuerySuperTeamInfoCallback`](../wiki/nim_def.super_team_def#querysuperteaminfocallback) | 查询群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [`string`, [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:663

___

### querySuperTeamInfoOnlineAsync

▸ **querySuperTeamInfoOnlineAsync**(`tid`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 获取群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:693

___

### muteMemberAsync

▸ **muteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:728

___

### muteAsync

▸ **muteAsync**(`tid`, `set_mute`, `cb`, `jsonExtension`): `Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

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
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) | 踢人的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<``null`` \| [[`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:767

___

### querySuperTeamsInfoByKeywordAsync

▸ **querySuperTeamsInfoByKeywordAsync**(`keyword`, `cb`, `jsonExtension`): `Promise`<[`number`, [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)[]]\>

查询所有群信息

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `keyword` | `string` | 要查询的关键字 |
| `cb` | ``null`` \| [`QueryAllMySuperTeamsInfoCallback`](../wiki/nim_def.super_team_def#queryallmysuperteamsinfocallback) | 查询所有群信息的回调函数 |
| `jsonExtension` | `string` | json扩展参数（备用，目前不需要） |

#### Returns

`Promise`<[`number`, [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)[]]\>

boolean 检查参数如果不符合要求则返回失败

#### Defined in

ts/nim/super_team.ts:793

## Properties

### team

• **team**: [`NIMSuperTeamAPI`](../wiki/nim_def.super_team_def.NIMSuperTeamAPI)

#### Defined in

ts/nim/super_team.ts:23

## Constructors

### constructor

• **new NIMSuperTeam**()

#### Overrides

EventEmitter&lt;NIMSuperTeamEvents\&gt;.constructor

#### Defined in

ts/nim/super_team.ts:24
