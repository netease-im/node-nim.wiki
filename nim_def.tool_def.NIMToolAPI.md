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

#### Defined in

ts/nim_def/tool_def.ts:22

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

ts/nim_def/tool_def.ts:24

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

#### Defined in

ts/nim_def/tool_def.ts:26

___

### GetLocalAppdataDir

▸ **GetLocalAppdataDir**(): `string`

#### Returns

`string`

#### Defined in

ts/nim_def/tool_def.ts:28

___

### GetCurModuleDir

▸ **GetCurModuleDir**(): `string`

#### Returns

`string`

#### Defined in

ts/nim_def/tool_def.ts:30

___

### GetMd5

▸ **GetMd5**(`input`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `input` | `string` |

#### Returns

`string`

#### Defined in

ts/nim_def/tool_def.ts:32

___

### GetFileMd5

▸ **GetFileMd5**(`filePath`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `filePath` | `string` |

#### Returns

`string`

#### Defined in

ts/nim_def/tool_def.ts:34

___

### GetUuid

▸ **GetUuid**(): `string`

#### Returns

`string`

#### Defined in

ts/nim_def/tool_def.ts:36

___

### GetAudioTextAsync

▸ **GetAudioTextAsync**(`audioInfo`, `cb`, `jsonExtension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `audioInfo` | [`AudioInfo`](../wiki/nim_def.tool_def.AudioInfo) |
| `cb` | ``null`` \| [`GetAudioTextCallback`](../wiki/nim_def.tool_def#getaudiotextcallback) |
| `jsonExtension` | `string` |

#### Returns

`boolean`

#### Defined in

ts/nim_def/tool_def.ts:38

___

### FilterClientAntispam

▸ **FilterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `replaceString` | `string` |
| `libName` | `string` |
| `cb` | ``null`` \| [`FilterClientAntispamCallback`](../wiki/nim_def.tool_def#filterclientantispamcallback) |

#### Returns

`void`

#### Defined in

ts/nim_def/tool_def.ts:40
