# Interface: NIMGlobalAPI

[global_def](../wiki/global_def).NIMGlobalAPI

## Table of contents

### Methods

- [DeleteSDKCachedFileAsync](../wiki/global_def.NIMGlobalAPI#deletesdkcachedfileasync)
- [DetectProxy](../wiki/global_def.NIMGlobalAPI#detectproxy)
- [GetSDKCachedFileInfoAsync](../wiki/global_def.NIMGlobalAPI#getsdkcachedfileinfoasync)
- [RegSDKDBError](../wiki/global_def.NIMGlobalAPI#regsdkdberror)
- [SDKFeedbackAsync](../wiki/global_def.NIMGlobalAPI#sdkfeedbackasync)
- [SetExceptionReportCallback](../wiki/global_def.NIMGlobalAPI#setexceptionreportcallback)
- [SetProxy](../wiki/global_def.NIMGlobalAPI#setproxy)
- [UploadSDKLog](../wiki/global_def.NIMGlobalAPI#uploadsdklog)

## Methods

### DeleteSDKCachedFileAsync

▸ **DeleteSDKCachedFileAsync**(`loginId`, `fileType`, `endTimestamp`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `cb` | [`NIMDeleteCachedFileCallback`](../wiki/global_def.NIMDeleteCachedFileCallback) |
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
| `type` | [`NIMProxyType`](../wiki/global_def.NIMProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |
| `cb` | [`NIMDetectProxyCallback`](../wiki/global_def.NIMDetectProxyCallback) |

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
| `fileType` | [`NIMCachedFileType`](../wiki/global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `cb` | [`NIMGetCachedFileInfoCallback`](../wiki/global_def.NIMGetCachedFileInfoCallback) |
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
| `cb` | [`NIMSDKDBErrorCallback`](../wiki/global_def.NIMSDKDBErrorCallback) |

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
| `cb` | [`NIMSDKFeedbackCallback`](../wiki/global_def.NIMSDKFeedbackCallback) |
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
| `cb` | [`NIMExceptionCallback`](../wiki/global_def.NIMExceptionCallback) |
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
| `type` | [`NIMProxyType`](../wiki/global_def.NIMProxyType) |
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
| `cb` | [`NIMUploadSDKLogCallback`](../wiki/global_def.NIMUploadSDKLogCallback) |

#### Returns

`void`

#### Defined in

[ts/api/global_def.ts:104](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/global_def.ts#L104)
