# Interface: NIMMsgLogEvents

[nim/msglog](../wiki/nim.msglog).NIMMsgLogEvents

## Table of contents

### Properties

- [localMsgDeleted](../wiki/nim.msglog.NIMMsgLogEvents#localmsgdeleted)
- [onlineMsgDeleted](../wiki/nim.msglog.NIMMsgLogEvents#onlinemsgdeleted)
- [msgStatusChanged](../wiki/nim.msglog.NIMMsgLogEvents#msgstatuschanged)

## Properties

### localMsgDeleted

• **localMsgDeleted**: [[`DeleteMsglogSelfNotifyItemInfo`](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyItemInfo)[]]

单向删除消息记录通知

#### Defined in

[ts/nim/msglog.ts:40](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/msglog.ts#L40)

___

### onlineMsgDeleted

• **onlineMsgDeleted**: [[`DeleteMsglogSelfNotifyParam`](../wiki/nim_def.msglog_def.DeleteMsglogSelfNotifyParam)[]]

删除某一会话的云端的历史记录通知

#### Defined in

[ts/nim/msglog.ts:42](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/msglog.ts#L42)

___

### msgStatusChanged

• **msgStatusChanged**: [[`MessageStatusChangedResult`](../wiki/nim_def.msglog_def.MessageStatusChangedResult)]

消息状态变更

#### Defined in

[ts/nim/msglog.ts:44](https://github.com/netease-im/node-nim/blob/f2a7b3b/ts/nim/msglog.ts#L44)
