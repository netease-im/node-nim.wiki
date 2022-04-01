# Interface: NIMFriendAPI

[def/friend_def](../wiki/def.friend_def).NIMFriendAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.friend_def.NIMFriendAPI#initeventhandlers)
- [Request](../wiki/def.friend_def.NIMFriendAPI#request)
- [Delete](../wiki/def.friend_def.NIMFriendAPI#delete)
- [Update](../wiki/def.friend_def.NIMFriendAPI#update)
- [GetList](../wiki/def.friend_def.NIMFriendAPI#getlist)
- [GetFriendProfile](../wiki/def.friend_def.NIMFriendAPI#getfriendprofile)
- [QueryFriendListByKeyword](../wiki/def.friend_def.NIMFriendAPI#queryfriendlistbykeyword)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/friend_def.ts:67](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/friend_def.ts#L67)

___

### Request

▸ **Request**(`accid`, `verify_type`, `msg`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `verify_type` | [`NIMVerifyType`](../wiki/def.friend_def.NIMVerifyType) |
| `msg` | `string` |
| `cb` | [`FriendOptCallback`](../wiki/def.friend_def#friendoptcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/friend_def.ts:69](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/friend_def.ts#L69)

___

### Delete

▸ **Delete**(`accid`, `option`, `cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `option` | [`DeleteFriendOption`](../wiki/def.friend_def.DeleteFriendOption) |
| `cb` | [`FriendOptCallback`](../wiki/def.friend_def#friendoptcallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/friend_def.ts:71](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/friend_def.ts#L71)

___

### Update

▸ **Update**(`profile`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `profile` | [`FriendProfile`](../wiki/def.friend_def.FriendProfile) |
| `cb` | [`FriendOptCallback`](../wiki/def.friend_def#friendoptcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/friend_def.ts:73](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/friend_def.ts#L73)

___

### GetList

▸ **GetList**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`GetFriendsListCallback`](../wiki/def.friend_def#getfriendslistcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/friend_def.ts:75](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/friend_def.ts#L75)

___

### GetFriendProfile

▸ **GetFriendProfile**(`accid`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `cb` | [`GetFriendProfileCallback`](../wiki/def.friend_def#getfriendprofilecallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/friend_def.ts:77](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/friend_def.ts#L77)

___

### QueryFriendListByKeyword

▸ **QueryFriendListByKeyword**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`GetFriendsListCallback`](../wiki/def.friend_def#getfriendslistcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/friend_def.ts:79](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/friend_def.ts#L79)
