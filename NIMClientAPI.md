# Interface: NIMClientAPI

## Table of contents

### Methods

- [CleanUp](../wiki/NIMClientAPI#cleanup)
- [GetCurrentUserAccount](../wiki/NIMClientAPI#getcurrentuseraccount)
- [GetLoginState](../wiki/NIMClientAPI#getloginstate)
- [GetMultiportPushConfigAsync](../wiki/NIMClientAPI#getmultiportpushconfigasync)
- [GetSDKConfig](../wiki/NIMClientAPI#getsdkconfig)
- [GetSDKVersion](../wiki/NIMClientAPI#getsdkversion)
- [GetServerCurrentTime](../wiki/NIMClientAPI#getservercurrenttime)
- [Init](../wiki/NIMClientAPI#init)
- [KickOtherClient](../wiki/NIMClientAPI#kickotherclient)
- [Login](../wiki/NIMClientAPI#login)
- [LoginCustomDataToJson](../wiki/NIMClientAPI#logincustomdatatojson)
- [Logout](../wiki/NIMClientAPI#logout)
- [RegDisconnectCb](../wiki/NIMClientAPI#regdisconnectcb)
- [RegKickOtherClientCb](../wiki/NIMClientAPI#regkickotherclientcb)
- [RegKickoutCb](../wiki/NIMClientAPI#regkickoutcb)
- [RegMultispotLoginCb](../wiki/NIMClientAPI#regmultispotlogincb)
- [RegReloginCb](../wiki/NIMClientAPI#regrelogincb)
- [RegReloginRequestTokenCb](../wiki/NIMClientAPI#regreloginrequesttokencb)
- [RegSyncMultiportPushConfigCb](../wiki/NIMClientAPI#regsyncmultiportpushconfigcb)
- [Relogin](../wiki/NIMClientAPI#relogin)
- [SetMultiportPushConfigAsync](../wiki/NIMClientAPI#setmultiportpushconfigasync)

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

ts/def/client_def.ts:182

___

### GetCurrentUserAccount

▸ **GetCurrentUserAccount**(): `string`

#### Returns

`string`

#### Defined in

ts/def/client_def.ts:218

___

### GetLoginState

▸ **GetLoginState**(`json_extension`): [`NIMLoginState`](../wiki/NIMLoginState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

[`NIMLoginState`](../wiki/NIMLoginState)

#### Defined in

ts/def/client_def.ts:188

___

### GetMultiportPushConfigAsync

▸ **GetMultiportPushConfigAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/NIMSyncMultiportPushConfigCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:212

___

### GetSDKConfig

▸ **GetSDKConfig**(): [`NIMSDKConfig`](../wiki/NIMSDKConfig)

#### Returns

[`NIMSDKConfig`](../wiki/NIMSDKConfig)

#### Defined in

ts/def/client_def.ts:184

___

### GetSDKVersion

▸ **GetSDKVersion**(): `string`

#### Returns

`string`

#### Defined in

ts/def/client_def.ts:214

___

### GetServerCurrentTime

▸ **GetServerCurrentTime**(`cb`, `calcLocal`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMGetServerCurrentTimeCallback`](../wiki/NIMGetServerCurrentTimeCallback) |
| `calcLocal` | `boolean` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:216

___

### Init

▸ **Init**(`appKey`, `appDataDir`, `appInstallDir`, `config`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `appDataDir` | `string` |
| `appInstallDir` | `string` |
| `config` | [`NIMSDKConfig`](../wiki/NIMSDKConfig) |

#### Returns

`boolean`

#### Defined in

ts/def/client_def.ts:167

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

ts/def/client_def.ts:192

___

### Login

▸ **Login**(`appKey`, `account`, `password`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `account` | `string` |
| `password` | `string` |
| `cb` | [`NIMLoginCallback`](../wiki/NIMLoginCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/client_def.ts:172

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

ts/def/client_def.ts:186

___

### Logout

▸ **Logout**(`logoutType`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `logoutType` | [`NIMLogoutType`](../wiki/NIMLogoutType) |
| `cb` | [`NIMLogoutCallback`](../wiki/NIMLogoutCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:178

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

ts/def/client_def.ts:198

___

### RegKickOtherClientCb

▸ **RegKickOtherClientCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMKickotherCallback`](../wiki/NIMKickotherCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:202

___

### RegKickoutCb

▸ **RegKickoutCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMKickoutCallback`](../wiki/NIMKickoutCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:196

___

### RegMultispotLoginCb

▸ **RegMultispotLoginCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMMultispotCallback`](../wiki/NIMMultispotCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:200

___

### RegReloginCb

▸ **RegReloginCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMLoginCallback`](../wiki/NIMLoginCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:194

___

### RegReloginRequestTokenCb

▸ **RegReloginRequestTokenCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReloginRequestTokenCallback`](../wiki/NIMReloginRequestTokenCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:206

___

### RegSyncMultiportPushConfigCb

▸ **RegSyncMultiportPushConfigCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/NIMSyncMultiportPushConfigCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:204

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

ts/def/client_def.ts:190

___

### SetMultiportPushConfigAsync

▸ **SetMultiportPushConfigAsync**(`switch_on`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `switch_on` | `boolean` |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/NIMSyncMultiportPushConfigCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:208
