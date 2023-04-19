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
- [ChatRoomConfig](../wiki/chatroom_def.chatroom_def.ChatRoomConfig)
- [ChatRoomEnterInfoValue](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfoValue)
- [ChatRoomEnterInfo](../wiki/chatroom_def.chatroom_def.ChatRoomEnterInfo)
- [ChatRoomMessageSetting](../wiki/chatroom_def.chatroom_def.ChatRoomMessageSetting)
- [ChatRoomMessage](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)
- [ChatRoomNotification](../wiki/chatroom_def.chatroom_def.ChatRoomNotification)
- [ChatRoomGetMembersParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersParameters)
- [ChatRoomGetMembersByTagParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMembersByTagParameters)
- [ChatRoomGetMsgHistoryParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryParameters)
- [ChatRoomGetMsgHistoryByTagsParameters](../wiki/chatroom_def.chatroom_def.ChatRoomGetMsgHistoryByTagsParameters)
- [ChatRoomSetMemberAttributeParameters](../wiki/chatroom_def.chatroom_def.ChatRoomSetMemberAttributeParameters)
- [ChatRoomMemberInfo](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)
- [ChatRoomQueueElement](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)
- [ChatRoomBatchMembers](../wiki/chatroom_def.chatroom_def.ChatRoomBatchMembers)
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

Ƭ **GetMembersCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `infos`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[]) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `infos`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `infos` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)[] |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:449

___

### GetMembersCountByTagCallback

Ƭ **GetMembersCountByTagCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `count`: `number`) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `count`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `count` | `number` |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:450

___

### GetMsgHistoryCallback

Ƭ **GetMsgHistoryCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `msgs`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `msgs`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `msgs` | [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[] |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:451

___

### SetMemberAttributeCallback

Ƭ **SetMemberAttributeCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `info`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `info` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:452

___

### GetChatRoomInfoCallback

Ƭ **GetChatRoomInfoCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `info`: [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `info` | [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:453

___

### KickMemberCallback

Ƭ **KickMemberCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:454

___

### TempMuteMemberCallback

Ƭ **TempMuteMemberCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `info`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `info`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `info` | [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:455

___

### UpdateRoomInfoCallback

Ƭ **UpdateRoomInfoCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:456

___

### UpdateMyRoomRoleCallback

Ƭ **UpdateMyRoomRoleCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:457

___

### UpdateLocationCallback

Ƭ **UpdateLocationCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:458

___

### UpdateTagsCallback

Ƭ **UpdateTagsCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:459

___

### QueueOfferCallback

Ƭ **QueueOfferCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `element`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:460

___

### QueuePollCallback

Ƭ **QueuePollCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `element`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:461

___

### QueueListCallback

Ƭ **QueueListCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `queue`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[]) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `queue`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `queue` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)[] |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:462

___

### QueueDropCallback

Ƭ **QueueDropCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:463

___

### QueueHeaderCallback

Ƭ **QueueHeaderCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `element`: [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement)) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `element`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `element` | [`ChatRoomQueueElement`](../wiki/chatroom_def.chatroom_def.ChatRoomQueueElement) |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:464

___

### QueueBatchUpdateCallback

Ƭ **QueueBatchUpdateCallback**: (`room_id`: `number`, `rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `not_in_queue`: `string`[]) => `void`

#### Type declaration

▸ (`room_id`, `rescode`, `not_in_queue`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `room_id` | `number` |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `not_in_queue` | `string`[] |

##### Returns

`void`

#### Defined in

ts/chatroom_def/chatroom_def.ts:465
