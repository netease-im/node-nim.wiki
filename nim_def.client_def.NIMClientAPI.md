# Interface: NIMClientAPI

[nim_def/client_def](../wiki/nim_def.client_def).NIMClientAPI

## Table of contents

### Methods

- [Init](../wiki/nim_def.client_def.NIMClientAPI#init)
- [InitEventHandlers](../wiki/nim_def.client_def.NIMClientAPI#initeventhandlers)
- [Login](../wiki/nim_def.client_def.NIMClientAPI#login)
- [Logout](../wiki/nim_def.client_def.NIMClientAPI#logout)
- [Cleanup](../wiki/nim_def.client_def.NIMClientAPI#cleanup)
- [GetSDKConfig](../wiki/nim_def.client_def.NIMClientAPI#getsdkconfig)
- [LoginCustomDataToJson](../wiki/nim_def.client_def.NIMClientAPI#logincustomdatatojson)
- [GetLoginState](../wiki/nim_def.client_def.NIMClientAPI#getloginstate)
- [Relogin](../wiki/nim_def.client_def.NIMClientAPI#relogin)
- [KickOtherClient](../wiki/nim_def.client_def.NIMClientAPI#kickotherclient)
- [SetMultiportPushConfigAsync](../wiki/nim_def.client_def.NIMClientAPI#setmultiportpushconfigasync)
- [GetMultiportPushConfigAsync](../wiki/nim_def.client_def.NIMClientAPI#getmultiportpushconfigasync)
- [GetSDKVersion](../wiki/nim_def.client_def.NIMClientAPI#getsdkversion)
- [GetServerCurrentTime](../wiki/nim_def.client_def.NIMClientAPI#getservercurrenttime)
- [GetCurrentUserAccount](../wiki/nim_def.client_def.NIMClientAPI#getcurrentuseraccount)

## Methods

### Init

▸ **Init**(`appKey`, `appDataDir`, `appInstallDir`, `config`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `appDataDir` | `string` |
| `appInstallDir` | `string` |
| `config` | [`SDKConfig`](../wiki/nim_def.client_def.SDKConfig) |

#### Returns

`boolean`

#### Defined in

ts/nim_def/client_def.ts:303

___

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/client_def.ts:305

___

### Login

▸ **Login**(`appKey`, `account`, `password`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `account` | `string` |
| `password` | `string` |
| `cb` | [`LoginCallback`](../wiki/nim_def.client_def#logincallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/client_def.ts:307

___

### Logout

▸ **Logout**(`logoutType`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `logoutType` | [`NIMLogoutType`](../wiki/nim_def.client_def.NIMLogoutType) |
| `cb` | [`LogoutCallback`](../wiki/nim_def.client_def#logoutcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/client_def.ts:309

___

### Cleanup

▸ **Cleanup**(`jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/client_def.ts:311

___

### GetSDKConfig

▸ **GetSDKConfig**(): [`SDKConfig`](../wiki/nim_def.client_def.SDKConfig)

#### Returns

[`SDKConfig`](../wiki/nim_def.client_def.SDKConfig)

#### Defined in

ts/nim_def/client_def.ts:313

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

ts/nim_def/client_def.ts:315

___

### GetLoginState

▸ **GetLoginState**(`jsonExtension`): [`NIMLoginState`](../wiki/nim_def.client_def.NIMLoginState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonExtension` | `string` |

#### Returns

[`NIMLoginState`](../wiki/nim_def.client_def.NIMLoginState)

#### Defined in

ts/nim_def/client_def.ts:317

___

### Relogin

▸ **Relogin**(`jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/client_def.ts:319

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

ts/nim_def/client_def.ts:321

___

### SetMultiportPushConfigAsync

▸ **SetMultiportPushConfigAsync**(`switch_on`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `switch_on` | `boolean` |
| `cb` | [`MultiportPushConfigCallback`](../wiki/nim_def.client_def#multiportpushconfigcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/client_def.ts:323

___

### GetMultiportPushConfigAsync

▸ **GetMultiportPushConfigAsync**(`cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`MultiportPushConfigCallback`](../wiki/nim_def.client_def#multiportpushconfigcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/client_def.ts:325

___

### GetSDKVersion

▸ **GetSDKVersion**(): `string`

#### Returns

`string`

#### Defined in

ts/nim_def/client_def.ts:327

___

### GetServerCurrentTime

▸ **GetServerCurrentTime**(`cb`, `calcLocal`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`GetCurrentServerTimeCallback`](../wiki/nim_def.client_def#getcurrentservertimecallback) |
| `calcLocal` | `boolean` |

#### Returns

`void`

#### Defined in

ts/nim_def/client_def.ts:329

___

### GetCurrentUserAccount

▸ **GetCurrentUserAccount**(): `string`

#### Returns

`string`

#### Defined in

ts/nim_def/client_def.ts:331
