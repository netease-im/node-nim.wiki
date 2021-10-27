[node-nim](../README.md) / [Exports](../modules.md) / [nos\_def](../modules/nos_def.md) / NIMNOSAPI

# Interface: NIMNOSAPI

[nos_def](../modules/nos_def.md).NIMNOSAPI

## Table of contents

### Methods

- [DownloadResource](nos_def.NIMNOSAPI.md#downloadresource)
- [FetchMedia](nos_def.NIMNOSAPI.md#fetchmedia)
- [InitConfig](nos_def.NIMNOSAPI.md#initconfig)
- [RegDownloadCb](nos_def.NIMNOSAPI.md#regdownloadcb)
- [RegUploadCb](nos_def.NIMNOSAPI.md#reguploadcb)
- [SafeURLToOriginURL](nos_def.NIMNOSAPI.md#safeurltooriginurl)
- [SetSupportQuickTrans](nos_def.NIMNOSAPI.md#setsupportquicktrans)
- [StopDownloadResource](nos_def.NIMNOSAPI.md#stopdownloadresource)
- [StopFetchMedia](nos_def.NIMNOSAPI.md#stopfetchmedia)
- [StopUploadResource](nos_def.NIMNOSAPI.md#stopuploadresource)
- [UploadResource](nos_def.NIMNOSAPI.md#uploadresource)

## Methods

### DownloadResource

▸ **DownloadResource**(`nosUrl`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nosUrl` | `string` |
| `param` | [`NIMNOSParams`](nos_def.NIMNOSParams.md) |
| `res_cb` | [`NIMDownloadMediaExCallback`](nos_def.NIMDownloadMediaExCallback.md) |
| `prg_cb` | [`NIMProgressExCallback`](nos_def.NIMProgressExCallback.md) |
| `speed_cb` | [`NIMSpeedCallback`](nos_def.NIMSpeedCallback.md) |
| `transfer_cb` | [`NIMTransferInfoCallback`](nos_def.NIMTransferInfoCallback.md) |

#### Returns

`boolean`

#### Defined in

[ts/api/nos_def.ts:122](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L122)

___

### FetchMedia

▸ **FetchMedia**(`msg`, `json_extension`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `json_extension` | `string` |
| `res_cb` | [`NIMDownloadMediaCallback`](nos_def.NIMDownloadMediaCallback.md) |
| `prg_cb` | [`NIMProgressCallback`](nos_def.NIMProgressCallback.md) |
| `speed_cb` | [`NIMSpeedCallback`](nos_def.NIMSpeedCallback.md) |
| `transfer_cb` | [`NIMTransferInfoCallback`](nos_def.NIMTransferInfoCallback.md) |

#### Returns

`boolean`

#### Defined in

[ts/api/nos_def.ts:103](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L103)

___

### InitConfig

▸ **InitConfig**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMInitConfigParam`](nos_def.NIMInitConfigParam.md) |
| `cb` | [`NIMInitNosResultCallback`](nos_def.NIMInitNosResultCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/nos_def.ts:97](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L97)

___

### RegDownloadCb

▸ **RegDownloadCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDownloadMediaCallback`](nos_def.NIMDownloadMediaCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/nos_def.ts:99](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L99)

___

### RegUploadCb

▸ **RegUploadCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMUploadMediaExCallback`](nos_def.NIMUploadMediaExCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/nos_def.ts:101](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L101)

___

### SafeURLToOriginURL

▸ **SafeURLToOriginURL**(`safe_url`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `safe_url` | `string` |
| `cb` | [`NIMsafe_urlToOriginURLCallback`](nos_def.NIMsafe_urlToOriginURLCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/nos_def.ts:131](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L131)

___

### SetSupportQuickTrans

▸ **SetSupportQuickTrans**(`quick`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `quick` | `boolean` |

#### Returns

`void`

#### Defined in

[ts/api/nos_def.ts:135](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L135)

___

### StopDownloadResource

▸ **StopDownloadResource**(`task_id`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `task_id` | `string` |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/nos_def.ts:129](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L129)

___

### StopFetchMedia

▸ **StopFetchMedia**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |

#### Returns

`boolean`

#### Defined in

[ts/api/nos_def.ts:110](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L110)

___

### StopUploadResource

▸ **StopUploadResource**(`task_id`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `task_id` | `string` |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/nos_def.ts:120](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L120)

___

### UploadResource

▸ **UploadResource**(`local_file`, `tag`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `local_file` | `string` |
| `tag` | `string` |
| `param` | [`NIMNOSParams`](nos_def.NIMNOSParams.md) |
| `res_cb` | [`NIMUploadMediaExCallback`](nos_def.NIMUploadMediaExCallback.md) |
| `prg_cb` | [`NIMProgressExCallback`](nos_def.NIMProgressExCallback.md) |
| `speed_cb` | [`NIMSpeedCallback`](nos_def.NIMSpeedCallback.md) |
| `transfer_cb` | [`NIMTransferInfoCallback`](nos_def.NIMTransferInfoCallback.md) |

#### Returns

`boolean`

#### Defined in

[ts/api/nos_def.ts:112](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L112)
