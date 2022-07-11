# Module: nim\_def/plugin\_def

## Table of contents

### Type Aliases

- [ChatRoomRequestEnterCallback](../wiki/nim_def.plugin_def#chatroomrequestentercallback)
- [QChatRequestLinkAddressCallback](../wiki/nim_def.plugin_def#qchatrequestlinkaddresscallback)

### Interfaces

- [NIMPluginAPI](../wiki/nim_def.plugin_def.NIMPluginAPI)

## Type Aliases

### ChatRoomRequestEnterCallback

Ƭ **ChatRoomRequestEnterCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: `string`) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | `string` |

##### Returns

`void`

#### Defined in

[ts/nim_def/plugin_def.ts:3](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/plugin_def.ts#L3)

___

### QChatRequestLinkAddressCallback

Ƭ **QChatRequestLinkAddressCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: `string`[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/plugin_def.ts:4](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/plugin_def.ts#L4)
