# Class: QChatRoleModule

[qchat/role](../wiki/qchat.role).QChatRoleModule

## Hierarchy

- `EventEmitter`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>

  ↳ **`QChatRoleModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.role.QChatRoleModule#eventnames)
- [listeners](../wiki/qchat.role.QChatRoleModule#listeners)
- [listenerCount](../wiki/qchat.role.QChatRoleModule#listenercount)
- [emit](../wiki/qchat.role.QChatRoleModule#emit)
- [on](../wiki/qchat.role.QChatRoleModule#on)
- [addListener](../wiki/qchat.role.QChatRoleModule#addlistener)
- [once](../wiki/qchat.role.QChatRoleModule#once)
- [removeListener](../wiki/qchat.role.QChatRoleModule#removelistener)
- [off](../wiki/qchat.role.QChatRoleModule#off)
- [removeAllListeners](../wiki/qchat.role.QChatRoleModule#removealllisteners)
- [initEventHandlers](../wiki/qchat.role.QChatRoleModule#initeventhandlers)
- [createServerRole](../wiki/qchat.role.QChatRoleModule#createserverrole)
- [updateServerRole](../wiki/qchat.role.QChatRoleModule#updateserverrole)
- [updateServerRolePriorities](../wiki/qchat.role.QChatRoleModule#updateserverrolepriorities)
- [deleteServerRole](../wiki/qchat.role.QChatRoleModule#deleteserverrole)
- [getServerRoles](../wiki/qchat.role.QChatRoleModule#getserverroles)
- [addMembersToServerRole](../wiki/qchat.role.QChatRoleModule#addmemberstoserverrole)
- [removeMembersFromServerRole](../wiki/qchat.role.QChatRoleModule#removemembersfromserverrole)
- [getMembersFromServerRole](../wiki/qchat.role.QChatRoleModule#getmembersfromserverrole)
- [addChannelRole](../wiki/qchat.role.QChatRoleModule#addchannelrole)
- [updateChannelRole](../wiki/qchat.role.QChatRoleModule#updatechannelrole)
- [removeChannelRole](../wiki/qchat.role.QChatRoleModule#removechannelrole)
- [getChannelRoles](../wiki/qchat.role.QChatRoleModule#getchannelroles)
- [addMemberRole](../wiki/qchat.role.QChatRoleModule#addmemberrole)
- [updateMemberRole](../wiki/qchat.role.QChatRoleModule#updatememberrole)
- [removeMemberRole](../wiki/qchat.role.QChatRoleModule#removememberrole)
- [getMemberRoles](../wiki/qchat.role.QChatRoleModule#getmemberroles)
- [getRolesByAccid](../wiki/qchat.role.QChatRoleModule#getrolesbyaccid)
- [getExistingServerRolesByAccids](../wiki/qchat.role.QChatRoleModule#getexistingserverrolesbyaccids)
- [getExistingChannelRolesByServerRoleIds](../wiki/qchat.role.QChatRoleModule#getexistingchannelrolesbyserverroleids)
- [getExistingAccidsOfMemberRoles](../wiki/qchat.role.QChatRoleModule#getexistingaccidsofmemberroles)
- [getExistingAccidsInServerRole](../wiki/qchat.role.QChatRoleModule#getexistingaccidsinserverrole)
- [checkPermission](../wiki/qchat.role.QChatRoleModule#checkpermission)
- [checkPermissions](../wiki/qchat.role.QChatRoleModule#checkpermissions)
- [addChannelCategoryRole](../wiki/qchat.role.QChatRoleModule#addchannelcategoryrole)
- [removeChannelCategoryRole](../wiki/qchat.role.QChatRoleModule#removechannelcategoryrole)
- [updateChannelCategoryRole](../wiki/qchat.role.QChatRoleModule#updatechannelcategoryrole)
- [getChannelCategoryRolesPage](../wiki/qchat.role.QChatRoleModule#getchannelcategoryrolespage)
- [addChannelCategoryMemberRole](../wiki/qchat.role.QChatRoleModule#addchannelcategorymemberrole)
- [removeChannelCategoryMemberRole](../wiki/qchat.role.QChatRoleModule#removechannelcategorymemberrole)
- [updateChannelCategoryMemberRole](../wiki/qchat.role.QChatRoleModule#updatechannelcategorymemberrole)
- [getChannelCategoryMemberRolesPage](../wiki/qchat.role.QChatRoleModule#getchannelcategorymemberrolespage)

### Properties

- [instance](../wiki/qchat.role.QChatRoleModule#instance)

### Constructors

- [constructor](../wiki/qchat.role.QChatRoleModule#constructor)

## Methods

### eventNames

▸ **eventNames**(): `never`[]

Return an array listing the events for which the emitter has registered
listeners.

#### Returns

`never`[]

#### Inherited from

EventEmitter.eventNames

#### Defined in

node_modules/eventemitter3/index.d.ts:15

___

### listeners

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>]) => `void`[]

Return the listeners registered for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |

#### Returns

(...`args`: `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>]) => `void`[]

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
| `event` | `never` |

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
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `...args` | `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatRoleEvents`](../wiki/qchat.role.QChatRoleEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `undefined` |

#### Returns

[`QChatRoleModule`](../wiki/qchat.role.QChatRoleModule)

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

ts/qchat/role.ts:77

___

### createServerRole

▸ **createServerRole**(`param`): `Promise`<[`QChatCreateServerRoleResp`](../wiki/qchat_def.role_def.QChatCreateServerRoleResp)\>

**`Fn`**

createServerRole(param: QChatCreateServerRoleParam)

**`Brief`**

在服务器中创建一个身份组

**`See`**

QChatCreateServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatCreateServerRoleParam`](../wiki/qchat_def.role_def.QChatCreateServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatCreateServerRoleResp`](../wiki/qchat_def.role_def.QChatCreateServerRoleResp)\>

