# Module: nim\_def/friend\_def

## Table of contents

### Enumerations

- [NIMFriendFlag](../wiki/nim_def.friend_def.NIMFriendFlag)
- [NIMFriendSource](../wiki/nim_def.friend_def.NIMFriendSource)
- [NIMVerifyType](../wiki/nim_def.friend_def.NIMVerifyType)
- [NIMFriendQueryType](../wiki/nim_def.friend_def.NIMFriendQueryType)
- [NIMFriendChangeType](../wiki/nim_def.friend_def.NIMFriendChangeType)

### Interfaces

- [DeleteFriendOption](../wiki/nim_def.friend_def.DeleteFriendOption)
- [FriendProfile](../wiki/nim_def.friend_def.FriendProfile)
- [FriendChangeEvent](../wiki/nim_def.friend_def.FriendChangeEvent)
- [NIMFriendAPI](../wiki/nim_def.friend_def.NIMFriendAPI)

### Type Aliases

- [FriendChangeCallback](../wiki/nim_def.friend_def#friendchangecallback)
- [FriendOptCallback](../wiki/nim_def.friend_def#friendoptcallback)
- [GetFriendsListCallback](../wiki/nim_def.friend_def#getfriendslistcallback)
- [GetFriendProfileCallback](../wiki/nim_def.friend_def#getfriendprofilecallback)

## Type Aliases

### FriendChangeCallback

Ƭ **FriendChangeCallback**: (`result`: [`FriendChangeEvent`](../wiki/nim_def.friend_def.FriendChangeEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`FriendChangeEvent`](../wiki/nim_def.friend_def.FriendChangeEvent) |

##### Returns

`void`

#### Defined in

[ts/nim_def/friend_def.ts:61](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/friend_def.ts#L61)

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

[ts/nim_def/friend_def.ts:62](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/friend_def.ts#L62)

___

### GetFriendsListCallback

Ƭ **GetFriendsListCallback**: (`rescode`: `number`, `result`: [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/friend_def.ts:63](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/friend_def.ts#L63)

___

### GetFriendProfileCallback

Ƭ **GetFriendProfileCallback**: (`accid`: `string`, `result`: [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)) => `void`

#### Type declaration

▸ (`accid`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `accid` | `string` |
| `result` | [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile) |

##### Returns

`void`

#### Defined in

[ts/nim_def/friend_def.ts:64](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/friend_def.ts#L64)
