# Interface: NIMToolAPI

## Table of contents

### Methods

- [FilterClientAntispam](../wiki/NIMToolAPI#filterclientantispam)
- [GetAudioTextAsync](../wiki/NIMToolAPI#getaudiotextasync)
- [GetCurModuleDir](../wiki/NIMToolAPI#getcurmoduledir)
- [GetFileMD5](../wiki/NIMToolAPI#getfilemd5)
- [GetLocalAppdataDir](../wiki/NIMToolAPI#getlocalappdatadir)
- [GetMD5](../wiki/NIMToolAPI#getmd5)
- [GetSpecificAppdataDir](../wiki/NIMToolAPI#getspecificappdatadir)
- [GetUUID](../wiki/NIMToolAPI#getuuid)
- [GetUserAppdataDir](../wiki/NIMToolAPI#getuserappdatadir)

## Methods

### FilterClientAntispam

▸ **FilterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `replaceString` | `string` |
| `libName` | `string` |
| `cb` | [`NIMFilterClientAntispamCallback`](../wiki/NIMFilterClientAntispamCallback) |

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
| `audioInfo` | [`NIMAudioInfo`](../wiki/NIMAudioInfo) |
| `cb` | [`NIMGetAudioTextCallback`](../wiki/NIMGetAudioTextCallback) |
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
| `appdataType` | [`NIMAppDataType`](../wiki/NIMAppDataType) |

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
