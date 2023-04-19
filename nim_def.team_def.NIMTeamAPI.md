# Interface: NIMTeamAPI

[nim_def/team_def](../wiki/nim_def.team_def).NIMTeamAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.team_def.NIMTeamAPI#initeventhandlers)
- [CreateTeamAsync](../wiki/nim_def.team_def.NIMTeamAPI#createteamasync)
- [CreateTeamAsyncEx](../wiki/nim_def.team_def.NIMTeamAPI#createteamasyncex)
- [InviteAsync](../wiki/nim_def.team_def.NIMTeamAPI#inviteasync)
- [KickAsync](../wiki/nim_def.team_def.NIMTeamAPI#kickasync)
- [LeaveAsync](../wiki/nim_def.team_def.NIMTeamAPI#leaveasync)
- [DismissAsync](../wiki/nim_def.team_def.NIMTeamAPI#dismissasync)
- [UpdateTeamInfoAsync](../wiki/nim_def.team_def.NIMTeamAPI#updateteaminfoasync)
- [ApplyJoinAsync](../wiki/nim_def.team_def.NIMTeamAPI#applyjoinasync)
- [PassJoinApplyAsync](../wiki/nim_def.team_def.NIMTeamAPI#passjoinapplyasync)
- [RejectJoinApplyAsync](../wiki/nim_def.team_def.NIMTeamAPI#rejectjoinapplyasync)
- [AddManagersAsync](../wiki/nim_def.team_def.NIMTeamAPI#addmanagersasync)
- [RemoveManagersAsync](../wiki/nim_def.team_def.NIMTeamAPI#removemanagersasync)
- [TransferTeamAsync](../wiki/nim_def.team_def.NIMTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/nim_def.team_def.NIMTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/nim_def.team_def.NIMTeamAPI#updateothernickasync)
- [AcceptInvitationAsync](../wiki/nim_def.team_def.NIMTeamAPI#acceptinvitationasync)
- [RejectInvitationAsync](../wiki/nim_def.team_def.NIMTeamAPI#rejectinvitationasync)
- [QueryAllMyTeamsAsync](../wiki/nim_def.team_def.NIMTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/nim_def.team_def.NIMTeamAPI#queryallmyteamsinfoasync)
- [QueryMyAllMemberInfosAsync](../wiki/nim_def.team_def.NIMTeamAPI#querymyallmemberinfosasync)
- [QueryTeamMembersAsync](../wiki/nim_def.team_def.NIMTeamAPI#queryteammembersasync)
- [QueryTeamMemberAsync](../wiki/nim_def.team_def.NIMTeamAPI#queryteammemberasync)
- [QueryTeamInfoAsync](../wiki/nim_def.team_def.NIMTeamAPI#queryteaminfoasync)
- [QueryTeamInfoOnlineAsync](../wiki/nim_def.team_def.NIMTeamAPI#queryteaminfoonlineasync)
- [MuteMemberAsync](../wiki/nim_def.team_def.NIMTeamAPI#mutememberasync)
- [QueryMuteListOnlineAsync](../wiki/nim_def.team_def.NIMTeamAPI#querymutelistonlineasync)
- [MuteAsync](../wiki/nim_def.team_def.NIMTeamAPI#muteasync)
- [TeamMsgAckRead](../wiki/nim_def.team_def.NIMTeamAPI#teammsgackread)
- [TeamMsgQueryUnreadList](../wiki/nim_def.team_def.NIMTeamAPI#teammsgqueryunreadlist)
- [QueryTeamMembersInvitor](../wiki/nim_def.team_def.NIMTeamAPI#queryteammembersinvitor)
- [QueryTeamInfoByKeywordAsync](../wiki/nim_def.team_def.NIMTeamAPI#queryteaminfobykeywordasync)
- [UpdateTInfoLocal](../wiki/nim_def.team_def.NIMTeamAPI#updatetinfolocal)
- [GetTeamInfoBatchSFTrans](../wiki/nim_def.team_def.NIMTeamAPI#getteaminfobatchsftrans)
- [GetTeaminfoList](../wiki/nim_def.team_def.NIMTeamAPI#getteaminfolist)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:148

___

### CreateTeamAsync

▸ **CreateTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:150

___

### CreateTeamAsyncEx

▸ **CreateTeamAsyncEx**(`info`, `ids`, `invitationPostscript`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:152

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
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:154

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:163

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:165

___

### DismissAsync

▸ **DismissAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:167

___

### UpdateTeamInfoAsync

▸ **UpdateTeamInfoAsync**(`tid`, `info`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:169

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:171

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:173

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:175

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:177

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:179

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:181

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:183

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:185

___

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:187

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:189

___

### QueryAllMyTeamsAsync

▸ **QueryAllMyTeamsAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMyTeamsCallback`](../wiki/nim_def.team_def#queryallmyteamscallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:191

___

### QueryAllMyTeamsInfoAsync

▸ **QueryAllMyTeamsInfoAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QueryAllMyTeamsInfoCallback`](../wiki/nim_def.team_def#queryallmyteamsinfocallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:193

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`QueryTeamMyAllMemberInfosCallback`](../wiki/nim_def.team_def#queryteammyallmemberinfoscallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:195

___

### QueryTeamMembersAsync

▸ **QueryTeamMembersAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`QueryTeamMembersCallback`](../wiki/nim_def.team_def#queryteammemberscallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:197

___

### QueryTeamMemberAsync

▸ **QueryTeamMemberAsync**(`tid`, `id`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | ``null`` \| [`QueryTeamMemberCallback`](../wiki/nim_def.team_def#queryteammembercallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:199

___

### QueryTeamInfoAsync

▸ **QueryTeamInfoAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`QueryTeamInfoCallback`](../wiki/nim_def.team_def#queryteaminfocallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:201

___

### QueryTeamInfoOnlineAsync

▸ **QueryTeamInfoOnlineAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:203

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:205

___

### QueryMuteListOnlineAsync

▸ **QueryMuteListOnlineAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | ``null`` \| [`QueryTeamMembersOnlineCallback`](../wiki/nim_def.team_def#queryteammembersonlinecallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:207

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:209

___

### TeamMsgAckRead

▸ **TeamMsgAckRead**(`tid`, `msgs`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msgs` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[] |
| `cb` | ``null`` \| [`TeamMsgAckReadCallback`](../wiki/nim_def.team_def#teammsgackreadcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:211

___

### TeamMsgQueryUnreadList

▸ **TeamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `accids` | `string`[] |
| `cb` | ``null`` \| [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:213

___

### QueryTeamMembersInvitor

▸ **QueryTeamMembersInvitor**(`tid`, `members`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `members` | `string`[] |
| `cb` | ``null`` \| [`QueryTeamMembersInvitorCallback`](../wiki/nim_def.team_def#queryteammembersinvitorcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:215

___

### QueryTeamInfoByKeywordAsync

▸ **QueryTeamInfoByKeywordAsync**(`keyword`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | ``null`` \| [`QueryTeamsInfoCallback`](../wiki/nim_def.team_def#queryteamsinfocallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/team_def.ts:217

___

### UpdateTInfoLocal

▸ **UpdateTInfoLocal**(`infos`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `infos` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] |
| `cb` | ``null`` \| [`UpdateTInfoLocalCallback`](../wiki/nim_def.team_def#updatetinfolocalcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:219

___

### GetTeamInfoBatchSFTrans

▸ **GetTeamInfoBatchSFTrans**(`cb`, `time_tag`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | ``null`` \| [`GetTeamInfoBatchSFTransCallback`](../wiki/nim_def.team_def#getteaminfobatchsftranscallback) |
| `time_tag` | `number` |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:221

___

### GetTeaminfoList

▸ **GetTeaminfoList**(`tids`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tids` | `string`[] |
| `cb` | ``null`` \| [`GetTeamInfoListCallback`](../wiki/nim_def.team_def#getteaminfolistcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/team_def.ts:223
