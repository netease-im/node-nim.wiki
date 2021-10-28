# Interface: NIMFriendAPI

## Table of contents

### Methods

- [Delete](../wiki/NIMFriendAPI#delete)
- [GetFriendProfile](../wiki/NIMFriendAPI#getfriendprofile)
- [GetList](../wiki/NIMFriendAPI#getlist)
- [QueryFriendListByKeyword](../wiki/NIMFriendAPI#queryfriendlistbykeyword)
- [RegChangeCb](../wiki/NIMFriendAPI#regchangecb)
- [Request](../wiki/NIMFriendAPI#request)
- [Update](../wiki/NIMFriendAPI#update)

## Methods

### Delete

▸ **Delete**(`accid`, `option`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `option` | [`NIMDeleteFriendOption`](../wiki/NIMDeleteFriendOption) |
| `cb` | [`NIMFriendOptCallback`](../wiki/NIMFriendOptCallback) |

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
| `cb` | [`NIMGetFriendProfileCallback`](../wiki/NIMGetFriendProfileCallback) |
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
| `cb` | [`NIMGetFriendsListCallback`](../wiki/NIMGetFriendsListCallback) |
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
| `cb` | [`NIMGetFriendsListCallback`](../wiki/NIMGetFriendsListCallback) |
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
| `cb` | [`NIMFriendChangeCallback`](../wiki/NIMFriendChangeCallback) |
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
| `verify_type` | [`NIMverify_type`](../wiki/NIMverify_type) |
| `msg` | `string` |
| `cb` | [`NIMFriendOptCallback`](../wiki/NIMFriendOptCallback) |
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
| `profile` | [`NIMFriendProfile`](../wiki/NIMFriendProfile) |
| `cb` | [`NIMFriendOptCallback`](../wiki/NIMFriendOptCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/friend_def.ts:88
