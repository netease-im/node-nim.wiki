# Interface: NIMTalkAPI

[def/talk_def](../wiki/def.talk_def).NIMTalkAPI

## Table of contents

### Methods

- [InitEventHandlers](../wiki/def.talk_def.NIMTalkAPI#initeventhandlers)
- [SendMsg](../wiki/def.talk_def.NIMTalkAPI#sendmsg)
- [StopSendMsg](../wiki/def.talk_def.NIMTalkAPI#stopsendmsg)
- [RecallMsg](../wiki/def.talk_def.NIMTalkAPI#recallmsg)
- [GetAttachmentPathFromMsg](../wiki/def.talk_def.NIMTalkAPI#getattachmentpathfrommsg)
- [ReplyMessage](../wiki/def.talk_def.NIMTalkAPI#replymessage)

## Methods

### InitEventHandlers

▸ **InitEventHandlers**(): `void`

#### Returns

`void`

#### Defined in

[ts/def/talk_def.ts:47](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talk_def.ts#L47)

___

### SendMsg

▸ **SendMsg**(`msg`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/talk_def.ts:49](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talk_def.ts#L49)

___

### StopSendMsg

▸ **StopSendMsg**(`clientMsgId`, `type`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `type` | [`NIMMessageType`](../wiki/def.msglog_def.NIMMessageType) |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/talk_def.ts:52](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talk_def.ts#L52)

___

### RecallMsg

▸ **RecallMsg**(`msg`, `notify_msg`, `cb`, `apnstext`, `pushpayloadconst`, `jsonExtension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `notify_msg` | `string` |
| `cb` | [`RecallMsgsCallback`](../wiki/def.talk_def#recallmsgscallback) |
| `apnstext` | `string` |
| `pushpayloadconst` | `string` |
| `jsonExtension` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/talk_def.ts:56](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talk_def.ts#L56)

___

### GetAttachmentPathFromMsg

▸ **GetAttachmentPathFromMsg**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |

#### Returns

`string`

#### Defined in

[ts/def/talk_def.ts:63](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talk_def.ts#L63)

___

### ReplyMessage

▸ **ReplyMessage**(`msg`, `json_reply_msg`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`IMMessage`](../wiki/def.msglog_def.IMMessage) |
| `json_reply_msg` | `string` |

#### Returns

`void`

#### Defined in

[ts/def/talk_def.ts:65](https://github.com/netease-im/node-nim/blob/a766f58/ts/def/talk_def.ts#L65)
