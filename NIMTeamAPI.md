# Interface: NIMTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](../wiki/NIMTeamAPI#acceptinvitationasync)
- [AddManagersAsync](../wiki/NIMTeamAPI#addmanagersasync)
- [ApplyJoinAsync](../wiki/NIMTeamAPI#applyjoinasync)
- [CreateTeamAsync](../wiki/NIMTeamAPI#createteamasync)
- [DismissAsync](../wiki/NIMTeamAPI#dismissasync)
- [GetTeamInfoBatchSFTrans](../wiki/NIMTeamAPI#getteaminfobatchsftrans)
- [GetTeaminfoList](../wiki/NIMTeamAPI#getteaminfolist)
- [InviteAsync](../wiki/NIMTeamAPI#inviteasync)
- [KickAsync](../wiki/NIMTeamAPI#kickasync)
- [LeaveAsync](../wiki/NIMTeamAPI#leaveasync)
- [MuteAsync](../wiki/NIMTeamAPI#muteasync)
- [MuteMemberAsync](../wiki/NIMTeamAPI#mutememberasync)
- [PassJoinApplyAsync](../wiki/NIMTeamAPI#passjoinapplyasync)
- [QueryAllMyTeamsAsync](../wiki/NIMTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/NIMTeamAPI#queryallmyteamsinfoasync)
- [QueryMuteListOnlineAsync](../wiki/NIMTeamAPI#querymutelistonlineasync)
- [QueryMyAllMemberInfosAsync](../wiki/NIMTeamAPI#querymyallmemberinfosasync)
- [QueryTeamInfoAsync](../wiki/NIMTeamAPI#queryteaminfoasync)
- [QueryTeamInfoByKeywordAsync](../wiki/NIMTeamAPI#queryteaminfobykeywordasync)
- [QueryTeamInfoOnlineAsync](../wiki/NIMTeamAPI#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](../wiki/NIMTeamAPI#queryteammemberasync)
- [QueryTeamMembersAsync](../wiki/NIMTeamAPI#queryteammembersasync)
- [QueryTeamMembersInvitor](../wiki/NIMTeamAPI#queryteammembersinvitor)
- [RegTeamEventCb](../wiki/NIMTeamAPI#regteameventcb)
- [RejectInvitationAsync](../wiki/NIMTeamAPI#rejectinvitationasync)
- [RejectJoinApplyAsync](../wiki/NIMTeamAPI#rejectjoinapplyasync)
- [RemoveManagersAsync](../wiki/NIMTeamAPI#removemanagersasync)
- [TeamMsgAckRead](../wiki/NIMTeamAPI#teammsgackread)
- [TeamMsgQueryUnreadList](../wiki/NIMTeamAPI#teammsgqueryunreadlist)
- [TransferTeamAsync](../wiki/NIMTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/NIMTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/NIMTeamAPI#updateothernickasync)
- [UpdateTInfoLocal](../wiki/NIMTeamAPI#updatetinfolocal)
- [UpdateTeamInfoAsync](../wiki/NIMTeamAPI#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `info` | [`NIMTeamInfo`](../wiki/NIMTeamInfo) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMGetTeamInfoBatchSFTransCallback`](../wiki/NIMGetTeamInfoBatchSFTransCallback) |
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
| `cb` | [`NIMGetTeamInfoListCallback`](../wiki/NIMGetTeamInfoListCallback) |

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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMQueryAllMyTeamsCallback`](../wiki/NIMQueryAllMyTeamsCallback) |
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
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](../wiki/NIMQueryAllMyTeamsInfoCallback) |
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
| `cb` | [`NIMQueryTeamMembersOnlineCallback`](../wiki/NIMQueryTeamMembersOnlineCallback) |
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
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](../wiki/NIMQueryMyAllMemberInfosCallback) |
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
| `cb` | [`NIMQueryTeamInfoCallback`](../wiki/NIMQueryTeamInfoCallback) |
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
| `cb` | [`NIMQueryTeamsInfoCallback`](../wiki/NIMQueryTeamsInfoCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMQueryTeamMemberCallback`](../wiki/NIMQueryTeamMemberCallback) |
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
| `cb` | [`NIMQueryTeamMembersCallback`](../wiki/NIMQueryTeamMembersCallback) |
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
| `cb` | [`NIMQueryTeamMembersInvitorCallback`](../wiki/NIMQueryTeamMembersInvitorCallback) |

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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `msgs` | [`NIMMessage`](../wiki/NIMMessage)[] |
| `cb` | [`NIMTeamMsgAckReadCallback`](../wiki/NIMTeamMsgAckReadCallback) |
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
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `accids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `prop` | [`NIMTeamMemberProperty`](../wiki/NIMTeamMemberProperty) |
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `prop` | [`NIMTeamMemberProperty`](../wiki/NIMTeamMemberProperty) |
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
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
| `infos` | [`NIMTeamInfo`](../wiki/NIMTeamInfo)[] |
| `cb` | [`NIMUpdateTInfoLocalCallback`](../wiki/NIMUpdateTInfoLocalCallback) |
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
| `info` | [`NIMTeamInfo`](../wiki/NIMTeamInfo) |
| `cb` | [`NIMTeamEventCallback`](../wiki/NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/team_def.ts:222
