# Interface: NIMClientAPI

[client_def](../wiki/client_def).NIMClientAPI

## Table of contents

### Methods

- [CleanUp](../wiki/client_def.NIMClientAPI#cleanup)
- [GetCurrentUserAccount](../wiki/client_def.NIMClientAPI#getcurrentuseraccount)
- [GetLoginState](../wiki/client_def.NIMClientAPI#getloginstate)
- [GetMultiportPushConfigAsync](../wiki/client_def.NIMClientAPI#getmultiportpushconfigasync)
- [GetSDKConfig](../wiki/client_def.NIMClientAPI#getsdkconfig)
- [GetSDKVersion](../wiki/client_def.NIMClientAPI#getsdkversion)
- [GetServerCurrentTime](../wiki/client_def.NIMClientAPI#getservercurrenttime)
- [Init](../wiki/client_def.NIMClientAPI#init)
- [KickOtherClient](../wiki/client_def.NIMClientAPI#kickotherclient)
- [Login](../wiki/client_def.NIMClientAPI#login)
- [LoginCustomDataToJson](../wiki/client_def.NIMClientAPI#logincustomdatatojson)
- [Logout](../wiki/client_def.NIMClientAPI#logout)
- [RegDisconnectCb](../wiki/client_def.NIMClientAPI#regdisconnectcb)
- [RegKickOtherClientCb](../wiki/client_def.NIMClientAPI#regkickotherclientcb)
- [RegKickoutCb](../wiki/client_def.NIMClientAPI#regkickoutcb)
- [RegMultispotLoginCb](../wiki/client_def.NIMClientAPI#regmultispotlogincb)
- [RegReloginCb](../wiki/client_def.NIMClientAPI#regrelogincb)
- [RegReloginRequestTokenCb](../wiki/client_def.NIMClientAPI#regreloginrequesttokencb)
- [RegSyncMultiportPushConfigCb](../wiki/client_def.NIMClientAPI#regsyncmultiportpushconfigcb)
- [Relogin](../wiki/client_def.NIMClientAPI#relogin)
- [SetMultiportPushConfigAsync](../wiki/client_def.NIMClientAPI#setmultiportpushconfigasync)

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

▸ **GetLoginState**(`json_extension`): [`NIMLoginState`](../wiki/client_def.NIMLoginState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

[`NIMLoginState`](../wiki/client_def.NIMLoginState)

#### Defined in

[ts/api/client_def.ts:188](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L188)

___

### GetMultiportPushConfigAsync

▸ **GetMultiportPushConfigAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/client_def.NIMSyncMultiportPushConfigCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:212](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L212)

___

### GetSDKConfig

▸ **GetSDKConfig**(): [`NIMSDKConfig`](../wiki/client_def.NIMSDKConfig)

#### Returns

[`NIMSDKConfig`](../wiki/client_def.NIMSDKConfig)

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
| `cb` | [`NIMGetServerCurrentTimeCallback`](../wiki/client_def.NIMGetServerCurrentTimeCallback) |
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
| `config` | [`NIMSDKConfig`](../wiki/client_def.NIMSDKConfig) |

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
| `cb` | [`NIMLoginCallback`](../wiki/client_def.NIMLoginCallback) |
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
| `logoutType` | [`NIMLogoutType`](../wiki/client_def.NIMLogoutType) |
| `cb` | [`NIMLogoutCallback`](../wiki/client_def.NIMLogoutCallback) |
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
| `cb` | [`NIMKickotherCallback`](../wiki/client_def.NIMKickotherCallback) |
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
| `cb` | [`NIMKickoutCallback`](../wiki/client_def.NIMKickoutCallback) |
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
| `cb` | [`NIMMultispotCallback`](../wiki/client_def.NIMMultispotCallback) |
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
| `cb` | [`NIMLoginCallback`](../wiki/client_def.NIMLoginCallback) |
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
| `cb` | [`NIMReloginRequestTokenCallback`](../wiki/client_def.NIMReloginRequestTokenCallback) |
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
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/client_def.NIMSyncMultiportPushConfigCallback) |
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
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/client_def.NIMSyncMultiportPushConfigCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/client_def.ts:208](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/client_def.ts#L208)
