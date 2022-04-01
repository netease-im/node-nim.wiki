# Interface: NIMPluginAPI

[def/plugin_def](../wiki/def.plugin_def).NIMPluginAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.plugin_def.NIMPluginAPI#initeventhandlers)
- [ChatRoomRequestEnterAsync](../wiki/def.plugin_def.NIMPluginAPI#chatroomrequestenterasync)
- [QChatRequestLinkAddress](../wiki/def.plugin_def.NIMPluginAPI#qchatrequestlinkaddress)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/plugin_def.ts:5](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/plugin_def.ts#L5)

___

### ChatRoomRequestEnterAsync

▸ **ChatRoomRequestEnterAsync**(`room_id`, `cb`, `ext`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `cb` | [`ChatRoomRequestEnterCallback`](../wiki/def.plugin_def#chatroomrequestentercallback) |
| `ext` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/plugin_def.ts:7](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/plugin_def.ts#L7)

___

### QChatRequestLinkAddress

▸ **QChatRequestLinkAddress**(`ip_version`, `cb`, `ext`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `ip_version` | `number` |
| `cb` | [`QChatRequestLinkAddressCallback`](../wiki/def.plugin_def#qchatrequestlinkaddresscallback) |
| `ext` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/plugin_def.ts:9](https://github.com/netease-im/node-nim/blob/4a1615b/ts/def/plugin_def.ts#L9)
