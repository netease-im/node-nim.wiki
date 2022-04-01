# Interface: NIMGlobalAPI

[def/global_def](../wiki/def.global_def).NIMGlobalAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.global_def.NIMGlobalAPI#initeventhandlers)
- [SetExceptionReportCallback](../wiki/def.global_def.NIMGlobalAPI#setexceptionreportcallback)
- [SetProxy](../wiki/def.global_def.NIMGlobalAPI#setproxy)
- [DetectProxy](../wiki/def.global_def.NIMGlobalAPI#detectproxy)
- [GetSDKCachedFileInfoAsync](../wiki/def.global_def.NIMGlobalAPI#getsdkcachedfileinfoasync)
- [DeleteSDKCachedFileAsync](../wiki/def.global_def.NIMGlobalAPI#deletesdkcachedfileasync)
- [SDKFeedbackAsync](../wiki/def.global_def.NIMGlobalAPI#sdkfeedbackasync)
- [UploadSDKLog](../wiki/def.global_def.NIMGlobalAPI#uploadsdklog)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/global_def.ts:70](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L70)

___

### SetExceptionReportCallback

▸ **SetExceptionReportCallback**(`json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `json_extension` | `string` |
| `cb` | [`ExceptionCallback`](../wiki/def.global_def#exceptioncallback) |

#### Returns

`void`

#### Defined in

[ts/def/global_def.ts:72](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L72)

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

[ts/def/global_def.ts:74](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L74)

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
| `cb` | [`DetectProxyCallback`](../wiki/def.global_def#detectproxycallback) |

#### Returns

`void`

#### Defined in

[ts/def/global_def.ts:76](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L76)

___

### GetSDKCachedFileInfoAsync

▸ **GetSDKCachedFileInfoAsync**(`loginId`, `fileType`, `endTimestamp`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/def.global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `json_extension` | `string` |
| `cb` | [`GetCachedFileInfoCallback`](../wiki/def.global_def#getcachedfileinfocallback) |

#### Returns

`void`

#### Defined in

[ts/def/global_def.ts:78](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L78)

___

### DeleteSDKCachedFileAsync

▸ **DeleteSDKCachedFileAsync**(`loginId`, `fileType`, `endTimestamp`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `loginId` | `string` |
| `fileType` | [`NIMCachedFileType`](../wiki/def.global_def.NIMCachedFileType) |
| `endTimestamp` | `number` |
| `json_extension` | `string` |
| `cb` | [`DeleteCachedFileCallback`](../wiki/def.global_def#deletecachedfilecallback) |

#### Returns

`void`

#### Defined in

[ts/def/global_def.ts:80](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L80)

___

### SDKFeedbackAsync

▸ **SDKFeedbackAsync**(`url`, `json_extension`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `json_extension` | `string` |
| `cb` | [`SDKFeedbackCallback`](../wiki/def.global_def#sdkfeedbackcallback) |

#### Returns

`void`

#### Defined in

[ts/def/global_def.ts:82](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L82)

___

### UploadSDKLog

▸ **UploadSDKLog**(`feedbackStr`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `feedbackStr` | `string` |
| `cb` | [`UploadSDKLogCallback`](../wiki/def.global_def#uploadsdklogcallback) |

#### Returns

`void`

#### Defined in

[ts/def/global_def.ts:84](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L84)
