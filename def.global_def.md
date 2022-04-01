# Module: def/global\_def

## Table of contents

### Enumerations

- [NIMSDKLogLevel](../wiki/def.global_def.NIMSDKLogLevel)
- [NIMSDKException](../wiki/def.global_def.NIMSDKException)
- [NIMProxyDetectStep](../wiki/def.global_def.NIMProxyDetectStep)
- [NIMProxyType](../wiki/def.global_def.NIMProxyType)
- [NIMCachedFileType](../wiki/def.global_def.NIMCachedFileType)
- [NIMDBOperation](../wiki/def.global_def.NIMDBOperation)

### Interfaces

- [CachedFileInfo](../wiki/def.global_def.CachedFileInfo)
- [SDKDBErrorInfo](../wiki/def.global_def.SDKDBErrorInfo)
- [NIMGlobalAPI](../wiki/def.global_def.NIMGlobalAPI)

### Type aliases

- [ExceptionCallback](../wiki/def.global_def#exceptioncallback)
- [SDKFeedbackCallback](../wiki/def.global_def#sdkfeedbackcallback)
- [DetectProxyCallback](../wiki/def.global_def#detectproxycallback)
- [GetCachedFileInfoCallback](../wiki/def.global_def#getcachedfileinfocallback)
- [DeleteCachedFileCallback](../wiki/def.global_def#deletecachedfilecallback)
- [SDKDBErrorCallback](../wiki/def.global_def#sdkdberrorcallback)
- [UploadSDKLogCallback](../wiki/def.global_def#uploadsdklogcallback)

## Type aliases

### ExceptionCallback

Ƭ **ExceptionCallback**: (`exception`: [`NIMSDKException`](../wiki/def.global_def.NIMSDKException), `log`: `string`) => `void`

#### Type declaration

▸ (`exception`, `log`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `exception` | [`NIMSDKException`](../wiki/def.global_def.NIMSDKException) |
| `log` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/global_def.ts:61](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L61)

___

### SDKFeedbackCallback

Ƭ **SDKFeedbackCallback**: (`rescode`: `number`) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/global_def.ts:62](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L62)

___

### DetectProxyCallback

Ƭ **DetectProxyCallback**: (`connect`: `boolean`, `step`: [`NIMProxyDetectStep`](../wiki/def.global_def.NIMProxyDetectStep), `json_extension`: `string`) => `void`

#### Type declaration

▸ (`connect`, `step`, `json_extension`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `connect` | `boolean` |
| `step` | [`NIMProxyDetectStep`](../wiki/def.global_def.NIMProxyDetectStep) |
| `json_extension` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/global_def.ts:63](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L63)

___

### GetCachedFileInfoCallback

Ƭ **GetCachedFileInfoCallback**: (`rescode`: `number`, `result`: [`CachedFileInfo`](../wiki/def.global_def.CachedFileInfo)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`CachedFileInfo`](../wiki/def.global_def.CachedFileInfo) |

##### Returns

`void`

#### Defined in

[ts/def/global_def.ts:64](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L64)

___

### DeleteCachedFileCallback

Ƭ **DeleteCachedFileCallback**: (`rescode`: `number`) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/global_def.ts:65](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L65)

___

### SDKDBErrorCallback

Ƭ **SDKDBErrorCallback**: (`result`: [`SDKDBErrorInfo`](../wiki/def.global_def.SDKDBErrorInfo)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SDKDBErrorInfo`](../wiki/def.global_def.SDKDBErrorInfo) |

##### Returns

`void`

#### Defined in

[ts/def/global_def.ts:66](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L66)

___

### UploadSDKLogCallback

Ƭ **UploadSDKLogCallback**: (`rescode`: `number`) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |

##### Returns

`void`

#### Defined in

[ts/def/global_def.ts:67](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/global_def.ts#L67)
