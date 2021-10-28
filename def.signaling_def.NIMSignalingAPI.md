# Interface: NIMSignalingAPI

[def/signaling_def](../wiki/def.signaling_def).NIMSignalingAPI

## Table of contents

### Methods

- [Accept](../wiki/def.signaling_def.NIMSignalingAPI#accept)
- [Call](../wiki/def.signaling_def.NIMSignalingAPI#call)
- [CancelInvite](../wiki/def.signaling_def.NIMSignalingAPI#cancelinvite)
- [Control](../wiki/def.signaling_def.NIMSignalingAPI#control)
- [Invite](../wiki/def.signaling_def.NIMSignalingAPI#invite)
- [Join](../wiki/def.signaling_def.NIMSignalingAPI#join)
- [Leave](../wiki/def.signaling_def.NIMSignalingAPI#leave)
- [QueryChannelInfo](../wiki/def.signaling_def.NIMSignalingAPI#querychannelinfo)
- [RegChannelsSyncCb](../wiki/def.signaling_def.NIMSignalingAPI#regchannelssynccb)
- [RegMembersSyncCb](../wiki/def.signaling_def.NIMSignalingAPI#regmemberssynccb)
- [RegMutilClientSyncNotifyCb](../wiki/def.signaling_def.NIMSignalingAPI#regmutilclientsyncnotifycb)
- [RegOfflineNotifyCb](../wiki/def.signaling_def.NIMSignalingAPI#regofflinenotifycb)
- [RegOnlineNotifyCb](../wiki/def.signaling_def.NIMSignalingAPI#regonlinenotifycb)
- [Reject](../wiki/def.signaling_def.NIMSignalingAPI#reject)
- [SignalingClose](../wiki/def.signaling_def.NIMSignalingAPI#signalingclose)
- [SignalingCreate](../wiki/def.signaling_def.NIMSignalingAPI#signalingcreate)

## Methods

### Accept

▸ **Accept**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingAcceptParam`](../wiki/def.signaling_def.SignalingAcceptParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:187

___

### Call

▸ **Call**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCallParam`](../wiki/def.signaling_def.SignalingCallParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:179

___

### CancelInvite

▸ **CancelInvite**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCancelInviteParam`](../wiki/def.signaling_def.SignalingCancelInviteParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:183

___

### Control

▸ **Control**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingControlParam`](../wiki/def.signaling_def.SignalingControlParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:189

___

### Invite

▸ **Invite**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingInviteParam`](../wiki/def.signaling_def.SignalingInviteParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:181

___

### Join

▸ **Join**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingJoinParam`](../wiki/def.signaling_def.SignalingJoinParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:173

___

### Leave

▸ **Leave**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingLeaveParam`](../wiki/def.signaling_def.SignalingLeaveParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:175

___

### QueryChannelInfo

▸ **QueryChannelInfo**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingQueryChannelInfoParam`](../wiki/def.signaling_def.SignalingQueryChannelInfoParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:177

___

### RegChannelsSyncCb

▸ **RegChannelsSyncCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingChannelListCallback`](../wiki/def.signaling_def.SignalingChannelListCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:165

___

### RegMembersSyncCb

▸ **RegMembersSyncCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingChannelCallback`](../wiki/def.signaling_def.SignalingChannelCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:167

___

### RegMutilClientSyncNotifyCb

▸ **RegMutilClientSyncNotifyCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingNotifyCallback`](../wiki/def.signaling_def.SignalingNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:161

___

### RegOfflineNotifyCb

▸ **RegOfflineNotifyCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingNotifyListCallback`](../wiki/def.signaling_def.SignalingNotifyListCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:163

___

### RegOnlineNotifyCb

▸ **RegOnlineNotifyCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`SignalingNotifyCallback`](../wiki/def.signaling_def.SignalingNotifyCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:159

___

### Reject

▸ **Reject**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingRejectParam`](../wiki/def.signaling_def.SignalingRejectParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:185

___

### SignalingClose

▸ **SignalingClose**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCloseParam`](../wiki/def.signaling_def.SignalingCloseParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:171

___

### SignalingCreate

▸ **SignalingCreate**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingCreateParam`](../wiki/def.signaling_def.SignalingCreateParam) |
| `cb` | [`SignalingOptCallback`](../wiki/def.signaling_def.SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:169
