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

___

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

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

___

### Cleanup

▸ **Cleanup**(`jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### GetSDKConfig

▸ **GetSDKConfig**(): [`SDKConfig`](../wiki/nim_def.client_def.SDKConfig)

#### Returns

[`SDKConfig`](../wiki/nim_def.client_def.SDKConfig)

___

### LoginCustomDataToJson

▸ **LoginCustomDataToJson**(`customData`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `customData` | `string` |

#### Returns

`string`

___

### GetLoginState

▸ **GetLoginState**(`jsonExtension`): [`NIMLoginState`](../wiki/nim_def.client_def.NIMLoginState)

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonExtension` | `string` |

#### Returns

[`NIMLoginState`](../wiki/nim_def.client_def.NIMLoginState)

___

### Relogin

▸ **Relogin**(`jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### KickOtherClient

▸ **KickOtherClient**(`clients`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clients` | `string`[] |

#### Returns

`void`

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

___

### GetSDKVersion

▸ **GetSDKVersion**(): `string`

#### Returns

`string`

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

___

### GetCurrentUserAccount

▸ **GetCurrentUserAccount**(): `string`

#### Returns

`string`
