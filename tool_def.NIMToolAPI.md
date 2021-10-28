# Interface: NIMToolAPI

[tool_def](../wiki/tool_def).NIMToolAPI

## Table of contents

### Methods

- [FilterClientAntispam](../wiki/tool_def.NIMToolAPI#filterclientantispam)
- [GetAudioTextAsync](../wiki/tool_def.NIMToolAPI#getaudiotextasync)
- [GetCurModuleDir](../wiki/tool_def.NIMToolAPI#getcurmoduledir)
- [GetFileMD5](../wiki/tool_def.NIMToolAPI#getfilemd5)
- [GetLocalAppdataDir](../wiki/tool_def.NIMToolAPI#getlocalappdatadir)
- [GetMD5](../wiki/tool_def.NIMToolAPI#getmd5)
- [GetSpecificAppdataDir](../wiki/tool_def.NIMToolAPI#getspecificappdatadir)
- [GetUUID](../wiki/tool_def.NIMToolAPI#getuuid)
- [GetUserAppdataDir](../wiki/tool_def.NIMToolAPI#getuserappdatadir)

## Methods

### FilterClientAntispam

▸ **FilterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `replaceString` | `string` |
| `libName` | `string` |
| `cb` | [`NIMFilterClientAntispamCallback`](../wiki/tool_def.NIMFilterClientAntispamCallback) |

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
| `audioInfo` | [`NIMAudioInfo`](../wiki/tool_def.NIMAudioInfo) |
| `cb` | [`NIMGetAudioTextCallback`](../wiki/tool_def.NIMGetAudioTextCallback) |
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
| `appdataType` | [`NIMAppDataType`](../wiki/tool_def.NIMAppDataType) |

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
