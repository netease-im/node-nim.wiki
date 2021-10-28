# Interface: NIMSignalingAPI

[signaling_def](../wiki/signaling_def).NIMSignalingAPI

## Table of contents

### Methods

- [Accept](../wiki/signaling_def.NIMSignalingAPI#accept)
- [Call](../wiki/signaling_def.NIMSignalingAPI#call)
- [CancelInvite](../wiki/signaling_def.NIMSignalingAPI#cancelinvite)
- [Control](../wiki/signaling_def.NIMSignalingAPI#control)
- [Invite](../wiki/signaling_def.NIMSignalingAPI#invite)
- [Join](../wiki/signaling_def.NIMSignalingAPI#join)
- [Leave](../wiki/signaling_def.NIMSignalingAPI#leave)
- [QueryChannelInfo](../wiki/signaling_def.NIMSignalingAPI#querychannelinfo)
- [RegChannelsSyncCb](../wiki/signaling_def.NIMSignalingAPI#regchannelssynccb)
- [RegMembersSyncCb](../wiki/signaling_def.NIMSignalingAPI#regmemberssynccb)
- [RegMutilClientSyncNotifyCb](../wiki/signaling_def.NIMSignalingAPI#regmutilclientsyncnotifycb)
- [RegOfflineNotifyCb](../wiki/signaling_def.NIMSignalingAPI#regofflinenotifycb)
- [RegOnlineNotifyCb](../wiki/signaling_def.NIMSignalingAPI#regonlinenotifycb)
- [Reject](../wiki/signaling_def.NIMSignalingAPI#reject)
- [SignalingClose](../wiki/signaling_def.NIMSignalingAPI#signalingclose)
- [SignalingCreate](../wiki/signaling_def.NIMSignalingAPI#signalingcreate)

## Methods

### Accept

▸ **Accept**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingAcceptParam`](../wiki/signaling_def.SignalingAcceptParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingCallParam`](../wiki/signaling_def.SignalingCallParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingCancelInviteParam`](../wiki/signaling_def.SignalingCancelInviteParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingControlParam`](../wiki/signaling_def.SignalingControlParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingInviteParam`](../wiki/signaling_def.SignalingInviteParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingJoinParam`](../wiki/signaling_def.SignalingJoinParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingLeaveParam`](../wiki/signaling_def.SignalingLeaveParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingQueryChannelInfoParam`](../wiki/signaling_def.SignalingQueryChannelInfoParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `cb` | [`SignalingChannelListCallback`](../wiki/signaling_def.SignalingChannelListCallback) |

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
| `cb` | [`SignalingChannelCallback`](../wiki/signaling_def.SignalingChannelCallback) |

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
| `cb` | [`SignalingNotifyCallback`](../wiki/signaling_def.SignalingNotifyCallback) |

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
| `cb` | [`SignalingNotifyListCallback`](../wiki/signaling_def.SignalingNotifyListCallback) |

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
| `cb` | [`SignalingNotifyCallback`](../wiki/signaling_def.SignalingNotifyCallback) |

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
| `param` | [`SignalingRejectParam`](../wiki/signaling_def.SignalingRejectParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingCloseParam`](../wiki/signaling_def.SignalingCloseParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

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
| `param` | [`SignalingCreateParam`](../wiki/signaling_def.SignalingCreateParam) |
| `cb` | [`SignalingOptCallback`](../wiki/signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

[ts/api/signaling_def.ts:169](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/signaling_def.ts#L169)
