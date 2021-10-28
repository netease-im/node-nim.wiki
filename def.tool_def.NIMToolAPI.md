# Interface: NIMToolAPI

[def/tool_def](../wiki/def.tool_def).NIMToolAPI

## Table of contents

### Methods

- [FilterClientAntispam](../wiki/def.tool_def.NIMToolAPI#filterclientantispam)
- [GetAudioTextAsync](../wiki/def.tool_def.NIMToolAPI#getaudiotextasync)
- [GetCurModuleDir](../wiki/def.tool_def.NIMToolAPI#getcurmoduledir)
- [GetFileMD5](../wiki/def.tool_def.NIMToolAPI#getfilemd5)
- [GetLocalAppdataDir](../wiki/def.tool_def.NIMToolAPI#getlocalappdatadir)
- [GetMD5](../wiki/def.tool_def.NIMToolAPI#getmd5)
- [GetSpecificAppdataDir](../wiki/def.tool_def.NIMToolAPI#getspecificappdatadir)
- [GetUUID](../wiki/def.tool_def.NIMToolAPI#getuuid)
- [GetUserAppdataDir](../wiki/def.tool_def.NIMToolAPI#getuserappdatadir)

## Methods

### FilterClientAntispam

▸ **FilterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `replaceString` | `string` |
| `libName` | `string` |
| `cb` | [`NIMFilterClientAntispamCallback`](../wiki/def.tool_def.NIMFilterClientAntispamCallback) |

#### Returns

`void`

#### Defined in

ts/def/tool_def.ts:41

___

### GetAudioTextAsync

▸ **GetAudioTextAsync**(`audioInfo`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `audioInfo` | [`NIMAudioInfo`](../wiki/def.tool_def.NIMAudioInfo) |
| `cb` | [`NIMGetAudioTextCallback`](../wiki/def.tool_def.NIMGetAudioTextCallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/def/tool_def.ts:39

___

### GetCurModuleDir

▸ **GetCurModuleDir**(): `string`

#### Returns

`string`

#### Defined in

ts/def/tool_def.ts:31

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

ts/def/tool_def.ts:35

___

### GetLocalAppdataDir

▸ **GetLocalAppdataDir**(): `string`

#### Returns

`string`

#### Defined in

ts/def/tool_def.ts:29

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

ts/def/tool_def.ts:33

___

### GetSpecificAppdataDir

▸ **GetSpecificAppdataDir**(`appAccount`, `appdataType`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `appAccount` | `string` |
| `appdataType` | [`NIMAppDataType`](../wiki/def.tool_def.NIMAppDataType) |

#### Returns

`string`

#### Defined in

ts/def/tool_def.ts:27

___

### GetUUID

▸ **GetUUID**(): `string`

#### Returns

`string`

#### Defined in

ts/def/tool_def.ts:37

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

ts/def/tool_def.ts:25
