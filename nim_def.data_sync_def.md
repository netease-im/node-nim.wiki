# Module: nim\_def/data\_sync\_def

## Table of contents

### Enumerations

- [NIMDataSyncType](../wiki/nim_def.data_sync_def.NIMDataSyncType)
- [NIMDataSyncStatus](../wiki/nim_def.data_sync_def.NIMDataSyncStatus)

### Type Aliases

- [DataSyncCallback](../wiki/nim_def.data_sync_def#datasynccallback)

### Interfaces

- [NIMDataSyncAPI](../wiki/nim_def.data_sync_def.NIMDataSyncAPI)

## Type Aliases

### DataSyncCallback

Ƭ **DataSyncCallback**: (`syncType`: [`NIMDataSyncType`](../wiki/nim_def.data_sync_def.NIMDataSyncType), `status`: [`NIMDataSyncStatus`](../wiki/nim_def.data_sync_def.NIMDataSyncStatus), `dataSyncInfo`: `string`) => `void`

#### Type declaration

▸ (`syncType`, `status`, `dataSyncInfo`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `syncType` | [`NIMDataSyncType`](../wiki/nim_def.data_sync_def.NIMDataSyncType) |
| `status` | [`NIMDataSyncStatus`](../wiki/nim_def.data_sync_def.NIMDataSyncStatus) |
| `dataSyncInfo` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/data_sync_def.ts:18](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim_def/data_sync_def.ts#L18)
