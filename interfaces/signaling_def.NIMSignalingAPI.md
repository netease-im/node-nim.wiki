[node-nim](../README.md) / [Exports](../modules.md) / [signaling\_def](../modules/signaling_def.md) / NIMSignalingAPI

# Interface: NIMSignalingAPI

[signaling_def](../modules/signaling_def.md).NIMSignalingAPI

## Table of contents

### Methods

- [Accept](signaling_def.NIMSignalingAPI.md#accept)
- [Call](signaling_def.NIMSignalingAPI.md#call)
- [CancelInvite](signaling_def.NIMSignalingAPI.md#cancelinvite)
- [Control](signaling_def.NIMSignalingAPI.md#control)
- [Invite](signaling_def.NIMSignalingAPI.md#invite)
- [Join](signaling_def.NIMSignalingAPI.md#join)
- [Leave](signaling_def.NIMSignalingAPI.md#leave)
- [QueryChannelInfo](signaling_def.NIMSignalingAPI.md#querychannelinfo)
- [RegChannelsSyncCb](signaling_def.NIMSignalingAPI.md#regchannelssynccb)
- [RegMembersSyncCb](signaling_def.NIMSignalingAPI.md#regmemberssynccb)
- [RegMutilClientSyncNotifyCb](signaling_def.NIMSignalingAPI.md#regmutilclientsyncnotifycb)
- [RegOfflineNotifyCb](signaling_def.NIMSignalingAPI.md#regofflinenotifycb)
- [RegOnlineNotifyCb](signaling_def.NIMSignalingAPI.md#regonlinenotifycb)
- [Reject](signaling_def.NIMSignalingAPI.md#reject)
- [SignalingClose](signaling_def.NIMSignalingAPI.md#signalingclose)
- [SignalingCreate](signaling_def.NIMSignalingAPI.md#signalingcreate)

## Methods

### Accept

▸ **Accept**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingAcceptParam`](signaling_def.SignalingAcceptParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:187](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L187)

___

### Call

▸ **Call**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCallParam`](signaling_def.SignalingCallParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:179](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L179)

___

### CancelInvite

▸ **CancelInvite**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCancelInviteParam`](signaling_def.SignalingCancelInviteParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:183](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L183)

___

### Control

▸ **Control**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingControlParam`](signaling_def.SignalingControlParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:189](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L189)

___

### Invite

▸ **Invite**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingInviteParam`](signaling_def.SignalingInviteParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:181](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L181)

___

### Join

▸ **Join**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingJoinParam`](signaling_def.SignalingJoinParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:173](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L173)

___

### Leave

▸ **Leave**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingLeaveParam`](signaling_def.SignalingLeaveParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:175](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L175)

___

### QueryChannelInfo

▸ **QueryChannelInfo**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingQueryChannelInfoParam`](signaling_def.SignalingQueryChannelInfoParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:177](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L177)

___

### RegChannelsSyncCb

▸ **RegChannelsSyncCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingChannelListCallback`](signaling_def.SignalingChannelListCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:165](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L165)

___

### RegMembersSyncCb

▸ **RegMembersSyncCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingChannelCallback`](signaling_def.SignalingChannelCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:167](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L167)

___

### RegMutilClientSyncNotifyCb

▸ **RegMutilClientSyncNotifyCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingNotifyCallback`](signaling_def.SignalingNotifyCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:161](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L161)

___

### RegOfflineNotifyCb

▸ **RegOfflineNotifyCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingNotifyListCallback`](signaling_def.SignalingNotifyListCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:163](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L163)

___

### RegOnlineNotifyCb

▸ **RegOnlineNotifyCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingNotifyCallback`](signaling_def.SignalingNotifyCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:159](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L159)

___

### Reject

▸ **Reject**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingRejectParam`](signaling_def.SignalingRejectParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:185](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L185)

___

### SignalingClose

▸ **SignalingClose**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCloseParam`](signaling_def.SignalingCloseParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:171](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L171)

___

### SignalingCreate

▸ **SignalingCreate**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCreateParam`](signaling_def.SignalingCreateParam.md) |
| `cb` | [`SignalingOptCallback`](signaling_def.SignalingOptCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:169](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L169)
