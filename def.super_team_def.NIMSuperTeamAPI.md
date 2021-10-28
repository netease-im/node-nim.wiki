# Interface: NIMSuperTeamAPI

[def/super_team_def](../wiki/def.super_team_def).NIMSuperTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#acceptinvitationasync)
- [AddManagersAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#addmanagersasync)
- [ApplyJoinAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#applyjoinasync)
- [InviteAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#inviteasync)
- [KickAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#kickasync)
- [LeaveAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#leaveasync)
- [MuteAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#muteasync)
- [MuteMemberAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#mutememberasync)
- [PassJoinApplyAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#passjoinapplyasync)
- [QueryAllMyTeamsAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryallmyteamsinfoasync)
- [QueryMyAllMemberInfosAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querymyallmemberinfosasync)
- [QuerySuperTeamsInfoByKeywordAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#querysuperteamsinfobykeywordasync)
- [QueryTeamInfoAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryteaminfoasync)
- [QueryTeamInfoOnlineAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryteammemberasync)
- [QueryTeamMembersAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#queryteammembersasync)
- [RegTeamEventCb](../wiki/def.super_team_def.NIMSuperTeamAPI#regteameventcb)
- [RejectInvitationAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#rejectinvitationasync)
- [RejectJoinApplyAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#rejectjoinapplyasync)
- [RemoveManagersAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#removemanagersasync)
- [TransferTeamAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#updateothernickasync)
- [UpdateTeamInfoAsync](../wiki/def.super_team_def.NIMSuperTeamAPI#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:217

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:193

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:177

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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:156

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:163

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:168

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:251

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:245

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:182

___

### QueryAllMyTeamsAsync

▸ **QueryAllMyTeamsAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsCallback`](../wiki/def.super_team_def.NIMQueryAllMyTeamsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/super_team_def.ts:228

___

### QueryAllMyTeamsInfoAsync

▸ **QueryAllMyTeamsInfoAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](../wiki/def.super_team_def.NIMQueryAllMyTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/super_team_def.ts:230

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](../wiki/def.super_team_def.NIMQueryMyAllMemberInfosCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/super_team_def.ts:232

___

### QuerySuperTeamsInfoByKeywordAsync

▸ **QuerySuperTeamsInfoByKeywordAsync**(`keyword`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMQueryTeamsInfoCallback`](../wiki/def.super_team_def.NIMQueryTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/super_team_def.ts:256

___

### QueryTeamInfoAsync

▸ **QueryTeamInfoAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamInfoCallback`](../wiki/def.super_team_def.NIMQueryTeamInfoCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:241

___

### QueryTeamInfoOnlineAsync

▸ **QueryTeamInfoOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:243

___

### QueryTeamMemberAsync

▸ **QueryTeamMemberAsync**(`tid`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | [`NIMQueryTeamMemberCallback`](../wiki/def.super_team_def.NIMQueryTeamMemberCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/super_team_def.ts:236

___

### QueryTeamMembersAsync

▸ **QueryTeamMembersAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamMembersCallback`](../wiki/def.super_team_def.NIMQueryTeamMembersCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:234

___

### RegTeamEventCb

▸ **RegTeamEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/super_team_def.ts:154

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:222

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:187

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:198

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:203

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMSuperTeamMemberProperty`](../wiki/def.super_team_def.NIMSuperTeamMemberProperty) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:209

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMSuperTeamMemberProperty`](../wiki/def.super_team_def.NIMSuperTeamMemberProperty) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:213

___

### UpdateTeamInfoAsync

▸ **UpdateTeamInfoAsync**(`tid`, `info`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`NIMSuperTeamInfo`](../wiki/def.super_team_def.NIMSuperTeamInfo) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/def.super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:172
