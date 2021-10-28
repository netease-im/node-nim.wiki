# Interface: NIMFriendAPI

[def/friend_def](../wiki/def.friend_def).NIMFriendAPI

## Table of contents

### Methods

- [Delete](../wiki/def.friend_def.NIMFriendAPI#delete)
- [GetFriendProfile](../wiki/def.friend_def.NIMFriendAPI#getfriendprofile)
- [GetList](../wiki/def.friend_def.NIMFriendAPI#getlist)
- [QueryFriendListByKeyword](../wiki/def.friend_def.NIMFriendAPI#queryfriendlistbykeyword)
- [RegChangeCb](../wiki/def.friend_def.NIMFriendAPI#regchangecb)
- [Request](../wiki/def.friend_def.NIMFriendAPI#request)
- [Update](../wiki/def.friend_def.NIMFriendAPI#update)

## Methods

### Delete

▸ **Delete**(`accid`, `option`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `option` | [`NIMDeleteFriendOption`](../wiki/def.friend_def.NIMDeleteFriendOption) |
| `cb` | [`NIMFriendOptCallback`](../wiki/def.friend_def.NIMFriendOptCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/friend_def.ts:86

___

### GetFriendProfile

▸ **GetFriendProfile**(`accid`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `cb` | [`NIMGetFriendProfileCallback`](../wiki/def.friend_def.NIMGetFriendProfileCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/friend_def.ts:92

___

### GetList

▸ **GetList**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetFriendsListCallback`](../wiki/def.friend_def.NIMGetFriendsListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/friend_def.ts:90

___

### QueryFriendListByKeyword

▸ **QueryFriendListByKeyword**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMGetFriendsListCallback`](../wiki/def.friend_def.NIMGetFriendsListCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/friend_def.ts:94

___

### RegChangeCb

▸ **RegChangeCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMFriendChangeCallback`](../wiki/def.friend_def.NIMFriendChangeCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/friend_def.ts:82

___

### Request

▸ **Request**(`accid`, `verify_type`, `msg`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `verify_type` | [`NIMverify_type`](../wiki/def.friend_def.NIMverify_type) |
| `msg` | `string` |
| `cb` | [`NIMFriendOptCallback`](../wiki/def.friend_def.NIMFriendOptCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/friend_def.ts:84

___

### Update

▸ **Update**(`profile`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `profile` | [`NIMFriendProfile`](../wiki/def.friend_def.NIMFriendProfile) |
| `cb` | [`NIMFriendOptCallback`](../wiki/def.friend_def.NIMFriendOptCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/friend_def.ts:88
