# Interface: NIMToolAPI

[def/tool_def](../wiki/def.tool_def).NIMToolAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.tool_def.NIMToolAPI#initeventhandlers)
- [GetUserAppdataDir](../wiki/def.tool_def.NIMToolAPI#getuserappdatadir)
- [GetSpecificAppdataDir](../wiki/def.tool_def.NIMToolAPI#getspecificappdatadir)
- [GetLocalAppdataDir](../wiki/def.tool_def.NIMToolAPI#getlocalappdatadir)
- [GetCurModuleDir](../wiki/def.tool_def.NIMToolAPI#getcurmoduledir)
- [GetMd5](../wiki/def.tool_def.NIMToolAPI#getmd5)
- [GetFileMd5](../wiki/def.tool_def.NIMToolAPI#getfilemd5)
- [GetUuid](../wiki/def.tool_def.NIMToolAPI#getuuid)
- [GetAudioTextAsync](../wiki/def.tool_def.NIMToolAPI#getaudiotextasync)
- [FilterClientAntispam](../wiki/def.tool_def.NIMToolAPI#filterclientantispam)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/tool_def.ts:20](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L20)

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

[ts/def/tool_def.ts:22](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L22)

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

[ts/def/tool_def.ts:24](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L24)

___

### GetLocalAppdataDir

▸ **GetLocalAppdataDir**(): `string`

#### Returns

`string`

#### Defined in

[ts/def/tool_def.ts:26](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L26)

___

### GetCurModuleDir

▸ **GetCurModuleDir**(): `string`

#### Returns

`string`

#### Defined in

[ts/def/tool_def.ts:28](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L28)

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

[ts/def/tool_def.ts:30](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L30)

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

[ts/def/tool_def.ts:32](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L32)

___

### GetUuid

▸ **GetUuid**(): `string`

#### Returns

`string`

#### Defined in

[ts/def/tool_def.ts:34](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L34)

___

### GetAudioTextAsync

▸ **GetAudioTextAsync**(`audioInfo`, `cb`, `json_extension`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `audioInfo` | [`AudioInfo`](../wiki/def.tool_def.AudioInfo) |
| `cb` | [`GetAudioTextCallback`](../wiki/def.tool_def#getaudiotextcallback) |
| `json_extension` | `string` |

#### Returns

`boolean`

#### Defined in

[ts/def/tool_def.ts:36](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L36)

___

### FilterClientAntispam

▸ **FilterClientAntispam**(`text`, `replaceString`, `libName`, `cb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `text` | `string` |
| `replaceString` | `string` |
| `libName` | `string` |
| `cb` | [`FilterClientAntispamCallback`](../wiki/def.tool_def#filterclientantispamcallback) |

#### Returns

`void`

#### Defined in

[ts/def/tool_def.ts:38](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/tool_def.ts#L38)
