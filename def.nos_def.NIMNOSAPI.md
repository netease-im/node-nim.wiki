# Interface: NIMNOSAPI

[def/nos_def](../wiki/def.nos_def).NIMNOSAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.nos_def.NIMNOSAPI#initeventhandlers)
- [InitConfig](../wiki/def.nos_def.NIMNOSAPI#initconfig)
- [FetchMedia](../wiki/def.nos_def.NIMNOSAPI#fetchmedia)
- [StopFetchMedia](../wiki/def.nos_def.NIMNOSAPI#stopfetchmedia)
- [UploadResource](../wiki/def.nos_def.NIMNOSAPI#uploadresource)
- [StopUploadResource](../wiki/def.nos_def.NIMNOSAPI#stopuploadresource)
- [DownloadResource](../wiki/def.nos_def.NIMNOSAPI#downloadresource)
- [StopDownloadResource](../wiki/def.nos_def.NIMNOSAPI#stopdownloadresource)
- [SafeURLToOriginURL](../wiki/def.nos_def.NIMNOSAPI#safeurltooriginurl)
- [SetSupportQuickTrans](../wiki/def.nos_def.NIMNOSAPI#setsupportquicktrans)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:70](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L70)

___

### InitConfig

▸ **InitConfig**(`param`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `param` | [`InitNosConfigParam`](../wiki/def.nos_def.InitNosConfigParam) |
| `cb` | [`InitNosResultCallback`](../wiki/def.nos_def#initnosresultcallback) |

#### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:72](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L72)

___

### FetchMedia

▸ **FetchMedia**(`msg`, `json_extension`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `json_extension` | `string` |
| `res_cb` | [`DownloadMediaCallback`](../wiki/def.nos_def#downloadmediacallback) |
| `prg_cb` | [`ProgressCallback`](../wiki/def.nos_def#progresscallback) |
| `speed_cb` | [`SpeedCallback`](../wiki/def.nos_def#speedcallback) |
| `transfer_cb` | [`TransferInfoCallback`](../wiki/def.nos_def#transferinfocallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/nos_def.ts:74](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L74)

___

### StopFetchMedia

▸ **StopFetchMedia**(`msg`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |

#### Returns

`boolean`

#### Defined in

[ts/def/nos_def.ts:81](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L81)

___

### UploadResource

▸ **UploadResource**(`local_file`, `tag`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `local_file` | `string` |
| `tag` | `string` |
| `param` | [`NOSParams`](../wiki/def.nos_def.NOSParams) |
| `res_cb` | [`UploadMediaExCallback`](../wiki/def.nos_def#uploadmediaexcallback) |
| `prg_cb` | [`ProgressExCallback`](../wiki/def.nos_def#progressexcallback) |
| `speed_cb` | [`SpeedCallback`](../wiki/def.nos_def#speedcallback) |
| `transfer_cb` | [`TransferInfoCallback`](../wiki/def.nos_def#transferinfocallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/nos_def.ts:83](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L83)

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

[ts/def/nos_def.ts:91](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L91)

___

### DownloadResource

▸ **DownloadResource**(`nosUrl`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nosUrl` | `string` |
| `param` | [`NOSParams`](../wiki/def.nos_def.NOSParams) |
| `res_cb` | [`DownloadMediaExCallback`](../wiki/def.nos_def#downloadmediaexcallback) |
| `prg_cb` | [`ProgressExCallback`](../wiki/def.nos_def#progressexcallback) |
| `speed_cb` | [`SpeedCallback`](../wiki/def.nos_def#speedcallback) |
| `transfer_cb` | [`TransferInfoCallback`](../wiki/def.nos_def#transferinfocallback) |

#### Returns

`boolean`

#### Defined in

[ts/def/nos_def.ts:93](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L93)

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

[ts/def/nos_def.ts:100](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L100)

___

### SafeURLToOriginURL

▸ **SafeURLToOriginURL**(`safe_url`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `safe_url` | `string` |
| `cb` | [`SafeURLToOriginURLCallback`](../wiki/def.nos_def#safeurltooriginurlcallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:102](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L102)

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

[ts/def/nos_def.ts:106](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/nos_def.ts#L106)
