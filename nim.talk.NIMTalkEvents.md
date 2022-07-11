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

[ts/nim/talk.ts:16](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/talk.ts#L16)

___

### receiveMsg

• **receiveMsg**: [[`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)]

接收消息

#### Defined in

[ts/nim/talk.ts:18](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/talk.ts#L18)

___

### receiveMsgs

• **receiveMsgs**: [[`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[]]

批量接收消息，如离线/漫游消息

#### Defined in

[ts/nim/talk.ts:20](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/talk.ts#L20)

___

### recallMsgs

• **recallMsgs**: [`number`, [`RecallMsgNotify`](../wiki/nim_def.talk_def.RecallMsgNotify)[]]

消息撤回通知

#### Defined in

[ts/nim/talk.ts:22](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/talk.ts#L22)

___

### receiveBroadcastMsg

• **receiveBroadcastMsg**: [[`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage)]

接收广播消息

#### Defined in

[ts/nim/talk.ts:24](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/talk.ts#L24)

___

### receiveBroadcastMsgs

• **receiveBroadcastMsgs**: [[`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage)[]]

批量接收广播消息

#### Defined in

[ts/nim/talk.ts:26](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/talk.ts#L26)
