# Module: nim\_def/plugin\_def

## Table of contents

### Type Aliases

- [ChatRoomRequestEnterCallback](../wiki/nim_def.plugin_def#chatroomrequestentercallback)
- [QChatRequestLinkAddressCallback](../wiki/nim_def.plugin_def#qchatrequestlinkaddresscallback)

### Interfaces

- [NIMPluginAPI](../wiki/nim_def.plugin_def.NIMPluginAPI)

## Type Aliases

### ChatRoomRequestEnterCallback

Ƭ **ChatRoomRequestEnterCallback**: (`rescode`: `number`, `result`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/plugin_def.ts:1](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/plugin_def.ts#L1)

___

### QChatRequestLinkAddressCallback

Ƭ **QChatRequestLinkAddressCallback**: (`rescode`: `number`, `result`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | `number` |
| `result` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/plugin_def.ts:2](https://github.com/netease-im/node-nim/blob/7b4b4b3/ts/nim_def/plugin_def.ts#L2)
