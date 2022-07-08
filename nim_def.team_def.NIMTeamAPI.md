# Interface: NIMTeamAPI

[nim_def/team_def](../wiki/nim_def.team_def).NIMTeamAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.team_def.NIMTeamAPI#initeventhandlers)
- [CreateTeamAsync](../wiki/nim_def.team_def.NIMTeamAPI#createteamasync)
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

___

### CreateTeamAsync

▸ **CreateTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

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
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### DismissAsync

▸ **DismissAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### UpdateTeamInfoAsync

▸ **UpdateTeamInfoAsync**(`tid`, `info`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### QueryAllMyTeamsAsync

▸ **QueryAllMyTeamsAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryAllMyTeamsCallback`](../wiki/nim_def.team_def#queryallmyteamscallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### QueryAllMyTeamsInfoAsync

▸ **QueryAllMyTeamsInfoAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryAllMyTeamsInfoCallback`](../wiki/nim_def.team_def#queryallmyteamsinfocallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryTeamMyAllMemberInfosCallback`](../wiki/nim_def.team_def#queryteammyallmemberinfoscallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### QueryTeamMembersAsync

▸ **QueryTeamMembersAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QueryTeamMembersCallback`](../wiki/nim_def.team_def#queryteammemberscallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### QueryTeamMemberAsync

▸ **QueryTeamMemberAsync**(`tid`, `id`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | [`QueryTeamMemberCallback`](../wiki/nim_def.team_def#queryteammembercallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### QueryTeamInfoAsync

▸ **QueryTeamInfoAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QueryTeamInfoCallback`](../wiki/nim_def.team_def#queryteaminfocallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### QueryTeamInfoOnlineAsync

▸ **QueryTeamInfoOnlineAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### QueryMuteListOnlineAsync

▸ **QueryMuteListOnlineAsync**(`tid`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QueryTeamMembersOnlineCallback`](../wiki/nim_def.team_def#queryteammembersonlinecallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### TeamMsgAckRead

▸ **TeamMsgAckRead**(`tid`, `msgs`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msgs` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[] |
| `cb` | [`TeamMsgAckReadCallback`](../wiki/nim_def.team_def#teammsgackreadcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### TeamMsgQueryUnreadList

▸ **TeamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `accids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/nim_def.team_def#teameventcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### QueryTeamMembersInvitor

▸ **QueryTeamMembersInvitor**(`tid`, `members`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `members` | `string`[] |
| `cb` | [`QueryTeamMembersInvitorCallback`](../wiki/nim_def.team_def#queryteammembersinvitorcallback) |

#### Returns

`void`

___

### QueryTeamInfoByKeywordAsync

▸ **QueryTeamInfoByKeywordAsync**(`keyword`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`QueryTeamsInfoCallback`](../wiki/nim_def.team_def#queryteamsinfocallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### UpdateTInfoLocal

▸ **UpdateTInfoLocal**(`infos`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `infos` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] |
| `cb` | [`UpdateTInfoLocalCallback`](../wiki/nim_def.team_def#updatetinfolocalcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### GetTeamInfoBatchSFTrans

▸ **GetTeamInfoBatchSFTrans**(`cb`, `time_tag`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`GetTeamInfoBatchSFTransCallback`](../wiki/nim_def.team_def#getteaminfobatchsftranscallback) |
| `time_tag` | `number` |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### GetTeaminfoList

▸ **GetTeaminfoList**(`tids`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tids` | `string`[] |
| `cb` | [`GetTeamInfoListCallback`](../wiki/nim_def.team_def#getteaminfolistcallback) |

#### Returns

`void`
