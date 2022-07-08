# Interface: ChatRoom

[chatroom/chatroom](../wiki/chatroom.chatroom).ChatRoom

## Table of contents

### Methods

- [on](../wiki/chatroom.chatroom.ChatRoom#on)
- [once](../wiki/chatroom.chatroom.ChatRoom#once)

## Methods

### on

▸ **on**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"enter"`` |
| `listener` | (`room_id`: `number`, `step`: [`NIMChatRoomEnterStep`](../wiki/chatroom_def.chatroom_def.NIMChatRoomEnterStep), `error_code`: `number`, `info`: [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo), `my_info`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **on**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"exit"`` |
| `listener` | (`room_id`: `number`, `error_code`: `number`, `exit_reason`: [`NIMChatRoomExitReason`](../wiki/chatroom_def.chatroom_def.NIMChatRoomExitReason)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **on**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"sendMsg"`` |
| `listener` | (`room_id`: `number`, `error_code`: `number`, `message`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **on**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"receiveMsg"`` |
| `listener` | (`room_id`: `number`, `message`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **on**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"receiveMsgs"`` |
| `listener` | (`room_id`: `number`, `message`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **on**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"notification"`` |
| `listener` | (`room_id`: `number`, `notification`: [`ChatRoomNotification`](../wiki/chatroom_def.chatroom_def.ChatRoomNotification)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **on**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"linkCondition"`` |
| `listener` | (`room_id`: `number`, `condition`: [`NIMChatRoomLinkCondition`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLinkCondition)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

___

### once

▸ **once**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"enter"`` |
| `listener` | (`room_id`: `number`, `step`: [`NIMChatRoomEnterStep`](../wiki/chatroom_def.chatroom_def.NIMChatRoomEnterStep), `error_code`: `number`, `info`: [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo), `my_info`: [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **once**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"exit"`` |
| `listener` | (`room_id`: `number`, `error_code`: `number`, `exit_reason`: [`NIMChatRoomExitReason`](../wiki/chatroom_def.chatroom_def.NIMChatRoomExitReason)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **once**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"sendMsg"`` |
| `listener` | (`room_id`: `number`, `error_code`: `number`, `message`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **once**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"receiveMsg"`` |
| `listener` | (`room_id`: `number`, `message`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **once**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"receiveMsgs"`` |
| `listener` | (`room_id`: `number`, `message`: [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **once**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"notification"`` |
| `listener` | (`room_id`: `number`, `notification`: [`ChatRoomNotification`](../wiki/chatroom_def.chatroom_def.ChatRoomNotification)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

▸ **once**(`event`, `listener`): [`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | ``"linkCondition"`` |
| `listener` | (`room_id`: `number`, `condition`: [`NIMChatRoomLinkCondition`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLinkCondition)) => `void` |

#### Returns

[`ChatRoom`](../wiki/chatroom.chatroom.ChatRoom)
