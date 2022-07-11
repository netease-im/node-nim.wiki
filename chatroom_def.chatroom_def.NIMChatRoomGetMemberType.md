# Enumeration: NIMChatRoomGetMemberType

[chatroom_def/chatroom_def](../wiki/chatroom_def.chatroom_def).NIMChatRoomGetMemberType

## Table of contents

### Enumeration Members

- [kNIMChatRoomGetMemberTypeSolid](../wiki/chatroom_def.chatroom_def.NIMChatRoomGetMemberType#knimchatroomgetmembertypesolid)
- [kNIMChatRoomGetMemberTypeTemp](../wiki/chatroom_def.chatroom_def.NIMChatRoomGetMemberType#knimchatroomgetmembertypetemp)
- [kNIMChatRoomGetMemberTypeSolidOL](../wiki/chatroom_def.chatroom_def.NIMChatRoomGetMemberType#knimchatroomgetmembertypesolidol)
- [kNIMChatRoomGetMemberTypeTempOL](../wiki/chatroom_def.chatroom_def.NIMChatRoomGetMemberType#knimchatroomgetmembertypetempol)

## Enumeration Members

### kNIMChatRoomGetMemberTypeSolid

• **kNIMChatRoomGetMemberTypeSolid** = ``0``

固定成员,固定成员,包括创建者,管理员,普通等级用户,受限用户(禁言+黑名单)即使非在线也可以在列表中看到,有数量限制,查询时时间戳使用"updatetime"

#### Defined in

[ts/chatroom_def/chatroom_def.ts:61](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L61)

___

### kNIMChatRoomGetMemberTypeTemp

• **kNIMChatRoomGetMemberTypeTemp** = ``1``

非固定成员,非固定成员,又称临时成员,只有在线时才能在列表中看到,数量无上限,查询时时间戳使用"进入聊天室时间"

#### Defined in

[ts/chatroom_def/chatroom_def.ts:63](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L63)

___

### kNIMChatRoomGetMemberTypeSolidOL

• **kNIMChatRoomGetMemberTypeSolidOL** = ``2``

在线固定成员 查询时时间戳使用"updatetime"

#### Defined in

[ts/chatroom_def/chatroom_def.ts:65](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L65)

___

### kNIMChatRoomGetMemberTypeTempOL

• **kNIMChatRoomGetMemberTypeTempOL** = ``3``

非固定成员(反向查询) 查询时时间戳使用"进入聊天室时间"

#### Defined in

[ts/chatroom_def/chatroom_def.ts:67](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/chatroom_def/chatroom_def.ts#L67)
