# Interface: NIMGlobalAPI

[def/global_def](../wiki/def.global_def).NIMGlobalAPI

## Table of contents

### Methods

- [DeleteSDKCachedFileAsync](../wiki/def.global_def.NIMGlobalAPI#deletesdkcachedfileasync)
- [DetectProxy](../wiki/def.global_def.NIMGlobalAPI#detectproxy)
- [GetSDKCachedFileInfoAsync](../wiki/def.global_def.NIMGlobalAPI#getsdkcachedfileinfoasync)
- [RegSDKDBError](../wiki/def.global_def.NIMGlobalAPI#regsdkdberror)
- [SDKFeedbackAsync](../wiki/def.global_def.NIMGlobalAPI#sdkfeedbackasync)
- [SetExceptionReportCallback](../wiki/def.global_def.NIMGlobalAPI#setexceptionreportcallback)
- [SetProxy](../wiki/def.global_def.NIMGlobalAPI#setproxy)
- [UploadSDKLog](../wiki/def.global_def.NIMGlobalAPI#uploadsdklog)

## Methods

### DeleteSDKCachedFileAsync

▸ **DeleteSDKCachedFileAsync**(`loginId`, `fileType`, `endTimestamp`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/def.global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `cb` | [`NIMDeleteCachedFileCallback`](../wiki/def.global_def.NIMDeleteCachedFileCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:98

___

### DetectProxy

▸ **DetectProxy**(`type`, `host`, `port`, `user`, `password`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMProxyType`](../wiki/def.global_def.NIMProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |
| `cb` | [`NIMDetectProxyCallback`](../wiki/def.global_def.NIMDetectProxyCallback) |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:94

___

### GetSDKCachedFileInfoAsync

▸ **GetSDKCachedFileInfoAsync**(`loginId`, `fileType`, `endTimestamp`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/def.global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `cb` | [`NIMGetCachedFileInfoCallback`](../wiki/def.global_def.NIMGetCachedFileInfoCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:96

___

### RegSDKDBError

▸ **RegSDKDBError**(`cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSDKDBErrorCallback`](../wiki/def.global_def.NIMSDKDBErrorCallback) |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:102

___

### SDKFeedbackAsync

▸ **SDKFeedbackAsync**(`url`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `cb` | [`NIMSDKFeedbackCallback`](../wiki/def.global_def.NIMSDKFeedbackCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:100

___

### SetExceptionReportCallback

▸ **SetExceptionReportCallback**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMExceptionCallback`](../wiki/def.global_def.NIMExceptionCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:90

___

### SetProxy

▸ **SetProxy**(`type`, `host`, `port`, `user`, `password`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMProxyType`](../wiki/def.global_def.NIMProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:92

___

### UploadSDKLog

▸ **UploadSDKLog**(`feedbackStr`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `feedbackStr` | `string` |
| `cb` | [`NIMUploadSDKLogCallback`](../wiki/def.global_def.NIMUploadSDKLogCallback) |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:104
