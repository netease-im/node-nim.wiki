# Module: def/friend\_def

## Table of contents

### Enumerations

- [NIMFriendFlag](../wiki/def.friend_def.NIMFriendFlag)
- [NIMFriendSource](../wiki/def.friend_def.NIMFriendSource)
- [NIMVerifyType](../wiki/def.friend_def.NIMVerifyType)
- [NIMFriendQueryType](../wiki/def.friend_def.NIMFriendQueryType)
- [NIMFriendChangeType](../wiki/def.friend_def.NIMFriendChangeType)

### Interfaces

- [DeleteFriendOption](../wiki/def.friend_def.DeleteFriendOption)
- [FriendProfile](../wiki/def.friend_def.FriendProfile)
- [FriendChangeEvent](../wiki/def.friend_def.FriendChangeEvent)
- [NIMFriendAPI](../wiki/def.friend_def.NIMFriendAPI)

### Type aliases

- [FriendChangeCallback](../wiki/def.friend_def#friendchangecallback)
- [FriendOptCallback](../wiki/def.friend_def#friendoptcallback)
- [GetFriendsListCallback](../wiki/def.friend_def#getfriendslistcallback)
- [GetFriendProfileCallback](../wiki/def.friend_def#getfriendprofilecallback)

## Type aliases

### FriendChangeCallback

Ƭ **FriendChangeCallback**: (`result`: [`FriendChangeEvent`](../wiki/def.friend_def.FriendChangeEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`FriendChangeEvent`](../wiki/def.friend_def.FriendChangeEvent) |

##### Returns

`void`

#### Defined in

[ts/def/friend_def.ts:61](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/friend_def.ts#L61)

___

### FriendOptCallback

Ƭ **FriendOptCallback**: (`rescode`: `number`) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/friend_def.ts:62](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/friend_def.ts#L62)

___

### GetFriendsListCallback

Ƭ **GetFriendsListCallback**: (`rescode`: `number`, `result`: [`FriendProfile`](../wiki/def.friend_def.FriendProfile)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`FriendProfile`](../wiki/def.friend_def.FriendProfile)[] |

##### Returns

`void`

#### Defined in

[ts/def/friend_def.ts:63](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/friend_def.ts#L63)

___

### GetFriendProfileCallback

Ƭ **GetFriendProfileCallback**: (`accid`: `string`, `result`: [`FriendProfile`](../wiki/def.friend_def.FriendProfile)) => `void`

#### Type declaration

▸ (`accid`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `result` | [`FriendProfile`](../wiki/def.friend_def.FriendProfile) |

##### Returns

`void`

#### Defined in

[ts/def/friend_def.ts:64](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/friend_def.ts#L64)
