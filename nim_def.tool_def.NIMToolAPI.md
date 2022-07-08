# Interface: NIMToolAPI

[nim_def/tool_def](../wiki/nim_def.tool_def).NIMToolAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.tool_def.NIMToolAPI#initeventhandlers)
- [GetUserAppdataDir](../wiki/nim_def.tool_def.NIMToolAPI#getuserappdatadir)
- [GetSpecificAppdataDir](../wiki/nim_def.tool_def.NIMToolAPI#getspecificappdatadir)
- [GetLocalAppdataDir](../wiki/nim_def.tool_def.NIMToolAPI#getlocalappdatadir)
- [GetCurModuleDir](../wiki/nim_def.tool_def.NIMToolAPI#getcurmoduledir)
- [GetMd5](../wiki/nim_def.tool_def.NIMToolAPI#getmd5)
- [GetFileMd5](../wiki/nim_def.tool_def.NIMToolAPI#getfilemd5)
- [GetUuid](../wiki/nim_def.tool_def.NIMToolAPI#getuuid)
- [GetAudioTextAsync](../wiki/nim_def.tool_def.NIMToolAPI#getaudiotextasync)
- [FilterClientAntispam](../wiki/nim_def.tool_def.NIMToolAPI#filterclientantispam)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

___

### GetUserAppdataDir

▸ **GetUserAppdataDir**(`appAccount`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appAccount` | `string` |

#### Returns

`string`

___

### GetSpecificAppdataDir

▸ **GetSpecificAppdataDir**(`appAccount`, `appdataType`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appAccount` | `string` |
| `appdataType` | [`NIMAppDataType`](../wiki/nim_def.tool_def.NIMAppDataType) |

#### Returns

`string`

___

### GetLocalAppdataDir

▸ **GetLocalAppdataDir**(): `string`

#### Returns

`string`

___

### GetCurModuleDir

▸ **GetCurModuleDir**(): `string`

#### Returns

`string`

___

### GetMd5

▸ **GetMd5**(`input`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `string` |

#### Returns

`string`

___

### GetFileMd5

▸ **GetFileMd5**(`filePath`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `filePath` | `string` |

#### Returns

`string`

___

### GetUuid

▸ **GetUuid**(): `string`

#### Returns

`string`

___

### GetAudioTextAsync

▸ **GetAudioTextAsync**(`audioInfo`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `audioInfo` | [`AudioInfo`](../wiki/nim_def.tool_def.AudioInfo) |
| `cb` | [`GetAudioTextCallback`](../wiki/nim_def.tool_def#getaudiotextcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

___

### FilterClientAntispam

▸ **FilterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `replaceString` | `string` |
| `libName` | `string` |
| `cb` | [`FilterClientAntispamCallback`](../wiki/nim_def.tool_def#filterclientantispamcallback) |

#### Returns

`void`
