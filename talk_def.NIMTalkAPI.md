# Interface: NIMTalkAPI

[talk_def](../wiki/talk_def).NIMTalkAPI

## Table of contents

### Methods

- [GetAttachmentPathFromMsg](../wiki/talk_def.NIMTalkAPI#getattachmentpathfrommsg)
- [RecallMsg](../wiki/talk_def.NIMTalkAPI#recallmsg)
- [RegMessageFilter](../wiki/talk_def.NIMTalkAPI#regmessagefilter)
- [RegRecallMsgsCb](../wiki/talk_def.NIMTalkAPI#regrecallmsgscb)
- [RegReceiveBroadcastMsgCb](../wiki/talk_def.NIMTalkAPI#regreceivebroadcastmsgcb)
- [RegReceiveBroadcastMsgsCb](../wiki/talk_def.NIMTalkAPI#regreceivebroadcastmsgscb)
- [RegReceiveCb](../wiki/talk_def.NIMTalkAPI#regreceivecb)
- [RegReceiveMessagesCb](../wiki/talk_def.NIMTalkAPI#regreceivemessagescb)
- [RegSendMsgCb](../wiki/talk_def.NIMTalkAPI#regsendmsgcb)
- [RegTeamNotificationFilter](../wiki/talk_def.NIMTalkAPI#regteamnotificationfilter)
- [ReplyMessage](../wiki/talk_def.NIMTalkAPI#replymessage)
- [SendMsg](../wiki/talk_def.NIMTalkAPI#sendmsg)
- [StopSendMsg](../wiki/talk_def.NIMTalkAPI#stopsendmsg)

## Methods

### GetAttachmentPathFromMsg

▸ **GetAttachmentPathFromMsg**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |

#### Returns

`string`

#### Defined in

[ts/api/talk_def.ts:162](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L162)

___

### RecallMsg

▸ **RecallMsg**(`msg`, `notify_msg`, `cb`, `param`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `notify_msg` | `string` |
| `cb` | [`NIMRecallMsgsCallback`](../wiki/talk_def.NIMRecallMsgsCallback) |
| `param` | [`NIMRecallMsgParam`](../wiki/talk_def.NIMRecallMsgParam) |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:157](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L157)

___

### RegMessageFilter

▸ **RegMessageFilter**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMMessageFilterCallback`](../wiki/talk_def.NIMMessageFilterCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:149](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L149)

___

### RegRecallMsgsCb

▸ **RegRecallMsgsCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMRecallMsgsCallback`](../wiki/talk_def.NIMRecallMsgsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:155](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L155)

___

### RegReceiveBroadcastMsgCb

▸ **RegReceiveBroadcastMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveBroadcastMsgCallback`](../wiki/talk_def.NIMReceiveBroadcastMsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:151](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L151)

___

### RegReceiveBroadcastMsgsCb

▸ **RegReceiveBroadcastMsgsCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveBroadcastMsgsCallback`](../wiki/talk_def.NIMReceiveBroadcastMsgsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:153](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L153)

___

### RegReceiveCb

▸ **RegReceiveCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveMsgCallback`](../wiki/talk_def.NIMReceiveMsgCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:143](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L143)

___

### RegReceiveMessagesCb

▸ **RegReceiveMessagesCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMReceiveMsgsCallback`](../wiki/talk_def.NIMReceiveMsgsCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:145](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L145)

___

### RegSendMsgCb

▸ **RegSendMsgCb**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMSendMsgAckCallback`](../wiki/talk_def.NIMSendMsgAckCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:132](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L132)

___

### RegTeamNotificationFilter

▸ **RegTeamNotificationFilter**(`cb`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `cb` | [`NIMTeamNotificationFilterCallback`](../wiki/talk_def.NIMTeamNotificationFilterCallback) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:147](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L147)

___

### ReplyMessage

▸ **ReplyMessage**(`msg`, `jason_obj`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `jason_obj` | `any` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:164](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L164)

___

### SendMsg

▸ **SendMsg**(`msg`, `json_extension`, `fileUploadProgressCb`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](../wiki/talk_def.NIMMessage) |
| `json_extension` | `string` |
| `fileUploadProgressCb` | [`NIMFileUpPrgCallback`](../wiki/talk_def.NIMFileUpPrgCallback) |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:135](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L135)

___

### StopSendMsg

▸ **StopSendMsg**(`clientMsgId`, `type`, `json_extension`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `clientMsgId` | `string` |
| `type` | [`NIMMessageType`](../wiki/msglog_def.NIMMessageType) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:139](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L139)
