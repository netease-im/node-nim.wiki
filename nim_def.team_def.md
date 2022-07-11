# Module: nim\_def/team\_def

## Table of contents

### Enumerations

- [NIMTeamBeInviteMode](../wiki/nim_def.team_def.NIMTeamBeInviteMode)
- [NIMTeamInviteMode](../wiki/nim_def.team_def.NIMTeamInviteMode)
- [NIMTeamUpdateInfoMode](../wiki/nim_def.team_def.NIMTeamUpdateInfoMode)
- [NIMTeamUpdateCustomMode](../wiki/nim_def.team_def.NIMTeamUpdateCustomMode)
- [NIMTeamMuteType](../wiki/nim_def.team_def.NIMTeamMuteType)
- [NIMTeamBitsConfigMask](../wiki/nim_def.team_def.NIMTeamBitsConfigMask)
- [NIMTeamType](../wiki/nim_def.team_def.NIMTeamType)
- [NIMTeamUserType](../wiki/nim_def.team_def.NIMTeamUserType)
- [NIMTeamJoinMode](../wiki/nim_def.team_def.NIMTeamJoinMode)
- [NIMTeamQueryType](../wiki/nim_def.team_def.NIMTeamQueryType)

### Interfaces

- [TeamEvent](../wiki/nim_def.team_def.TeamEvent)
- [TeamInfoJsonValue](../wiki/nim_def.team_def.TeamInfoJsonValue)
- [TeamInfo](../wiki/nim_def.team_def.TeamInfo)
- [TeamMemberPropertyJsonValue](../wiki/nim_def.team_def.TeamMemberPropertyJsonValue)
- [TeamMemberProperty](../wiki/nim_def.team_def.TeamMemberProperty)
- [NIMTeamAPI](../wiki/nim_def.team_def.NIMTeamAPI)

### Type Aliases

- [TeamEventCallback](../wiki/nim_def.team_def#teameventcallback)
- [QueryAllMyTeamsCallback](../wiki/nim_def.team_def#queryallmyteamscallback)
- [QueryAllMyTeamsInfoCallback](../wiki/nim_def.team_def#queryallmyteamsinfocallback)
- [QueryTeamMyAllMemberInfosCallback](../wiki/nim_def.team_def#queryteammyallmemberinfoscallback)
- [QueryTeamMembersCallback](../wiki/nim_def.team_def#queryteammemberscallback)
- [QueryTeamMemberCallback](../wiki/nim_def.team_def#queryteammembercallback)
- [QueryTeamInfoCallback](../wiki/nim_def.team_def#queryteaminfocallback)
- [QueryTeamMembersOnlineCallback](../wiki/nim_def.team_def#queryteammembersonlinecallback)
- [QueryTeamMembersInvitorCallback](../wiki/nim_def.team_def#queryteammembersinvitorcallback)
- [QueryTeamsInfoCallback](../wiki/nim_def.team_def#queryteamsinfocallback)
- [TeamMsgAckReadCallback](../wiki/nim_def.team_def#teammsgackreadcallback)
- [UpdateTInfoLocalCallback](../wiki/nim_def.team_def#updatetinfolocalcallback)
- [GetTeamInfoBatchSFTransCallback](../wiki/nim_def.team_def#getteaminfobatchsftranscallback)
- [GetTeamInfoListCallback](../wiki/nim_def.team_def#getteaminfolistcallback)

## Type Aliases

### TeamEventCallback

Ƭ **TeamEventCallback**: (`result`: [`TeamEvent`](../wiki/nim_def.team_def.TeamEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`TeamEvent`](../wiki/nim_def.team_def.TeamEvent) |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:132](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L132)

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

[ts/nim_def/team_def.ts:133](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L133)

___

### QueryAllMyTeamsInfoCallback

Ƭ **QueryAllMyTeamsInfoCallback**: (`count`: `number`, `result`: [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:134](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L134)

___

### QueryTeamMyAllMemberInfosCallback

Ƭ **QueryTeamMyAllMemberInfosCallback**: (`count`: `number`, `result`: [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:135](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L135)

___

### QueryTeamMembersCallback

Ƭ **QueryTeamMembersCallback**: (`tid`: `string`, `count`: `number`, `result`: [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`tid`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `count` | `number` |
| `result` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:136](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L136)

___

### QueryTeamMemberCallback

Ƭ **QueryTeamMemberCallback**: (`result`: [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty) |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:137](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L137)

___

### QueryTeamInfoCallback

Ƭ **QueryTeamInfoCallback**: (`tid`: `string`, `result`: [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)) => `void`

#### Type declaration

▸ (`tid`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `result` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:138](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L138)

___

### QueryTeamMembersOnlineCallback

Ƭ **QueryTeamMembersOnlineCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `count`: `number`, `result`: [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`rescode`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `count` | `number` |
| `result` | [`TeamMemberProperty`](../wiki/nim_def.team_def.TeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:139](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L139)

___

### QueryTeamMembersInvitorCallback

Ƭ **QueryTeamMembersInvitorCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `count`: `number`, `result`: `Map`<`string`, `string`\>) => `void`

#### Type declaration

▸ (`rescode`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `count` | `number` |
| `result` | `Map`<`string`, `string`\> |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:140](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L140)

___

### QueryTeamsInfoCallback

Ƭ **QueryTeamsInfoCallback**: (`count`: `number`, `result`: [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:141](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L141)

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

[ts/nim_def/team_def.ts:142](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L142)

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

[ts/nim_def/team_def.ts:143](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L143)

___

### GetTeamInfoBatchSFTransCallback

Ƭ **GetTeamInfoBatchSFTransCallback**: (`count`: `number`, `infos`: [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `infos`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `infos` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:144](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L144)

___

### GetTeamInfoListCallback

Ƭ **GetTeamInfoListCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `infos`: [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[], `failure_ids`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `infos`, `failure_ids`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `infos` | [`TeamInfo`](../wiki/nim_def.team_def.TeamInfo)[] |
| `failure_ids` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/team_def.ts:145](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/team_def.ts#L145)
