# Module: def/client\_def

## Table of contents

### Enumerations

- [NIMSDKLogLevel](../wiki/def.client_def.NIMSDKLogLevel)
- [NIMLogoutType](../wiki/def.client_def.NIMLogoutType)
- [NIMLoginState](../wiki/def.client_def.NIMLoginState)
- [NIMClientType](../wiki/def.client_def.NIMClientType)
- [NIMResCode](../wiki/def.client_def.NIMResCode)
- [NIMLoginStep](../wiki/def.client_def.NIMLoginStep)
- [NIMKickReason](../wiki/def.client_def.NIMKickReason)
- [NIMMultiSpotNotifyType](../wiki/def.client_def.NIMMultiSpotNotifyType)
- [NIMSDKType](../wiki/def.client_def.NIMSDKType)

### Interfaces

- [SDKConfig](../wiki/def.client_def.SDKConfig)
- [LoginRes](../wiki/def.client_def.LoginRes)
- [OtherClientPres](../wiki/def.client_def.OtherClientPres)
- [KickoutRes](../wiki/def.client_def.KickoutRes)
- [MultiSpotLoginRes](../wiki/def.client_def.MultiSpotLoginRes)
- [KickOtherRes](../wiki/def.client_def.KickOtherRes)
- [NIMClientAPI](../wiki/def.client_def.NIMClientAPI)

### Type aliases

- [LoginCallback](../wiki/def.client_def#logincallback)
- [LogoutCallback](../wiki/def.client_def#logoutcallback)
- [KickoutCallback](../wiki/def.client_def#kickoutcallback)
- [DisconnectCallback](../wiki/def.client_def#disconnectcallback)
- [MultiSpotLoginCallback](../wiki/def.client_def#multispotlogincallback)
- [KickOtherCallback](../wiki/def.client_def#kickothercallback)
- [MultiportPushConfigCallback](../wiki/def.client_def#multiportpushconfigcallback)
- [GetCurrentServerTimeCallback](../wiki/def.client_def#getcurrentservertimecallback)

## Type aliases

### LoginCallback

Ƭ **LoginCallback**: (`result`: [`LoginRes`](../wiki/def.client_def.LoginRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`LoginRes`](../wiki/def.client_def.LoginRes) |

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:287](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L287)

___

### LogoutCallback

Ƭ **LogoutCallback**: (`rescode`: [`NIMResCode`](../wiki/def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:288](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L288)

___

### KickoutCallback

Ƭ **KickoutCallback**: (`result`: [`KickoutRes`](../wiki/def.client_def.KickoutRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`KickoutRes`](../wiki/def.client_def.KickoutRes) |

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:289](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L289)

___

### DisconnectCallback

Ƭ **DisconnectCallback**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:290](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L290)

___

### MultiSpotLoginCallback

Ƭ **MultiSpotLoginCallback**: (`result`: [`MultiSpotLoginRes`](../wiki/def.client_def.MultiSpotLoginRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`MultiSpotLoginRes`](../wiki/def.client_def.MultiSpotLoginRes) |

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:291](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L291)

___

### KickOtherCallback

Ƭ **KickOtherCallback**: (`result`: [`KickOtherRes`](../wiki/def.client_def.KickOtherRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`KickOtherRes`](../wiki/def.client_def.KickOtherRes) |

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:292](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L292)

___

### MultiportPushConfigCallback

Ƭ **MultiportPushConfigCallback**: (`rescode`: `number`, `open`: `boolean`) => `void`

#### Type declaration

▸ (`rescode`, `open`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `open` | `boolean` |

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:293](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L293)

___

### GetCurrentServerTimeCallback

Ƭ **GetCurrentServerTimeCallback**: (`rescode`: `number`, `calcLocal`: `boolean`, `time`: `number`) => `void`

#### Type declaration

▸ (`rescode`, `calcLocal`, `time`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `calcLocal` | `boolean` |
| `time` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/client_def.ts:294](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/client_def.ts#L294)
