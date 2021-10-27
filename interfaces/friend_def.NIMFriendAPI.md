[node-nim](../README.md) / [Exports](../modules.md) / [friend\_def](../modules/friend_def.md) / NIMFriendAPI

# Interface: NIMFriendAPI

[friend_def](../modules/friend_def.md).NIMFriendAPI

## Table of contents

### Methods

- [Delete](friend_def.NIMFriendAPI.md#delete)
- [GetFriendProfile](friend_def.NIMFriendAPI.md#getfriendprofile)
- [GetList](friend_def.NIMFriendAPI.md#getlist)
- [QueryFriendListByKeyword](friend_def.NIMFriendAPI.md#queryfriendlistbykeyword)
- [RegChangeCb](friend_def.NIMFriendAPI.md#regchangecb)
- [Request](friend_def.NIMFriendAPI.md#request)
- [Update](friend_def.NIMFriendAPI.md#update)

## Methods

### Delete

▸ **Delete**(`accid`, `option`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `option` | [`NIMDeleteFriendOption`](friend_def.NIMDeleteFriendOption.md) |
| `cb` | [`NIMFriendOptCallback`](friend_def.NIMFriendOptCallback.md) |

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
| `cb` | [`NIMGetFriendProfileCallback`](friend_def.NIMGetFriendProfileCallback.md) |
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
| `cb` | [`NIMGetFriendsListCallback`](friend_def.NIMGetFriendsListCallback.md) |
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
| `cb` | [`NIMGetFriendsListCallback`](friend_def.NIMGetFriendsListCallback.md) |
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
| `cb` | [`NIMFriendChangeCallback`](friend_def.NIMFriendChangeCallback.md) |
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
| `verify_type` | [`NIMverify_type`](../enums/friend_def.NIMverify_type.md) |
| `msg` | `string` |
| `cb` | [`NIMFriendOptCallback`](friend_def.NIMFriendOptCallback.md) |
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
| `profile` | [`NIMFriendProfile`](friend_def.NIMFriendProfile.md) |
| `cb` | [`NIMFriendOptCallback`](friend_def.NIMFriendOptCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/friend_def.ts:88](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/friend_def.ts#L88)
