# Interface: NIMTeamAPI

[team_def](../wiki/team_def).NIMTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](../wiki/team_def.NIMTeamAPI#acceptinvitationasync)
- [AddManagersAsync](../wiki/team_def.NIMTeamAPI#addmanagersasync)
- [ApplyJoinAsync](../wiki/team_def.NIMTeamAPI#applyjoinasync)
- [CreateTeamAsync](../wiki/team_def.NIMTeamAPI#createteamasync)
- [DismissAsync](../wiki/team_def.NIMTeamAPI#dismissasync)
- [GetTeamInfoBatchSFTrans](../wiki/team_def.NIMTeamAPI#getteaminfobatchsftrans)
- [GetTeaminfoList](../wiki/team_def.NIMTeamAPI#getteaminfolist)
- [InviteAsync](../wiki/team_def.NIMTeamAPI#inviteasync)
- [KickAsync](../wiki/team_def.NIMTeamAPI#kickasync)
- [LeaveAsync](../wiki/team_def.NIMTeamAPI#leaveasync)
- [MuteAsync](../wiki/team_def.NIMTeamAPI#muteasync)
- [MuteMemberAsync](../wiki/team_def.NIMTeamAPI#mutememberasync)
- [PassJoinApplyAsync](../wiki/team_def.NIMTeamAPI#passjoinapplyasync)
- [QueryAllMyTeamsAsync](../wiki/team_def.NIMTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/team_def.NIMTeamAPI#queryallmyteamsinfoasync)
- [QueryMuteListOnlineAsync](../wiki/team_def.NIMTeamAPI#querymutelistonlineasync)
- [QueryMyAllMemberInfosAsync](../wiki/team_def.NIMTeamAPI#querymyallmemberinfosasync)
- [QueryTeamInfoAsync](../wiki/team_def.NIMTeamAPI#queryteaminfoasync)
- [QueryTeamInfoByKeywordAsync](../wiki/team_def.NIMTeamAPI#queryteaminfobykeywordasync)
- [QueryTeamInfoOnlineAsync](../wiki/team_def.NIMTeamAPI#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](../wiki/team_def.NIMTeamAPI#queryteammemberasync)
- [QueryTeamMembersAsync](../wiki/team_def.NIMTeamAPI#queryteammembersasync)
- [QueryTeamMembersInvitor](../wiki/team_def.NIMTeamAPI#queryteammembersinvitor)
- [RegTeamEventCb](../wiki/team_def.NIMTeamAPI#regteameventcb)
- [RejectInvitationAsync](../wiki/team_def.NIMTeamAPI#rejectinvitationasync)
- [RejectJoinApplyAsync](../wiki/team_def.NIMTeamAPI#rejectjoinapplyasync)
- [RemoveManagersAsync](../wiki/team_def.NIMTeamAPI#removemanagersasync)
- [TeamMsgAckRead](../wiki/team_def.NIMTeamAPI#teammsgackread)
- [TeamMsgQueryUnreadList](../wiki/team_def.NIMTeamAPI#teammsgqueryunreadlist)
- [TransferTeamAsync](../wiki/team_def.NIMTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/team_def.NIMTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/team_def.NIMTeamAPI#updateothernickasync)
- [UpdateTInfoLocal](../wiki/team_def.NIMTeamAPI#updatetinfolocal)
- [UpdateTeamInfoAsync](../wiki/team_def.NIMTeamAPI#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:268](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L268)

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:244](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L244)

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:228](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L228)

___

### CreateTeamAsync

▸ **CreateTeamAsync**(`info`, `ids`, `invitationPostscript`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | [`NIMTeamInfo`](../wiki/team_def.NIMTeamInfo) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:196](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L196)

___

### DismissAsync

▸ **DismissAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:219](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L219)

___

### GetTeamInfoBatchSFTrans

▸ **GetTeamInfoBatchSFTrans**(`cb`, `time_tag`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetTeamInfoBatchSFTransCallback`](../wiki/team_def.NIMGetTeamInfoBatchSFTransCallback) |
| `time_tag` | `number` |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:330](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L330)

___

### GetTeaminfoList

▸ **GetTeaminfoList**(`tids`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tids` | `string`[] |
| `cb` | [`NIMGetTeamInfoListCallback`](../wiki/team_def.NIMGetTeamInfoListCallback) |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:332](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L332)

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
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:203](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L203)

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:210](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L210)

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:215](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L215)

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:304](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L304)

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:296](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L296)

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:233](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L233)

___

### QueryAllMyTeamsAsync

▸ **QueryAllMyTeamsAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsCallback`](../wiki/team_def.NIMQueryAllMyTeamsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:279](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L279)

___

### QueryAllMyTeamsInfoAsync

▸ **QueryAllMyTeamsInfoAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](../wiki/team_def.NIMQueryAllMyTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:281](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L281)

___

### QueryMuteListOnlineAsync

▸ **QueryMuteListOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamMembersOnlineCallback`](../wiki/team_def.NIMQueryTeamMembersOnlineCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:302](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L302)

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](../wiki/team_def.NIMQueryMyAllMemberInfosCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:283](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L283)

___

### QueryTeamInfoAsync

▸ **QueryTeamInfoAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamInfoCallback`](../wiki/team_def.NIMQueryTeamInfoCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:292](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L292)

___

### QueryTeamInfoByKeywordAsync

▸ **QueryTeamInfoByKeywordAsync**(`keyword`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMQueryTeamsInfoCallback`](../wiki/team_def.NIMQueryTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:324](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L324)

___

### QueryTeamInfoOnlineAsync

▸ **QueryTeamInfoOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:294](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L294)

___

### QueryTeamMemberAsync

▸ **QueryTeamMemberAsync**(`tid`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | [`NIMQueryTeamMemberCallback`](../wiki/team_def.NIMQueryTeamMemberCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:287](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L287)

___

### QueryTeamMembersAsync

▸ **QueryTeamMembersAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamMembersCallback`](../wiki/team_def.NIMQueryTeamMembersCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:285](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L285)

___

### QueryTeamMembersInvitor

▸ **QueryTeamMembersInvitor**(`tid`, `members`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `members` | `string`[] |
| `cb` | [`NIMQueryTeamMembersInvitorCallback`](../wiki/team_def.NIMQueryTeamMembersInvitorCallback) |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:320](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L320)

___

### RegTeamEventCb

▸ **RegTeamEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:194](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L194)

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:273](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L273)

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:238](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L238)

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:249](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L249)

___

### TeamMsgAckRead

▸ **TeamMsgAckRead**(`tid`, `msgs`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msgs` | [`NIMMessage`](../wiki/talk_def.NIMMessage)[] |
| `cb` | [`NIMTeamMsgAckReadCallback`](../wiki/team_def.NIMTeamMsgAckReadCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:309](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L309)

___

### TeamMsgQueryUnreadList

▸ **TeamMsgQueryUnreadList**(`tid`, `msg`, `accids`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `accids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:314](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L314)

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:254](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L254)

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMTeamMemberProperty`](../wiki/team_def.NIMTeamMemberProperty) |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:260](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L260)

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMTeamMemberProperty`](../wiki/team_def.NIMTeamMemberProperty) |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:264](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L264)

___

### UpdateTInfoLocal

▸ **UpdateTInfoLocal**(`infos`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `infos` | [`NIMTeamInfo`](../wiki/team_def.NIMTeamInfo)[] |
| `cb` | [`NIMUpdateTInfoLocalCallback`](../wiki/team_def.NIMUpdateTInfoLocalCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/team_def.ts:328](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L328)

___

### UpdateTeamInfoAsync

▸ **UpdateTeamInfoAsync**(`tid`, `info`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`NIMTeamInfo`](../wiki/team_def.NIMTeamInfo) |
| `cb` | [`NIMTeamEventCallback`](../wiki/team_def.NIMTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:223](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L223)
