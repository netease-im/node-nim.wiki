# Module: def/team\_def

## Table of contents

### Enumerations

- [NIMTeamBeInviteMode](../wiki/def.team_def.NIMTeamBeInviteMode)
- [NIMTeamInviteMode](../wiki/def.team_def.NIMTeamInviteMode)
- [NIMTeamUpdateInfoMode](../wiki/def.team_def.NIMTeamUpdateInfoMode)
- [NIMTeamUpdateCustomMode](../wiki/def.team_def.NIMTeamUpdateCustomMode)
- [NIMTeamMuteType](../wiki/def.team_def.NIMTeamMuteType)
- [NIMTeamBitsConfigMask](../wiki/def.team_def.NIMTeamBitsConfigMask)
- [NIMTeamType](../wiki/def.team_def.NIMTeamType)
- [NIMTeamUserType](../wiki/def.team_def.NIMTeamUserType)
- [NIMTeamJoinMode](../wiki/def.team_def.NIMTeamJoinMode)
- [NIMTeamQueryType](../wiki/def.team_def.NIMTeamQueryType)

### Interfaces

- [TeamEvent](../wiki/def.team_def.TeamEvent)
- [TeamInfoJsonValue](../wiki/def.team_def.TeamInfoJsonValue)
- [TeamInfo](../wiki/def.team_def.TeamInfo)
- [TeamMemberPropertyJsonValue](../wiki/def.team_def.TeamMemberPropertyJsonValue)
- [TeamMemberProperty](../wiki/def.team_def.TeamMemberProperty)
- [NIMTeamAPI](../wiki/def.team_def.NIMTeamAPI)

### Type aliases

- [TeamEventCallback](../wiki/def.team_def#teameventcallback)
- [QueryAllMyTeamsCallback](../wiki/def.team_def#queryallmyteamscallback)
- [QueryAllMyTeamsInfoCallback](../wiki/def.team_def#queryallmyteamsinfocallback)
- [QueryMyAllMemberInfosCallback](../wiki/def.team_def#querymyallmemberinfoscallback)
- [QueryTeamMembersCallback](../wiki/def.team_def#queryteammemberscallback)
- [QueryTeamMemberCallback](../wiki/def.team_def#queryteammembercallback)
- [QueryTeamInfoCallback](../wiki/def.team_def#queryteaminfocallback)
- [QueryTeamMembersOnlineCallback](../wiki/def.team_def#queryteammembersonlinecallback)
- [QueryTeamMembersInvitorCallback](../wiki/def.team_def#queryteammembersinvitorcallback)
- [QueryTeamsInfoCallback](../wiki/def.team_def#queryteamsinfocallback)
- [TeamMsgAckReadCallback](../wiki/def.team_def#teammsgackreadcallback)
- [UpdateTInfoLocalCallback](../wiki/def.team_def#updatetinfolocalcallback)
- [GetTeamInfoBatchSFTransCallback](../wiki/def.team_def#getteaminfobatchsftranscallback)
- [GetTeamInfoListCallback](../wiki/def.team_def#getteaminfolistcallback)

## Type aliases

### TeamEventCallback

Ƭ **TeamEventCallback**: (`result`: [`TeamEvent`](../wiki/def.team_def.TeamEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`TeamEvent`](../wiki/def.team_def.TeamEvent) |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:119](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L119)

___

### QueryAllMyTeamsCallback

Ƭ **QueryAllMyTeamsCallback**: (`count`: `number`, `result`: `string`[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:120](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L120)

___

### QueryAllMyTeamsInfoCallback

Ƭ **QueryAllMyTeamsInfoCallback**: (`count`: `number`, `result`: [`TeamInfo`](../wiki/def.team_def.TeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`TeamInfo`](../wiki/def.team_def.TeamInfo)[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:121](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L121)

___

### QueryMyAllMemberInfosCallback

Ƭ **QueryMyAllMemberInfosCallback**: (`count`: `number`, `result`: [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:122](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L122)

___

### QueryTeamMembersCallback

Ƭ **QueryTeamMembersCallback**: (`tid`: `string`, `count`: `number`, `result`: [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`tid`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `count` | `number` |
| `result` | [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:123](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L123)

___

### QueryTeamMemberCallback

Ƭ **QueryTeamMemberCallback**: (`result`: [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty) |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:124](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L124)

___

### QueryTeamInfoCallback

Ƭ **QueryTeamInfoCallback**: (`tid`: `string`, `result`: [`TeamInfo`](../wiki/def.team_def.TeamInfo)) => `void`

#### Type declaration

▸ (`tid`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `result` | [`TeamInfo`](../wiki/def.team_def.TeamInfo) |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:125](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L125)

___

### QueryTeamMembersOnlineCallback

Ƭ **QueryTeamMembersOnlineCallback**: (`rescode`: `number`, `count`: `number`, `result`: [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`rescode`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `count` | `number` |
| `result` | [`TeamMemberProperty`](../wiki/def.team_def.TeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:126](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L126)

___

### QueryTeamMembersInvitorCallback

Ƭ **QueryTeamMembersInvitorCallback**: (`rescode`: `number`, `count`: `number`, `result`: `Map`<`string`, `string`\>) => `void`

#### Type declaration

▸ (`rescode`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `count` | `number` |
| `result` | `Map`<`string`, `string`\> |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:127](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L127)

___

### QueryTeamsInfoCallback

Ƭ **QueryTeamsInfoCallback**: (`count`: `number`, `result`: [`TeamInfo`](../wiki/def.team_def.TeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`TeamInfo`](../wiki/def.team_def.TeamInfo)[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:128](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L128)

___

### TeamMsgAckReadCallback

Ƭ **TeamMsgAckReadCallback**: (`tid`: `string`, `success_ids`: `string`[], `failure_ids`: `string`[], `ignored_ids`: `string`[]) => `void`

#### Type declaration

▸ (`tid`, `success_ids`, `failure_ids`, `ignored_ids`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `success_ids` | `string`[] |
| `failure_ids` | `string`[] |
| `ignored_ids` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:129](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L129)

___

### UpdateTInfoLocalCallback

Ƭ **UpdateTInfoLocalCallback**: (`success_ids`: `string`[], `failure_ids`: `string`[]) => `void`

#### Type declaration

▸ (`success_ids`, `failure_ids`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `success_ids` | `string`[] |
| `failure_ids` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:130](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L130)

___

### GetTeamInfoBatchSFTransCallback

Ƭ **GetTeamInfoBatchSFTransCallback**: (`count`: `number`, `infos`: [`TeamInfo`](../wiki/def.team_def.TeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `infos`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `infos` | [`TeamInfo`](../wiki/def.team_def.TeamInfo)[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:131](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L131)

___

### GetTeamInfoListCallback

Ƭ **GetTeamInfoListCallback**: (`rescode`: [`NIMResCode`](../wiki/def.client_def.NIMResCode), `infos`: [`TeamInfo`](../wiki/def.team_def.TeamInfo)[], `failure_ids`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `infos`, `failure_ids`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/def.client_def.NIMResCode) |
| `infos` | [`TeamInfo`](../wiki/def.team_def.TeamInfo)[] |
| `failure_ids` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/def/team_def.ts:132](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/team_def.ts#L132)
