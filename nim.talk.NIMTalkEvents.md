# Interface: NIMTalkEvents

[nim/talk](../wiki/nim.talk).NIMTalkEvents

## Table of contents

### Properties

- [sendMsg](../wiki/nim.talk.NIMTalkEvents#sendmsg)
- [receiveMsg](../wiki/nim.talk.NIMTalkEvents#receivemsg)
- [receiveMsgs](../wiki/nim.talk.NIMTalkEvents#receivemsgs)
- [recallMsgs](../wiki/nim.talk.NIMTalkEvents#recallmsgs)
- [receiveBroadcastMsg](../wiki/nim.talk.NIMTalkEvents#receivebroadcastmsg)
- [receiveBroadcastMsgs](../wiki/nim.talk.NIMTalkEvents#receivebroadcastmsgs)

## Properties

### sendMsg

• **sendMsg**: [[`SendMessageArc`](../wiki/nim_def.talk_def.SendMessageArc)]

发送消息回调

#### Defined in

[ts/nim/talk.ts:17](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/talk.ts#L17)

___

### receiveMsg

• **receiveMsg**: [[`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)]

接收消息

#### Defined in

[ts/nim/talk.ts:19](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/talk.ts#L19)

___

### receiveMsgs

• **receiveMsgs**: [[`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[]]

批量接收消息，如离线/漫游消息

#### Defined in

[ts/nim/talk.ts:21](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/talk.ts#L21)

___

### recallMsgs

• **recallMsgs**: [`number`, [`RecallMsgNotify`](../wiki/nim_def.talk_def.RecallMsgNotify)[]]

消息撤回通知

#### Defined in

[ts/nim/talk.ts:23](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/talk.ts#L23)

___

### receiveBroadcastMsg

• **receiveBroadcastMsg**: [[`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage)]

接收广播消息

#### Defined in

[ts/nim/talk.ts:25](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/talk.ts#L25)

___

### receiveBroadcastMsgs

• **receiveBroadcastMsgs**: [[`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage)[]]

批量接收广播消息

#### Defined in

[ts/nim/talk.ts:27](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim/talk.ts#L27)
