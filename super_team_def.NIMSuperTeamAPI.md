# Interface: NIMSuperTeamAPI

[super_team_def](../wiki/super_team_def).NIMSuperTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](../wiki/super_team_def.NIMSuperTeamAPI#acceptinvitationasync)
- [AddManagersAsync](../wiki/super_team_def.NIMSuperTeamAPI#addmanagersasync)
- [ApplyJoinAsync](../wiki/super_team_def.NIMSuperTeamAPI#applyjoinasync)
- [InviteAsync](../wiki/super_team_def.NIMSuperTeamAPI#inviteasync)
- [KickAsync](../wiki/super_team_def.NIMSuperTeamAPI#kickasync)
- [LeaveAsync](../wiki/super_team_def.NIMSuperTeamAPI#leaveasync)
- [MuteAsync](../wiki/super_team_def.NIMSuperTeamAPI#muteasync)
- [MuteMemberAsync](../wiki/super_team_def.NIMSuperTeamAPI#mutememberasync)
- [PassJoinApplyAsync](../wiki/super_team_def.NIMSuperTeamAPI#passjoinapplyasync)
- [QueryAllMyTeamsAsync](../wiki/super_team_def.NIMSuperTeamAPI#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](../wiki/super_team_def.NIMSuperTeamAPI#queryallmyteamsinfoasync)
- [QueryMyAllMemberInfosAsync](../wiki/super_team_def.NIMSuperTeamAPI#querymyallmemberinfosasync)
- [QuerySuperTeamsInfoByKeywordAsync](../wiki/super_team_def.NIMSuperTeamAPI#querysuperteamsinfobykeywordasync)
- [QueryTeamInfoAsync](../wiki/super_team_def.NIMSuperTeamAPI#queryteaminfoasync)
- [QueryTeamInfoOnlineAsync](../wiki/super_team_def.NIMSuperTeamAPI#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](../wiki/super_team_def.NIMSuperTeamAPI#queryteammemberasync)
- [QueryTeamMembersAsync](../wiki/super_team_def.NIMSuperTeamAPI#queryteammembersasync)
- [RegTeamEventCb](../wiki/super_team_def.NIMSuperTeamAPI#regteameventcb)
- [RejectInvitationAsync](../wiki/super_team_def.NIMSuperTeamAPI#rejectinvitationasync)
- [RejectJoinApplyAsync](../wiki/super_team_def.NIMSuperTeamAPI#rejectjoinapplyasync)
- [RemoveManagersAsync](../wiki/super_team_def.NIMSuperTeamAPI#removemanagersasync)
- [TransferTeamAsync](../wiki/super_team_def.NIMSuperTeamAPI#transferteamasync)
- [UpdateMyPropertyAsync](../wiki/super_team_def.NIMSuperTeamAPI#updatemypropertyasync)
- [UpdateOtherNickAsync](../wiki/super_team_def.NIMSuperTeamAPI#updateothernickasync)
- [UpdateTeamInfoAsync](../wiki/super_team_def.NIMSuperTeamAPI#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:219](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L219)

___

### AddManagersAsync

▸ **AddManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:195](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L195)

___

### ApplyJoinAsync

▸ **ApplyJoinAsync**(`tid`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `reason` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:179](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L179)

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
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:158](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L158)

___

### KickAsync

▸ **KickAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:165](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L165)

___

### LeaveAsync

▸ **LeaveAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:170](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L170)

___

### MuteAsync

▸ **MuteAsync**(`tid`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:253](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L253)

___

### MuteMemberAsync

▸ **MuteMemberAsync**(`tid`, `member_id`, `set_mute`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `member_id` | `string` |
| `set_mute` | `boolean` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:247](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L247)

___

### PassJoinApplyAsync

▸ **PassJoinApplyAsync**(`tid`, `applicantId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:184](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L184)

___

### QueryAllMyTeamsAsync

▸ **QueryAllMyTeamsAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsCallback`](../wiki/super_team_def.NIMQueryAllMyTeamsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/super_team_def.ts:230](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L230)

___

### QueryAllMyTeamsInfoAsync

▸ **QueryAllMyTeamsInfoAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](../wiki/super_team_def.NIMQueryAllMyTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/super_team_def.ts:232](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L232)

___

### QueryMyAllMemberInfosAsync

▸ **QueryMyAllMemberInfosAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](../wiki/super_team_def.NIMQueryMyAllMemberInfosCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/super_team_def.ts:234](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L234)

___

### QuerySuperTeamsInfoByKeywordAsync

▸ **QuerySuperTeamsInfoByKeywordAsync**(`keyword`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `keyword` | `string` |
| `cb` | [`NIMQueryTeamsInfoCallback`](../wiki/super_team_def.NIMQueryTeamsInfoCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/super_team_def.ts:258](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L258)

___

### QueryTeamInfoAsync

▸ **QueryTeamInfoAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamInfoCallback`](../wiki/super_team_def.NIMQueryTeamInfoCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:243](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L243)

___

### QueryTeamInfoOnlineAsync

▸ **QueryTeamInfoOnlineAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:245](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L245)

___

### QueryTeamMemberAsync

▸ **QueryTeamMemberAsync**(`tid`, `id`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `id` | `string` |
| `cb` | [`NIMQueryTeamMemberCallback`](../wiki/super_team_def.NIMQueryTeamMemberCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/super_team_def.ts:238](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L238)

___

### QueryTeamMembersAsync

▸ **QueryTeamMembersAsync**(`tid`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `cb` | [`NIMQueryTeamMembersCallback`](../wiki/super_team_def.NIMQueryTeamMembersCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:236](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L236)

___

### RegTeamEventCb

▸ **RegTeamEventCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/super_team_def.ts:156](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L156)

___

### RejectInvitationAsync

▸ **RejectInvitationAsync**(`tid`, `inviterId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:224](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L224)

___

### RejectJoinApplyAsync

▸ **RejectJoinApplyAsync**(`tid`, `applicantId`, `reason`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `applicantId` | `string` |
| `reason` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:189](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L189)

___

### RemoveManagersAsync

▸ **RemoveManagersAsync**(`tid`, `ids`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `ids` | `string`[] |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:200](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L200)

___

### TransferTeamAsync

▸ **TransferTeamAsync**(`tid`, `newOwnerId`, `isLeave`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `newOwnerId` | `string` |
| `isLeave` | `boolean` |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:205](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L205)

___

### UpdateMyPropertyAsync

▸ **UpdateMyPropertyAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMSuperTeamMemberProperty`](../wiki/super_team_def.NIMSuperTeamMemberProperty) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:211](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L211)

___

### UpdateOtherNickAsync

▸ **UpdateOtherNickAsync**(`prop`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `prop` | [`NIMSuperTeamMemberProperty`](../wiki/super_team_def.NIMSuperTeamMemberProperty) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:215](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L215)

___

### UpdateTeamInfoAsync

▸ **UpdateTeamInfoAsync**(`tid`, `info`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `info` | [`NIMSuperTeamInfo`](../wiki/super_team_def.NIMSuperTeamInfo) |
| `cb` | [`NIMSuperTeamEventCallback`](../wiki/super_team_def.NIMSuperTeamEventCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:174](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L174)
