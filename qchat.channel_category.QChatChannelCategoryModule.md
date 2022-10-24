# Class: QChatChannelCategoryModule

[qchat/channel_category](../wiki/qchat.channel_category).QChatChannelCategoryModule

## Hierarchy

- `EventEmitter`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>

  ↳ **`QChatChannelCategoryModule`**

## Table of contents

### Methods

- [eventNames](../wiki/qchat.channel_category.QChatChannelCategoryModule#eventnames)
- [listeners](../wiki/qchat.channel_category.QChatChannelCategoryModule#listeners)
- [listenerCount](../wiki/qchat.channel_category.QChatChannelCategoryModule#listenercount)
- [emit](../wiki/qchat.channel_category.QChatChannelCategoryModule#emit)
- [on](../wiki/qchat.channel_category.QChatChannelCategoryModule#on)
- [addListener](../wiki/qchat.channel_category.QChatChannelCategoryModule#addlistener)
- [once](../wiki/qchat.channel_category.QChatChannelCategoryModule#once)
- [removeListener](../wiki/qchat.channel_category.QChatChannelCategoryModule#removelistener)
- [off](../wiki/qchat.channel_category.QChatChannelCategoryModule#off)
- [removeAllListeners](../wiki/qchat.channel_category.QChatChannelCategoryModule#removealllisteners)
- [initEventHandlers](../wiki/qchat.channel_category.QChatChannelCategoryModule#initeventhandlers)
- [createChannelCategory](../wiki/qchat.channel_category.QChatChannelCategoryModule#createchannelcategory)
- [updateChannelCategory](../wiki/qchat.channel_category.QChatChannelCategoryModule#updatechannelcategory)
- [removeChannelCategory](../wiki/qchat.channel_category.QChatChannelCategoryModule#removechannelcategory)
- [getChannelCategoriesByID](../wiki/qchat.channel_category.QChatChannelCategoryModule#getchannelcategoriesbyid)
- [getChannelCategoriesPage](../wiki/qchat.channel_category.QChatChannelCategoryModule#getchannelcategoriespage)
- [getChannelCategoryChannelsPage](../wiki/qchat.channel_category.QChatChannelCategoryModule#getchannelcategorychannelspage)
- [updateChannelCategoryWhiteBlackRole](../wiki/qchat.channel_category.QChatChannelCategoryModule#updatechannelcategorywhiteblackrole)
- [getExistingChannelCategoryWhiteBlackRoles](../wiki/qchat.channel_category.QChatChannelCategoryModule#getexistingchannelcategorywhiteblackroles)
- [getChannelCategoryWhiteBlackRolesPage](../wiki/qchat.channel_category.QChatChannelCategoryModule#getchannelcategorywhiteblackrolespage)
- [updateChannelCategoryWhiteBlackMembers](../wiki/qchat.channel_category.QChatChannelCategoryModule#updatechannelcategorywhiteblackmembers)
- [getExistingChannelCategoryWhiteBlackMembers](../wiki/qchat.channel_category.QChatChannelCategoryModule#getexistingchannelcategorywhiteblackmembers)
- [getChannelCategoryWhiteBlackMembersPage](../wiki/qchat.channel_category.QChatChannelCategoryModule#getchannelcategorywhiteblackmemberspage)

### Properties

- [instance](../wiki/qchat.channel_category.QChatChannelCategoryModule#instance)

### Constructors

- [constructor](../wiki/qchat.channel_category.QChatChannelCategoryModule#constructor)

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

▸ **listeners**<`T`\>(`event`): (...`args`: `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>]) => `void`[]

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

(...`args`: `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>]) => `void`[]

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
| `...args` | `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>] |

#### Returns

`boolean`

#### Inherited from

EventEmitter.emit

#### Defined in

node_modules/eventemitter3/index.d.ts:32

___

### on

▸ **on**<`T`\>(`event`, `fn`, `context?`): [`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

Add a listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

#### Inherited from

EventEmitter.on

#### Defined in

node_modules/eventemitter3/index.d.ts:40

___

### addListener

▸ **addListener**<`T`\>(`event`, `fn`, `context?`): [`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

#### Inherited from

EventEmitter.addListener

#### Defined in

node_modules/eventemitter3/index.d.ts:45

___

### once

▸ **once**<`T`\>(`event`, `fn`, `context?`): [`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

Add a one-time listener for a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn` | (...`args`: `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |

#### Returns

[`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

#### Inherited from

EventEmitter.once

#### Defined in

node_modules/eventemitter3/index.d.ts:54

___

### removeListener

▸ **removeListener**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

Remove the listeners of a given event.

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

#### Inherited from

EventEmitter.removeListener

#### Defined in

node_modules/eventemitter3/index.d.ts:63

___

### off

▸ **off**<`T`\>(`event`, `fn?`, `context?`, `once?`): [`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `T` |
| `fn?` | (...`args`: `ArgumentMap`<[`QChatChannelCategoryEvents`](../wiki/qchat.channel_category.QChatChannelCategoryEvents)\>[`Extract`<`T`, `never`\>]) => `void` |
| `context?` | `any` |
| `once?` | `boolean` |

#### Returns

[`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

#### Inherited from

EventEmitter.off

#### Defined in

node_modules/eventemitter3/index.d.ts:69

___

### removeAllListeners

▸ **removeAllListeners**(`event?`): [`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

Remove all listeners, or those of the specified event.

#### Parameters

| Name | Type |
| :------ | :------ |
| `event?` | `undefined` |

#### Returns

[`QChatChannelCategoryModule`](../wiki/qchat.channel_category.QChatChannelCategoryModule)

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

ts/qchat/channel_category.ts:39

___

### createChannelCategory

▸ **createChannelCategory**(`param`): `Promise`<[`QChatChannelCategoryCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)\>

**`Fn`**

createChannelCategory(param: QChatChannelCategoryCreateParam)
创建频道分组
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryCreateParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateParam) |

#### Returns

`Promise`<[`QChatChannelCategoryCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:47

___

### updateChannelCategory

▸ **updateChannelCategory**(`param`): `Promise`<[`QChatChannelCategoryCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)\>

**`Fn`**

updateChannelCategory(param: QChatChannelCategoryUpdateParam)
更新频道分组
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryUpdateParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateParam) |

#### Returns

`Promise`<[`QChatChannelCategoryCreateResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryCreateResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:66

___

### removeChannelCategory

▸ **removeChannelCategory**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

removeChannelCategory(param: QChatChannelCategoryRemoveParam)
删除频道分组
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryRemoveParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryRemoveParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:85

___

### getChannelCategoriesByID

▸ **getChannelCategoriesByID**(`param`): `Promise`<[`QChatChannelGetCategoriesByIDResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDResp)\>

**`Fn`**

getChannelCategoriesByID(param: QChatChannelGetCategoriesByIDParam)
根据分组ID查询频道分组
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetCategoriesByIDParam`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDParam) |

#### Returns

`Promise`<[`QChatChannelGetCategoriesByIDResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesByIDResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:104

___

### getChannelCategoriesPage

▸ **getChannelCategoriesPage**(`param`): `Promise`<[`QChatChannelGetCategoriesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageResp)\>

**`Fn`**

getChannelCategoriesPage(param: QChatChannelGetCategoriesPageParam)
查询频道分组列表(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetCategoriesPageParam`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageParam) |

#### Returns

`Promise`<[`QChatChannelGetCategoriesPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetCategoriesPageResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:123

___

### getChannelCategoryChannelsPage

▸ **getChannelCategoryChannelsPage**(`param`): `Promise`<[`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)\>

**`Fn`**

getChannelCategoryChannelsPage(param: QChatChannelGetCategoryChannelsPageParam)
查询频道分组下频道列表(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelGetCategoryChannelsPageParam`](../wiki/qchat_def.channel_def.QChatChannelGetCategoryChannelsPageParam) |

#### Returns

`Promise`<[`QChatChannelGetChannelsPageResp`](../wiki/qchat_def.channel_def.QChatChannelGetChannelsPageResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:142

___

### updateChannelCategoryWhiteBlackRole

▸ **updateChannelCategoryWhiteBlackRole**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

updateChannelCategoryWhiteBlackRole(param: QChatChannelCategoryUpdateWhiteBlackRoleParam)
更新频道分组白/黑名单身份组
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryUpdateWhiteBlackRoleParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackRoleParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:161

___

### getExistingChannelCategoryWhiteBlackRoles

▸ **getExistingChannelCategoryWhiteBlackRoles**(`param`): `Promise`<[`QChatChannelCategoryGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesResp)\>

**`Fn`**

getExistingChannelCategoryWhiteBlackRoles(param: QChatChannelCategoryGetExistingWhiteBlackRolesParam)
根据身份组ID查询频道分组白/黑名单身份组列表
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryGetExistingWhiteBlackRolesParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesParam) |

#### Returns

`Promise`<[`QChatChannelCategoryGetExistingWhiteBlackRolesResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackRolesResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:180

___

### getChannelCategoryWhiteBlackRolesPage

▸ **getChannelCategoryWhiteBlackRolesPage**(`param`): `Promise`<[`QChatChannelCategoryGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageResp)\>

**`Fn`**

getChannelCategoryWhiteBlackRolesPage(param: QChatChannelCategoryGetWhiteBlackRolesPageParam)
查询频道分组白/黑名单身份组列表(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryGetWhiteBlackRolesPageParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageParam) |

#### Returns

`Promise`<[`QChatChannelCategoryGetWhiteBlackRolesPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackRolesPageResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:201

___

### updateChannelCategoryWhiteBlackMembers

▸ **updateChannelCategoryWhiteBlackMembers**(`param`): `Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

**`Fn`**

updateChannelCategoryWhiteBlackMembers(param: QChatChannelCategoryUpdateWhiteBlackMembersParam)
更新频道分组白/黑名单成员
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryUpdateWhiteBlackMembersParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryUpdateWhiteBlackMembersParam) |

#### Returns

`Promise`<[`QChatBaseResp`](../wiki/qchat_def.public_def.QChatBaseResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:220

___

### getExistingChannelCategoryWhiteBlackMembers

▸ **getExistingChannelCategoryWhiteBlackMembers**(`param`): `Promise`<[`QChatChannelCategoryGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersResp)\>

**`Fn`**

getExistingChannelCategoryWhiteBlackMembers(param: QChatChannelCategoryGetExistingWhiteBlackMembersParam)
根据成员ID查询频道分组白/黑名单成员列表
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryGetExistingWhiteBlackMembersParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersParam) |

#### Returns

`Promise`<[`QChatChannelCategoryGetExistingWhiteBlackMembersResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetExistingWhiteBlackMembersResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:239

___

### getChannelCategoryWhiteBlackMembersPage

▸ **getChannelCategoryWhiteBlackMembersPage**(`param`): `Promise`<[`QChatChannelCategoryGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageResp)\>

**`Fn`**

getChannelCategoryWhiteBlackMembersPage(param: QChatChannelCategoryGetWhiteBlackMembersPageParam)
查询频道分组白/黑名单成员列表(分页)
@param[in] param 接口参数

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`QChatChannelCategoryGetWhiteBlackMembersPageParam`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageParam) |

#### Returns

`Promise`<[`QChatChannelCategoryGetWhiteBlackMembersPageResp`](../wiki/qchat_def.channel_def.QChatChannelCategoryGetWhiteBlackMembersPageResp)\>

void

#### Defined in

ts/qchat/channel_category.ts:260

## Properties

### instance

• **instance**: `any`

#### Defined in

ts/qchat/channel_category.ts:33

## Constructors

### constructor

• **new QChatChannelCategoryModule**()

#### Overrides

EventEmitter&lt;QChatChannelCategoryEvents\&gt;.constructor

#### Defined in

ts/qchat/channel_category.ts:34
