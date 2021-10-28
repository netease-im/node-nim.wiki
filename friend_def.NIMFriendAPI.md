# Interface: NIMFriendAPI

[friend_def](../wiki/friend_def).NIMFriendAPI

## Table of contents

### Methods

- [Delete](../wiki/friend_def.NIMFriendAPI#delete)
- [GetFriendProfile](../wiki/friend_def.NIMFriendAPI#getfriendprofile)
- [GetList](../wiki/friend_def.NIMFriendAPI#getlist)
- [QueryFriendListByKeyword](../wiki/friend_def.NIMFriendAPI#queryfriendlistbykeyword)
- [RegChangeCb](../wiki/friend_def.NIMFriendAPI#regchangecb)
- [Request](../wiki/friend_def.NIMFriendAPI#request)
- [Update](../wiki/friend_def.NIMFriendAPI#update)

## Methods

### Delete

▸ **Delete**(`accid`, `option`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `option` | [`NIMDeleteFriendOption`](../wiki/friend_def.NIMDeleteFriendOption) |
| `cb` | [`NIMFriendOptCallback`](../wiki/friend_def.NIMFriendOptCallback) |

#### Returns

`boolean`

#### Defined in

[ts/api/friend_def.ts:86](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L86)

___

### GetFriendProfile

▸ **GetFriendProfile**(`accid`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `cb` | [`NIMGetFriendProfileCallback`](../wiki/friend_def.NIMGetFriendProfileCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/friend_def.ts:92](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L92)

___

### GetList

▸ **GetList**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetFriendsListCallback`](../wiki/friend_def.NIMGetFriendsListCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/friend_def.ts:90](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L90)

___

### QueryFriendListByKeyword

▸ **QueryFriendListByKeyword**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMGetFriendsListCallback`](../wiki/friend_def.NIMGetFriendsListCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/friend_def.ts:94](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L94)

___

### RegChangeCb

▸ **RegChangeCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMFriendChangeCallback`](../wiki/friend_def.NIMFriendChangeCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/friend_def.ts:82](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L82)

___

### Request

▸ **Request**(`accid`, `verify_type`, `msg`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `verify_type` | [`NIMverify_type`](../wiki/friend_def.NIMverify_type) |
| `msg` | `string` |
| `cb` | [`NIMFriendOptCallback`](../wiki/friend_def.NIMFriendOptCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/friend_def.ts:84](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L84)

___

### Update

▸ **Update**(`profile`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `profile` | [`NIMFriendProfile`](../wiki/friend_def.NIMFriendProfile) |
| `cb` | [`NIMFriendOptCallback`](../wiki/friend_def.NIMFriendOptCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/friend_def.ts:88](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L88)
