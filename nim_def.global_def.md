# Module: nim\_def/global\_def

## Table of contents

### Enumerations

- [NIMSDKException](../wiki/nim_def.global_def.NIMSDKException)
- [NIMProxyDetectStep](../wiki/nim_def.global_def.NIMProxyDetectStep)
- [NIMProxyType](../wiki/nim_def.global_def.NIMProxyType)
- [NIMCachedFileType](../wiki/nim_def.global_def.NIMCachedFileType)
- [NIMDBOperation](../wiki/nim_def.global_def.NIMDBOperation)

### Interfaces

- [CachedFileInfo](../wiki/nim_def.global_def.CachedFileInfo)
- [SDKDBErrorInfo](../wiki/nim_def.global_def.SDKDBErrorInfo)
- [NIMGlobalAPI](../wiki/nim_def.global_def.NIMGlobalAPI)

### Type Aliases

- [ExceptionCallback](../wiki/nim_def.global_def#exceptioncallback)
- [SDKFeedbackCallback](../wiki/nim_def.global_def#sdkfeedbackcallback)
- [DetectProxyCallback](../wiki/nim_def.global_def#detectproxycallback)
- [GetCachedFileInfoCallback](../wiki/nim_def.global_def#getcachedfileinfocallback)
- [DeleteCachedFileCallback](../wiki/nim_def.global_def#deletecachedfilecallback)
- [SDKDBErrorCallback](../wiki/nim_def.global_def#sdkdberrorcallback)
- [UploadSDKLogCallback](../wiki/nim_def.global_def#uploadsdklogcallback)

## Type Aliases

### ExceptionCallback

Ƭ **ExceptionCallback**: (`exception`: [`NIMSDKException`](../wiki/nim_def.global_def.NIMSDKException), `log`: `string`) => `void`

#### Type declaration

▸ (`exception`, `log`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `exception` | [`NIMSDKException`](../wiki/nim_def.global_def.NIMSDKException) |
| `log` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/global_def.ts:54](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/global_def.ts#L54)

___

### SDKFeedbackCallback

Ƭ **SDKFeedbackCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/global_def.ts:55](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/global_def.ts#L55)

___

### DetectProxyCallback

Ƭ **DetectProxyCallback**: (`connect`: `boolean`, `step`: [`NIMProxyDetectStep`](../wiki/nim_def.global_def.NIMProxyDetectStep), `jsonExtension`: `string`) => `void`

#### Type declaration

▸ (`connect`, `step`, `jsonExtension`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `connect` | `boolean` |
| `step` | [`NIMProxyDetectStep`](../wiki/nim_def.global_def.NIMProxyDetectStep) |
| `jsonExtension` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/global_def.ts:56](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/global_def.ts#L56)

___

### GetCachedFileInfoCallback

Ƭ **GetCachedFileInfoCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`CachedFileInfo`](../wiki/nim_def.global_def.CachedFileInfo)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`CachedFileInfo`](../wiki/nim_def.global_def.CachedFileInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/global_def.ts:57](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/global_def.ts#L57)

___

### DeleteCachedFileCallback

Ƭ **DeleteCachedFileCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/global_def.ts:58](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/global_def.ts#L58)

___

### SDKDBErrorCallback

Ƭ **SDKDBErrorCallback**: (`result`: [`SDKDBErrorInfo`](../wiki/nim_def.global_def.SDKDBErrorInfo)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SDKDBErrorInfo`](../wiki/nim_def.global_def.SDKDBErrorInfo) |

##### Returns

`void`

#### Defined in

[ts/nim_def/global_def.ts:59](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/global_def.ts#L59)

___

### UploadSDKLogCallback

Ƭ **UploadSDKLogCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

[ts/nim_def/global_def.ts:60](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/global_def.ts#L60)
