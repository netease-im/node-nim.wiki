# Interface: NIMPluginAPI

[nim_def/plugin_def](../wiki/nim_def.plugin_def).NIMPluginAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/nim_def.plugin_def.NIMPluginAPI#initeventhandlers)
- [ChatRoomRequestEnterAsync](../wiki/nim_def.plugin_def.NIMPluginAPI#chatroomrequestenterasync)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

ts/nim_def/plugin_def.ts:6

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

#### Defined in

ts/nim_def/plugin_def.ts:8
