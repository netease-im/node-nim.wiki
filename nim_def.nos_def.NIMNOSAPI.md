# Interface: NIMNOSAPI

[nim_def/nos_def](../wiki/nim_def.nos_def).NIMNOSAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.nos_def.NIMNOSAPI#initeventhandlers)
- [InitConfig](../wiki/nim_def.nos_def.NIMNOSAPI#initconfig)
- [FetchMedia](../wiki/nim_def.nos_def.NIMNOSAPI#fetchmedia)
- [StopFetchMedia](../wiki/nim_def.nos_def.NIMNOSAPI#stopfetchmedia)
- [UploadResource](../wiki/nim_def.nos_def.NIMNOSAPI#uploadresource)
- [StopUploadResource](../wiki/nim_def.nos_def.NIMNOSAPI#stopuploadresource)
- [DownloadResource](../wiki/nim_def.nos_def.NIMNOSAPI#downloadresource)
- [StopDownloadResource](../wiki/nim_def.nos_def.NIMNOSAPI#stopdownloadresource)
- [SafeURLToOriginURL](../wiki/nim_def.nos_def.NIMNOSAPI#safeurltooriginurl)
- [SetSupportQuickTrans](../wiki/nim_def.nos_def.NIMNOSAPI#setsupportquicktrans)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

___

### InitConfig

▸ **InitConfig**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`InitNosConfigParam`](../wiki/nim_def.nos_def.InitNosConfigParam) |
| `cb` | [`InitNosResultCallback`](../wiki/nim_def.nos_def#initnosresultcallback) |

#### Returns

`void`

___

### FetchMedia

▸ **FetchMedia**(`msg`, `jsonExtension`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |
| `jsonExtension` | `string` |
| `res_cb` | [`DownloadMediaCallback`](../wiki/nim_def.nos_def#downloadmediacallback) |
| `prg_cb` | [`ProgressCallback`](../wiki/nim_def.nos_def#progresscallback) |
| `speed_cb` | [`SpeedCallback`](../wiki/nim_def.nos_def#speedcallback) |
| `transfer_cb` | [`TransferInfoCallback`](../wiki/nim_def.nos_def#transferinfocallback) |

#### Returns

`boolean`

___

### StopFetchMedia

▸ **StopFetchMedia**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

#### Returns

`boolean`

___

### UploadResource

▸ **UploadResource**(`local_file`, `tag`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `local_file` | `string` |
| `tag` | `string` |
| `param` | [`NOSParams`](../wiki/nim_def.nos_def.NOSParams) |
| `res_cb` | [`UploadMediaExCallback`](../wiki/nim_def.nos_def#uploadmediaexcallback) |
| `prg_cb` | [`ProgressExCallback`](../wiki/nim_def.nos_def#progressexcallback) |
| `speed_cb` | [`SpeedCallback`](../wiki/nim_def.nos_def#speedcallback) |
| `transfer_cb` | [`TransferInfoCallback`](../wiki/nim_def.nos_def#transferinfocallback) |

#### Returns

`boolean`

___

### StopUploadResource

▸ **StopUploadResource**(`task_id`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `task_id` | `string` |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### DownloadResource

▸ **DownloadResource**(`nosUrl`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nosUrl` | `string` |
| `param` | [`NOSParams`](../wiki/nim_def.nos_def.NOSParams) |
| `res_cb` | [`DownloadMediaExCallback`](../wiki/nim_def.nos_def#downloadmediaexcallback) |
| `prg_cb` | [`ProgressExCallback`](../wiki/nim_def.nos_def#progressexcallback) |
| `speed_cb` | [`SpeedCallback`](../wiki/nim_def.nos_def#speedcallback) |
| `transfer_cb` | [`TransferInfoCallback`](../wiki/nim_def.nos_def#transferinfocallback) |

#### Returns

`boolean`

___

### StopDownloadResource

▸ **StopDownloadResource**(`task_id`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `task_id` | `string` |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### SafeURLToOriginURL

▸ **SafeURLToOriginURL**(`safe_url`, `cb`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `safe_url` | `string` |
| `cb` | [`SafeURLToOriginURLCallback`](../wiki/nim_def.nos_def#safeurltooriginurlcallback) |
| `jsonExtension` | `string` |

#### Returns

`void`

___

### SetSupportQuickTrans

▸ **SetSupportQuickTrans**(`quick`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `quick` | `boolean` |

#### Returns

`void`
