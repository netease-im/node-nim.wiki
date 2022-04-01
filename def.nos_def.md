# Module: def/nos\_def

## Table of contents

### Enumerations

- [NIMNosInitConfigResultType](../wiki/def.nos_def.NIMNosInitConfigResultType)
- [NIMNosUploadType](../wiki/def.nos_def.NIMNosUploadType)

### Interfaces

- [NOSParams](../wiki/def.nos_def.NOSParams)
- [InitNosConfigParam](../wiki/def.nos_def.InitNosConfigParam)
- [InitNosResult](../wiki/def.nos_def.InitNosResult)
- [DownloadMediaResult](../wiki/def.nos_def.DownloadMediaResult)
- [UploadMediaResult](../wiki/def.nos_def.UploadMediaResult)
- [ProgressData](../wiki/def.nos_def.ProgressData)
- [NIMNOSAPI](../wiki/def.nos_def.NIMNOSAPI)

### Type aliases

- [InitNosResultCallback](../wiki/def.nos_def#initnosresultcallback)
- [DownloadMediaCallback](../wiki/def.nos_def#downloadmediacallback)
- [UploadMediaExCallback](../wiki/def.nos_def#uploadmediaexcallback)
- [ProgressCallback](../wiki/def.nos_def#progresscallback)
- [TransferInfoCallback](../wiki/def.nos_def#transferinfocallback)
- [ProgressExCallback](../wiki/def.nos_def#progressexcallback)
- [DownloadMediaExCallback](../wiki/def.nos_def#downloadmediaexcallback)
- [SafeURLToOriginURLCallback](../wiki/def.nos_def#safeurltooriginurlcallback)
- [SpeedCallback](../wiki/def.nos_def#speedcallback)

## Type aliases

### InitNosResultCallback

Ƭ **InitNosResultCallback**: (`res`: [`InitNosResult`](../wiki/def.nos_def.InitNosResult)) => `void`

#### Type declaration

▸ (`res`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `res` | [`InitNosResult`](../wiki/def.nos_def.InitNosResult) |

##### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:59](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L59)

___

### DownloadMediaCallback

Ƭ **DownloadMediaCallback**: (`rescode`: `number`, `filePath`: `string`, `callId`: `string`, `resId`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `filePath`, `callId`, `resId`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `filePath` | `string` |
| `callId` | `string` |
| `resId` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:60](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L60)

___

### UploadMediaExCallback

Ƭ **UploadMediaExCallback**: (`rescode`: `number`, `result`: [`UploadMediaResult`](../wiki/def.nos_def.UploadMediaResult)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`UploadMediaResult`](../wiki/def.nos_def.UploadMediaResult) |

##### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:61](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L61)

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

[ts/def/nos_def.ts:62](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L62)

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

[ts/def/nos_def.ts:63](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L63)

___

### ProgressExCallback

Ƭ **ProgressExCallback**: (`completeSsize`: `number`, `fileSize`: `number`, `result`: [`ProgressData`](../wiki/def.nos_def.ProgressData)) => `void`

#### Type declaration

▸ (`completeSsize`, `fileSize`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `completeSsize` | `number` |
| `fileSize` | `number` |
| `result` | [`ProgressData`](../wiki/def.nos_def.ProgressData) |

##### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:64](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L64)

___

### DownloadMediaExCallback

Ƭ **DownloadMediaExCallback**: (`rescode`: `number`, `result`: [`DownloadMediaResult`](../wiki/def.nos_def.DownloadMediaResult)) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | [`DownloadMediaResult`](../wiki/def.nos_def.DownloadMediaResult) |

##### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:65](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L65)

___

### SafeURLToOriginURLCallback

Ƭ **SafeURLToOriginURLCallback**: (`rescode`: `number`, `originalUrl`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `originalUrl`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `originalUrl` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/nos_def.ts:66](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L66)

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

[ts/def/nos_def.ts:67](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/nos_def.ts#L67)
