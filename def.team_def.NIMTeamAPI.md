# Interface: NIMTeamAPI

[def/team_def](../wiki/def.team_def).NIMTeamAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.team_def.NIMTeamAPI#initeventhandlers)
- [CreateTeamAsync](../wiki/def.team_def.NIMTeamAPI#createteamasync)
- [InviteAsync](../wiki/def.team_def.NIMTeamAPI#inviteasync)
- [KickAsync](../wiki/def.team_def.NIMTeamAPI#kickasync)
- [LeaveAsync](../wiki/def.team_def.NIMTeamAPI#leaveasync)
- [DismissAsync](../wiki/def.team_def.NIMTeamAPI#dismissasync)
- [UpdateTeamInfoAsync](../wiki/def.team_def.NIMTeamAPI#updateteaminfoasync)
- [ApplyJoinAsync](../wiki/def.team_def.NIMTeamAPI#applyjoinasync)
- [PassJoinApplyAsync](../wiki/def.team_def.NIMTeamAPI#passjoinapplyasync)
- [RejectJoinApplyAsync](../wiki/def.team_def.NIMTeamAPI#rejectjoinapplyasync)
- [AddManagersAsync](../wiki/def.team_def.NIMTeamAPI#addmanagersasync)
- [RemoveManagersAsync](../wiki/def.team_def.NIMTeamAPI#removemanagersasync)
- [TransferTeamAsync](../wiki/def.team_def.NIMTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/def.team_def.NIMTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/def.team_def.NIMTeamAPI#updateothernickasync)
- [AcceptInvitationAsync](../wiki/def.team_def.NIMTeamAPI#acceptinvitationasync)
- [RejectInvitationAsync](../wiki/def.team_def.NIMTeamAPI#rejectinvitationasync)
- [QueryAllMyTeamsAsync](../wiki/def.team_def.NIMTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/def.team_def.NIMTeamAPI#queryallmyteamsinfoasync)
- [QueryMyAllMemberInfosAsync](../wiki/def.team_def.NIMTeamAPI#querymyallmemberinfosasync)
- [QueryTeamMembersAsync](../wiki/def.team_def.NIMTeamAPI#queryteammembersasync)
- [QueryTeamMemberAsync](../wiki/def.team_def.NIMTeamAPI#queryteammemberasync)
- [QueryTeamInfoAsync](../wiki/def.team_def.NIMTeamAPI#queryteaminfoasync)
- [QueryTeamInfoOnlineAsync](../wiki/def.team_def.NIMTeamAPI#queryteaminfoonlineasync)
- [MuteMemberAsync](../wiki/def.team_def.NIMTeamAPI#mutememberasync)
- [QueryMuteListOnlineAsync](../wiki/def.team_def.NIMTeamAPI#querymutelistonlineasync)
- [MuteAsync](../wiki/def.team_def.NIMTeamAPI#muteasync)
- [TeamMsgAckRead](../wiki/def.team_def.NIMTeamAPI#teammsgackread)
- [TeamMsgQueryUnreadList](../wiki/def.team_def.NIMTeamAPI#teammsgqueryunreadlist)
- [QueryTeamMembersInvitor](../wiki/def.team_def.NIMTeamAPI#queryteammembersinvitor)
- [QueryTeamInfoByKeywordAsync](../wiki/def.team_def.NIMTeamAPI#queryteaminfobykeywordasync)
- [UpdateTInfoLocal](../wiki/def.team_def.NIMTeamAPI#updatetinfolocal)
- [GetTeamInfoBatchSFTrans](../wiki/def.team_def.NIMTeamAPI#getteaminfobatchsftrans)
- [GetTeaminfoList](../wiki/def.team_def.NIMTeamAPI#getteaminfolist)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:135](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L135)

___

### CreateTeamAsync

▸ **CreateTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | [`TeamInfo`](../wiki/def.team_def.TeamInfo) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:137](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L137)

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
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:144](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L144)

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:151](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L151)

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:156](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L156)

___

### DismissAsync

▸ **DismissAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:160](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L160)

___

### UpdateTeamInfoAsync

▸ **UpdateTeamInfoAsync**(`tid`, `info`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`TeamInfo`](../wiki/def.team_def.TeamInfo) |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:164](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L164)

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:169](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L169)

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:174](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L174)

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:179](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L179)

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:185](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L185)

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:190](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L190)

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:195](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L195)

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty) |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:201](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L201)

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty) |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:205](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L205)

___

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:209](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L209)

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:214](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L214)

___

### QueryAllMyTeamsAsync

▸ **QueryAllMyTeamsAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryAllMyTeamsCallback`](../wiki/def.team_def#queryallmyteamscallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:220](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L220)

___

### QueryAllMyTeamsInfoAsync

▸ **QueryAllMyTeamsInfoAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryAllMyTeamsInfoCallback`](../wiki/def.team_def#queryallmyteamsinfocallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:222](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L222)

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`QueryMyAllMemberInfosCallback`](../wiki/def.team_def#querymyallmemberinfoscallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:224](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L224)

___

### QueryTeamMembersAsync

▸ **QueryTeamMembersAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QueryTeamMembersCallback`](../wiki/def.team_def#queryteammemberscallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:226](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L226)

___

### QueryTeamMemberAsync

▸ **QueryTeamMemberAsync**(`tid`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | [`QueryTeamMemberCallback`](../wiki/def.team_def#queryteammembercallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:228](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L228)

___

### QueryTeamInfoAsync

▸ **QueryTeamInfoAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QueryTeamInfoCallback`](../wiki/def.team_def#queryteaminfocallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:233](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L233)

___

### QueryTeamInfoOnlineAsync

▸ **QueryTeamInfoOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:235](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L235)

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:237](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L237)

___

### QueryMuteListOnlineAsync

▸ **QueryMuteListOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`QueryTeamMembersOnlineCallback`](../wiki/def.team_def#queryteammembersonlinecallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:243](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L243)

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:245](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L245)

___

### TeamMsgAckRead

▸ **TeamMsgAckRead**(`tid`, `msgs`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msgs` | [`IMMessage`](../wiki/def.msglog_def.IMMessage)[] |
| `cb` | [`TeamMsgAckReadCallback`](../wiki/def.team_def#teammsgackreadcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:250](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L250)

___

### TeamMsgQueryUnreadList

▸ **TeamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `accids` | `string`[] |
| `cb` | [`TeamEventCallback`](../wiki/def.team_def#teameventcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:255](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L255)

___

### QueryTeamMembersInvitor

▸ **QueryTeamMembersInvitor**(`tid`, `members`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `members` | `string`[] |
| `cb` | [`QueryTeamMembersInvitorCallback`](../wiki/def.team_def#queryteammembersinvitorcallback) |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:261](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L261)

___

### QueryTeamInfoByKeywordAsync

▸ **QueryTeamInfoByKeywordAsync**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`QueryTeamsInfoCallback`](../wiki/def.team_def#queryteamsinfocallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/team_def.ts:265](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L265)

___

### UpdateTInfoLocal

▸ **UpdateTInfoLocal**(`infos`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `infos` | [`TeamInfo`](../wiki/def.team_def.TeamInfo)[] |
| `cb` | [`UpdateTInfoLocalCallback`](../wiki/def.team_def#updatetinfolocalcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:269](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L269)

___

### GetTeamInfoBatchSFTrans

▸ **GetTeamInfoBatchSFTrans**(`cb`, `time_tag`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`GetTeamInfoBatchSFTransCallback`](../wiki/def.team_def#getteaminfobatchsftranscallback) |
| `time_tag` | `number` |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:271](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L271)

___

### GetTeaminfoList

▸ **GetTeaminfoList**(`tids`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tids` | `string`[] |
| `cb` | [`GetTeamInfoListCallback`](../wiki/def.team_def#getteaminfolistcallback) |

#### Returns

`void`

#### Defined in

[ts/def/team_def.ts:273](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/team_def.ts#L273)