#### Defined in

ts/qchat/role.ts:84

___

### updateServerRole

▸ **updateServerRole**(`param`): `Promise`<[`QChatUpdateServerRoleResp`](../wiki/qchat_def.role_def.QChatUpdateServerRoleResp)\>

**`Fn`**

updateServerRole(param: QChatUpdateServerRoleParam)

**`Brief`**

更新服务器中指定身份组

**`See`**

QChatUpdateServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateServerRoleParam`](../wiki/qchat_def.role_def.QChatUpdateServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatUpdateServerRoleResp`](../wiki/qchat_def.role_def.QChatUpdateServerRoleResp)\>

#### Defined in

ts/qchat/role.ts:102

___

### updateServerRolePriorities

▸ **updateServerRolePriorities**(`param`): `Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

**`Fn`**

updateServerRolePriorities(param: QChatUpdateServerRolePrioritiesParam)

**`Brief`**

批量更新服务器身份组优先级，如果具备修改身份组优先级权限，则服务器会应用您传递的参数中身份组优先级列表所有的内容
如在 UI 展示中，允许拖拽对身份组优先级进行排序，则在排序完成后将最终的排序列表传递到参数中即可。

**`See`**

QChatUpdateServerRolePrioritiesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateServerRolePrioritiesParam`](../wiki/qchat_def.role_def.QChatUpdateServerRolePrioritiesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

#### Defined in

ts/qchat/role.ts:121

___

### deleteServerRole

▸ **deleteServerRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

deleteServerRole(param: QChatDeleteServerRoleParam)

**`Brief`**

从服务器中删除指定身份组

**`See`**

QChatDeleteServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatDeleteServerRoleParam`](../wiki/qchat_def.role_def.QChatDeleteServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

#### Defined in

ts/qchat/role.ts:139

___

### getServerRoles

▸ **getServerRoles**(`param`): `Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

**`Fn`**

getServerRoles(param: QChatGetServerRolesParam)

**`Brief`**

获取指定服务器下已创建的身份组列表

**`See`**

QChatGetServerRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetServerRolesParam`](../wiki/qchat_def.role_def.QChatGetServerRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

#### Defined in

ts/qchat/role.ts:157

___

### addMembersToServerRole

▸ **addMembersToServerRole**(`param`): `Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

**`Fn`**

addMembersToServerRole(param: QChatAddMembersToServerRoleParam)

**`Brief`**

添加部分成员到服务器指定的身份组中

**`See`**

QChatAddMembersToServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddMembersToServerRoleParam`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

#### Defined in

ts/qchat/role.ts:175

___

### removeMembersFromServerRole

▸ **removeMembersFromServerRole**(`param`): `Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

**`Fn`**

removeMembersFromServerRole(param: QChatRemoveMembersFromServerRoleParam)

**`Brief`**

从服务器指定身份组移除部分成员

**`See`**

QChatRemoveMembersFromServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveMembersFromServerRoleParam`](../wiki/qchat_def.role_def.QChatRemoveMembersFromServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMembersToServerRoleResp`](../wiki/qchat_def.role_def.QChatAddMembersToServerRoleResp)\>

