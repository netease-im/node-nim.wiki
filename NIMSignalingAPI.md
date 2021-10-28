# Interface: NIMSignalingAPI

## Table of contents

### Methods

- [Accept](../wiki/NIMSignalingAPI#accept)
- [Call](../wiki/NIMSignalingAPI#call)
- [CancelInvite](../wiki/NIMSignalingAPI#cancelinvite)
- [Control](../wiki/NIMSignalingAPI#control)
- [Invite](../wiki/NIMSignalingAPI#invite)
- [Join](../wiki/NIMSignalingAPI#join)
- [Leave](../wiki/NIMSignalingAPI#leave)
- [QueryChannelInfo](../wiki/NIMSignalingAPI#querychannelinfo)
- [RegChannelsSyncCb](../wiki/NIMSignalingAPI#regchannelssynccb)
- [RegMembersSyncCb](../wiki/NIMSignalingAPI#regmemberssynccb)
- [RegMutilClientSyncNotifyCb](../wiki/NIMSignalingAPI#regmutilclientsyncnotifycb)
- [RegOfflineNotifyCb](../wiki/NIMSignalingAPI#regofflinenotifycb)
- [RegOnlineNotifyCb](../wiki/NIMSignalingAPI#regonlinenotifycb)
- [Reject](../wiki/NIMSignalingAPI#reject)
- [SignalingClose](../wiki/NIMSignalingAPI#signalingclose)
- [SignalingCreate](../wiki/NIMSignalingAPI#signalingcreate)

## Methods

### Accept

▸ **Accept**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`SignalingAcceptParam`](../wiki/SignalingAcceptParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingCallParam`](../wiki/SignalingCallParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingCancelInviteParam`](../wiki/SignalingCancelInviteParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingControlParam`](../wiki/SignalingControlParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingInviteParam`](../wiki/SignalingInviteParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingJoinParam`](../wiki/SignalingJoinParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingLeaveParam`](../wiki/SignalingLeaveParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingQueryChannelInfoParam`](../wiki/SignalingQueryChannelInfoParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `cb` | [`SignalingChannelListCallback`](../wiki/SignalingChannelListCallback) |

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
| `cb` | [`SignalingChannelCallback`](../wiki/SignalingChannelCallback) |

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
| `cb` | [`SignalingNotifyCallback`](../wiki/SignalingNotifyCallback) |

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
| `cb` | [`SignalingNotifyListCallback`](../wiki/SignalingNotifyListCallback) |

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
| `cb` | [`SignalingNotifyCallback`](../wiki/SignalingNotifyCallback) |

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
| `param` | [`SignalingRejectParam`](../wiki/SignalingRejectParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingCloseParam`](../wiki/SignalingCloseParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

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
| `param` | [`SignalingCreateParam`](../wiki/SignalingCreateParam) |
| `cb` | [`SignalingOptCallback`](../wiki/SignalingOptCallback) |

#### Returns

`void`

#### Defined in

ts/def/signaling_def.ts:169
