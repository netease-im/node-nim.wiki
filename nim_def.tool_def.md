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

Ƭ **GetAudioTextCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `text`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `text`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `text` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/tool_def.ts:18](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/tool_def.ts#L18)

___

### FilterClientAntispamCallback

Ƭ **FilterClientAntispamCallback**: (`succeed`: `boolean`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `text`: `string`) => `void`

#### Type declaration

▸ (`succeed`, `rescode`, `text`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `succeed` | `boolean` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `text` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/tool_def.ts:19](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/tool_def.ts#L19)