#### Defined in

ts/qchat/role.ts:193

___

### getMembersFromServerRole

▸ **getMembersFromServerRole**(`param`): `Promise`<[`QChatGetMembersFromServerRoleResp`](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleResp)\>

**`Fn`**

getMembersFromServerRole(param: QChatGetMembersFromServerRoleParam)

**`Brief`**

分页从服务器指定身份组中查询成员列表

**`See`**

QChatGetMembersFromServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMembersFromServerRoleParam`](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetMembersFromServerRoleResp`](../wiki/qchat_def.role_def.QChatGetMembersFromServerRoleResp)\>

#### Defined in

ts/qchat/role.ts:211

___

### addChannelRole

▸ **addChannelRole**(`param`): `Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

**`Fn`**

addChannelRole(param: QChatAddChannelRoleParam)

**`Brief`**

添加一个身份组到频道

**`See`**

QChatAddChannelRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddChannelRoleParam`](../wiki/qchat_def.role_def.QChatAddChannelRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

#### Defined in

ts/qchat/role.ts:229

___

### updateChannelRole

▸ **updateChannelRole**(`param`): `Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

**`Fn`**

updateChannelRole(param: QChatUpdateChannelRoleParam)

**`Brief`**

更新频道中指定身份组的信息

**`See`**

QChatUpdateChannelRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateChannelRoleParam`](../wiki/qchat_def.role_def.QChatUpdateChannelRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelRoleResp)\>

#### Defined in

ts/qchat/role.ts:247

___

### removeChannelRole

▸ **removeChannelRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeChannelRole(param: QChatRemoveChannelRoleParam)

**`Brief`**

从频道中移除指定身份组

**`See`**

QChatRemoveChannelRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveChannelRoleParam`](../wiki/qchat_def.role_def.QChatRemoveChannelRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

#### Defined in

ts/qchat/role.ts:265

___

### getChannelRoles

▸ **getChannelRoles**(`param`): `Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

**`Fn`**

getChannelRoles(param: QChatGetChannelRolesParam)

**`Brief`**

获取频道下所有已分配的身份组信息

**`See`**

QChatGetChannelRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetChannelRolesParam`](../wiki/qchat_def.role_def.QChatGetChannelRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

#### Defined in

ts/qchat/role.ts:283

___

### addMemberRole

▸ **addMemberRole**(`param`): `Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

**`Fn`**

addMemberRole(param: QChatAddMemberRoleParam)

**`Brief`**

在频道中添加针对指定人的特殊权限配置

**`See`**

QChatAddMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddMemberRoleParam`](../wiki/qchat_def.role_def.QChatAddMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

#### Defined in

ts/qchat/role.ts:301

___

### updateMemberRole

▸ **updateMemberRole**(`param`): `Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

**`Fn`**

updateMemberRole(param: QChatUpdateMemberRoleParam)

**`Brief`**

更新频道中指定人的特殊权限配置

**`See`**

QChatUpdateMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateMemberRoleParam`](../wiki/qchat_def.role_def.QChatUpdateMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddMemberRoleResp)\>

#### Defined in

ts/qchat/role.ts:319

___

### removeMemberRole

▸ **removeMemberRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeMemberRole(param: QChatRemoveMemberRoleParam)

**`Brief`**

从频道中移除指定人的特殊权限配置

**`See`**

QChatRemoveMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveMemberRoleParam`](../wiki/qchat_def.role_def.QChatRemoveMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

#### Defined in

ts/qchat/role.ts:337

___

### getMemberRoles

▸ **getMemberRoles**(`param`): `Promise`<[`QChatGetMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetMemberRolesResp)\>

**`Fn`**

getMemberRoles(param: QChatGetMemberRolesParam)

**`Brief`**

分页获取频道下所有针对人的特殊权限配置列表

**`See`**

QChatGetMemberRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetMemberRolesParam`](../wiki/qchat_def.role_def.QChatGetMemberRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetMemberRolesResp)\>

#### Defined in

ts/qchat/role.ts:355

___

### getRolesByAccid

▸ **getRolesByAccid**(`param`): `Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

**`Fn`**

getRolesByAccid(param: QChatGetRolesByAccidParam)

**`Brief`**

根据用户 ID 获取其已经分配的身份组列表

**`See`**

QChatGetRolesByAccidParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetRolesByAccidParam`](../wiki/qchat_def.role_def.QChatGetRolesByAccidParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetServerRolesResp`](../wiki/qchat_def.role_def.QChatGetServerRolesResp)\>

#### Defined in

ts/qchat/role.ts:373

___

### getExistingServerRolesByAccids

▸ **getExistingServerRolesByAccids**(`param`): `Promise`<[`QChatGetExistingServerRolesByAccidsResp`](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsResp)\>

**`Fn`**

getExistingServerRolesByAccids(param: QChatGetExistingServerRolesByAccidsParam)

**`Brief`**

根据一组用户列表查询该列表下所有用户的身份组列表信息

**`See`**

QChatGetExistingServerRolesByAccidsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingServerRolesByAccidsParam`](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetExistingServerRolesByAccidsResp`](../wiki/qchat_def.role_def.QChatGetExistingServerRolesByAccidsResp)\>

#### Defined in

ts/qchat/role.ts:391

___

### getExistingChannelRolesByServerRoleIds

▸ **getExistingChannelRolesByServerRoleIds**(`param`): `Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

**`Fn`**

getExistingChannelRolesByServerRoleIds(param: QChatGetExistingChannelRolesByServerRoleIdsParam)

**`Brief`**

根据一组身份组列表查询频道中已经存在的身份组

**`See`**

QChatGetExistingChannelRolesByServerRoleIdsParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingChannelRolesByServerRoleIdsParam`](../wiki/qchat_def.role_def.QChatGetExistingChannelRolesByServerRoleIdsParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelRolesResp`](../wiki/qchat_def.role_def.QChatGetChannelRolesResp)\>

#### Defined in

ts/qchat/role.ts:409

___

### getExistingAccidsOfMemberRoles

▸ **getExistingAccidsOfMemberRoles**(`param`): `Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

**`Fn`**

getExistingAccidsOfMemberRoles(param: QChatGetExistingAccidsOfMemberRolesParam)

**`Brief`**

根据一组用户 ID 查询指定频道下的定制权限信息

**`See`**

QChatGetExistingAccidsOfMemberRolesParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingAccidsOfMemberRolesParam`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

#### Defined in

ts/qchat/role.ts:427

___

### getExistingAccidsInServerRole

▸ **getExistingAccidsInServerRole**(`param`): `Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

void GetExistingAccidsInServerRole(const QChatGetExistingAccidsInServerRoleParam& param)

**`Brief`**

查询服务器某身份组是否包含指定成员

**`See`**

QChatGetExistingAccidsInServerRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetExistingAccidsInServerRoleParam`](../wiki/qchat_def.role_def.QChatGetExistingAccidsInServerRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetExistingAccidsOfMemberRolesResp`](../wiki/qchat_def.role_def.QChatGetExistingAccidsOfMemberRolesResp)\>

#### Defined in

ts/qchat/role.ts:445

___

### checkPermission

▸ **checkPermission**(`param`): `Promise`<[`QChatCheckPermissionResp`](../wiki/qchat_def.role_def.QChatCheckPermissionResp)\>

**`Fn`**

checkPermission(param: QChatCheckPermissionParam)

**`Brief`**

查询当前登录用户是否拥有特定权限

**`See`**

QChatGetRolesByAccidParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatCheckPermissionParam`](../wiki/qchat_def.role_def.QChatCheckPermissionParam) | 参数见 |

#### Returns

`Promise`<[`QChatCheckPermissionResp`](../wiki/qchat_def.role_def.QChatCheckPermissionResp)\>

#### Defined in

ts/qchat/role.ts:463

___

### checkPermissions

▸ **checkPermissions**(`param`): `Promise`<[`QChatCheckPermissionsResp`](../wiki/qchat_def.role_def.QChatCheckPermissionsResp)\>

**`Fn`**

checkPermissions(param: QChatCheckPermissionsParam)

**`Brief`**

查询当前登录用户是否拥有特定权限

**`See`**

QChatGetRolesByAccidParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatCheckPermissionsParam`](../wiki/qchat_def.role_def.QChatCheckPermissionsParam) | 参数见 |

#### Returns

`Promise`<[`QChatCheckPermissionsResp`](../wiki/qchat_def.role_def.QChatCheckPermissionsResp)\>

#### Defined in

ts/qchat/role.ts:481

___

### addChannelCategoryRole

▸ **addChannelCategoryRole**(`param`): `Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

**`Fn`**

addChannelCategoryRole(param: QChatAddChannelCategoryRoleParam)

