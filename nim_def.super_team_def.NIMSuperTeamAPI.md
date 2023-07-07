# Interface: NIMSuperTeamAPI

[nim_def/super_team_def](../wiki/nim_def.super_team_def).NIMSuperTeamAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#initeventhandlers)
- [InviteAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#inviteasync)
- [KickAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#kickasync)
- [LeaveAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#leaveasync)
- [UpdateSuperTeamInfoAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#updatesuperteaminfoasync)
- [ApplyJoinAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#applyjoinasync)
- [PassJoinApplyAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#passjoinapplyasync)
- [RejectJoinApplyAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#rejectjoinapplyasync)
- [AddManagersAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#addmanagersasync)
- [RemoveManagersAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#removemanagersasync)
- [TransferTeamAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#updateothernickasync)
- [AcceptInvitationAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#acceptinvitationasync)
- [RejectInvitationAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#rejectinvitationasync)
- [QueryAllMySuperTeamsAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#queryallmysuperteamsasync)
- [QueryAllMySuperTeamsInfoAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#queryallmysuperteamsinfoasync)
- [QueryMyAllMemberInfosAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#querymyallmemberinfosasync)
- [QuerySuperTeamMembersAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#querysuperteammembersasync)
- [QuerySuperTeamMemberAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#querysuperteammemberasync)
- [QuerySuperTeamInfoAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#querysuperteaminfoasync)
- [QuerySuperTeamInfoOnlineAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#querysuperteaminfoonlineasync)
- [MuteMemberAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#mutememberasync)
- [MuteAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#muteasync)
- [QuerySuperTeamsInfoByKeywordAsync](../wiki/nim_def.super_team_def.NIMSuperTeamAPI#querysuperteamsinfobykeywordasync)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:128

___

### InviteAsync

▸ **InviteAsync**(`tid`, `ids`, `invitationPostscript`, `invitationAttachment`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `invitationAttachment` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:130

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:139

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:141

___

### UpdateSuperTeamInfoAsync

▸ **UpdateSuperTeamInfoAsync**(`tid`, `info`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo) |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:143

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:145

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:147

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:149

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:151

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:153

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:155

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty) |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:157

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty) |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:159

___

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:161

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:163

___

### QueryAllMySuperTeamsAsync

▸ **QueryAllMySuperTeamsAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMySuperTeamsCallback`](../wiki/nim_def.super_team_def#queryallmysuperteamscallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:165

___

### QueryAllMySuperTeamsInfoAsync

▸ **QueryAllMySuperTeamsInfoAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMySuperTeamsInfoCallback`](../wiki/nim_def.super_team_def#queryallmysuperteamsinfocallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:167

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QuerySuperTeamMyAllMemberInfosCallback`](../wiki/nim_def.super_team_def#querysuperteammyallmemberinfoscallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:169

___

### QuerySuperTeamMembersAsync

▸ **QuerySuperTeamMembersAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`QuerySuperTeamMembersCallback`](../wiki/nim_def.super_team_def#querysuperteammemberscallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:171

___

### QuerySuperTeamMemberAsync

▸ **QuerySuperTeamMemberAsync**(`tid`, `id`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | ``null`` \| [`QuerySuperTeamMemberCallback`](../wiki/nim_def.super_team_def#querysuperteammembercallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:173

___

### QuerySuperTeamInfoAsync

▸ **QuerySuperTeamInfoAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`QuerySuperTeamInfoCallback`](../wiki/nim_def.super_team_def#querysuperteaminfocallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:175

___

### QuerySuperTeamInfoOnlineAsync

▸ **QuerySuperTeamInfoOnlineAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:177

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:179

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | ``null`` \| [`SuperTeamEventCallback`](../wiki/nim_def.super_team_def#superteameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/super_team_def.ts:181

___

### QuerySuperTeamsInfoByKeywordAsync

▸ **QuerySuperTeamsInfoByKeywordAsync**(`keyword`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | ``null`` \| [`QueryAllMySuperTeamsInfoCallback`](../wiki/nim_def.super_team_def#queryallmysuperteamsinfocallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:183
