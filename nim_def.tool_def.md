# Module: nim\_def/tool\_def

## Table of contents

### Enumerations

- [NIMAppDataType](../wiki/nim_def.tool_def.NIMAppDataType)

### Interfaces

- [AudioInfo](../wiki/nim_def.tool_def.AudioInfo)
- [NIMToolAPI](../wiki/nim_def.tool_def.NIMToolAPI)

### Type Aliases

- [GetAudioTextCallback](../wiki/nim_def.tool_def#getaudiotextcallback)
- [FilterClientAntispamCallback](../wiki/nim_def.tool_def#filterclientantispamcallback)

## Type Aliases

### GetAudioTextCallback

Ƭ **GetAudioTextCallback**: (`rescode`: `number`, `text`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `text`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `text` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/tool_def.ts:16](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/tool_def.ts#L16)

___

### FilterClientAntispamCallback

Ƭ **FilterClientAntispamCallback**: (`succeed`: `boolean`, `rescode`: `number`, `text`: `string`) => `void`

#### Type declaration

▸ (`succeed`, `rescode`, `text`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `succeed` | `boolean` |
| `rescode` | `number` |
| `text` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/tool_def.ts:17](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/tool_def.ts#L17)
