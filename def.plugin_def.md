# Module: def/plugin\_def

## Table of contents

### Type aliases

- [ChatRoomRequestEnterCallback](../wiki/def.plugin_def#chatroomrequestentercallback)
- [QChatRequestLinkAddressCallback](../wiki/def.plugin_def#qchatrequestlinkaddresscallback)

### Interfaces

- [NIMPluginAPI](../wiki/def.plugin_def.NIMPluginAPI)

## Type aliases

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

[ts/def/plugin_def.ts:1](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/plugin_def.ts#L1)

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

[ts/def/plugin_def.ts:2](https://github.com/netease-im/node-nim/blob/4de4179/ts/def/plugin_def.ts#L2)
