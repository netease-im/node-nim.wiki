# Module: nim\_def/client\_def

## Table of contents

### Enumerations

- [NIMSDKLogLevel](../wiki/nim_def.client_def.NIMSDKLogLevel)
- [NIMLogoutType](../wiki/nim_def.client_def.NIMLogoutType)
- [NIMLoginState](../wiki/nim_def.client_def.NIMLoginState)
- [NIMClientType](../wiki/nim_def.client_def.NIMClientType)
- [NIMResCode](../wiki/nim_def.client_def.NIMResCode)
- [NIMLoginStep](../wiki/nim_def.client_def.NIMLoginStep)
- [NIMKickReason](../wiki/nim_def.client_def.NIMKickReason)
- [NIMMultiSpotNotifyType](../wiki/nim_def.client_def.NIMMultiSpotNotifyType)
- [NIMSDKType](../wiki/nim_def.client_def.NIMSDKType)

### Interfaces

- [SDKConfig](../wiki/nim_def.client_def.SDKConfig)
- [LoginRes](../wiki/nim_def.client_def.LoginRes)
- [OtherClientPres](../wiki/nim_def.client_def.OtherClientPres)
- [KickoutRes](../wiki/nim_def.client_def.KickoutRes)
- [MultiSpotLoginRes](../wiki/nim_def.client_def.MultiSpotLoginRes)
- [KickOtherRes](../wiki/nim_def.client_def.KickOtherRes)
- [NIMClientAPI](../wiki/nim_def.client_def.NIMClientAPI)

### Type Aliases

- [LoginCallback](../wiki/nim_def.client_def#logincallback)
- [LogoutCallback](../wiki/nim_def.client_def#logoutcallback)
- [KickoutCallback](../wiki/nim_def.client_def#kickoutcallback)
- [DisconnectCallback](../wiki/nim_def.client_def#disconnectcallback)
- [MultiSpotLoginCallback](../wiki/nim_def.client_def#multispotlogincallback)
- [KickOtherCallback](../wiki/nim_def.client_def#kickothercallback)
- [MultiportPushConfigCallback](../wiki/nim_def.client_def#multiportpushconfigcallback)
- [GetCurrentServerTimeCallback](../wiki/nim_def.client_def#getcurrentservertimecallback)

## Type Aliases

### LoginCallback

Ƭ **LoginCallback**: (`result`: [`LoginRes`](../wiki/nim_def.client_def.LoginRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`LoginRes`](../wiki/nim_def.client_def.LoginRes) |

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:291](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L291)

___

### LogoutCallback

Ƭ **LogoutCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:292](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L292)

___

### KickoutCallback

Ƭ **KickoutCallback**: (`result`: [`KickoutRes`](../wiki/nim_def.client_def.KickoutRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`KickoutRes`](../wiki/nim_def.client_def.KickoutRes) |

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:293](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L293)

___

### DisconnectCallback

Ƭ **DisconnectCallback**: () => `void`

#### Type declaration

▸ (): `void`

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:294](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L294)

___

### MultiSpotLoginCallback

Ƭ **MultiSpotLoginCallback**: (`result`: [`MultiSpotLoginRes`](../wiki/nim_def.client_def.MultiSpotLoginRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`MultiSpotLoginRes`](../wiki/nim_def.client_def.MultiSpotLoginRes) |

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:295](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L295)

___

### KickOtherCallback

Ƭ **KickOtherCallback**: (`result`: [`KickOtherRes`](../wiki/nim_def.client_def.KickOtherRes)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`KickOtherRes`](../wiki/nim_def.client_def.KickOtherRes) |

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:296](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L296)

___

### MultiportPushConfigCallback

Ƭ **MultiportPushConfigCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `open`: `boolean`) => `void`

#### Type declaration

▸ (`rescode`, `open`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `open` | `boolean` |

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:297](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L297)

___

### GetCurrentServerTimeCallback

Ƭ **GetCurrentServerTimeCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `calcLocal`: `boolean`, `time`: `number`) => `void`

#### Type declaration

▸ (`rescode`, `calcLocal`, `time`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `calcLocal` | `boolean` |
| `time` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/client_def.ts:298](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/client_def.ts#L298)
