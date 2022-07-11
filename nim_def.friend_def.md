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

[ts/nim_def/friend_def.ts:63](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/friend_def.ts#L63)

___

### FriendOptCallback

Ƭ **FriendOptCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/friend_def.ts:64](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/friend_def.ts#L64)

___

### GetFriendsListCallback

Ƭ **GetFriendsListCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`FriendProfile`](../wiki/nim_def.friend_def.FriendProfile)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/friend_def.ts:65](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/friend_def.ts#L65)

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

[ts/nim_def/friend_def.ts:66](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/friend_def.ts#L66)
