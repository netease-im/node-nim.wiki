[node-nim](../README.md) / [Exports](../modules.md) / [client\_def](../modules/client_def.md) / NIMClientAPI

# Interface: NIMClientAPI

[client_def](../modules/client_def.md).NIMClientAPI

## Table of contents

### Methods

- [CleanUp](client_def.NIMClientAPI.md#cleanup)
- [GetCurrentUserAccount](client_def.NIMClientAPI.md#getcurrentuseraccount)
- [GetLoginState](client_def.NIMClientAPI.md#getloginstate)
- [GetMultiportPushConfigAsync](client_def.NIMClientAPI.md#getmultiportpushconfigasync)
- [GetSDKConfig](client_def.NIMClientAPI.md#getsdkconfig)
- [GetSDKVersion](client_def.NIMClientAPI.md#getsdkversion)
- [GetServerCurrentTime](client_def.NIMClientAPI.md#getservercurrenttime)
- [Init](client_def.NIMClientAPI.md#init)
- [KickOtherClient](client_def.NIMClientAPI.md#kickotherclient)
- [Login](client_def.NIMClientAPI.md#login)
- [LoginCustomDataToJson](client_def.NIMClientAPI.md#logincustomdatatojson)
- [Logout](client_def.NIMClientAPI.md#logout)
- [RegDisconnectCb](client_def.NIMClientAPI.md#regdisconnectcb)
- [RegKickOtherClientCb](client_def.NIMClientAPI.md#regkickotherclientcb)
- [RegKickoutCb](client_def.NIMClientAPI.md#regkickoutcb)
- [RegMultispotLoginCb](client_def.NIMClientAPI.md#regmultispotlogincb)
- [RegReloginCb](client_def.NIMClientAPI.md#regrelogincb)
- [RegReloginRequestTokenCb](client_def.NIMClientAPI.md#regreloginrequesttokencb)
- [RegSyncMultiportPushConfigCb](client_def.NIMClientAPI.md#regsyncmultiportpushconfigcb)
- [Relogin](client_def.NIMClientAPI.md#relogin)
- [SetMultiportPushConfigAsync](client_def.NIMClientAPI.md#setmultiportpushconfigasync)

## Methods

### CleanUp

▸ **CleanUp**(`json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:182](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L182)

___

### GetCurrentUserAccount

▸ **GetCurrentUserAccount**(): `string`

#### Returns

`string`

#### Defined in

[ts/api/client_def.ts:218](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L218)

___

### GetLoginState

▸ **GetLoginState**(`json_extension`): [`NIMLoginState`](../enums/client_def.NIMLoginState.md)

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

[`NIMLoginState`](../enums/client_def.NIMLoginState.md)

#### Defined in

[ts/api/client_def.ts:188](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L188)

___

### GetMultiportPushConfigAsync

▸ **GetMultiportPushConfigAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](client_def.NIMSyncMultiportPushConfigCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:212](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L212)

___

### GetSDKConfig

▸ **GetSDKConfig**(): [`NIMSDKConfig`](client_def.NIMSDKConfig.md)

#### Returns

[`NIMSDKConfig`](client_def.NIMSDKConfig.md)

#### Defined in

[ts/api/client_def.ts:184](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L184)

___

### GetSDKVersion

▸ **GetSDKVersion**(): `string`

#### Returns

`string`

#### Defined in

[ts/api/client_def.ts:214](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L214)

___

### GetServerCurrentTime

▸ **GetServerCurrentTime**(`cb`, `calcLocal`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetServerCurrentTimeCallback`](client_def.NIMGetServerCurrentTimeCallback.md) |
| `calcLocal` | `boolean` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:216](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L216)

___

### Init

▸ **Init**(`appKey`, `appDataDir`, `appInstallDir`, `config`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `appDataDir` | `string` |
| `appInstallDir` | `string` |
| `config` | [`NIMSDKConfig`](client_def.NIMSDKConfig.md) |

#### Returns

`boolean`

#### Defined in

[ts/api/client_def.ts:167](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L167)

___

### KickOtherClient

▸ **KickOtherClient**(`clients`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clients` | `string`[] |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:192](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L192)

___

### Login

▸ **Login**(`appKey`, `account`, `password`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `account` | `string` |
| `password` | `string` |
| `cb` | [`NIMLoginCallback`](client_def.NIMLoginCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/client_def.ts:172](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L172)

___

### LoginCustomDataToJson

▸ **LoginCustomDataToJson**(`customData`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `customData` | `string` |

#### Returns

`string`

#### Defined in

[ts/api/client_def.ts:186](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L186)

___

### Logout

▸ **Logout**(`logoutType`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `logoutType` | [`NIMLogoutType`](../enums/client_def.NIMLogoutType.md) |
| `cb` | [`NIMLogoutCallback`](client_def.NIMLogoutCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:178](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L178)

___

### RegDisconnectCb

▸ **RegDisconnectCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | `Function` |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:198](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L198)

___

### RegKickOtherClientCb

▸ **RegKickOtherClientCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMKickotherCallback`](client_def.NIMKickotherCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:202](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L202)

___

### RegKickoutCb

▸ **RegKickoutCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMKickoutCallback`](client_def.NIMKickoutCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:196](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L196)

___

### RegMultispotLoginCb

▸ **RegMultispotLoginCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMMultispotCallback`](client_def.NIMMultispotCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:200](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L200)

___

### RegReloginCb

▸ **RegReloginCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMLoginCallback`](client_def.NIMLoginCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:194](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L194)

___

### RegReloginRequestTokenCb

▸ **RegReloginRequestTokenCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReloginRequestTokenCallback`](client_def.NIMReloginRequestTokenCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:206](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L206)

___

### RegSyncMultiportPushConfigCb

▸ **RegSyncMultiportPushConfigCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](client_def.NIMSyncMultiportPushConfigCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:204](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L204)

___

### Relogin

▸ **Relogin**(`json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:190](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L190)

___

### SetMultiportPushConfigAsync

▸ **SetMultiportPushConfigAsync**(`switch_on`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `switch_on` | `boolean` |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](client_def.NIMSyncMultiportPushConfigCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:208](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L208)
