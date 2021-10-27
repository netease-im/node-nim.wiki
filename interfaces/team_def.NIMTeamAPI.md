[node-nim](../README.md) / [Exports](../modules.md) / [team\_def](../modules/team_def.md) / NIMTeamAPI

# Interface: NIMTeamAPI

[team_def](../modules/team_def.md).NIMTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](team_def.NIMTeamAPI.md#acceptinvitationasync)
- [AddManagersAsync](team_def.NIMTeamAPI.md#addmanagersasync)
- [ApplyJoinAsync](team_def.NIMTeamAPI.md#applyjoinasync)
- [CreateTeamAsync](team_def.NIMTeamAPI.md#createteamasync)
- [DismissAsync](team_def.NIMTeamAPI.md#dismissasync)
- [GetTeamInfoBatchSFTrans](team_def.NIMTeamAPI.md#getteaminfobatchsftrans)
- [GetTeaminfoList](team_def.NIMTeamAPI.md#getteaminfolist)
- [InviteAsync](team_def.NIMTeamAPI.md#inviteasync)
- [KickAsync](team_def.NIMTeamAPI.md#kickasync)
- [LeaveAsync](team_def.NIMTeamAPI.md#leaveasync)
- [MuteAsync](team_def.NIMTeamAPI.md#muteasync)
- [MuteMemberAsync](team_def.NIMTeamAPI.md#mutememberasync)
- [PassJoinApplyAsync](team_def.NIMTeamAPI.md#passjoinapplyasync)
- [QueryAllMyTeamsAsync](team_def.NIMTeamAPI.md#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](team_def.NIMTeamAPI.md#queryallmyteamsinfoasync)
- [QueryMuteListOnlineAsync](team_def.NIMTeamAPI.md#querymutelistonlineasync)
- [QueryMyAllMemberInfosAsync](team_def.NIMTeamAPI.md#querymyallmemberinfosasync)
- [QueryTeamInfoAsync](team_def.NIMTeamAPI.md#queryteaminfoasync)
- [QueryTeamInfoByKeywordAsync](team_def.NIMTeamAPI.md#queryteaminfobykeywordasync)
- [QueryTeamInfoOnlineAsync](team_def.NIMTeamAPI.md#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](team_def.NIMTeamAPI.md#queryteammemberasync)
- [QueryTeamMembersAsync](team_def.NIMTeamAPI.md#queryteammembersasync)
- [QueryTeamMembersInvitor](team_def.NIMTeamAPI.md#queryteammembersinvitor)
- [RegTeamEventCb](team_def.NIMTeamAPI.md#regteameventcb)
- [RejectInvitationAsync](team_def.NIMTeamAPI.md#rejectinvitationasync)
- [RejectJoinApplyAsync](team_def.NIMTeamAPI.md#rejectjoinapplyasync)
- [RemoveManagersAsync](team_def.NIMTeamAPI.md#removemanagersasync)
- [TeamMsgAckRead](team_def.NIMTeamAPI.md#teammsgackread)
- [TeamMsgQueryUnreadList](team_def.NIMTeamAPI.md#teammsgqueryunreadlist)
- [TransferTeamAsync](team_def.NIMTeamAPI.md#transferteamasync)
- [UpdateMyPropertyAsync](team_def.NIMTeamAPI.md#updatemypropertyasync)
- [UpdateOtherNickAsync](team_def.NIMTeamAPI.md#updateothernickasync)
- [UpdateTInfoLocal](team_def.NIMTeamAPI.md#updatetinfolocal)
- [UpdateTeamInfoAsync](team_def.NIMTeamAPI.md#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `info` | [`NIMTeamInfo`](team_def.NIMTeamInfo.md) |
| `ids` | `string`[] |
| `invitationPostscript` | `string` |
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMGetTeamInfoBatchSFTransCallback`](team_def.NIMGetTeamInfoBatchSFTransCallback.md) |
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
| `cb` | [`NIMGetTeamInfoListCallback`](team_def.NIMGetTeamInfoListCallback.md) |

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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMQueryAllMyTeamsCallback`](team_def.NIMQueryAllMyTeamsCallback.md) |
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
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](team_def.NIMQueryAllMyTeamsInfoCallback.md) |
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
| `cb` | [`NIMQueryTeamMembersOnlineCallback`](team_def.NIMQueryTeamMembersOnlineCallback.md) |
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
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](team_def.NIMQueryMyAllMemberInfosCallback.md) |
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
| `cb` | [`NIMQueryTeamInfoCallback`](team_def.NIMQueryTeamInfoCallback.md) |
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
| `cb` | [`NIMQueryTeamsInfoCallback`](team_def.NIMQueryTeamsInfoCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMQueryTeamMemberCallback`](team_def.NIMQueryTeamMemberCallback.md) |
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
| `cb` | [`NIMQueryTeamMembersCallback`](team_def.NIMQueryTeamMembersCallback.md) |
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
| `cb` | [`NIMQueryTeamMembersInvitorCallback`](team_def.NIMQueryTeamMembersInvitorCallback.md) |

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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `msgs` | [`NIMMessage`](talk_def.NIMMessage.md)[] |
| `cb` | [`NIMTeamMsgAckReadCallback`](team_def.NIMTeamMsgAckReadCallback.md) |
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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `accids` | `string`[] |
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `prop` | [`NIMTeamMemberProperty`](team_def.NIMTeamMemberProperty.md) |
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `prop` | [`NIMTeamMemberProperty`](team_def.NIMTeamMemberProperty.md) |
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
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
| `infos` | [`NIMTeamInfo`](team_def.NIMTeamInfo.md)[] |
| `cb` | [`NIMUpdateTInfoLocalCallback`](team_def.NIMUpdateTInfoLocalCallback.md) |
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
| `info` | [`NIMTeamInfo`](team_def.NIMTeamInfo.md) |
| `cb` | [`NIMTeamEventCallback`](team_def.NIMTeamEventCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/team_def.ts:223](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/team_def.ts#L223)
