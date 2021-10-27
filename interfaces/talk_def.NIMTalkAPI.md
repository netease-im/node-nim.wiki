[node-nim](../README.md) / [Exports](../modules.md) / [talk\_def](../modules/talk_def.md) / NIMTalkAPI

# Interface: NIMTalkAPI

[talk_def](../modules/talk_def.md).NIMTalkAPI

## Table of contents

### Methods

- [GetAttachmentPathFromMsg](talk_def.NIMTalkAPI.md#getattachmentpathfrommsg)
- [RecallMsg](talk_def.NIMTalkAPI.md#recallmsg)
- [RegMessageFilter](talk_def.NIMTalkAPI.md#regmessagefilter)
- [RegRecallMsgsCb](talk_def.NIMTalkAPI.md#regrecallmsgscb)
- [RegReceiveBroadcastMsgCb](talk_def.NIMTalkAPI.md#regreceivebroadcastmsgcb)
- [RegReceiveBroadcastMsgsCb](talk_def.NIMTalkAPI.md#regreceivebroadcastmsgscb)
- [RegReceiveCb](talk_def.NIMTalkAPI.md#regreceivecb)
- [RegReceiveMessagesCb](talk_def.NIMTalkAPI.md#regreceivemessagescb)
- [RegSendMsgCb](talk_def.NIMTalkAPI.md#regsendmsgcb)
- [RegTeamNotificationFilter](talk_def.NIMTalkAPI.md#regteamnotificationfilter)
- [ReplyMessage](talk_def.NIMTalkAPI.md#replymessage)
- [SendMsg](talk_def.NIMTalkAPI.md#sendmsg)
- [StopSendMsg](talk_def.NIMTalkAPI.md#stopsendmsg)

## Methods

### GetAttachmentPathFromMsg

▸ **GetAttachmentPathFromMsg**(`msg`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |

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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `notify_msg` | `string` |
| `cb` | [`NIMRecallMsgsCallback`](talk_def.NIMRecallMsgsCallback.md) |
| `param` | [`NIMRecallMsgParam`](talk_def.NIMRecallMsgParam.md) |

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
| `cb` | [`NIMMessageFilterCallback`](talk_def.NIMMessageFilterCallback.md) |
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
| `cb` | [`NIMRecallMsgsCallback`](talk_def.NIMRecallMsgsCallback.md) |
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
| `cb` | [`NIMReceiveBroadcastMsgCallback`](talk_def.NIMReceiveBroadcastMsgCallback.md) |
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
| `cb` | [`NIMReceiveBroadcastMsgsCallback`](talk_def.NIMReceiveBroadcastMsgsCallback.md) |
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
| `cb` | [`NIMReceiveMsgCallback`](talk_def.NIMReceiveMsgCallback.md) |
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
| `cb` | [`NIMReceiveMsgsCallback`](talk_def.NIMReceiveMsgsCallback.md) |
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
| `cb` | [`NIMSendMsgAckCallback`](talk_def.NIMSendMsgAckCallback.md) |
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
| `cb` | [`NIMTeamNotificationFilterCallback`](talk_def.NIMTeamNotificationFilterCallback.md) |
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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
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
| `msg` | [`NIMMessage`](talk_def.NIMMessage.md) |
| `json_extension` | `string` |
| `fileUploadProgressCb` | [`NIMFileUpPrgCallback`](talk_def.NIMFileUpPrgCallback.md) |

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
| `type` | [`NIMMessageType`](../enums/msglog_def.NIMMessageType.md) |
| `json_extension` | `string` |

#### Returns

`void`

#### Defined in

[ts/api/talk_def.ts:139](https://github.com/netease-im/node-nim/blob/c98a915/ts/api/talk_def.ts#L139)
