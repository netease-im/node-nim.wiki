# Module: chatroom\_def/chatroom\_def

## Table of contents

### Enumerations

- [NIMChatRoomLoginState](../wiki/chatroom_def.chatroom_def.NIMChatRoomLoginState)
- [NIMChatRoomEnterStep](../wiki/chatroom_def.chatroom_def.NIMChatRoomEnterStep)
- [NIMChatRoomExitReason](../wiki/chatroom_def.chatroom_def.NIMChatRoomExitReason)
- [NIMChatRoomLinkCondition](../wiki/chatroom_def.chatroom_def.NIMChatRoomLinkCondition)
- [NIMChatRoomMsgType](../wiki/chatroom_def.chatroom_def.NIMChatRoomMsgType)
- [NIMChatRoomClientType](../wiki/chatroom_def.chatroom_def.NIMChatRoomClientType)
- [NIMChatRoomProxyType](../wiki/chatroom_def.chatroom_def.NIMChatRoomProxyType)
- [NIMChatRoomGetMemberType](../wiki/chatroom_def.chatroom_def.NIMChatRoomGetMemberType)
- [NIMChatRoomMemberAttribute](../wiki/chatroom_def.chatroom_def.NIMChatRoomMemberAttribute)
- [NIMChatRoomOnlineState](../wiki/chatroom_def.chatroom_def.NIMChatRoomOnlineState)
- [NIMChatRoomGuestFlag](../wiki/chatroom_def.chatroom_def.NIMChatRoomGuestFlag)
- [NIMChatRoomNotificationId](../wiki/chatroom_def.chatroom_def.NIMChatRoomNotificationId)

### Interfaces

- [NIMChatRoomLocation](../wiki/chatroom_def.chatroom_def.NIMChatRoomLocation)
- [ChatRoomIndependentEnterInfo](../wiki/chatroom_def.chatroom_def.ChatRoomIndependentEnterInfo)
- [ChatRoomAnoymityEnterInfo](../wiki/chatroom_def.chatroom_def.ChatRoomAnoymityEnterInfo)
- [ChatRoomEnterInfoValue](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue)
- [ChatRoomEnterInfo](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo)
- [ChatRoomMessageSetting](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting)
- [ChatRoomMessage](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)
- [ChatRoomNotification](../wiki/chatroom_def.chatroom_def.ChatRoomNotification)
- [ChatRoomGetMembersParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters)
- [ChatRoomGetMembersByTagParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersByTagParameters)
- [ChatRoomGetMsgHistoryParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryParameters)
- [ChatRoomSetMemberAttributeParameters](../wiki/chatroom_def.chatroom_def.ChatRoomSetMemberAttributeParameters)
- [ChatRoomMemberInfo](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)
- [ChatRoomQueueElement](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)
- [ChatRoomQueueOfferOption](../wiki/chatroom_def.chatroom_def.ChatRoomQueueOfferOption)
- [ChatRoomUpdateTagsInfo](../wiki/chatroom_def.chatroom_def.ChatRoomUpdateTagsInfo)
- [ChatRoomInfo](../wiki/chatroom_def.chatroom_def.ChatRoomInfo)

### Type Aliases

