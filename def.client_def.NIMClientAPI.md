# Interface: NIMClientAPI

[def/client_def](../wiki/def.client_def).NIMClientAPI

## Table of contents

### Methods

- [Init](../wiki/def.client_def.NIMClientAPI#init)
- [InitEventHandlers](../wiki/def.client_def.NIMClientAPI#initeventhandlers)
- [Login](../wiki/def.client_def.NIMClientAPI#login)
- [Logout](../wiki/def.client_def.NIMClientAPI#logout)
- [Cleanup](../wiki/def.client_def.NIMClientAPI#cleanup)
- [GetSDKConfig](../wiki/def.client_def.NIMClientAPI#getsdkconfig)
- [LoginCustomDataToJson](../wiki/def.client_def.NIMClientAPI#logincustomdatatojson)
- [GetLoginState](../wiki/def.client_def.NIMClientAPI#getloginstate)
- [Relogin](../wiki/def.client_def.NIMClientAPI#relogin)
- [KickOtherClient](../wiki/def.client_def.NIMClientAPI#kickotherclient)
- [SetMultiportPushConfigAsync](../wiki/def.client_def.NIMClientAPI#setmultiportpushconfigasync)
- [GetMultiportPushConfigAsync](../wiki/def.client_def.NIMClientAPI#getmultiportpushconfigasync)
- [GetSDKVersion](../wiki/def.client_def.NIMClientAPI#getsdkversion)
- [GetServerCurrentTime](../wiki/def.client_def.NIMClientAPI#getservercurrenttime)
- [GetCurrentUserAccount](../wiki/def.client_def.NIMClientAPI#getcurrentuseraccount)

## Methods

### Init

▸ **Init**(`appKey`, `appDataDir`, `appInstallDir`, `config`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `appDataDir` | `string` |
| `appInstallDir` | `string` |
| `config` | [`SDKConfig`](../wiki/def.client_def.SDKConfig) |

#### Returns

`boolean`

#### Defined in

[ts/def/client_def.ts:297](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L297)

___

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/client_def.ts:302](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L302)

___

### Login

▸ **Login**(`appKey`, `account`, `password`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appKey` | `string` |
| `account` | `string` |
| `password` | `string` |
| `cb` | [`LoginCallback`](../wiki/def.client_def#logincallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/client_def.ts:304](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L304)

___

### Logout

▸ **Logout**(`logoutType`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `logoutType` | [`NIMLogoutType`](../wiki/def.client_def.NIMLogoutType) |
| `cb` | [`LogoutCallback`](../wiki/def.client_def#logoutcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/client_def.ts:310](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L310)

___

### Cleanup

▸ **Cleanup**(`json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/client_def.ts:314](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L314)

___

### GetSDKConfig

▸ **GetSDKConfig**(): [`SDKConfig`](../wiki/def.client_def.SDKConfig)

#### Returns

[`SDKConfig`](../wiki/def.client_def.SDKConfig)

#### Defined in

[ts/def/client_def.ts:316](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L316)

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

[ts/def/client_def.ts:318](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L318)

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

[ts/def/client_def.ts:320](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L320)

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

[ts/def/client_def.ts:322](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L322)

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

[ts/def/client_def.ts:324](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L324)

___

### SetMultiportPushConfigAsync

▸ **SetMultiportPushConfigAsync**(`switch_on`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `switch_on` | `boolean` |
| `cb` | [`MultiportPushConfigCallback`](../wiki/def.client_def#multiportpushconfigcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/client_def.ts:326](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L326)

___

### GetMultiportPushConfigAsync

▸ **GetMultiportPushConfigAsync**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`MultiportPushConfigCallback`](../wiki/def.client_def#multiportpushconfigcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/client_def.ts:330](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L330)

___

### GetSDKVersion

▸ **GetSDKVersion**(): `string`

#### Returns

`string`

#### Defined in

[ts/def/client_def.ts:332](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L332)

___

### GetServerCurrentTime

▸ **GetServerCurrentTime**(`cb`, `calcLocal`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`GetCurrentServerTimeCallback`](../wiki/def.client_def#getcurrentservertimecallback) |
| `calcLocal` | `boolean` |

#### Returns

`void`

#### Defined in

[ts/def/client_def.ts:334](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L334)

___

### GetCurrentUserAccount

▸ **GetCurrentUserAccount**(): `string`

#### Returns

`string`

#### Defined in

[ts/def/client_def.ts:336](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/client_def.ts#L336)
