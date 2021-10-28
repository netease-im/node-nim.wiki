# Interface: NIMSuperTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](../wiki/NIMSuperTeamAPI#acceptinvitationasync)
- [AddManagersAsync](../wiki/NIMSuperTeamAPI#addmanagersasync)
- [ApplyJoinAsync](../wiki/NIMSuperTeamAPI#applyjoinasync)
- [InviteAsync](../wiki/NIMSuperTeamAPI#inviteasync)
- [KickAsync](../wiki/NIMSuperTeamAPI#kickasync)
- [LeaveAsync](../wiki/NIMSuperTeamAPI#leaveasync)
- [MuteAsync](../wiki/NIMSuperTeamAPI#muteasync)
- [MuteMemberAsync](../wiki/NIMSuperTeamAPI#mutememberasync)
- [PassJoinApplyAsync](../wiki/NIMSuperTeamAPI#passjoinapplyasync)
- [QueryAllMyTeamsAsync](../wiki/NIMSuperTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/NIMSuperTeamAPI#queryallmyteamsinfoasync)
- [QueryMyAllMemberInfosAsync](../wiki/NIMSuperTeamAPI#querymyallmemberinfosasync)
- [QuerySuperTeamsInfoByKeywordAsync](../wiki/NIMSuperTeamAPI#querysuperteamsinfobykeywordasync)
- [QueryTeamInfoAsync](../wiki/NIMSuperTeamAPI#queryteaminfoasync)
- [QueryTeamInfoOnlineAsync](../wiki/NIMSuperTeamAPI#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](../wiki/NIMSuperTeamAPI#queryteammemberasync)
- [QueryTeamMembersAsync](../wiki/NIMSuperTeamAPI#queryteammembersasync)
- [RegTeamEventCb](../wiki/NIMSuperTeamAPI#regteameventcb)
- [RejectInvitationAsync](../wiki/NIMSuperTeamAPI#rejectinvitationasync)
- [RejectJoinApplyAsync](../wiki/NIMSuperTeamAPI#rejectjoinapplyasync)
- [RemoveManagersAsync](../wiki/NIMSuperTeamAPI#removemanagersasync)
- [TransferTeamAsync](../wiki/NIMSuperTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/NIMSuperTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/NIMSuperTeamAPI#updateothernickasync)
- [UpdateTeamInfoAsync](../wiki/NIMSuperTeamAPI#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMQueryAllMyTeamsCallback`](../wiki/NIMQueryAllMyTeamsCallback) |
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
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](../wiki/NIMQueryAllMyTeamsInfoCallback) |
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
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](../wiki/NIMQueryMyAllMemberInfosCallback) |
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
| `cb` | [`NIMQueryTeamsInfoCallback`](../wiki/NIMQueryTeamsInfoCallback) |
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
| `cb` | [`NIMQueryTeamInfoCallback`](../wiki/NIMQueryTeamInfoCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMQueryTeamMemberCallback`](../wiki/NIMQueryTeamMemberCallback) |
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
| `cb` | [`NIMQueryTeamMembersCallback`](../wiki/NIMQueryTeamMembersCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `prop` | [`NIMSuperTeamMemberProperty`](../wiki/NIMSuperTeamMemberProperty) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `prop` | [`NIMSuperTeamMemberProperty`](../wiki/NIMSuperTeamMemberProperty) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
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
| `info` | [`NIMSuperTeamInfo`](../wiki/NIMSuperTeamInfo) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/super_team_def.ts:172
