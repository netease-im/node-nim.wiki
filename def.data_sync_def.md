# Module: def/data\_sync\_def

## Table of contents

### Enumerations

- [NIMDataSyncType](../wiki/def.data_sync_def.NIMDataSyncType)
- [NIMDataSyncStatus](../wiki/def.data_sync_def.NIMDataSyncStatus)

### Type aliases

- [DataSyncCallback](../wiki/def.data_sync_def#datasynccallback)

### Interfaces

- [NIMDataSyncAPI](../wiki/def.data_sync_def.NIMDataSyncAPI)

## Type aliases

### DataSyncCallback

Ƭ **DataSyncCallback**: (`syncType`: [`NIMDataSyncType`](../wiki/def.data_sync_def.NIMDataSyncType), `status`: [`NIMDataSyncStatus`](../wiki/def.data_sync_def.NIMDataSyncStatus), `dataSyncInfo`: `string`) => `void`

#### Type declaration

▸ (`syncType`, `status`, `dataSyncInfo`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `syncType` | [`NIMDataSyncType`](../wiki/def.data_sync_def.NIMDataSyncType) |
| `status` | [`NIMDataSyncStatus`](../wiki/def.data_sync_def.NIMDataSyncStatus) |
| `dataSyncInfo` | `string` |

##### Returns

`void`

#### Defined in

[ts/def/data_sync_def.ts:18](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/data_sync_def.ts#L18)