**`Brief`**

添加一个身份组到频道分组

**`See`**

QChatAddChannelCategoryRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddChannelCategoryRoleParam`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

#### Defined in

ts/qchat/role.ts:499

___

### removeChannelCategoryRole

▸ **removeChannelCategoryRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeChannelCategoryRole(param: QChatRemoveChannelCategoryRoleParam)

**`Brief`**

从频道分组中移除身份组

**`See`**

QChatRemoveChannelCategoryRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveChannelCategoryRoleParam`](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

#### Defined in

ts/qchat/role.ts:517

___

### updateChannelCategoryRole

▸ **updateChannelCategoryRole**(`param`): `Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

**`Fn`**

updateChannelCategoryRole(param: QChatUpdateChannelCategoryRoleParam)

**`Brief`**

更新频道分组中的身份组

**`See`**

QChatUpdateChannelCategoryRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateChannelCategoryRoleParam`](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryRoleResp)\>

#### Defined in

ts/qchat/role.ts:535

___

### getChannelCategoryRolesPage

▸ **getChannelCategoryRolesPage**(`param`): `Promise`<[`QChatGetChannelCategoryRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageResp)\>

**`Fn`**

getChannelCategoryRolesPage(param: QChatGetChannelCategoryRolesPageParam)

**`Brief`**

分页获取频道分组下的身份组列表

**`See`**

QChatGetChannelCategoryRolesPageParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetChannelCategoryRolesPageParam`](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelCategoryRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryRolesPageResp)\>

#### Defined in

ts/qchat/role.ts:553

___

### addChannelCategoryMemberRole

▸ **addChannelCategoryMemberRole**(`param`): `Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

**`Fn`**

addChannelCategoryMemberRole(param: QChatAddChannelCategoryMemberRoleParam)

**`Brief`**

定制指定成员在频道分组中的权限

**`See`**

QChatAddChannelCategoryMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatAddChannelCategoryMemberRoleParam`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

#### Defined in

ts/qchat/role.ts:571

___

### removeChannelCategoryMemberRole

▸ **removeChannelCategoryMemberRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeChannelCategoryMemberRole(param: QChatRemoveChannelCategoryMemberRoleParam)

**`Brief`**

取消指定成员在频道分组中的权限

**`See`**

QChatRemoveChannelCategoryMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatRemoveChannelCategoryMemberRoleParam`](../wiki/qchat_def.role_def.QChatRemoveChannelCategoryMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

#### Defined in

ts/qchat/role.ts:589

___

### updateChannelCategoryMemberRole

▸ **updateChannelCategoryMemberRole**(`param`): `Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

**`Fn`**

updateChannelCategoryMemberRole(param: QChatUpdateChannelCategoryMemberRoleParam)

**`Brief`**

更新指定成员在频道分组中的权限

**`See`**

QChatUpdateChannelCategoryMemberRoleParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatUpdateChannelCategoryMemberRoleParam`](../wiki/qchat_def.role_def.QChatUpdateChannelCategoryMemberRoleParam) | 参数见 |

#### Returns

`Promise`<[`QChatAddChannelCategoryMemberRoleResp`](../wiki/qchat_def.role_def.QChatAddChannelCategoryMemberRoleResp)\>

#### Defined in

ts/qchat/role.ts:607

___

### getChannelCategoryMemberRolesPage

▸ **getChannelCategoryMemberRolesPage**(`param`): `Promise`<[`QChatGetChannelCategoryMemberRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageResp)\>

**`Fn`**

getChannelCategoryMemberRolesPage(param: QChatGetChannelCategoryMemberRolesPageParam)

**`Brief`**

分页获取频道分组下的成员权限列表

**`See`**

QChatGetChannelCategoryMemberRolesPageParam

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `param` | [`QChatGetChannelCategoryMemberRolesPageParam`](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageParam) | 参数见 |

#### Returns

`Promise`<[`QChatGetChannelCategoryMemberRolesPageResp`](../wiki/qchat_def.role_def.QChatGetChannelCategoryMemberRolesPageResp)\>

#### Defined in

ts/qchat/role.ts:625

## Properties

### instance

• **instance**: `any`

#### Defined in

ts/qchat/role.ts:71

## Constructors

### constructor

• **new QChatRoleModule**()

#### Overrides

EventEmitter&lt;QChatRoleEvents\&gt;.constructor

#### Defined in

ts/qchat/role.ts:72
