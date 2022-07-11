# Interface: ChatRoomEvents

[chatroom/chatroom](../wiki/chatroom.chatroom).ChatRoomEvents

## Table of contents

### Properties

- [enter](../wiki/chatroom.chatroom.ChatRoomEvents#enter)
- [exit](../wiki/chatroom.chatroom.ChatRoomEvents#exit)
- [sendMsg](../wiki/chatroom.chatroom.ChatRoomEvents#sendmsg)
- [receiveMsg](../wiki/chatroom.chatroom.ChatRoomEvents#receivemsg)
- [receiveMsgs](../wiki/chatroom.chatroom.ChatRoomEvents#receivemsgs)
- [notification](../wiki/chatroom.chatroom.ChatRoomEvents#notification)
- [linkCondition](../wiki/chatroom.chatroom.ChatRoomEvents#linkcondition)

## Properties

### enter

• **enter**: [`number`, [`NIMChatRoomEnterStep`](../wiki/chatroom_def.chatroom_def.NIMChatRoomEnterStep), `number`, [`ChatRoomInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomInfo), [`ChatRoomMemberInfo`](../wiki/chatroom_def.chatroom_def.ChatRoomMemberInfo)]

登录

#### Defined in

[ts/chatroom/chatroom.ts:44](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L44)

___

### exit

• **exit**: [`number`, `number`, [`NIMChatRoomExitReason`](../wiki/chatroom_def.chatroom_def.NIMChatRoomExitReason)]

登出、被踢

#### Defined in

[ts/chatroom/chatroom.ts:46](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L46)

___

### sendMsg

• **sendMsg**: [`number`, `number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)]

发送消息

#### Defined in

[ts/chatroom/chatroom.ts:48](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L48)

___

### receiveMsg

• **receiveMsg**: [`number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)]

接收消息

#### Defined in

[ts/chatroom/chatroom.ts:50](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L50)

___

### receiveMsgs

• **receiveMsgs**: [`number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]]

接收批量消息

#### Defined in

[ts/chatroom/chatroom.ts:52](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L52)

___

### notification

• **notification**: [`number`, [`ChatRoomNotification`](../wiki/chatroom_def.chatroom_def.ChatRoomNotification)]

通知

#### Defined in

[ts/chatroom/chatroom.ts:54](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L54)

___

### linkCondition

• **linkCondition**: [`number`, [`NIMChatRoomLinkCondition`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLinkCondition)]

服务连接情况

#### Defined in

[ts/chatroom/chatroom.ts:56](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/chatroom/chatroom.ts#L56)
