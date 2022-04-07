# Module: def/super\_team\_def

## Table of contents

### Enumerations

- [NIMSuperTeamBitsConfigMask](../wiki/def.super_team_def.NIMSuperTeamBitsConfigMask)
- [NIMSuperTeamUserType](../wiki/def.super_team_def.NIMSuperTeamUserType)
- [NIMSuperTeamBeInviteMode](../wiki/def.super_team_def.NIMSuperTeamBeInviteMode)
- [NIMSuperTeamInviteMode](../wiki/def.super_team_def.NIMSuperTeamInviteMode)
- [NIMSuperTeamUpdateInfoMode](../wiki/def.super_team_def.NIMSuperTeamUpdateInfoMode)
- [NIMSuperTeamUpdateCustomMode](../wiki/def.super_team_def.NIMSuperTeamUpdateCustomMode)
- [NIMSuperTeamJoinMode](../wiki/def.super_team_def.NIMSuperTeamJoinMode)
- [NIMSuperTeamQueryType](../wiki/def.super_team_def.NIMSuperTeamQueryType)
- [NIMSuperTeamMuteType](../wiki/def.super_team_def.NIMSuperTeamMuteType)

### Interfaces

- [SuperTeamEvent](../wiki/def.super_team_def.SuperTeamEvent)
- [SuperTeamInfoJsonValue](../wiki/def.super_team_def.SuperTeamInfoJsonValue)
- [SuperTeamInfo](../wiki/def.super_team_def.SuperTeamInfo)
- [SuperTeamMemberPropertyJsonValue](../wiki/def.super_team_def.SuperTeamMemberPropertyJsonValue)
- [SuperTeamMemberProperty](../wiki/def.super_team_def.SuperTeamMemberProperty)
- [NIMSuperTeamAPI](../wiki/def.super_team_def.NIMSuperTeamAPI)

### Type aliases

- [SuperTeamEventCallback](../wiki/def.super_team_def#superteameventcallback)
- [QueryAllMySuperTeamsCallback](../wiki/def.super_team_def#queryallmysuperteamscallback)
- [QueryAllMySuperTeamsInfoCallback](../wiki/def.super_team_def#queryallmysuperteamsinfocallback)
- [QueryMyAllMemberInfosCallback](../wiki/def.super_team_def#querymyallmemberinfoscallback)
- [QuerySuperTeamMembersCallback](../wiki/def.super_team_def#querysuperteammemberscallback)
- [QuerySuperTeamMemberCallback](../wiki/def.super_team_def#querysuperteammembercallback)
- [QuerySuperTeamInfoCallback](../wiki/def.super_team_def#querysuperteaminfocallback)
- [QuerySuperTeamMembersOnlineCallback](../wiki/def.super_team_def#querysuperteammembersonlinecallback)

## Type aliases

### SuperTeamEventCallback

Ƭ **SuperTeamEventCallback**: (`result`: [`SuperTeamEvent`](../wiki/def.super_team_def.SuperTeamEvent)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SuperTeamEvent`](../wiki/def.super_team_def.SuperTeamEvent) |

##### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:116](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L116)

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

[ts/def/super_team_def.ts:117](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L117)

___

### QueryAllMySuperTeamsInfoCallback

Ƭ **QueryAllMySuperTeamsInfoCallback**: (`count`: `number`, `result`: [`SuperTeamInfo`](../wiki/def.super_team_def.SuperTeamInfo)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`SuperTeamInfo`](../wiki/def.super_team_def.SuperTeamInfo)[] |

##### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:118](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L118)

___

### QueryMyAllMemberInfosCallback

Ƭ **QueryMyAllMemberInfosCallback**: (`count`: `number`, `result`: [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `count` | `number` |
| `result` | [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:119](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L119)

___

### QuerySuperTeamMembersCallback

Ƭ **QuerySuperTeamMembersCallback**: (`tid`: `string`, `count`: `number`, `result`: [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`tid`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `count` | `number` |
| `result` | [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:120](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L120)

___

### QuerySuperTeamMemberCallback

Ƭ **QuerySuperTeamMemberCallback**: (`result`: [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty) |

##### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:121](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L121)

___

### QuerySuperTeamInfoCallback

Ƭ **QuerySuperTeamInfoCallback**: (`tid`: `string`, `result`: [`SuperTeamInfo`](../wiki/def.super_team_def.SuperTeamInfo)) => `void`

#### Type declaration

▸ (`tid`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `tid` | `string` |
| `result` | [`SuperTeamInfo`](../wiki/def.super_team_def.SuperTeamInfo) |

##### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:122](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L122)

___

### QuerySuperTeamMembersOnlineCallback

Ƭ **QuerySuperTeamMembersOnlineCallback**: (`rescode`: `number`, `count`: `number`, `result`: [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty)[]) => `void`

#### Type declaration

▸ (`rescode`, `count`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `count` | `number` |
| `result` | [`SuperTeamMemberProperty`](../wiki/def.super_team_def.SuperTeamMemberProperty)[] |

##### Returns

`void`

#### Defined in

[ts/def/super_team_def.ts:123](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/super_team_def.ts#L123)
