# Interface: NIMClientAPI

[def/client_def](../wiki/def.client_def).NIMClientAPI

## Table of contents

### Methods

- [CleanUp](../wiki/def.client_def.NIMClientAPI#cleanup)
- [GetCurrentUserAccount](../wiki/def.client_def.NIMClientAPI#getcurrentuseraccount)
- [GetLoginState](../wiki/def.client_def.NIMClientAPI#getloginstate)
- [GetMultiportPushConfigAsync](../wiki/def.client_def.NIMClientAPI#getmultiportpushconfigasync)
- [GetSDKConfig](../wiki/def.client_def.NIMClientAPI#getsdkconfig)
- [GetSDKVersion](../wiki/def.client_def.NIMClientAPI#getsdkversion)
- [GetServerCurrentTime](../wiki/def.client_def.NIMClientAPI#getservercurrenttime)
- [Init](../wiki/def.client_def.NIMClientAPI#init)
- [KickOtherClient](../wiki/def.client_def.NIMClientAPI#kickotherclient)
- [Login](../wiki/def.client_def.NIMClientAPI#login)
- [LoginCustomDataToJson](../wiki/def.client_def.NIMClientAPI#logincustomdatatojson)
- [Logout](../wiki/def.client_def.NIMClientAPI#logout)
- [RegDisconnectCb](../wiki/def.client_def.NIMClientAPI#regdisconnectcb)
- [RegKickOtherClientCb](../wiki/def.client_def.NIMClientAPI#regkickotherclientcb)
- [RegKickoutCb](../wiki/def.client_def.NIMClientAPI#regkickoutcb)
- [RegMultispotLoginCb](../wiki/def.client_def.NIMClientAPI#regmultispotlogincb)
- [RegReloginCb](../wiki/def.client_def.NIMClientAPI#regrelogincb)
- [RegReloginRequestTokenCb](../wiki/def.client_def.NIMClientAPI#regreloginrequesttokencb)
- [RegSyncMultiportPushConfigCb](../wiki/def.client_def.NIMClientAPI#regsyncmultiportpushconfigcb)
- [Relogin](../wiki/def.client_def.NIMClientAPI#relogin)
- [SetMultiportPushConfigAsync](../wiki/def.client_def.NIMClientAPI#setmultiportpushconfigasync)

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

▸ **GetLoginState**(`json_extension`): [`NIMLoginState`](../wiki/def.client_def.NIMLoginState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

[`NIMLoginState`](../wiki/def.client_def.NIMLoginState)

#### Defined in

ts/def/client_def.ts:188

___

### GetMultiportPushConfigAsync

▸ **GetMultiportPushConfigAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/def.client_def.NIMSyncMultiportPushConfigCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:212

___

### GetSDKConfig

▸ **GetSDKConfig**(): [`NIMSDKConfig`](../wiki/def.client_def.NIMSDKConfig)

#### Returns

[`NIMSDKConfig`](../wiki/def.client_def.NIMSDKConfig)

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
| `cb` | [`NIMGetServerCurrentTimeCallback`](../wiki/def.client_def.NIMGetServerCurrentTimeCallback) |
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
| `config` | [`NIMSDKConfig`](../wiki/def.client_def.NIMSDKConfig) |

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
| `cb` | [`NIMLoginCallback`](../wiki/def.client_def.NIMLoginCallback) |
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
| `logoutType` | [`NIMLogoutType`](../wiki/def.client_def.NIMLogoutType) |
| `cb` | [`NIMLogoutCallback`](../wiki/def.client_def.NIMLogoutCallback) |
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
| `cb` | [`NIMKickotherCallback`](../wiki/def.client_def.NIMKickotherCallback) |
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
| `cb` | [`NIMKickoutCallback`](../wiki/def.client_def.NIMKickoutCallback) |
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
| `cb` | [`NIMMultispotCallback`](../wiki/def.client_def.NIMMultispotCallback) |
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
| `cb` | [`NIMLoginCallback`](../wiki/def.client_def.NIMLoginCallback) |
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
| `cb` | [`NIMReloginRequestTokenCallback`](../wiki/def.client_def.NIMReloginRequestTokenCallback) |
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
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/def.client_def.NIMSyncMultiportPushConfigCallback) |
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
| `cb` | [`NIMSyncMultiportPushConfigCallback`](../wiki/def.client_def.NIMSyncMultiportPushConfigCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/client_def.ts:208
