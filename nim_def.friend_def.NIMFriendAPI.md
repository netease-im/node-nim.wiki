# Interface: NIMFriendAPI

[nim_def/friend_def](../wiki/nim_def.friend_def).NIMFriendAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.friend_def.NIMFriendAPI#initeventhandlers)
- [Request](../wiki/nim_def.friend_def.NIMFriendAPI#request)
- [Delete](../wiki/nim_def.friend_def.NIMFriendAPI#delete)
- [Update](../wiki/nim_def.friend_def.NIMFriendAPI#update)
- [GetList](../wiki/nim_def.friend_def.NIMFriendAPI#getlist)
- [GetFriendProfile](../wiki/nim_def.friend_def.NIMFriendAPI#getfriendprofile)
- [QueryFriendListByKeyword](../wiki/nim_def.friend_def.NIMFriendAPI#queryfriendlistbykeyword)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/friend_def.ts:69

___

### Request

▸ **Request**(`accid`, `verify_type`, `msg`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `verify_type` | [`NIMVerifyType`](../wiki/nim_def.friend_def.NIMVerifyType) |
| `msg` | `string` |
| `cb` | ``null`` \| [`FriendOptCallback`](../wiki/nim_def.friend_def#friendoptcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/friend_def.ts:71

___

### Delete

▸ **Delete**(`accid`, `option`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `option` | [`DeleteFriendOption`](../wiki/nim_def.friend_def.DeleteFriendOption) |
| `cb` | ``null`` \| [`FriendOptCallback`](../wiki/nim_def.friend_def#friendoptcallback) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/friend_def.ts:73

___

### Update

▸ **Update**(`profile`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `profile` | [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile) |
| `cb` | ``null`` \| [`FriendOptCallback`](../wiki/nim_def.friend_def#friendoptcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/friend_def.ts:75

___

### GetList

▸ **GetList**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`GetFriendsListCallback`](../wiki/nim_def.friend_def#getfriendslistcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/friend_def.ts:77

___

### GetFriendProfile

▸ **GetFriendProfile**(`accid`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `cb` | ``null`` \| [`GetFriendProfileCallback`](../wiki/nim_def.friend_def#getfriendprofilecallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/friend_def.ts:79

___

### QueryFriendListByKeyword

▸ **QueryFriendListByKeyword**(`keyword`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | ``null`` \| [`GetFriendsListCallback`](../wiki/nim_def.friend_def#getfriendslistcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/friend_def.ts:81
