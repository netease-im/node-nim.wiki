# Interface: NIMNOSAPI

[def/nos_def](../wiki/def.nos_def).NIMNOSAPI

## Table of contents

### Methods

- [DownloadResource](../wiki/def.nos_def.NIMNOSAPI#downloadresource)
- [FetchMedia](../wiki/def.nos_def.NIMNOSAPI#fetchmedia)
- [InitConfig](../wiki/def.nos_def.NIMNOSAPI#initconfig)
- [RegDownloadCb](../wiki/def.nos_def.NIMNOSAPI#regdownloadcb)
- [RegUploadCb](../wiki/def.nos_def.NIMNOSAPI#reguploadcb)
- [SafeURLToOriginURL](../wiki/def.nos_def.NIMNOSAPI#safeurltooriginurl)
- [SetSupportQuickTrans](../wiki/def.nos_def.NIMNOSAPI#setsupportquicktrans)
- [StopDownloadResource](../wiki/def.nos_def.NIMNOSAPI#stopdownloadresource)
- [StopFetchMedia](../wiki/def.nos_def.NIMNOSAPI#stopfetchmedia)
- [StopUploadResource](../wiki/def.nos_def.NIMNOSAPI#stopuploadresource)
- [UploadResource](../wiki/def.nos_def.NIMNOSAPI#uploadresource)

## Methods

### DownloadResource

▸ **DownloadResource**(`nosUrl`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nosUrl` | `string` |
| `param` | [`NIMNOSParams`](../wiki/def.nos_def.NIMNOSParams) |
| `res_cb` | [`NIMDownloadMediaExCallback`](../wiki/def.nos_def.NIMDownloadMediaExCallback) |
| `prg_cb` | [`NIMProgressExCallback`](../wiki/def.nos_def.NIMProgressExCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/def.nos_def.NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/def.nos_def.NIMTransferInfoCallback) |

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
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |
| `json_extension` | `string` |
| `res_cb` | [`NIMDownloadMediaCallback`](../wiki/def.nos_def.NIMDownloadMediaCallback) |
| `prg_cb` | [`NIMProgressCallback`](../wiki/def.nos_def.NIMProgressCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/def.nos_def.NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/def.nos_def.NIMTransferInfoCallback) |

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
| `param` | [`NIMInitConfigParam`](../wiki/def.nos_def.NIMInitConfigParam) |
| `cb` | [`NIMInitNosResultCallback`](../wiki/def.nos_def.NIMInitNosResultCallback) |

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
| `cb` | [`NIMDownloadMediaCallback`](../wiki/def.nos_def.NIMDownloadMediaCallback) |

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
| `cb` | [`NIMUploadMediaExCallback`](../wiki/def.nos_def.NIMUploadMediaExCallback) |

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
| `cb` | [`NIMsafe_urlToOriginURLCallback`](../wiki/def.nos_def.NIMsafe_urlToOriginURLCallback) |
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
| `msg` | [`NIMMessage`](../wiki/def.talk_def.NIMMessage) |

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
| `param` | [`NIMNOSParams`](../wiki/def.nos_def.NIMNOSParams) |
| `res_cb` | [`NIMUploadMediaExCallback`](../wiki/def.nos_def.NIMUploadMediaExCallback) |
| `prg_cb` | [`NIMProgressExCallback`](../wiki/def.nos_def.NIMProgressExCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/def.nos_def.NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/def.nos_def.NIMTransferInfoCallback) |

#### Returns

`boolean`

#### Defined in

ts/def/nos_def.ts:112
