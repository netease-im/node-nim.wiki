# Interface: NIMPluginAPI

[nim_def/plugin_def](../wiki/nim_def.plugin_def).NIMPluginAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.plugin_def.NIMPluginAPI#initeventhandlers)
- [ChatRoomRequestEnterAsync](../wiki/nim_def.plugin_def.NIMPluginAPI#chatroomrequestenterasync)
- [QChatRequestLinkAddress](../wiki/nim_def.plugin_def.NIMPluginAPI#qchatrequestlinkaddress)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

___

### ChatRoomRequestEnterAsync

▸ **ChatRoomRequestEnterAsync**(`room_id`, `cb`, `ext`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `cb` | [`ChatRoomRequestEnterCallback`](../wiki/nim_def.plugin_def#chatroomrequestentercallback) |
| `ext` | `string` |

#### Returns

`void`

___

### QChatRequestLinkAddress

▸ **QChatRequestLinkAddress**(`ip_version`, `cb`, `ext`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `ip_version` | `number` |
| `cb` | [`QChatRequestLinkAddressCallback`](../wiki/nim_def.plugin_def#qchatrequestlinkaddresscallback) |
| `ext` | `string` |

#### Returns

`void`
