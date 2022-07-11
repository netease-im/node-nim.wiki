# Module: nim\_def/nos\_def

## Table of contents

### Enumerations

- [NIMNosInitConfigResultType](../wiki/nim_def.nos_def.NIMNosInitConfigResultType)
- [NIMNosUploadType](../wiki/nim_def.nos_def.NIMNosUploadType)

### Interfaces

- [NOSParams](../wiki/nim_def.nos_def.NOSParams)
- [InitNosConfigParam](../wiki/nim_def.nos_def.InitNosConfigParam)
- [InitNosResult](../wiki/nim_def.nos_def.InitNosResult)
- [DownloadMediaResult](../wiki/nim_def.nos_def.DownloadMediaResult)
- [UploadMediaResult](../wiki/nim_def.nos_def.UploadMediaResult)
- [ProgressData](../wiki/nim_def.nos_def.ProgressData)
- [NIMNOSAPI](../wiki/nim_def.nos_def.NIMNOSAPI)

### Type Aliases

- [InitNosResultCallback](../wiki/nim_def.nos_def#initnosresultcallback)
- [DownloadMediaCallback](../wiki/nim_def.nos_def#downloadmediacallback)
- [UploadMediaExCallback](../wiki/nim_def.nos_def#uploadmediaexcallback)
- [ProgressCallback](../wiki/nim_def.nos_def#progresscallback)
- [TransferInfoCallback](../wiki/nim_def.nos_def#transferinfocallback)
- [ProgressExCallback](../wiki/nim_def.nos_def#progressexcallback)
- [DownloadMediaExCallback](../wiki/nim_def.nos_def#downloadmediaexcallback)
- [SafeURLToOriginURLCallback](../wiki/nim_def.nos_def#safeurltooriginurlcallback)
- [SpeedCallback](../wiki/nim_def.nos_def#speedcallback)

## Type Aliases

### InitNosResultCallback

Ƭ **InitNosResultCallback**: (`res`: [`InitNosResult`](../wiki/nim_def.nos_def.InitNosResult)) => `void`

#### Type declaration

▸ (`res`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res` | [`InitNosResult`](../wiki/nim_def.nos_def.InitNosResult) |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:60](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L60)

___

### DownloadMediaCallback

Ƭ **DownloadMediaCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `filePath`: `string`, `callId`: `string`, `resId`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `filePath`, `callId`, `resId`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `filePath` | `string` |
| `callId` | `string` |
| `resId` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:61](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L61)

___

### UploadMediaExCallback

Ƭ **UploadMediaExCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`UploadMediaResult`](../wiki/nim_def.nos_def.UploadMediaResult)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`UploadMediaResult`](../wiki/nim_def.nos_def.UploadMediaResult) |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:62](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L62)

___

### ProgressCallback

Ƭ **ProgressCallback**: (`completedSize`: `number`, `fileSize`: `number`) => `void`

#### Type declaration

▸ (`completedSize`, `fileSize`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `completedSize` | `number` |
| `fileSize` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:63](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L63)

___

### TransferInfoCallback

Ƭ **TransferInfoCallback**: (`actualSize`: `number`, `speed`: `number`) => `void`

#### Type declaration

▸ (`actualSize`, `speed`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `actualSize` | `number` |
| `speed` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:64](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L64)

___

### ProgressExCallback

Ƭ **ProgressExCallback**: (`completeSsize`: `number`, `fileSize`: `number`, `result`: [`ProgressData`](../wiki/nim_def.nos_def.ProgressData)) => `void`

#### Type declaration

▸ (`completeSsize`, `fileSize`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `completeSsize` | `number` |
| `fileSize` | `number` |
| `result` | [`ProgressData`](../wiki/nim_def.nos_def.ProgressData) |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:65](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L65)

___

### DownloadMediaExCallback

Ƭ **DownloadMediaExCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`DownloadMediaResult`](../wiki/nim_def.nos_def.DownloadMediaResult)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`DownloadMediaResult`](../wiki/nim_def.nos_def.DownloadMediaResult) |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:66](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L66)

___

### SafeURLToOriginURLCallback

Ƭ **SafeURLToOriginURLCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `originalUrl`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `originalUrl`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `originalUrl` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:67](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L67)

___

### SpeedCallback

Ƭ **SpeedCallback**: (`speed`: `number`) => `void`

#### Type declaration

▸ (`speed`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `speed` | `number` |

##### Returns

`void`

#### Defined in

[ts/nim_def/nos_def.ts:68](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/nos_def.ts#L68)
