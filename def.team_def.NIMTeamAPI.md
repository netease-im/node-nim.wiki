# Interface: NIMTeamAPI

[def/team_def](../wiki/def.team_def).NIMTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](../wiki/def.team_def.NIMTeamAPI#acceptinvitationasync)
- [AddManagersAsync](../wiki/def.team_def.NIMTeamAPI#addmanagersasync)
- [ApplyJoinAsync](../wiki/def.team_def.NIMTeamAPI#applyjoinasync)
- [CreateTeamAsync](../wiki/def.team_def.NIMTeamAPI#createteamasync)
- [DismissAsync](../wiki/def.team_def.NIMTeamAPI#dismissasync)
- [GetTeamInfoBatchSFTrans](../wiki/def.team_def.NIMTeamAPI#getteaminfobatchsftrans)
- [GetTeaminfoList](../wiki/def.team_def.NIMTeamAPI#getteaminfolist)
- [InviteAsync](../wiki/def.team_def.NIMTeamAPI#inviteasync)
- [KickAsync](../wiki/def.team_def.NIMTeamAPI#kickasync)
- [LeaveAsync](../wiki/def.team_def.NIMTeamAPI#leaveasync)
- [MuteAsync](../wiki/def.team_def.NIMTeamAPI#muteasync)
- [MuteMemberAsync](../wiki/def.team_def.NIMTeamAPI#mutememberasync)
- [PassJoinApplyAsync](../wiki/def.team_def.NIMTeamAPI#passjoinapplyasync)
- [QueryAllMyTeamsAsync](../wiki/def.team_def.NIMTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/def.team_def.NIMTeamAPI#queryallmyteamsinfoasync)
- [QueryMuteListOnlineAsync](../wiki/def.team_def.NIMTeamAPI#querymutelistonlineasync)
- [QueryMyAllMemberInfosAsync](../wiki/def.team_def.NIMTeamAPI#querymyallmemberinfosasync)
- [QueryTeamInfoAsync](../wiki/def.team_def.NIMTeamAPI#queryteaminfoasync)
- [QueryTeamInfoByKeywordAsync](../wiki/def.team_def.NIMTeamAPI#queryteaminfobykeywordasync)
- [QueryTeamInfoOnlineAsync](../wiki/def.team_def.NIMTeamAPI#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](../wiki/def.team_def.NIMTeamAPI#queryteammemberasync)
- [QueryTeamMembersAsync](../wiki/def.team_def.NIMTeamAPI#queryteammembersasync)
- [QueryTeamMembersInvitor](../wiki/def.team_def.NIMTeamAPI#queryteammembersinvitor)
- [RegTeamEventCb](../wiki/def.team_def.NIMTeamAPI#regteameventcb)
- [RejectInvitationAsync](../wiki/def.team_def.NIMTeamAPI#rejectinvitationasync)
- [RejectJoinApplyAsync](../wiki/def.team_def.NIMTeamAPI#rejectjoinapplyasync)
- [RemoveManagersAsync](../wiki/def.team_def.NIMTeamAPI#removemanagersasync)
- [TeamMsgAckRead](../wiki/def.team_def.NIMTeamAPI#teammsgackread)
- [TeamMsgQueryUnreadList](../wiki/def.team_def.NIMTeamAPI#teammsgqueryunreadlist)
- [TransferTeamAsync](../wiki/def.team_def.NIMTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/def.team_def.NIMTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/def.team_def.NIMTeamAPI#updateothernickasync)
- [UpdateTInfoLocal](../wiki/def.team_def.NIMTeamAPI#updatetinfolocal)
- [UpdateTeamInfoAsync](../wiki/def.team_def.NIMTeamAPI#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:267

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:243

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:227

___

### CreateTeamAsync

▸ **CreateTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | [`NIMTeamInfo`](../wiki/def.team_def.NIMTeamInfo) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:195

___

### DismissAsync

▸ **DismissAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:218

___

### GetTeamInfoBatchSFTrans

▸ **GetTeamInfoBatchSFTrans**(`cb`, `time_tag`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetTeamInfoBatchSFTransCallback`](../wiki/def.team_def.NIMGetTeamInfoBatchSFTransCallback) |
| `time_tag` | `number` |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:329

___

### GetTeaminfoList

▸ **GetTeaminfoList**(`tids`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tids` | `string`[] |
| `cb` | [`NIMGetTeamInfoListCallback`](../wiki/def.team_def.NIMGetTeamInfoListCallback) |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:331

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
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:202

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:209

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:214

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:303

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:295

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:232

___

### QueryAllMyTeamsAsync

▸ **QueryAllMyTeamsAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsCallback`](../wiki/def.team_def.NIMQueryAllMyTeamsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:278

___

### QueryAllMyTeamsInfoAsync

▸ **QueryAllMyTeamsInfoAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](../wiki/def.team_def.NIMQueryAllMyTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:280

___

### QueryMuteListOnlineAsync

▸ **QueryMuteListOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamMembersOnlineCallback`](../wiki/def.team_def.NIMQueryTeamMembersOnlineCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:301

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](../wiki/def.team_def.NIMQueryMyAllMemberInfosCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:282

___

### QueryTeamInfoAsync

▸ **QueryTeamInfoAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamInfoCallback`](../wiki/def.team_def.NIMQueryTeamInfoCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:291

___

### QueryTeamInfoByKeywordAsync

▸ **QueryTeamInfoByKeywordAsync**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMQueryTeamsInfoCallback`](../wiki/def.team_def.NIMQueryTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:323

___

### QueryTeamInfoOnlineAsync

▸ **QueryTeamInfoOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:293

___

### QueryTeamMemberAsync

▸ **QueryTeamMemberAsync**(`tid`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | [`NIMQueryTeamMemberCallback`](../wiki/def.team_def.NIMQueryTeamMemberCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:286

___

### QueryTeamMembersAsync

▸ **QueryTeamMembersAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamMembersCallback`](../wiki/def.team_def.NIMQueryTeamMembersCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:284

___

### QueryTeamMembersInvitor

▸ **QueryTeamMembersInvitor**(`tid`, `members`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `members` | `string`[] |
| `cb` | [`NIMQueryTeamMembersInvitorCallback`](../wiki/def.team_def.NIMQueryTeamMembersInvitorCallback) |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:319

___

### RegTeamEventCb

▸ **RegTeamEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:193

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:272

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:237

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:248

___

### TeamMsgAckRead

▸ **TeamMsgAckRead**(`tid`, `msgs`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msgs` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage)[] |
| `cb` | [`NIMTeamMsgAckReadCallback`](../wiki/def.team_def.NIMTeamMsgAckReadCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:308

___

### TeamMsgQueryUnreadList

▸ **TeamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `accids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:313

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:253

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMTeamMemberProperty`](../wiki/def.team_def.NIMTeamMemberProperty) |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:259

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMTeamMemberProperty`](../wiki/def.team_def.NIMTeamMemberProperty) |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:263

___

### UpdateTInfoLocal

▸ **UpdateTInfoLocal**(`infos`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `infos` | [`NIMTeamInfo`](../wiki/def.team_def.NIMTeamInfo)[] |
| `cb` | [`NIMUpdateTInfoLocalCallback`](../wiki/def.team_def.NIMUpdateTInfoLocalCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/team_def.ts:327

___

### UpdateTeamInfoAsync

▸ **UpdateTeamInfoAsync**(`tid`, `info`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`NIMTeamInfo`](../wiki/def.team_def.NIMTeamInfo) |
| `cb` | [`NIMTeamEventCallback`](../wiki/def.team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:222
