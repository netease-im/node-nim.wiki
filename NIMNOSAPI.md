# Interface: NIMNOSAPI

## Table of contents

### Methods

- [DownloadResource](../wiki/NIMNOSAPI#downloadresource)
- [FetchMedia](../wiki/NIMNOSAPI#fetchmedia)
- [InitConfig](../wiki/NIMNOSAPI#initconfig)
- [RegDownloadCb](../wiki/NIMNOSAPI#regdownloadcb)
- [RegUploadCb](../wiki/NIMNOSAPI#reguploadcb)
- [SafeURLToOriginURL](../wiki/NIMNOSAPI#safeurltooriginurl)
- [SetSupportQuickTrans](../wiki/NIMNOSAPI#setsupportquicktrans)
- [StopDownloadResource](../wiki/NIMNOSAPI#stopdownloadresource)
- [StopFetchMedia](../wiki/NIMNOSAPI#stopfetchmedia)
- [StopUploadResource](../wiki/NIMNOSAPI#stopuploadresource)
- [UploadResource](../wiki/NIMNOSAPI#uploadresource)

## Methods

### DownloadResource

▸ **DownloadResource**(`nosUrl`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nosUrl` | `string` |
| `param` | [`NIMNOSParams`](../wiki/NIMNOSParams) |
| `res_cb` | [`NIMDownloadMediaExCallback`](../wiki/NIMDownloadMediaExCallback) |
| `prg_cb` | [`NIMProgressExCallback`](../wiki/NIMProgressExCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/NIMTransferInfoCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/nos_def.ts:122

___

### FetchMedia

▸ **FetchMedia**(`msg`, `json_extension`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |
| `json_extension` | `string` |
| `res_cb` | [`NIMDownloadMediaCallback`](../wiki/NIMDownloadMediaCallback) |
| `prg_cb` | [`NIMProgressCallback`](../wiki/NIMProgressCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/NIMTransferInfoCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/nos_def.ts:103

___

### InitConfig

▸ **InitConfig**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`NIMInitConfigParam`](../wiki/NIMInitConfigParam) |
| `cb` | [`NIMInitNosResultCallback`](../wiki/NIMInitNosResultCallback) |

#### Returns

`void`

#### Defined in

ts/def/nos_def.ts:97

___

### RegDownloadCb

▸ **RegDownloadCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMDownloadMediaCallback`](../wiki/NIMDownloadMediaCallback) |

#### Returns

`void`

#### Defined in

ts/def/nos_def.ts:99

___

### RegUploadCb

▸ **RegUploadCb**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMUploadMediaExCallback`](../wiki/NIMUploadMediaExCallback) |

#### Returns

`void`

#### Defined in

ts/def/nos_def.ts:101

___

### SafeURLToOriginURL

▸ **SafeURLToOriginURL**(`safe_url`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `safe_url` | `string` |
| `cb` | [`NIMsafe_urlToOriginURLCallback`](../wiki/NIMsafe_urlToOriginURLCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/nos_def.ts:131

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

ts/def/nos_def.ts:135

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

ts/def/nos_def.ts:129

___

### StopFetchMedia

▸ **StopFetchMedia**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/NIMMessage) |

#### Returns

`boolean`

#### Defined in

ts/def/nos_def.ts:110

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

ts/def/nos_def.ts:120

___

### UploadResource

▸ **UploadResource**(`local_file`, `tag`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `local_file` | `string` |
| `tag` | `string` |
| `param` | [`NIMNOSParams`](../wiki/NIMNOSParams) |
| `res_cb` | [`NIMUploadMediaExCallback`](../wiki/NIMUploadMediaExCallback) |
| `prg_cb` | [`NIMProgressExCallback`](../wiki/NIMProgressExCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/NIMTransferInfoCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/nos_def.ts:112
