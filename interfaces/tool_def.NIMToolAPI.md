[node-nim](../README.md) / [Exports](../modules.md) / [tool\_def](../modules/tool_def.md) / NIMToolAPI

# Interface: NIMToolAPI

[tool_def](../modules/tool_def.md).NIMToolAPI

## Table of contents

### Methods

- [FilterClientAntispam](tool_def.NIMToolAPI.md#filterclientantispam)
- [GetAudioTextAsync](tool_def.NIMToolAPI.md#getaudiotextasync)
- [GetCurModuleDir](tool_def.NIMToolAPI.md#getcurmoduledir)
- [GetFileMD5](tool_def.NIMToolAPI.md#getfilemd5)
- [GetLocalAppdataDir](tool_def.NIMToolAPI.md#getlocalappdatadir)
- [GetMD5](tool_def.NIMToolAPI.md#getmd5)
- [GetSpecificAppdataDir](tool_def.NIMToolAPI.md#getspecificappdatadir)
- [GetUUID](tool_def.NIMToolAPI.md#getuuid)
- [GetUserAppdataDir](tool_def.NIMToolAPI.md#getuserappdatadir)

## Methods

### FilterClientAntispam

▸ **FilterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `replaceString` | `string` |
| `libName` | `string` |
| `cb` | [`NIMFilterClientAntispamCallback`](tool_def.NIMFilterClientAntispamCallback.md) |

#### Returns

`void`

#### Defined in

[ts/api/tool_def.ts:41](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L41)

___

### GetAudioTextAsync

▸ **GetAudioTextAsync**(`audioInfo`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `audioInfo` | [`NIMAudioInfo`](tool_def.NIMAudioInfo.md) |
| `cb` | [`NIMGetAudioTextCallback`](tool_def.NIMGetAudioTextCallback.md) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/api/tool_def.ts:39](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L39)

___

### GetCurModuleDir

▸ **GetCurModuleDir**(): `string`

#### Returns

`string`

#### Defined in

[ts/api/tool_def.ts:31](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L31)

___

### GetFileMD5

▸ **GetFileMD5**(`filePath`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `filePath` | `string` |

#### Returns

`string`

#### Defined in

[ts/api/tool_def.ts:35](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L35)

___

### GetLocalAppdataDir

▸ **GetLocalAppdataDir**(): `string`

#### Returns

`string`

#### Defined in

[ts/api/tool_def.ts:29](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L29)

___

### GetMD5

▸ **GetMD5**(`input`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `string` |

#### Returns

`string`

#### Defined in

[ts/api/tool_def.ts:33](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L33)

___

### GetSpecificAppdataDir

▸ **GetSpecificAppdataDir**(`appAccount`, `appdataType`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appAccount` | `string` |
| `appdataType` | [`NIMAppDataType`](../enums/tool_def.NIMAppDataType.md) |

#### Returns

`string`

#### Defined in

[ts/api/tool_def.ts:27](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L27)

___

### GetUUID

▸ **GetUUID**(): `string`

#### Returns

`string`

#### Defined in

[ts/api/tool_def.ts:37](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L37)

___

### GetUserAppdataDir

▸ **GetUserAppdataDir**(`appAccount`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appAccount` | `string` |

#### Returns

`string`

#### Defined in

[ts/api/tool_def.ts:25](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/tool_def.ts#L25)
