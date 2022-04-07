# Module: def/tool\_def

## Table of contents

### Enumerations

- [NIMAppDataType](../wiki/def.tool_def.NIMAppDataType)

### Interfaces

- [AudioInfo](../wiki/def.tool_def.AudioInfo)
- [NIMToolAPI](../wiki/def.tool_def.NIMToolAPI)

### Type aliases

- [GetAudioTextCallback](../wiki/def.tool_def#getaudiotextcallback)
- [FilterClientAntispamCallback](../wiki/def.tool_def#filterclientantispamcallback)

## Type aliases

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

[ts/def/tool_def.ts:16](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/tool_def.ts#L16)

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

[ts/def/tool_def.ts:17](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/tool_def.ts#L17)
