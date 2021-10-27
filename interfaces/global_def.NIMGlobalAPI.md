[node-nim](../README.md) / [Exports](../modules.md) / [global\_def](../modules/global_def.md) / NIMGlobalAPI

# Interface: NIMGlobalAPI

[global_def](../modules/global_def.md).NIMGlobalAPI

## Table of contents

### Methods

- [DeleteSDKCachedFileAsync](global_def.NIMGlobalAPI.md#deletesdkcachedfileasync)
- [DetectProxy](global_def.NIMGlobalAPI.md#detectproxy)
- [GetSDKCachedFileInfoAsync](global_def.NIMGlobalAPI.md#getsdkcachedfileinfoasync)
- [RegSDKDBError](global_def.NIMGlobalAPI.md#regsdkdberror)
- [SDKFeedbackAsync](global_def.NIMGlobalAPI.md#sdkfeedbackasync)
- [SetExceptionReportCallback](global_def.NIMGlobalAPI.md#setexceptionreportcallback)
- [SetProxy](global_def.NIMGlobalAPI.md#setproxy)
- [UploadSDKLog](global_def.NIMGlobalAPI.md#uploadsdklog)

## Methods

### DeleteSDKCachedFileAsync

▸ **DeleteSDKCachedFileAsync**(`loginId`, `fileType`, `endTimestamp`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../enums/global_def.NIMCachedFileType.md) |
| `endTimestamp` | `number` |
| `cb` | [`NIMDeleteCachedFileCallback`](global_def.NIMDeleteCachedFileCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:98](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L98)

___

### DetectProxy

▸ **DetectProxy**(`type`, `host`, `port`, `user`, `password`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMProxyType`](../enums/global_def.NIMProxyType.md) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |
| `cb` | [`NIMDetectProxyCallback`](global_def.NIMDetectProxyCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:94](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L94)

___

### GetSDKCachedFileInfoAsync

▸ **GetSDKCachedFileInfoAsync**(`loginId`, `fileType`, `endTimestamp`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../enums/global_def.NIMCachedFileType.md) |
| `endTimestamp` | `number` |
| `cb` | [`NIMGetCachedFileInfoCallback`](global_def.NIMGetCachedFileInfoCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:96](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L96)

___

### RegSDKDBError

▸ **RegSDKDBError**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSDKDBErrorCallback`](global_def.NIMSDKDBErrorCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:102](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L102)

___

### SDKFeedbackAsync

▸ **SDKFeedbackAsync**(`url`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `cb` | [`NIMSDKFeedbackCallback`](global_def.NIMSDKFeedbackCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:100](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L100)

___

### SetExceptionReportCallback

▸ **SetExceptionReportCallback**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMExceptionCallback`](global_def.NIMExceptionCallback.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:90](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L90)

___

### SetProxy

▸ **SetProxy**(`type`, `host`, `port`, `user`, `password`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMProxyType`](../enums/global_def.NIMProxyType.md) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:92](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L92)

___

### UploadSDKLog

▸ **UploadSDKLog**(`feedbackStr`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `feedbackStr` | `string` |
| `cb` | [`NIMUploadSDKLogCallback`](global_def.NIMUploadSDKLogCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:104](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L104)
