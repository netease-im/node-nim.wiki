# Module: nim\_def/talk\_def

## Table of contents

### Interfaces

- [SendMessageArc](../wiki/nim_def.talk_def.SendMessageArc)
- [BroadcastMessage](../wiki/nim_def.talk_def.BroadcastMessage)
- [RecallMsgNotify](../wiki/nim_def.talk_def.RecallMsgNotify)
- [NIMTalkAPI](../wiki/nim_def.talk_def.NIMTalkAPI)

### Type Aliases

- [SendMsgAckCallback](../wiki/nim_def.talk_def#sendmsgackcallback)
- [ReceiveMsgCallback](../wiki/nim_def.talk_def#receivemsgcallback)
- [ReceiveMsgsCallback](../wiki/nim_def.talk_def#receivemsgscallback)
- [RecallMsgsCallback](../wiki/nim_def.talk_def#recallmsgscallback)
- [ReceiveBroadcastMsgCallback](../wiki/nim_def.talk_def#receivebroadcastmsgcallback)
- [ReceiveBroadcastMsgsCallback](../wiki/nim_def.talk_def#receivebroadcastmsgscallback)
- [TeamNotificationFilterCallback](../wiki/nim_def.talk_def#teamnotificationfiltercallback)
- [MessageFilterCallback](../wiki/nim_def.talk_def#messagefiltercallback)

## Type Aliases

### SendMsgAckCallback

Ƭ **SendMsgAckCallback**: (`result`: [`SendMessageArc`](../wiki/nim_def.talk_def.SendMessageArc)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`SendMessageArc`](../wiki/nim_def.talk_def.SendMessageArc) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talk_def.ts:37](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L37)

___

### ReceiveMsgCallback

Ƭ **ReceiveMsgCallback**: (`result`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talk_def.ts:38](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L38)

___

### ReceiveMsgsCallback

Ƭ **ReceiveMsgsCallback**: (`result`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/talk_def.ts:39](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L39)

___

### RecallMsgsCallback

Ƭ **RecallMsgsCallback**: (`rescode`: [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode), `result`: [`RecallMsgNotify`](../wiki/nim_def.talk_def.RecallMsgNotify)[]) => `void`

#### Type declaration

▸ (`rescode`, `result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `rescode` | [`NIMResCode`](../wiki/nim_def.client_def.NIMResCode) |
| `result` | [`RecallMsgNotify`](../wiki/nim_def.talk_def.RecallMsgNotify)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/talk_def.ts:40](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L40)

___

### ReceiveBroadcastMsgCallback

Ƭ **ReceiveBroadcastMsgCallback**: (`result`: [`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage)) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage) |

##### Returns

`void`

#### Defined in

[ts/nim_def/talk_def.ts:41](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L41)

___

### ReceiveBroadcastMsgsCallback

Ƭ **ReceiveBroadcastMsgsCallback**: (`result`: [`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage)[]) => `void`

#### Type declaration

▸ (`result`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`BroadcastMessage`](../wiki/nim_def.talk_def.BroadcastMessage)[] |

##### Returns

`void`

#### Defined in

[ts/nim_def/talk_def.ts:42](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L42)

___

### TeamNotificationFilterCallback

Ƭ **TeamNotificationFilterCallback**: (`result`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)) => `boolean`

#### Type declaration

▸ (`result`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

##### Returns

`boolean`

#### Defined in

[ts/nim_def/talk_def.ts:43](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L43)

___

### MessageFilterCallback

Ƭ **MessageFilterCallback**: (`result`: [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage)) => `boolean`

#### Type declaration

▸ (`result`): `boolean`

##### Parameters

| Name | Type |
| :------ | :------ |
| `result` | [`IMMessage`](../wiki/nim_def.msglog_def.IMMessage) |

##### Returns

`boolean`

#### Defined in

[ts/nim_def/talk_def.ts:44](https://github.com/netease-im/node-nim/blob/dc5f28a/ts/nim_def/talk_def.ts#L44)
