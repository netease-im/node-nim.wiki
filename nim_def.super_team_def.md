# Module: nim\_def/super\_team\_def

## Table of contents

### Enumerations

- [NIMSuperTeamBitsConfigMask](../wiki/nim_def.super_team_def.NIMSuperTeamBitsConfigMask)
- [NIMSuperTeamUserType](../wiki/nim_def.super_team_def.NIMSuperTeamUserType)
- [NIMSuperTeamBeInviteMode](../wiki/nim_def.super_team_def.NIMSuperTeamBeInviteMode)
- [NIMSuperTeamInviteMode](../wiki/nim_def.super_team_def.NIMSuperTeamInviteMode)
- [NIMSuperTeamUpdateInfoMode](../wiki/nim_def.super_team_def.NIMSuperTeamUpdateInfoMode)
- [NIMSuperTeamUpdateCustomMode](../wiki/nim_def.super_team_def.NIMSuperTeamUpdateCustomMode)
- [NIMSuperTeamJoinMode](../wiki/nim_def.super_team_def.NIMSuperTeamJoinMode)
- [NIMSuperTeamQueryType](../wiki/nim_def.super_team_def.NIMSuperTeamQueryType)
- [NIMSuperTeamMuteType](../wiki/nim_def.super_team_def.NIMSuperTeamMuteType)

### Interfaces

- [SuperTeamEvent](../wiki/nim_def.super_team_def.SuperTeamEvent)
- [SuperTeamInfoJsonValue](../wiki/nim_def.super_team_def.SuperTeamInfoJsonValue)
- [SuperTeamInfo](../wiki/nim_def.super_team_def.SuperTeamInfo)
- [SuperTeamMemberPropertyJsonValue](../wiki/nim_def.super_team_def.SuperTeamMemberPropertyJsonValue)
- [SuperTeamMemberProperty](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)
- [NIMSuperTeamAPI](../wiki/nim_def.super_team_def.NIMSuperTeamAPI)

### Type Aliases

- [SuperTeamEventCallback](../wiki/nim_def.super_team_def#superteameventcallback)
- [QueryAllMySuperTeamsCallback](../wiki/nim_def.super_team_def#queryallmysuperteamscallback)
- [QueryAllMySuperTeamsInfoCallback](../wiki/nim_def.super_team_def#queryallmysuperteamsinfocallback)
- [QuerySuperTeamMyAllMemberInfosCallback](../wiki/nim_def.super_team_def#querysuperteammyallmemberinfoscallback)
- [QuerySuperTeamMembersCallback](../wiki/nim_def.super_team_def#querysuperteammemberscallback)
- [QuerySuperTeamMemberCallback](../wiki/nim_def.super_team_def#querysuperteammembercallback)
- [QuerySuperTeamInfoCallback](../wiki/nim_def.super_team_def#querysuperteaminfocallback)
- [QuerySuperTeamMembersOnlineCallback](../wiki/nim_def.super_team_def#querysuperteammembersonlinecallback)

## Type Aliases

### SuperTeamEventCallback

Ƭ **SuperTeamEventCallback**: (`result`: [`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SuperTeamEvent`](../wiki/nim_def.super_team_def.SuperTeamEvent) |

##### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:118

___

### QueryAllMySuperTeamsCallback

Ƭ **QueryAllMySuperTeamsCallback**: (`count`: `number`, `result`: `string`[]) => `void`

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

ts/nim_def/super_team_def.ts:119

___

### QueryAllMySuperTeamsInfoCallback

Ƭ **QueryAllMySuperTeamsInfoCallback**: (`count`: `number`, `result`: [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)[] |

##### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:120

___

### QuerySuperTeamMyAllMemberInfosCallback

Ƭ **QuerySuperTeamMyAllMemberInfosCallback**: (`count`: `number`, `result`: [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:121

___

### QuerySuperTeamMembersCallback

Ƭ **QuerySuperTeamMembersCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `tid`: `string`, `count`: `number`, `result`: [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`rescode`, `tid`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `tid` | `string` |
| `count` | `number` |
| `result` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:122

___

### QuerySuperTeamMemberCallback

Ƭ **QuerySuperTeamMemberCallback**: (`result`: [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty) |

##### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:123

___

### QuerySuperTeamInfoCallback

Ƭ **QuerySuperTeamInfoCallback**: (`tid`: `string`, `result`: [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo)) => `void`

#### Type declaration

▸ (`tid`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `result` | [`SuperTeamInfo`](../wiki/nim_def.super_team_def.SuperTeamInfo) |

##### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:124

___

### QuerySuperTeamMembersOnlineCallback

Ƭ **QuerySuperTeamMembersOnlineCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `count`: `number`, `result`: [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`rescode`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `count` | `number` |
| `result` | [`SuperTeamMemberProperty`](../wiki/nim_def.super_team_def.SuperTeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

ts/nim_def/super_team_def.ts:125