- [GetMembersCallback](../wiki/chatroom_def.chatroom_def#getmemberscallback)
- [GetMembersCountByTagCallback](../wiki/chatroom_def.chatroom_def#getmemberscountbytagcallback)
- [GetMsgHistoryCallback](../wiki/chatroom_def.chatroom_def#getmsghistorycallback)
- [SetMemberAttributeCallback](../wiki/chatroom_def.chatroom_def#setmemberattributecallback)
- [GetChatRoomInfoCallback](../wiki/chatroom_def.chatroom_def#getchatroominfocallback)
- [KickMemberCallback](../wiki/chatroom_def.chatroom_def#kickmembercallback)
- [TempMuteMemberCallback](../wiki/chatroom_def.chatroom_def#tempmutemembercallback)
- [UpdateRoomInfoCallback](../wiki/chatroom_def.chatroom_def#updateroominfocallback)
- [UpdateMyRoomRoleCallback](../wiki/chatroom_def.chatroom_def#updatemyroomrolecallback)
- [UpdateLocationCallback](../wiki/chatroom_def.chatroom_def#updatelocationcallback)
- [UpdateTagsCallback](../wiki/chatroom_def.chatroom_def#updatetagscallback)
- [QueueOfferCallback](../wiki/chatroom_def.chatroom_def#queueoffercallback)
- [QueuePollCallback](../wiki/chatroom_def.chatroom_def#queuepollcallback)
- [QueueListCallback](../wiki/chatroom_def.chatroom_def#queuelistcallback)
- [QueueDropCallback](../wiki/chatroom_def.chatroom_def#queuedropcallback)
- [QueueHeaderCallback](../wiki/chatroom_def.chatroom_def#queueheadercallback)
- [QueueBatchUpdateCallback](../wiki/chatroom_def.chatroom_def#queuebatchupdatecallback)

## Type Aliases

### GetMembersCallback

Ƭ **GetMembersCallback**: (`room_id`: `number`, `error_code`: `number`, `infos`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `infos`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `infos` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[] |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:416](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L416)

___

### GetMembersCountByTagCallback

Ƭ **GetMembersCountByTagCallback**: (`room_id`: `number`, `error_code`: `number`, `count`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `count` | `number` |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:417](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L417)

___

### GetMsgHistoryCallback

Ƭ **GetMsgHistoryCallback**: (`room_id`: `number`, `error_code`: `number`, `msgs`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `msgs`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `msgs` | [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[] |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:418](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L418)

___

### SetMemberAttributeCallback

Ƭ **SetMemberAttributeCallback**: (`room_id`: `number`, `error_code`: `number`, `info`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `info` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo) |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:419](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L419)

___

### GetChatRoomInfoCallback

Ƭ **GetChatRoomInfoCallback**: (`room_id`: `number`, `error_code`: `number`, `info`: [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo)) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `info` | [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo) |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:420](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L420)

___

### KickMemberCallback

Ƭ **KickMemberCallback**: (`room_id`: `number`, `error_code`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `error_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:421](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L421)

___

### TempMuteMemberCallback

Ƭ **TempMuteMemberCallback**: (`room_id`: `number`, `error_code`: `number`, `info`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `info` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo) |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:422](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L422)

___

### UpdateRoomInfoCallback

Ƭ **UpdateRoomInfoCallback**: (`room_id`: `number`, `error_code`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `error_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:423](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L423)

___

### UpdateMyRoomRoleCallback

Ƭ **UpdateMyRoomRoleCallback**: (`room_id`: `number`, `error_code`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `error_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:424](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L424)

___

### UpdateLocationCallback

Ƭ **UpdateLocationCallback**: (`room_id`: `number`, `error_code`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `error_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:425](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L425)

___

### UpdateTagsCallback

Ƭ **UpdateTagsCallback**: (`room_id`: `number`, `error_code`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `error_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:426](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L426)

___

### QueueOfferCallback

Ƭ **QueueOfferCallback**: (`room_id`: `number`, `error_code`: `number`, `element`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:427](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L427)

___

### QueuePollCallback

Ƭ **QueuePollCallback**: (`room_id`: `number`, `error_code`: `number`, `element`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:428](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L428)

___

### QueueListCallback

Ƭ **QueueListCallback**: (`room_id`: `number`, `error_code`: `number`, `queue`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[]) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `queue`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `queue` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[] |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:429](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L429)

___

### QueueDropCallback

Ƭ **QueueDropCallback**: (`room_id`: `number`, `error_code`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `error_code`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:430](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L430)

___

### QueueHeaderCallback

Ƭ **QueueHeaderCallback**: (`room_id`: `number`, `error_code`: `number`, `element`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:431](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L431)

___

### QueueBatchUpdateCallback

Ƭ **QueueBatchUpdateCallback**: (`room_id`: `number`, `error_code`: `number`, `not_in_queue`: `string`[]) => `void`

#### Type declaration

▸ (`room_id`, `error_code`, `not_in_queue`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `error_code` | `number` |
| `not_in_queue` | `string`[] |

##### Returns

`void`

#### Defined in

[ts/chatroom_def/chatroom_def.ts:432](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom_def/chatroom_def.ts#L432)
