# Interface: NIMSuperTeamAPI

[def/super_team_def](../wiki/def.super_team_def).NIMSuperTeamAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.super_team_def.NIMSuperTeamAPI#initeventhandlers)
- [InviteAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#inviteasync)
- [KickAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#kickasync)
- [LeaveAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#leaveasync)
- [UpdateSuperTeamInfoAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#updatesuperteaminfoasync)
- [ApplyJoinAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#applyjoinasync)
- [PassJoinApplyAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#passjoinapplyasync)
- [RejectJoinApplyAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#rejectjoinapplyasync)
- [AddManagersAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#addmanagersasync)
- [RemoveManagersAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#removemanagersasync)
- [TransferTeamAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#updateothernickasync)
- [AcceptInvitationAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#acceptinvitationasync)
- [RejectInvitationAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#rejectinvitationasync)
- [QueryAllMySuperTeamsAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryallmysuperteamsasync)
- [QueryAllMySuperTeamsInfoAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryallmysuperteamsinfoasync)
- [QueryMyAllMemberInfosAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querymyallmemberinfosasync)
- [QuerySuperTeamMembersAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querysuperteammembersasync)
- [QuerySuperTeamMemberAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querysuperteammemberasync)
- [QuerySuperTeamInfoAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querysuperteaminfoasync)
- [QuerySuperTeamInfoOnlineAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querysuperteaminfoonlineasync)
- [MuteMemberAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#mutememberasync)
- [MuteAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#muteasync)
- [QuerySuperTeamsInfoByKeywordAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querysuperteamsinfobykeywordasync)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:126](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L126)

___

### InviteAsync

▸ **InviteAsync**(`tid`, `ids`, `invitationPostscript`, `invitationAttachment`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `invitationAttachment` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:128](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L128)

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:135](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L135)

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:140](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L140)

___

### UpdateSuperTeamInfoAsync

▸ **UpdateSuperTeamInfoAsync**(`tid`, `info`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`SuperTeamInfo`](../wiki/def.super_team_def.SuperTeamInfo) |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:144](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L144)

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:149](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L149)

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:154](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L154)

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:159](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L159)

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:165](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L165)

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:170](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L170)

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:175](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L175)

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty) |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:181](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L181)

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty) |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:185](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L185)

___

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:189](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L189)

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:194](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L194)

___

### QueryAllMySuperTeamsAsync

▸ **QueryAllMySuperTeamsAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryAllMySuperTeamsCallback`](../wiki/def.super_team_def#queryallmysuperteamscallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:200](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L200)

___

### QueryAllMySuperTeamsInfoAsync

▸ **QueryAllMySuperTeamsInfoAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryAllMySuperTeamsInfoCallback`](../wiki/def.super_team_def#queryallmysuperteamsinfocallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:202](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L202)

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryMyAllMemberInfosCallback`](../wiki/def.super_team_def#querymyallmemberinfoscallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:204](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L204)

___

### QuerySuperTeamMembersAsync

▸ **QuerySuperTeamMembersAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QuerySuperTeamMembersCallback`](../wiki/def.super_team_def#querysuperteammemberscallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:206](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L206)

___

### QuerySuperTeamMemberAsync

▸ **QuerySuperTeamMemberAsync**(`tid`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | [`QuerySuperTeamMemberCallback`](../wiki/def.super_team_def#querysuperteammembercallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:208](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L208)

___

### QuerySuperTeamInfoAsync

▸ **QuerySuperTeamInfoAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QuerySuperTeamInfoCallback`](../wiki/def.super_team_def#querysuperteaminfocallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:213](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L213)

___

### QuerySuperTeamInfoOnlineAsync

▸ **QuerySuperTeamInfoOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:215](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L215)

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:217](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L217)

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`SuperTeamEventCallback`](../wiki/def.super_team_def#superteameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/super_team_def.ts:223](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L223)

___

### QuerySuperTeamsInfoByKeywordAsync

▸ **QuerySuperTeamsInfoByKeywordAsync**(`keyword`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`QueryAllMySuperTeamsInfoCallback`](../wiki/def.super_team_def#queryallmysuperteamsinfocallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:228](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/super_team_def.ts#L228)
