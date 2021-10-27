[node-nim](../README.md) / [Exports](../modules.md) / [super\_team\_def](../modules/super_team_def.md) / NIMSuperTeamAPI

# Interface: NIMSuperTeamAPI

[super_team_def](../modules/super_team_def.md).NIMSuperTeamAPI

## Table of contents

### Methods

- [AcceptInvitationAsync](super_team_def.NIMSuperTeamAPI.md#acceptinvitationasync)
- [AddManagersAsync](super_team_def.NIMSuperTeamAPI.md#addmanagersasync)
- [ApplyJoinAsync](super_team_def.NIMSuperTeamAPI.md#applyjoinasync)
- [InviteAsync](super_team_def.NIMSuperTeamAPI.md#inviteasync)
- [KickAsync](super_team_def.NIMSuperTeamAPI.md#kickasync)
- [LeaveAsync](super_team_def.NIMSuperTeamAPI.md#leaveasync)
- [MuteAsync](super_team_def.NIMSuperTeamAPI.md#muteasync)
- [MuteMemberAsync](super_team_def.NIMSuperTeamAPI.md#mutememberasync)
- [PassJoinApplyAsync](super_team_def.NIMSuperTeamAPI.md#passjoinapplyasync)
- [QueryAllMyTeamsAsync](super_team_def.NIMSuperTeamAPI.md#queryallmyteamsasync)
- [QueryAllMyTeamsInfoAsync](super_team_def.NIMSuperTeamAPI.md#queryallmyteamsinfoasync)
- [QueryMyAllMemberInfosAsync](super_team_def.NIMSuperTeamAPI.md#querymyallmemberinfosasync)
- [QuerySuperTeamsInfoByKeywordAsync](super_team_def.NIMSuperTeamAPI.md#querysuperteamsinfobykeywordasync)
- [QueryTeamInfoAsync](super_team_def.NIMSuperTeamAPI.md#queryteaminfoasync)
- [QueryTeamInfoOnlineAsync](super_team_def.NIMSuperTeamAPI.md#queryteaminfoonlineasync)
- [QueryTeamMemberAsync](super_team_def.NIMSuperTeamAPI.md#queryteammemberasync)
- [QueryTeamMembersAsync](super_team_def.NIMSuperTeamAPI.md#queryteammembersasync)
- [RegTeamEventCb](super_team_def.NIMSuperTeamAPI.md#regteameventcb)
- [RejectInvitationAsync](super_team_def.NIMSuperTeamAPI.md#rejectinvitationasync)
- [RejectJoinApplyAsync](super_team_def.NIMSuperTeamAPI.md#rejectjoinapplyasync)
- [RemoveManagersAsync](super_team_def.NIMSuperTeamAPI.md#removemanagersasync)
- [TransferTeamAsync](super_team_def.NIMSuperTeamAPI.md#transferteamasync)
- [UpdateMyPropertyAsync](super_team_def.NIMSuperTeamAPI.md#updatemypropertyasync)
- [UpdateOtherNickAsync](super_team_def.NIMSuperTeamAPI.md#updateothernickasync)
- [UpdateTeamInfoAsync](super_team_def.NIMSuperTeamAPI.md#updateteaminfoasync)

## Methods

### AcceptInvitationAsync

▸ **AcceptInvitationAsync**(`tid`, `inviterId`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `inviterId` | `string` |
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMQueryAllMyTeamsCallback`](super_team_def.NIMQueryAllMyTeamsCallback.md) |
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
| `cb` | [`NIMQueryAllMyTeamsInfoCallback`](super_team_def.NIMQueryAllMyTeamsInfoCallback.md) |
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
| `cb` | [`NIMQueryMyAllMemberInfosCallback`](super_team_def.NIMQueryMyAllMemberInfosCallback.md) |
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
| `cb` | [`NIMQueryTeamsInfoCallback`](super_team_def.NIMQueryTeamsInfoCallback.md) |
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
| `cb` | [`NIMQueryTeamInfoCallback`](super_team_def.NIMQueryTeamInfoCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMQueryTeamMemberCallback`](super_team_def.NIMQueryTeamMemberCallback.md) |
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
| `cb` | [`NIMQueryTeamMembersCallback`](super_team_def.NIMQueryTeamMembersCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `prop` | [`NIMSuperTeamMemberProperty`](super_team_def.NIMSuperTeamMemberProperty.md) |
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `prop` | [`NIMSuperTeamMemberProperty`](super_team_def.NIMSuperTeamMemberProperty.md) |
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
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
| `info` | [`NIMSuperTeamInfo`](super_team_def.NIMSuperTeamInfo.md) |
| `cb` | [`NIMSuperTeamEventCallback`](super_team_def.NIMSuperTeamEventCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/super_team_def.ts:174](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/super_team_def.ts#L174)
