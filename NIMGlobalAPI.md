# Interface: NIMGlobalAPI

## Table of contents

### Methods

- [DeleteSDKCachedFileAsync](../wiki/NIMGlobalAPI#deletesdkcachedfileasync)
- [DetectProxy](../wiki/NIMGlobalAPI#detectproxy)
- [GetSDKCachedFileInfoAsync](../wiki/NIMGlobalAPI#getsdkcachedfileinfoasync)
- [RegSDKDBError](../wiki/NIMGlobalAPI#regsdkdberror)
- [SDKFeedbackAsync](../wiki/NIMGlobalAPI#sdkfeedbackasync)
- [SetExceptionReportCallback](../wiki/NIMGlobalAPI#setexceptionreportcallback)
- [SetProxy](../wiki/NIMGlobalAPI#setproxy)
- [UploadSDKLog](../wiki/NIMGlobalAPI#uploadsdklog)

## Methods

### DeleteSDKCachedFileAsync

▸ **DeleteSDKCachedFileAsync**(`loginId`, `fileType`, `endTimestamp`, `cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/NIMCachedFileType) |
| `endTimestamp` | `number` |
| `cb` | [`NIMDeleteCachedFileCallback`](../wiki/NIMDeleteCachedFileCallback) |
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
| `type` | [`NIMProxyType`](../wiki/NIMProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |
| `cb` | [`NIMDetectProxyCallback`](../wiki/NIMDetectProxyCallback) |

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
| `fileType` | [`NIMCachedFileType`](../wiki/NIMCachedFileType) |
| `endTimestamp` | `number` |
| `cb` | [`NIMGetCachedFileInfoCallback`](../wiki/NIMGetCachedFileInfoCallback) |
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
| `cb` | [`NIMSDKDBErrorCallback`](../wiki/NIMSDKDBErrorCallback) |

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
| `cb` | [`NIMSDKFeedbackCallback`](../wiki/NIMSDKFeedbackCallback) |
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
| `cb` | [`NIMExceptionCallback`](../wiki/NIMExceptionCallback) |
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
| `type` | [`NIMProxyType`](../wiki/NIMProxyType) |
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
| `cb` | [`NIMUploadSDKLogCallback`](../wiki/NIMUploadSDKLogCallback) |

#### Returns

`void`

#### Defined in

ts/def/global_def.ts:104
