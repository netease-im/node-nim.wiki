# Interface: NIMNOSAPI

[nos_def](../wiki/nos_def).NIMNOSAPI

## Table of contents

### Methods

- [DownloadResource](../wiki/nos_def.NIMNOSAPI#downloadresource)
- [FetchMedia](../wiki/nos_def.NIMNOSAPI#fetchmedia)
- [InitConfig](../wiki/nos_def.NIMNOSAPI#initconfig)
- [RegDownloadCb](../wiki/nos_def.NIMNOSAPI#regdownloadcb)
- [RegUploadCb](../wiki/nos_def.NIMNOSAPI#reguploadcb)
- [SafeURLToOriginURL](../wiki/nos_def.NIMNOSAPI#safeurltooriginurl)
- [SetSupportQuickTrans](../wiki/nos_def.NIMNOSAPI#setsupportquicktrans)
- [StopDownloadResource](../wiki/nos_def.NIMNOSAPI#stopdownloadresource)
- [StopFetchMedia](../wiki/nos_def.NIMNOSAPI#stopfetchmedia)
- [StopUploadResource](../wiki/nos_def.NIMNOSAPI#stopuploadresource)
- [UploadResource](../wiki/nos_def.NIMNOSAPI#uploadresource)

## Methods

### DownloadResource

▸ **DownloadResource**(`nosUrl`, `param`, `res_cb`, `prg_cb`, `speed_cb`, `transfer_cb`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nosUrl` | `string` |
| `param` | [`NIMNOSParams`](../wiki/nos_def.NIMNOSParams) |
| `res_cb` | [`NIMDownloadMediaExCallback`](../wiki/nos_def.NIMDownloadMediaExCallback) |
| `prg_cb` | [`NIMProgressExCallback`](../wiki/nos_def.NIMProgressExCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/nos_def.NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/nos_def.NIMTransferInfoCallback) |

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
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `json_extension` | `string` |
| `res_cb` | [`NIMDownloadMediaCallback`](../wiki/nos_def.NIMDownloadMediaCallback) |
| `prg_cb` | [`NIMProgressCallback`](../wiki/nos_def.NIMProgressCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/nos_def.NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/nos_def.NIMTransferInfoCallback) |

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
| `param` | [`NIMInitConfigParam`](../wiki/nos_def.NIMInitConfigParam) |
| `cb` | [`NIMInitNosResultCallback`](../wiki/nos_def.NIMInitNosResultCallback) |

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
| `cb` | [`NIMDownloadMediaCallback`](../wiki/nos_def.NIMDownloadMediaCallback) |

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
| `cb` | [`NIMUploadMediaExCallback`](../wiki/nos_def.NIMUploadMediaExCallback) |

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
| `cb` | [`NIMsafe_urlToOriginURLCallback`](../wiki/nos_def.NIMsafe_urlToOriginURLCallback) |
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
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |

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
| `param` | [`NIMNOSParams`](../wiki/nos_def.NIMNOSParams) |
| `res_cb` | [`NIMUploadMediaExCallback`](../wiki/nos_def.NIMUploadMediaExCallback) |
| `prg_cb` | [`NIMProgressExCallback`](../wiki/nos_def.NIMProgressExCallback) |
| `speed_cb` | [`NIMSpeedCallback`](../wiki/nos_def.NIMSpeedCallback) |
| `transfer_cb` | [`NIMTransferInfoCallback`](../wiki/nos_def.NIMTransferInfoCallback) |

#### Returns

`boolean`

#### Defined in

[ts/api/nos_def.ts:112](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/nos_def.ts#L112)
