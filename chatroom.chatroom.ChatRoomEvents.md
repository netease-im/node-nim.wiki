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

ts/chatroom/chatroom.ts:47

___

### exit

• **exit**: [`number`, `number`, [`NIMChatRoomExitReason`](../wiki/chatroom_def.chatroom_def.NIMChatRoomExitReason)]

登出、被踢

#### Defined in

ts/chatroom/chatroom.ts:49

___

### sendMsg

• **sendMsg**: [`number`, `number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)]

发送消息

#### Defined in

ts/chatroom/chatroom.ts:51

___

### receiveMsg

• **receiveMsg**: [`number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)]

接收消息

#### Defined in

ts/chatroom/chatroom.ts:53

___

### receiveMsgs

• **receiveMsgs**: [`number`, [`ChatRoomMessage`](../wiki/chatroom_def.chatroom_def.ChatRoomMessage)[]]

接收批量消息

#### Defined in

ts/chatroom/chatroom.ts:55

___

### notification

• **notification**: [`number`, [`ChatRoomNotification`](../wiki/chatroom_def.chatroom_def.ChatRoomNotification)]

通知

#### Defined in

ts/chatroom/chatroom.ts:57

___

### linkCondition

• **linkCondition**: [`number`, [`NIMChatRoomLinkCondition`](../wiki/chatroom_def.chatroom_def.NIMChatRoomLinkCondition)]

服务连接情况

#### Defined in

ts/chatroom/chatroom.ts:59
