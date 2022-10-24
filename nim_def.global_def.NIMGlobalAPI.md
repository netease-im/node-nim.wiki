# Interface: NIMGlobalAPI

[nim_def/global_def](../wiki/nim_def.global_def).NIMGlobalAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.global_def.NIMGlobalAPI#initeventhandlers)
- [SetExceptionReportCallback](../wiki/nim_def.global_def.NIMGlobalAPI#setexceptionreportcallback)
- [SetProxy](../wiki/nim_def.global_def.NIMGlobalAPI#setproxy)
- [DetectProxy](../wiki/nim_def.global_def.NIMGlobalAPI#detectproxy)
- [GetSDKCachedFileInfoAsync](../wiki/nim_def.global_def.NIMGlobalAPI#getsdkcachedfileinfoasync)
- [DeleteSDKCachedFileAsync](../wiki/nim_def.global_def.NIMGlobalAPI#deletesdkcachedfileasync)
- [SDKFeedbackAsync](../wiki/nim_def.global_def.NIMGlobalAPI#sdkfeedbackasync)
- [UploadSDKLog](../wiki/nim_def.global_def.NIMGlobalAPI#uploadsdklog)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:63

___

### SetExceptionReportCallback

▸ **SetExceptionReportCallback**(`jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonExtension` | `string` |
| `cb` | [`ExceptionCallback`](../wiki/nim_def.global_def#exceptioncallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:65

___

### SetProxy

▸ **SetProxy**(`type`, `host`, `port`, `user`, `password`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMProxyType`](../wiki/nim_def.global_def.NIMProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:67

___

### DetectProxy

▸ **DetectProxy**(`type`, `host`, `port`, `user`, `password`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`NIMProxyType`](../wiki/nim_def.global_def.NIMProxyType) |
| `host` | `string` |
| `port` | `number` |
| `user` | `string` |
| `password` | `string` |
| `cb` | [`DetectProxyCallback`](../wiki/nim_def.global_def#detectproxycallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:69

___

### GetSDKCachedFileInfoAsync

▸ **GetSDKCachedFileInfoAsync**(`loginId`, `fileType`, `endTimestamp`, `jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/nim_def.global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `jsonExtension` | `string` |
| `cb` | [`GetCachedFileInfoCallback`](../wiki/nim_def.global_def#getcachedfileinfocallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:71

___

### DeleteSDKCachedFileAsync

▸ **DeleteSDKCachedFileAsync**(`loginId`, `fileType`, `endTimestamp`, `jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/nim_def.global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `jsonExtension` | `string` |
| `cb` | [`DeleteCachedFileCallback`](../wiki/nim_def.global_def#deletecachedfilecallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:73

___

### SDKFeedbackAsync

▸ **SDKFeedbackAsync**(`url`, `jsonExtension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `jsonExtension` | `string` |
| `cb` | [`SDKFeedbackCallback`](../wiki/nim_def.global_def#sdkfeedbackcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:75

___

### UploadSDKLog

▸ **UploadSDKLog**(`feedbackStr`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `feedbackStr` | `string` |
| `cb` | [`UploadSDKLogCallback`](../wiki/nim_def.global_def#uploadsdklogcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/global_def.ts:77
